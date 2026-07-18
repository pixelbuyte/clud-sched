# DayFlow

Personal daily time-block scheduler — a single static page, no backend, no build step. All data is stored in your browser's `localStorage`.

## Features

- 24-hour vertical timeline with colored time blocks
- Day view + Week view (click a week-view day header to jump into it)
- **Drag empty space** on the timeline to sketch a new block
- **Drag a block** to move it, drag its bottom edge to resize (15-minute snap)
- Smart overlap layout — concurrent blocks split into columns instead of stacking
- Recurring blocks (Daily / Weekdays / Weekly) with per-day done tracking
- Check off blocks; live progress, scheduled hours, and per-category breakdown
- Export / Import your schedule as JSON (backup or move devices)
- Keyboard shortcuts: `N` new block, `T` today, `← →` change day/week, `Esc` close
- Seeds a realistic demo week on first visit

## Run locally

```bash
npm run dev        # serves ./public
```

or just open `public/index.html` in a browser — there is no server component.

## Deploy

The app is fully static. `vercel.json` points Vercel at the `public/` directory:

```bash
vercel --prod
```

## Why no backend?

Earlier versions used Express + SQLite, but SQLite on Vercel serverless writes to ephemeral `/tmp`, so every deployment (and often every request) lost all data. Storing blocks in `localStorage` means data actually persists for the user, and the whole app deploys as a static site.
