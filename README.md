# Trip Timetable

A single-page trip planner. The page itself holds no trip data.

Files in `data/` are trip bundles encrypted in the browser (AES-256-GCM). The key is never stored here: it travels only inside the share link, after the `#`, which browsers do not send to the server.
