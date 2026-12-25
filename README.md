# Life Planner

**A calm, private, all-in-one life planner that makes you want to show up for your day.**

Life Planner brings your tasks, habits, goals, calendar, week plan, journal, self-care, money, notes, reading, vision board and weekly reset into one beautiful, quiet workspace. It opens with a calm sign-in welcome screen, works offline as an installable app, and — if you want — syncs privately to your own Google Drive. No sign-up, no server, no ads, no tracking.

[Open it locally](#open-it) · [Publish your own](#publish-on-github-pages) · [Google Drive sync](#google-drive-sync-optional)

![Life Planner — Today dashboard in the Lull theme](screenshots/today-lull.png)

## Why you'll love it

- **One calm place for your whole life** — 15 thoughtfully designed spaces covering everything people actually want to do, be and become.
- **A Today page that feels alive** — live clock, focus dial, generative soundscapes, daily intention, water, breathing, streaks and a clear view of what matters now.
- **A welcome screen that feels like you** — a soft neumorphic sign-in gate in light or dark, with an email step, password step, progress arc and smooth success animation. Email starts blank so you type it yourself, with no pre-fill or autofill. Every new visit or reload asks you to sign in again, and **Lock planner now** in Settings returns straight to the gate.
- **Ready from the very first second** — after sign-in, opens with an aspirational sample life across every space (and all sample dates are relative to today, so it always looks fresh). Keep what you like, start from a clean slate, or reload the sample anytime.
- **Truly private** — everything lives in your browser. The welcome screen gates the app on this device, and optional Google Drive sync goes only to your own hidden Drive app folder. There is no Life Planner server.
- **Works offline, installs like an app** — PWA manifest, icons, service worker cache and an embedded font (Plus Jakarta Sans) so it looks the same with zero internet.
- **Beautiful in every mood** — six complete themes: **Lull** (liquid dark, default), **Linen**, **Sage**, **Blush**, **Dusk** and **Ember** — plus custom accent colours, a background photo and a responsive layout from mobile to widescreen.
- **No build step, no dependencies** — one self-contained `index.html` and a handful of static assets. Drop it on any static host and it works.

## What's inside

| Space | What it does |
| --- | --- |
| **Today** | Live clock (tap to pause/reset), next-up bar, focus timer with 25/50-minute dial and **Begin focus / Reset**, four generative Web Audio soundscapes (Rainfall, Window rain, Ocean hush, Night static), daily intention, day-at-a-glance counters, tappable water vessel, breathing orb, a Habits progress widget, day-streak ring, "Empty your head" capture, the "Little things that count" habits list and today's promises. |
| **Calendar** | Monthly calendar, add/edit/delete events with title, date, start/end time, category, location and notes. Colour-coded categories, day agenda modal and one-tap back to today. |
| **Week plan** | A tray of flexible cards with time estimates and colour categories. Drag or tap cards onto days, set per-day capacity, and see how full each day really is. |
| **Tasks** | Today, Upcoming, Someday, Done and All views. A quick-add card with Task and Notes plus Area, Project, Due, Time, Mins, Priority and Repeat; quick due buttons and title shortcuts (`!high`, `@today`, `@9:30am`, `#Job`, `^30m`, `*1w`). Recurring tasks (daily, every 2 days, weekly, monthly or custom days) leave a completed copy in Done and create the next one, with repeat badges in rows and editable Repeat in the task modal. Inline edit, move to tomorrow, complete and delete. |
| **Habits** | Daily and weekday-scheduled habits with emoji, colour, completion history, streaks and a one-tap check-in. |
| **Goals** | Goals with target, current progress, unit, why it matters and deadline. Log progress, run the yearly "what if" simulator and watch your garden grow. |
| **Journal** | A mood face (5 moods), a one-line entry and three good things for any day. Browse your month at a glance, jump between days and clear or rewrite entries. |
| **Care** | Water intake toward your daily goal and a guided 4-7-8 breathing orb that counts your cycles. |
| **Money** | Monthly budgets, expense tracking with 8 categories, month navigation, quick add and five currencies (₹ default, $, €, £, ¥) with rupee-first formatting for Indian users. |
| **Notes** | Sticky notes in five paper colours, pin to top, search, edit and delete. |
| **Library** | Want-to-read, currently reading and finished shelves. Log pages quickly (+10 or custom), finish a book, start the next one and see reading progress. |
| **Vision board** | Vision cards with hand-painted generative artwork or your own image, a "next tiny step" that can be ticked done, pinning and editing. |
| **Weekly reset** | A guided reset ritual: what went well, what to let go, three priorities for next week and a word for the week. Finishing creates pinned tasks for Monday and keeps a history of past resets. |
| **Trophies** | 34 achievements to unlock, plus levels, XP and a streak ring that fills as you show up for your habits. |
| **Settings** | Profile name, six themes, custom accent, background photo, currency, water goal, **Lock planner now**, Google Drive sync, backup export/import, reload sample and start fresh. |

### Quick capture

One box understands natural language and routes it to the right space:

- `Dentist friday 3pm` → calendar event
- `Groceries ₹420` → money expense
- `Call mum tomorrow` → task due tomorrow
- `Read 20 pages` → library progress
- `Water +2` → glasses of water

Press **`N`** anywhere (outside a text field) to open quick capture.

### Keyboard shortcuts

| Key | Action |
| --- | --- |
| `N` | Quick capture |
| `1` | Today |
| `2` | Calendar |
| `3` | Tasks |
| `4` | Journal |
| `5` | Money |
| `H` | Habits |
| `Esc` | Close the open modal / sidebar |

`Tab` and `Enter`/`Space` work as expected through buttons and controls.

## The sample life (fresh install)

A fresh install opens with a ready-made, universal sample planner so every space is alive immediately:

- **37 tasks** (19 open, 18 done) across 10 projects — Career Growth, Health & Fitness, Money & Finance, Learning, Relationships, Travel, Home & Life, Side Project, Mindfulness and Weekly Planning
- **7 daily habits** — reading, movement, water, meditation, stretching, a skill and connecting with people
- **6 goals** — books, movement hours, journal lines, new places, savings and shared meals
- **16 calendar events**, **7 week-plan cards** and **8 journal pages**
- **Care entries** for water and breathing; a **₹45,000 monthly budget** with sample expenses
- **4 notes**, **8 books** on the shelves, **5 vision cards** and a **past weekly reset**

Every sample date is calculated relative to today. Go to **Settings → Reload sample** to restore it (your profile name is kept), or **Start fresh** to begin with an empty planner.

## Open it

- **Live site:** publish this folder with [GitHub Pages](#publish-on-github-pages), then open the URL GitHub gives you.
- **Offline / local:** double-click `index.html` and sign in on the welcome screen. Everything except Google sign-in works immediately, including saving to browser storage. Use **Settings → Lock planner now** to return to the welcome screen.
- **Installable PWA / Google sign-in:** serve the folder over `http://localhost` or `https://`:
  ```bash
  npx serve .
  ```
  Then open the printed URL. On Chrome/Edge you can install it as an app from the address bar; on mobile use "Add to Home Screen".

## Publish on GitHub Pages

1. Create a new GitHub repository and upload the contents of this folder (`index.html`, `manifest.webmanifest`, `sw.js`, `icons/`, `favicon.ico`, `apple-touch-icon.png`, `.nojekyll`, `_headers`, `README.md`, `screenshots/`).
2. In the repository go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then save.
4. GitHub serves the planner at `https://<your-username>.github.io/<repo-name>/`.

`.nojekyll` keeps every asset served as-is; `_headers` adds sensible caching if you also host on Netlify or Cloudflare Pages. No build step or environment variables are required.

## Google Drive sync (optional)

The planner is fully usable without an account. If you want cross-device sync:

- Sign-in uses Google Identity Services with the `drive.appdata` scope. The planner creates a single hidden file, `life-planner.json`, inside your own Google Drive app folder. Nothing passes through any Life Planner server.
- While signed in, changes auto-save to Drive; **Sync now**, **Upload this device** and **Download from Drive** give you manual control. If both this device and Drive have changes, you choose which one wins.
- The bundled Google OAuth client ID is pre-configured for the live demo origin. **For your own deployment**, create an OAuth 2.0 Web client in Google Cloud Console, enable the Google Drive API, add your site's origin (e.g. `https://<your-username>.github.io`) to **Authorised JavaScript origins**, and add your client ID in `index.html` before the main planner script:
  ```html
  <script>window.LIFE_PLANNER_GOOGLE_CLIENT_ID = 'YOUR_CLIENT_ID.apps.googleusercontent.com';</script>
  ```
- Google sign-in requires `https://` or `http://localhost` (not a `file://` page). Offline use works everywhere.

## Your data & privacy

Your data belongs to you:

| What | Where |
| --- | --- |
| Local planner data | Browser `localStorage` under `life-planner.v1` |
| Sign-in gate state | Not persisted — every visit/reload starts locked (`life-planner-auth.v1` is cleared on load and unlock) |
| Welcome screen theme | `localStorage` under `life-planner-auth-theme.v1` |
| Google Drive copy (optional) | `life-planner.json` in your Drive app-data folder |
| Sync preference flag | `localStorage` under `life-planner-g-on` |
| Backup export | `life-planner-backup-YYYY-MM-DD.json`, `app: "life-planner"`, version 2 |
| Offline cache | Service worker cache `life-planner-v4` |

- **No backend, no analytics, no tracking, no ads.** The welcome screen is a client-side gate built into the static page, so it keeps casual eyes out on your device but is not server-side authentication. The only external requests are Google's sign-in script (loaded for the optional Google button) and the Google Drive API when you connect; the embedded font needs no network at all.
- **Export** in Settings downloads a complete JSON backup of every space and setting. **Import** restores a Life Planner backup and rejects unrelated files.
- **Start fresh** erases local planner content; if signed in, it also replaces the Drive copy.
- The service worker caches only the app shell, icons and manifest on your own origin; Google requests are never cached.

## Files

```
.
├─ index.html              ← the entire planner (HTML + CSS + JS inline, ~0.6 MB)
├─ manifest.webmanifest    ← installable PWA manifest (“Life Planner”)
├─ sw.js                   ← offline service worker (cache life-planner-v4)
├─ _headers                ← optional cache headers for Netlify-style hosts
├─ .nojekyll               ← tells GitHub Pages to serve every file as-is
├─ favicon.ico
├─ apple-touch-icon.png
├─ icons/
│  ├─ app-icon.svg         ← dark liquid-blob mark
│  ├─ icon-32.png
│  ├─ icon-192.png
│  └─ icon-512.png
├─ screenshots/
│  └─ today-lull.png
└─ README.md
```

## Built with

Hand-crafted vanilla HTML, CSS and JavaScript — no frameworks, no bundler, no runtime dependencies. Plus Jakarta Sans (variable) is embedded in `index.html` under the SIL Open Font License. The Today dashboard, generative Web Audio soundscapes, SVG artwork, theme system and all 34 trophies are original to this project.
