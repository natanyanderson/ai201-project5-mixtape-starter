# Mixtape Bug Hunt — Submission

## AI Usage

I used an AI tool as a debugging partner during this project, mainly to pressure-test the issues I spotted and to help me reproduce each bug before fixing it. When I read a service file and suspected where the bug was, I used AI to confirm my understanding of the suspicious code — for example, what `datetime.weekday()` returns for Sunday, and what a `[:-1]` slice does to a list. I then reproduced every bug myself in a Flask shell with controlled inputs and confirmed the actual behavior against real data before changing any code.

The most useful moment was a case where AI and I were both wrong to trust the code at face value. Issue #3 (duplicate songs in search) *looked* like a real bug — the query does an outer join on tags, which should multiply rows for multi-tag songs — and the seed data even claimed it "exposes Issue #3." But when I actually ran the search in the shell, every song came back exactly once, because SQLAlchemy's ORM deduplicates identical entities. Rather than write a fix for behavior I couldn't reproduce, I switched to Issue #2 instead. This confirmed why the reproduce-before-fixing discipline matters: reading the code alone would have led me to "fix" a bug that wasn't actually manifesting.

## Codebase Map

Mixtape is a Flask app with a layered structure. Routes handle HTTP and immediately delegate to a service; all business logic lives in the `services/` layer; `models.py` defines the data.

**Main files:**
- `app.py` — Flask application factory. Sets up the database and registers four blueprints (songs, playlists, users, feed).
- `models.py` — SQLAlchemy models: User, Song, Tag, Playlist, ListeningEvent, Rating, Notification. Uses association tables for friendships, song tags, and playlist entries. The `playlist_entries` table is a join table with an extra `position` column, so songs in a playlist have an explicit order rather than just insertion order.
- `routes/` — Thin HTTP layer (songs, playlists, users, feed). Each route parses the request and calls a service function.
- `services/` — Where all the logic (and all the bugs) live: `streak_service`, `feed_service`, `search_service`, `notification_service`, `playlist_service`.
- `seed_data.py` — Populates the database with 5 users, 25 songs (with 0, 1, and 3+ tags), 3 playlists, listening events, and existing streaks/notifications.

**Traced data flow — a user's listening streak updates:**
When a user listens to a song, `record_listening_event(user_id, song_id)` in `streak_service.py` creates a `ListeningEvent` and calls `update_listening_streak(user, now)`. That function compares `now.date()` to the user's `last_listened_at.date()`: if the gap is 0 days it does nothing, if it's 1 day it increments the streak, otherwise it resets the streak to 1. The updated streak is stored on the User row and committed.

**Pattern I noticed:** Every route delegates immediately to a service function — routes do request parsing and response formatting, while all business logic lives in `services/`. That's why the README says every bug is traceable from a route back to its service.

## Issue #1 — My listening streak keeps resetting

**How I reproduced it:** In a Flask shell, I set a user's `last_listened_at` to a Saturday and called `update_listening_streak(user, now)` with `now` set to the following Sunday, with the user's streak at 5. A correct streak should increment to 6 (consecutive days), but it reset to 1.

**How I found the root cause:** I traced from the symptom (streak resets) into `services/streak_service.py` → `update_listening_streak()`. Reading the streak-increment condition line by line, I found the increment was gated on `today.weekday() != 6` in addition to `days_since_last == 1`.

**The root cause:** Python's `datetime.weekday()` returns 6 for Sunday. The increment branch was written as `elif days_since_last == 1 and today.weekday() != 6:`, so on Sundays the condition failed even when the user had listened exactly one day earlier. The code then fell through to the `else` branch, which resets the streak to 1. There was no legitimate reason for the Sunday exclusion — it was simply an incorrect condition.

**The fix and side-effect check:** I removed the `and today.weekday() != 6` clause so the branch reads `elif days_since_last == 1:`. I verified the fix by re-running the reproduction (Saturday → Sunday now correctly increments to 6) and confirmed the normal path still works by testing a Monday → Tuesday pair, which also increments to 6. No other code references `weekday()` in the streak logic, so nothing else was affected.

## Issue #5 — The last song in a playlist never shows up

**How I reproduced it:** In a Flask shell, I took a seeded playlist and counted the rows in the `playlist_entries` join table for it (7 songs). I then called `get_playlist_songs(playlist.id)` and it returned only 6 songs — one fewer than the playlist actually contained. The missing one was always the last by position.

**How I found the root cause:** I traced from the symptom into `services/playlist_service.py` → `get_playlist_songs()`. The query itself was correct — it joined `playlist_entries`, filtered by playlist, and ordered by ascending position. The problem was in the return statement.

**The root cause:** The function returned `[song.to_dict() for song in songs[:-1]]`. The slice `[:-1]` returns every element of the list except the last one, so the final song in the ordered playlist was always dropped before the response was built. Because the songs were ordered by position, the dropped song was consistently the last one in the playlist.

**The fix and side-effect check:** I changed `songs[:-1]` to `songs` so the full ordered list is returned. I verified by re-running the reproduction — the service now returns 7 songs matching the join-table count. Ordering was unaffected because the `order_by(asc(position))` clause was untouched, so songs still come back in playlist order.

## Issue #2 — Friends Listening Now shows people from yesterday

**How I reproduced it:** In a Flask shell, I took a user (nova) and counted how many of her friends' listening events fell within the service's 24-hour threshold versus a realistic "now" window of 30 minutes. The 24-hour threshold matched 5 events, but only 3 were actually recent — the extra 2 were hours old. Those stale events are what cause friends who listened long ago to appear in a "listening now" feed.

**How I found the root cause:** I traced from the symptom into `services/feed_service.py` → `get_friends_listening_now()`. The query logic was correct — it filtered friends' events by a cutoff and deduplicated to one per friend. The problem was the cutoff value itself, defined at the top of the file as `RECENT_THRESHOLD = timedelta(hours=24)`.

**The root cause:** "Friends Listening Now" is meant to show who is actively listening in the present moment, but the recency threshold was set to 24 hours. Any friend who listened at any point in the previous day qualified as "listening now," so the feed surfaced people whose activity was hours or nearly a full day old.

**The fix and side-effect check:** I changed `RECENT_THRESHOLD` from `timedelta(hours=24)` to `timedelta(minutes=15)`, so the feed only includes genuinely recent activity. I verified by re-running the reproduction: after the change, only friends with events inside the 15-minute window appear, and older events correctly drop off. I checked the other function in the file, `get_activity_feed()`, and confirmed it does not use `RECENT_THRESHOLD` (its docstring states it intentionally returns recent events regardless of time), so the activity feed is unaffected by this change.