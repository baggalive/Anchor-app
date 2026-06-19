# Anchor — Setup Guide

This is a 4-file web app: `index.html`, `manifest.json`, `service-worker.js`, `icon-192.png`, `icon-512.png`.

## Why you need to "host" it (quick, free, 5 minutes)

iOS only allows offline install + notifications for **web apps served over https** — not files opened directly from your Files app. The easiest free way to do that is **GitHub Pages**. No coding needed.

### Steps
1. Go to **github.com**, make a free account if you don't have one.
2. Create a new repository (e.g. `anchor-app`) — set it to **Public**.
3. Click **"uploading an existing file"** and drag in all 5 files from this folder.
4. Commit the changes.
5. Go to repo **Settings → Pages**. Under "Branch," choose `main` and `/ (root)`, then **Save**.
6. Wait ~1 minute. GitHub gives you a URL like:
   `https://yourname.github.io/anchor-app/`

### Install on your iPhone
1. Open that URL in **Safari** (must be Safari, not Chrome).
2. Tap the **Share** icon → **Add to Home Screen** → **Add**.
3. Open it from your home screen — it now runs full-screen, works offline, and remembers your checklist between days.
4. Tap **Enable** on the reminders banner to turn on notifications for each time block.

### On your Apple Watch
Open Safari on your Watch (or use Handoff from your phone) and visit the same URL — you'll get a simplified browser view of the current activity. True native Watch complications aren't possible without Xcode, but this gets you a glanceable version.

## If you'd rather not host anything
You can still open `index.html` directly on your iPhone (e.g. via AirDrop or iCloud Drive, opened in Safari) — the schedule, checklist, and streaks all work fine. You'll just lose: offline use without a network the very first time, and background notifications when the app is fully closed.

## How it works
- All your check-offs are stored **locally on your phone** (nothing leaves your device).
- A day counts toward your streak once you've completed 60%+ of blocks.
- The two **Golden Anchor** points (5:30 AM wake, 10:00 PM sleep) are flagged separately so you can see at a glance if you protected them, even on a messy day.
