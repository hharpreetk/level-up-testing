# LevelUp 2.0 — Personal RPG Progress Tracker

A responsive, installable Progressive Web App prototype.

## Features
- Multi-screen home, quest journal, evolving realm, daily challenges, achievements and character pages.
- Reading, Courses and Skills quests with custom units and targets.
- Progress logging with notes and progress history stored locally.
- XP, levels, rank titles, gems, achievement unlocks and realm landmarks.
- Custom character name and avatar.
- Local persistence with `localStorage`.
- PWA manifest and service worker for installation/offline app shell.

## Run locally
For a quick preview, open `index.html` in a modern browser. PWA installation and service worker features require HTTPS or localhost.

For local PWA testing:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## Publish
Upload the contents of this folder to a static host such as Vercel, Netlify or GitHub Pages. Use HTTPS. On Android, open the deployed URL in Chrome and choose **⋮ → Install app** or **Add to Home screen**.

## Data and privacy
This version stores app data in the browser's localStorage on the device. It does not sync between devices and clearing browser site data can erase it. Export/import and cloud sync are future improvements. The Google Fonts import requires internet; the app's core UI works without it after caching.

## Notes
This is an MVP prototype, not a production account-backed service. Daily challenges reset by local date; missed days do not remove earned progress. The sample challenge list is static and completion is self-reported.
