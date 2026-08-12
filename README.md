# AI Screen Time Logbook

A cross-platform digital wellness app that combines phone and laptop screen
time into one story, and asks Claude to explain *why* the day went the way
it did — instead of just charting how it went.

Built with React 19, Vite, Tailwind CSS v4, and `vite-plugin-pwa` (installable
on mobile — see "Running on mobile" below).

## What it does

- **Unified timeline** — phone and laptop sessions rendered on a single
  24-hour view, so you can see how "closed VS Code, opened Instagram" plays
  out across a real day.
- **Editable session log** — add or remove tracked sessions right from the
  Dashboard; the sample data is a starting point, not a fixture.
- **Three AI personas** — The Brutal Roaster, The Supportive Coach, and The
  Storyteller each turn the same day into a differently-voiced journal entry,
  always ending in exactly one small, concrete challenge for tomorrow.
- **Logbook streaks** — the app remembers how many consecutive days you've
  written an entry, because a logbook's whole value is accumulation.
- **Local persistence** — settings, sessions, and entries survive a refresh
  via `localStorage`. Nothing is sent anywhere except the Claude API call
  you explicitly trigger.
- **Works with zero setup** — without an API key, reports are written by a
  deterministic offline generator so the whole app is usable immediately.

## Quick start

```bash
npm install
npm run dev
```

Then open the printed local URL (typically `http://localhost:5173`).

```bash
npm run build      # production build to dist/
npm run preview    # preview the production build locally
```

## Running on mobile

The app is a Progressive Web App (PWA) — it can be installed on a phone's
home screen and used like a native app, with an offline-capable app shell.
There are three ways to get it onto a phone, from quickest to most "real":

### 1. View it on your phone over your local network (fastest, no install)

Good for a quick look, or while you're actively developing.

```bash
npm run dev -- --host
```

This prints a `Network:` URL (something like `http://192.168.1.23:5173`).
As long as your phone and computer are on the **same Wi-Fi network**, open
that URL in your phone's browser. The layout is already responsive down to
phone width, so no separate mobile view is needed.

### 2. Install it as an app on your phone (PWA — recommended)

This is the real "run it on mobile" path: it puts an actual icon on the
home screen, opens without browser chrome, and keeps working from a cached
shell even with a flaky connection.

**Step 1 — get the built app onto a URL your phone can reach.** A PWA needs
HTTPS (or `localhost`) to install, so your computer's local IP over plain
HTTP from step 1 above will *work* in the browser but generally won't offer
an install prompt. Two easy ways to get an HTTPS URL:

- **Deploy it** — push the `dist/` folder (after `npm run build`) to any
  static host: [Vercel](https://vercel.com), [Netlify](https://netlify.com/),
  [Cloudflare Pages](https://pages.cloudflare.com/), or GitHub Pages all
  have a free tier and give you an HTTPS URL in a couple of minutes.
- **Tunnel your local dev server** — run `npm run dev`, then in another
  terminal run `npx localtunnel --port 5173` (or `ngrok http 5173` if you
  have ngrok installed). Either gives you a temporary public HTTPS URL that
  tunnels to your machine.

**Step 2 — install from your phone's browser:**

- **iPhone (Safari)**: open the HTTPS URL → tap the Share icon → **Add to
  Home Screen** → Add. iOS doesn't show an automatic install prompt the way
  Android does; this manual step is the only way to install a PWA on iOS,
  and it must be done from Safari specifically (not Chrome-on-iOS, which is
  just Safari's engine under a different skin without this feature).
- **Android (Chrome)**: open the HTTPS URL → Chrome will usually show an
  **Install app** banner automatically, or tap the ⋮ menu → **Install app**
  (sometimes labeled **Add to Home Screen**).

Either way, you'll get a real app icon on the home screen that opens full-
screen with no address bar.

### 3. Wrap it as a native app (optional, further step)

If you eventually want this in the App Store / Play Store rather than as an
installed PWA, the React code doesn't need to change — wrap the built app
with [Capacitor](https://capacitorjs.com/) (`npx cap init`, `npx cap add
ios`, `npx cap add android`) to get a native shell around the same web app.
This is a meaningfully bigger step (needs Xcode/Android Studio and platform
accounts) and isn't set up in this project — mentioned here only as the next
rung up if you need it.

## Using your own Claude API key

Open **Settings → Claude API Key** and paste an Anthropic API key
(`sk-ant-...`). Reports will then be written by `claude-sonnet-4-6` instead
of the offline fallback.

### ⚠️ Important security note before deploying this publicly

This project calls the Anthropic API **directly from the browser** using the
key you enter in Settings, via the
`anthropic-dangerous-direct-browser-access` header. That's fine for local
development and personal use on your own machine, but it means:

- The API key is stored in that browser's `localStorage` and is visible to
  anyone with access to that browser or its dev tools.
- If you deploy this app publicly as-is, every visitor's key would be sent
  from *their* browser directly to Anthropic — workable for a personal tool
  only you use, but not a pattern to ship to other people.

**For a real multi-user deployment**, move the Claude API call server-side:
put your API key in a server environment variable, and add a small backend
endpoint (see `server/` for a starting point) that the frontend calls
instead of hitting `api.anthropic.com` directly. Then nobody's key ever
touches a browser.

## Project structure

```
src/
  App.jsx                    Root component: tabs, state, persistence wiring
  lib/
    data.js                  App metadata, sample sessions, persona definitions
    helpers.js               Time formatting, streak calculation, session summaries
    fallbackReport.js        Deterministic offline report writer (no API key needed)
    claudeReport.js          Real Claude API integration
    usePersistedState.js     localStorage persistence (debounced writes)
  components/
    Dashboard.jsx            Stats, timeline, editable session log, generate button
    LogbookPage.jsx          Today's entry + expandable history
    SettingsPage.jsx         Persona picker, trigger time, delivery, API key
    Timeline.jsx             24-hour combined phone/laptop view
    AppBreakdown.jsx         Per-app time breakdown bars
    SessionLog.jsx / AddSessionForm.jsx
    LogbookEntry.jsx / LogbookEntrySkeleton.jsx / HistoryRow.jsx
    UI.jsx                   Shared primitives (StatCard, ToggleSwitch, SectionLabel)
    icons/                   A handful of custom SVG glyphs (Figma, YouTube, etc.) —
                              lucide-react no longer ships brand/logo icons, so these
                              fill that gap without depending on an unstable icon set
```

## Design notes

The visual language is a "logbook," not a dashboard — warm paper tones, a
serif face for anything the AI actually wrote, sans-serif for UI chrome, and
a two-track timetable-style timeline instead of a generic stacked bar chart.
The idea is that your day should read like something *written*, not just
measured.

## What's not implemented

- **Automated background triggers**: the trigger-time setting is stored and
  displayed, and the "Generate Now" button works immediately, but there's no
  server/cron process actually firing at that time — that requires a
  backend, since a browser tab can't reliably run code at a scheduled time
  when it's closed.
- **Real email delivery**: the email toggle and address are stored and the
  UI reflects the delivery preference, but no email is actually sent — that
  also needs a backend (e.g. an API route that calls an email provider).

Both are natural next steps once this moves behind a small server, which is
also what you'd want for the API key security fix above.
