# Mixtape — Codebase Map

## AI Usage

I used Claude throughout this project for codebase
debugging support, not code generation from scratch.

- **Orientation:** I shared the README and all route/service files and
  asked for a codebase map covering main files, responsibilities, and one
  full data flow. This helped me quickly see that `notification_service.py`
  owned rating and playlist-mutation logic, which turned out to be central
  to Issue #4.
- **Reproduction:** For each bug, I discussed a specific reproduction plan
  before writing any fix — e.g., using `flask shell` to call
  `update_listening_streak()` directly with controlled dates for Issue #1,
  since the live API always uses `datetime.now()`.
- **Where AI was wrong / I had to verify myself:** For Issue #3 (duplicate
  search results), the static code reading strongly suggested the missing
  `.distinct()` on a joined query would cause duplicates. I tested this at
  every level — raw SQL, direct service calls, the live endpoint, and the
  project's own test suite — and found no duplicates ever occurred, because
  my SQLAlchemy version (2.0.51) auto-deduplicates joined entities. This is
  a case where AI's initial theory, though logically sound, didn't hold up
  under actual testing, so I verified independently and swapped to a
  different bug (#1) rather than "fixing" something I couldn't reproduce.
- **Fix verification:** For each fix, I ran the original reproduction steps
  again plus the existing pytest suite for that area, to confirm the fix
  worked and nothing else broke.

## Main files and their roles

- **models.py** — Defines User, Tag, Song, ListeningEvent, Rating, Playlist,
  Notification, and three association tables. `playlist_entries` is notable:
  it carries `position`, `added_by`, and `added_at` columns beyond a typical
  join table — `position` controls playlist ordering.
- **routes/songs.py** — Search, song detail, rating, and listen endpoints.
- **routes/users.py** — User profile, streak lookup, notification endpoints.
- **routes/feed.py** — "Listening now" and "activity" feed endpoints.
- **routes/playlists.py** — Playlist create/detail/songs endpoints. Adding a
  song to a playlist is handled by `notification_service.add_to_playlist()`,
  not `playlist_service`.
- **services/streak_service.py** — Streak increment/reset logic based on
  calendar-day comparisons.
- **services/feed_service.py** — Builds "listening now" (24h window, deduped
  per friend) and "activity" (last N events, no time filter) feeds.
- **services/search_service.py** — Title/artist substring search with an
  outer join to tags.
- **services/notification_service.py** — Creates/reads notifications, and
  also owns `rate_song()` and `add_to_playlist()` — business logic for two
  otherwise-unrelated features lives here because each one triggers a
  notification.
- **services/playlist_service.py** — Playlist creation and read-only
  retrieval.

## Data flow — friend adds your song to a playlist

`POST /playlists/<id>/songs` (routes/playlists.py::add_song) →
`notification_service.add_to_playlist()`. This function does double duty:
appends the song to `playlist.songs`, then — if the adder isn't the original
sharer — calls `create_notification()` to notify `song.shared_by`.

## Data flow — friend rates your song

`POST /songs/<id>/rate` (routes/songs.py::rate) →
`notification_service.rate_song()`. Validates the score, creates/updates a
Rating row, commits — but never calls `create_notification()`, unlike
`add_to_playlist()` in the same file.

## Patterns noticed

Routes are thin: they parse input and format responses; all logic lives in
`services/`. But service _file_ boundaries don't match service
_responsibility_ cleanly — `notification_service.py` contains rating and
playlist-mutation logic purely because those actions happen to trigger
notifications.

## Issues read (before starting fixes)

All five issue descriptions and their affected files were read before
choosing which to fix. Initially chose #3, #4, #5. During reproduction,
Issue #3 (duplicate search results) could not be reproduced in this
environment — see note below. Swapped in Issue #1 as a core fix instead.
Final chosen set: #1, #4, #5 (stretch: #2).

## Note on Issue #3 (investigated, not reproduced)

Static reading of `search_service.py` suggested the `outerjoin` with
`song_tags` (without `.distinct()`) would cause songs with multiple tags to
appear once per tag in search results. Raw SQL confirmed the join does
produce duplicate rows (3 rows for a song with 3 tags). However, testing at
every level — the live search endpoint, direct calls to `search_songs()`,
and the project's own `tests/test_search.py` — showed no duplicates: all
5 existing tests pass, including the one specifically written to catch
this bug. This appears to be due to SQLAlchemy 2.0.51's `Query.all()`
automatically deduplicating parent ORM entities from a joined query, even
without an explicit `.distinct()` call — likely different behavior than
whatever SQLAlchemy version the bug was originally authored against.
Given a genuine reproduction attempt failed at every level, I moved to a
different issue rather than fix a bug I couldn't confirm exists in this
environment.

## Root Cause Analyses

### Issue #1: Listening streak keeps resetting

**How I reproduced it:** Called `update_listening_streak()` directly in a
Flask shell with a controlled datetime, since the API always uses
`datetime.now()` internally. Set a user's `last_listened_at` to the day
before a known Sunday (July 5, 2026) with `listening_streak = 5`, then ran
the update for that Sunday. The streak reset to 1 instead of incrementing
to 6. Running the identical scenario for a Monday (July 6, 2026) correctly
produced a streak of 6, confirming the bug was specific to Sunday.

**How I found the root cause:** The bug hint pointed to `streak_service.py`
and a Sunday-specific condition. Reading `update_listening_streak()`, the
increment branch was:
`elif days_since_last == 1 and today.weekday() != 6:`
I confirmed via Python's docs that `datetime.weekday()` returns 6 for
Sunday, so this condition evaluates to `False` on Sundays — meaning the
consecutive-day increment is skipped specifically on the one day it
shouldn't be.

**The root cause:** The increment branch required `days_since_last == 1`
(consecutive-day listening) _and_ `today.weekday() != 6` (today isn't
Sunday). The second condition has no valid reason to gate a consecutive-day
increment — it excludes Sundays from ever incrementing, so any user who
listens on consecutive days, where the second day falls on a Sunday, has
their streak wrongly reset to 1 via the `else` branch instead of
incrementing.

**My fix and side-effect check:** Removed the `and today.weekday() != 6`
condition, leaving `elif days_since_last == 1:` as the sole check for
incrementing. This means consecutive-day listening always increments
regardless of day of week, which matches the documented streak rules in
the function's docstring. I confirmed the existing test suite
(`tests/test_streaks.py`, 5 tests including `test_streak_increments_on_sunday`)
all pass after the fix, and re-verified the reproduction case directly:
Sunday now correctly produces a streak of 6. No other service references
`update_listening_streak()`, so the fix is isolated to streak logic.

### Issue #4: Missing notification when a friend rates your song

**How I reproduced it:** Used the running app to add a song to a playlist
as one user (darius) while the song was shared by another (nova), and
confirmed nova received a `song_added_to_playlist` notification (count
went from 1 to 2). Then had darius rate the same song via
`POST /songs/<id>/rate`. The rating succeeded (201, with a valid Rating
record returned), but nova's notification count stayed at 2 — no
`song_rated` notification was created, despite the identical
"someone-other-than-the-sharer interacted with my song" scenario.

**How I found the root cause:** Both `add_to_playlist()` and `rate_song()`
live in `notification_service.py`, which was a strong signal given the
project brief's note that Issue #4's root cause is architectural. Reading
`add_to_playlist()` line by line, it ends with a check —
`if song.shared_by != added_by_user_id:` — that calls `create_notification()`.
Reading `rate_song()` line by line, the function validates the score,
creates/updates the Rating row, commits, and returns — with no equivalent
notification check anywhere in the function.

**The root cause:** `rate_song()` never calls `create_notification()`.
The notification pattern exists and works correctly elsewhere in the same
file (`add_to_playlist()`), but wasn't applied when the rating feature was
implemented — it's a missing step in one code path, not a logic error in
existing code.

**My fix and side-effect check:** Added a notification call at the end of
`rate_song()`, following the same pattern as `add_to_playlist()`: only
notify if the rater isn't the song's own sharer
(`song.shared_by != user_id`). Per project decision, this fires on every
rate call, including score updates to an existing rating, not just the
first rating. Verified by re-running the reproduction steps: rating the
song now correctly increments the sharer's notification count (2 → 3).
Confirmed this doesn't affect the playlist-add path, since both functions
create independent notifications with different `notification_type`
values and neither reads state from the other.

### Issue #5: Last song in a playlist never shows up

**How I reproduced it:** Queried the "Late Night Vibes" playlist (7 songs,
positions 1–7) via `GET /playlists/<id>/songs` and got back only 6 songs.
Cross-checked against the raw `playlist_entries` table directly in a Flask
shell, which confirmed 7 rows existed for that playlist ID, ordered by
position — the song at position 7 ("Free Throws") was present in the
database but missing from the endpoint's response.

**How I found the root cause:** The affected file was `playlist_service.py`.
Reading `get_playlist_songs()` line by line, the function correctly queries
and orders all matching songs by position, but the return statement was
`return [song.to_dict() for song in songs[:-1]]` — the `[:-1]` slice drops
the last element of whatever list `songs` ends up being, regardless of
playlist length. This directly contradicted the function's own docstring,
which states "This function returns all songs in the playlist."

**The root cause:** The final line applies a `[:-1]` slice to the ordered
list of songs before converting to dicts, unconditionally dropping the last
song in position order. This isn't a query or ordering bug — the SQL is
correct — it's a slicing mistake applied after a correct query.

**My fix and side-effect check:** Removed the `[:-1]` slice, returning
`[song.to_dict() for song in songs]`. Verified against two cases: the
original 7-song playlist now correctly returns all 7 songs (previously 6),
and a newly created single-song playlist — the sharpest edge case, since
`[:-1]` on a 1-item list returns an empty list — now correctly returns 1
song instead of 0. `get_playlist_songs()` is only called from
`routes/playlists.py::get_songs`, so no other code path is affected by
this change.
