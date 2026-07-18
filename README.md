# DayFlow

Personal daily time-block scheduler — a single-file static web app (vanilla JS), with an optional Node/Express + SQLite API server for local use.

## Features

- 24-hour vertical timeline with colored time blocks
- **Drag on empty space to create** a block, **drag a block to move it**, drag its bottom edge to resize (15-minute snap)
- Day view + Week view (click a week-day header to jump into it)
- Overlapping blocks lay out side-by-side automatically
- Recurring blocks (Daily / Weekdays / Weekly) with per-day completion tracking
- Check off blocks as done; live progress, scheduled hours, and per-category breakdown in the sidebar
- Export / Import your schedule as JSON
- Dark / light theme toggle
- Keyboard shortcuts: `N` new block, `T` today, `D`/`W` switch views, `← →` change day, `Esc` close

## Storage

The app stores all data in your browser's `localStorage` — no account, no server round-trips, and it works perfectly on static hosting. Use **Export / Import** in the sidebar to back up or move your schedule between browsers.

## Run locally

It's a static site — any file server works:

```bash
npx serve public
# or
python3 -m http.server -d public 3000
```

Open http://localhost:3000

### Optional API server

`server.js` (Express + better-sqlite3) still ships with a REST API (`/api/blocks`) and serves `public/`, if you want a server-backed variant:

```bash
npm install
npm run dev
```

| Method | Path                          | Description                            |
| ------ | ----------------------------- | -------------------------------------- |
| GET    | `/api/blocks?date=YYYY-MM-DD` | List blocks for date (incl. recurring) |
| POST   | `/api/blocks`                 | Create a block                         |
| PUT    | `/api/blocks/:id`             | Update a block                         |
| DELETE | `/api/blocks/:id`             | Delete a block                         |
| PATCH  | `/api/blocks/:id/done`        | Toggle done                            |

## Deploy to Vercel

The included `vercel.json` deploys `public/` as a plain static site — no build step, no serverless functions, nothing to break. Data persists per-user in their browser, which is more durable than SQLite in `/tmp` on serverless (wiped on every cold start).

```bash
vercel --prod
```
