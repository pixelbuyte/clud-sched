# DayFlow

Local-first daily time-block scheduler — a single static HTML page, zero dependencies, zero backend.

All data lives in your browser's `localStorage`. Nothing is ever sent to a server, and your schedule survives redeploys, cold starts, and offline use.

## Features

- 24-hour vertical timeline with colored time blocks
- Day view + Week view (click a week-day header to jump into it)
- Drag a block to move it, drag its bottom edge to resize (15-minute snap)
- Drag on empty timeline space to create a block for that time range
- Overlapping blocks lay out side by side automatically
- Recurring blocks (Daily / Weekdays / Weekly) with per-day completion tracking
- Check off blocks as done; live progress + "next up" sidebar
- JSON export / import for backup and moving between devices
- Keyboard shortcuts (`N` new, `T` today, `← →` change day, `Esc` close)
- First run seeds a full demo week so the app isn't empty
- Responsive — works on mobile

## Run locally

```bash
npm run dev        # serves public/ via `npx serve`
```

…or just open `public/index.html` in a browser. There is no build step.

## Deploy

Any static host works. For Vercel, the included `vercel.json` publishes the
`public/` directory as-is:

```bash
vercel
```

## Architecture

v1 was an Express + SQLite app. On serverless hosts the SQLite file lived in
`/tmp` and was wiped on every cold start, so deployed users lost their data
constantly. v2 moves the entire data layer into the browser (`localStorage`),
which makes persistence actually reliable for a single-user personal tool —
and removes the server, the native-module build, and all runtime dependencies.

Data model (in `localStorage`):

- `dayflow.blocks.v1` — array of block templates (`id`, `date`, `start`, `end`, `title`, `category`, colors, `recurrence`, `recurrence_end`, `notes`)
- `dayflow.done.v1` — map of `"<blockId>|<YYYY-MM-DD>": true`, so each occurrence of a recurring block is checked off independently
