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
choosing which to fix. Chosen: #3, #4, #5 (stretch: #1).
