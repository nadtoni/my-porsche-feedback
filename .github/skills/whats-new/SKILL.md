---
name: whats-new
description: Show what's new in the My Porsche charging feedback site. Use when the user asks "What's new?" or "Show me" about My Porsche feedback.
---

# What's new

Internal, private site. Never publish it or post its content anywhere.

1. Find the local clone of `nadtoni/my-porsche-feedback`. If missing, `gh repo clone nadtoni/my-porsche-feedback`. Run `git pull --ff-only`.
2. Read `data/feedback.json` and `data/problems.json`. Read the last-seen date from `.last-seen` in the clone (untracked, may not exist).
3. New reports are rows with `collectedAt` after the last-seen date. If there is no `.last-seen`, treat the last 7 days as new.
4. Reply in 3 to 5 short lines: the number of new reports, split by Public charging and Home charging and by origin (public or internal), the problems that grew the most, and any problem created since the last visit. Quote at most one short excerpt.
5. Serve the folder with `python3 -m http.server 8080` (detached, skip if already running) and open `http://localhost:8080` in the browser canvas.
6. Write the current ISO time to `.last-seen`.

Slack reviews are only imported when the user asks explicitly. Do not run that import here.
