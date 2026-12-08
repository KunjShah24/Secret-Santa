# Office Secret Santa 2026

A festive, lightweight web app for our office Secret Santa celebration—hosted on GitHub Pages with live multi-user sync via Firebase Realtime Database.

**Live Site:** https://www.google.com/search?q=https://kunjshah24.github.io/Secret-Santa/

## Features

- **Quick Flock ID Sign-In:** Log in anytime with your Flock ID and favourite colour (no traditional passwords needed).
- **16th December Time Poll:** Vote for one or more preferred time slots (`3:00 PM`, `5:00 PM`, `7:00 PM`, `9:00 PM`) or propose an alternative slot.
- **Handwritten Wishlist Board:** Unlocks right after voting—scribble multiple gift ideas at once (one per line) on a lined pencil-style notepad with optional categories, links, and hints.
- **Feedback & Ideas Wall:** Share party suggestions, snack ideas, or notes (with optional anonymous posting and upvotes).
- **Real-Time Sync:** Powered by Firebase Realtime Database so votes, wishlists, and notes sync automatically across everyone's devices.

## Hosting & Updates

This project is a single self-contained `index.html` deployed on GitHub Pages (`main` branch, root directory).

To push updates from the terminal:

```bash
git add index.html README.md
git commit -m "Update Secret Santa site"
git push origin main
```
