# Mixtape — Codebase Map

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
(consecutive-day listening) *and* `today.weekday() != 6` (today isn't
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