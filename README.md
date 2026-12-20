# Life Planner — Lull, after dark

A calm, private, single-page life planner that opens **directly on the planner** — no marketing page.

This folder is the **Life Planner** build: the earlier Hourplanner app with the same features, now wearing the dark liquid-neumorphic **Lull** look from the “Lull, after dark” reference and renamed **Life Planner** everywhere. It is deployed as its own GitHub Pages site so the original Hourplanner site remains available.

- **Live:** the GitHub Pages site
- **Repo:** the GitHub repository

## What is new in this variant

- **Lull theme is the default** across all 15 planner spaces: deep charcoal (`#1b2129`) surfaces, soft outer-raised / inner-recessed neumorphic cards, coral-orange accent (`#ff9a63 → #ff6a45 → #ff5a36`), rounded **Plus Jakarta Sans** type (embedded variable font, works offline).
- **Custom wide Today dashboard** inspired by the reference video:
  - big date + live clock (click it for **Pause** / **Reset**), greeting, level badge
  - recessed “current/next block” pill with calendar and add-event shortcuts
  - **focus dial** with live progress arc, hand and small duration caption, 25/50 min duration chips and **Begin focus** / **Reset** buttons (tapping the dial also starts or pauses)
  - **liquid ambience blob** with 4 generative Web Audio soundscapes (Rainfall, Window rain, Ocean hush, Night static) and previous / play-pause / next controls; the blob only melts while playing and the sound stops when you leave Today
  - **Today’s intention** line and three **at-a-glance** counters (events, tasks due, habits) inside the hero on wide screens
  - tappable **liquid water vessel** (tap a height to set today’s glasses), **Breathe** orb linking to Care, one-hour **Do not disturb** switch and a **day-streak ring** linking to Habits
  - quick capture, Today’s rhythm timeline, Today’s promises, Little things that count (habits) and a sleep snapshot
  - layout widens to **1180px** on desktop; hero switches to three columns (timer · intention · sound) from 1280px and stacks cleanly on tablet/mobile
- **Neumorphic sidebar** with raised brand tile, pillow profile/Google cards, recessed nav tray, recessed icon wells, raised hover/active pills and inset badges.
- **All other spaces** (Calendar, Week plan, Tasks, Habits, Goals & garden, Journal, Care, Money, Notes, Library, Vision, Weekly reset, Trophies, Settings) restyled in Lull; modals, toasts, inputs, dropdowns and the mobile layout included.
- **Six moods** in Settings → Theme & mood: Lull (default) plus Linen, Sage, Blush, Dusk and Ember. Every theme keeps the same neumorphic layout, Today dashboard and sidebar; only the colour tokens (`--l-*`) change.
- **Task time & estimate support:** tasks can now carry an optional time (shown beside the due date and editable in the task modal) and the 10-minute estimate from the CSV is preserved.
- **Brand rename** everywhere user-facing: page title, sidebar, manifest/PWA name, backup file name, sync copy, README and a new dark liquid-blob icon set.

## Open

- **Live:** the GitHub Pages site
- **Offline / local:** double-click `index.html` (everything works offline; Google Sign-In needs an `http://localhost` or `https://` origin) or run `npx serve life-planner` and open the printed URL.
- **Google Sign-In:** the live site uses the same `the GitHub Pages site` origin as Hourplanner, so the existing OAuth JavaScript origin covers it. If you later move the planner to a different domain, add that origin to the Google OAuth client’s **Authorised JavaScript origins**.

## Separate storage & Google Drive sync (safe to run beside the live app)

This variant uses its own keys so it never overwrites the live Hourplanner data on the same device or in Drive:

| | Live Hourplanner | This variant |
| --- | --- | --- |
| Local storage key | `hourplanner.v1` | `life-planner.v1` |
| Drive file | `hourplanner.json` | `life-planner.json` |
| Sync flag | `hourplanner-g-on` | `life-planner-g-on` |
| Backup export `app` | `hourplanner` | `life-planner` |
| Service worker cache | `hourplanner-v2` | `life-planner-v1` |

- OAuth client ID is unchanged: `591961645314-2m5saoavkt97hgkc4iebgmcus0asnrk7.apps.googleusercontent.com` (Drive `drive.appdata` scope).
- Fresh installs start with the **67 planner items from the 2026-12-19 JSON export**, saved under `life-planner.v1`.
- **First connection:** if `life-planner.json` is not in Drive yet, the app looks for an earlier **`hourplanner.json`** backup (carries it over as your planner, forces the Lull theme on the migrated copy and saves it as `life-planner.json`). If that is missing too, it falls back to the old Tasks `tasks.json` tasks. This is existing sync behaviour: signing in with a Google account that already has a Hourplanner backup will carry that backup over instead of the CSV seed.
- If `life-planner.json` exists and this device has fresh local edits, you get the same choice as before: download Drive or keep this device and upload.
- **Settings → Google Drive sync** gives you **Sync now**, **Upload this device**, **Download from Drive** and **Sign out**.
- Backups: **Settings → Export** downloads `life-planner-backup-YYYY-MM-DD.json` (`app: "life-planner"`, v2). **Import backup** accepts this variant's backups, live Hourplanner backups and old Tasks exports.

## Files

```
life-planner/
├─ index.html              ← the whole planner (HTML + CSS + JS inline, ~0.6 MB)
├─ manifest.webmanifest    ← installable PWA manifest “Life Planner”
├─ sw.js                   ← offline service worker (cache life-planner-v1)
├─ _headers                ← caching headers for Netlify-style hosts
├─ .nojekyll               ← tells GitHub Pages to serve every file as-is
├─ favicon.ico
├─ apple-touch-icon.png
├─ icons/
│  ├─ app-icon.svg         ← dark liquid-blob mark
│  ├─ icon-32.png
│  ├─ icon-192.png
│  └─ icon-512.png
└─ README.md
```

## Default task list (2026-12-19 JSON)

- **67 planner items from `tasks-2026-12-19.json`** (default seed for fresh installs): **65 tasks + 2 project boxes** (the unused “Renew MPCB certificate” and “Search for Aluminium Scrap Vendors” projects become top-level items) — **24 open / 43 completed**.
  - Preserves due dates, priorities, areas, 10 project names, notes, completion dates and the 10-minute estimate for “Send Stock Ledger to CA Sancheti Sir”.
  - Due times for 4 tasks are preserved and editable: `12:50`, `13:00`, `13:00`, `17:00`.
  - The 2 sub-tasks (“Get Documents from Navnath sir from CA Office” and “Prepare Sample Approval Request Draft on Letterhead of 3 Firms”) keep a “Sub-task of: …” note.
  - 23 repeating tasks keep their repeat notes (daily reading, monthly reminders/SIP/tally tasks).
  - Includes the Indian Overseas Bank Loan tasks and the latest statuses from the JSON export.
- **Rupee-first money:** default currency **₹** everywhere (quick capture, Money, budgets, expenses, goals), sample budget **₹45,000**. Other currencies remain in Settings.
- All 36 trophies, goals & garden simulator, journal, care, notes, library, vision board, weekly reset, week plan, calendar, PWA/offline and keyboard shortcuts (`N` capture · `1` Today · `2` Calendar · `3` Tasks · `4` Journal · `5` Money · `H` Habits · `Esc` close).

## Privacy

- Local data lives in this browser under `life-planner.v1`.
- With Google connected, a copy syncs only to your own Google Drive hidden app folder as `life-planner.json`; there is no server, no analytics and no tracking.
- The app shell, icons and manifest are cached by `sw.js`; Google Sign-In and Drive API requests are never cached.
