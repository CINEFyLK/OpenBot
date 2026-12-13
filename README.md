# OpenBot by Sanuka

A multi-session WhatsApp bot built on **Baileys 7.1.1** with a built-in web dashboard for
linking devices, monitoring sessions and controlling the bot — plus a plugin-style command
system, an AI assistant layer, and media downloaders.

This document explains **what the project is, how it is wired together, how a message flows
through it, and how to extend or operate it**. Read the [Architecture](#architecture) and
[Pairing flow](#pairing-flow-the-8-digit-code) sections if you only have five minutes.

---
<img src="images/image.png" alt="CINEFy Pro Interface" width="92%" style="border-radius: 20px; border: 3px solid #00ff00; box-shadow: 0 0 60px rgba(0, 255, 0, 0.35); margin-bottom: 25px;" />
---

## Table of contents

- [What it does](#what-it-does)
- [Tech stack](#tech-stack)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Environment variables](#environment-variables)
- [Project structure](#project-structure)
- [Architecture](#architecture)
  - [Startup sequence](#1-startup-sequence)
  - [Session lifecycle](#2-session-lifecycle)
  - [Pairing flow (the 8-digit code)](#pairing-flow-the-8-digit-code)
  - [Reconnect & failure handling](#4-reconnect--failure-handling)
  - [Incoming message pipeline](#5-incoming-message-pipeline)
  - [Command system](#6-command-system)
  - [Interactive reply sessions](#7-interactive-reply-sessions)
  - [Downloader engine](#8-downloader-engine)
  - [AI layer](#9-ai-layer)
  - [Dashboard & REST API](#10-dashboard--rest-api)
  - [Per-session settings](#11-per-session-settings)
- [REST API reference](#rest-api-reference)
- [Command reference](#command-reference)
- [Writing a new command](#writing-a-new-command)
- [Runtime data & storage](#runtime-data--storage)
- [NPM scripts & utilities](#npm-scripts--utilities)
- [Troubleshooting](#troubleshooting)
- [Operational notes & limitations](#operational-notes--limitations)
- [Safety, security & legal](#safety-security--legal)

---

## What it does

- **Links WhatsApp accounts without scanning a QR code.** The dashboard asks for a phone
  number and returns an **8-digit pairing code** that you type into WhatsApp → Linked Devices.
- **Runs multiple WhatsApp sessions in one Node.js process.** Each "session" is an
  independent Baileys socket with its own saved credentials.
- **Restores saved sessions** automatically on startup.
- **Ships a web dashboard** (Express + vanilla JS) to pair devices, start/restart/stop/delete
  sessions and watch live status, uptime and memory.
- **Exposes a JSON REST API** for everything the dashboard does.
- **Answers commands** sent to the linked WhatsApp number:
  - AI chat (Gemini, Groq, Mistral, Cerebras, OpenRouter, Pollinations, Meta AI)
  - AI image generation
  - YouTube / TikTok / Facebook / MediaFire downloads
  - Movies & TV series search/download
  - Utilities: menu, ping, uptime, JID, profile picture, view-once recovery, media compression,
    voice/document conversion
- **Handles reconnects gracefully**, including transient DNS/network failures while pairing.

> The bot replies looking like a normal WhatsApp client. There is no webhook and no external
> database — everything runs locally and state is kept in memory or on disk.

---

## Tech stack

| Area | Technology |
| --- | --- |
| Runtime | Node.js (ES Modules, global `fetch`) |
| WhatsApp engine | [`@whiskeysockets/baileys`](https://github.com/WhiskeySockets/Baileys) `7.1.1` |
| HTTP server / dashboard API | Express 4 |
| Config | `dotenv` |
| Media downloading | `yt-dlp` (audio/video), `ffmpeg` (merge/compress), optional `aria2c` |
| AI providers | `@google/genai` (Gemini), `@mistralai/mistralai`, Groq, Cerebras, OpenRouter, Pollinations (REST) |
| HTTP client | Native `fetch` + `axios` |
| Logging | Custom logger (`src/lib/logger.js`) → console + `logs/error.log` |

Unused packages (`sharp`, `openai`, `cheerio`, `fluent-ffmpeg`) have been removed. Media
compression uses the system `ffmpeg` binary through `child_process`; `@ffmpeg-installer/ffmpeg`
is imported dynamically only as a fallback when `ffmpeg` is not on `PATH`.

---

## Requirements

- **Node.js 20+** (the project uses ESM and global `fetch`; tested on Node 24).
- **yt-dlp** for `.song`, `.ytmp4` and `.fb`:
  ```bash
  py -m pip install -U yt-dlp
  # or: python -m pip install -U yt-dlp
  # or install the yt-dlp binary and put it on PATH
  ```
  The engine tries `py -m yt_dlp`, then `python -m yt_dlp`, then `yt-dlp`.
- **ffmpeg** on `PATH` for `/compress` and for yt-dlp video merging.
- (Optional) **aria2c** on `PATH` — the downloader automatically uses it for faster downloads.
- A phone with WhatsApp to link, and a working internet connection.
- Port `3000` free (or set `PORT`).

---

## Quick start

```bash
# 1. Install dependencies
npm install

# 2. Create your .env (see the table below)
#    Minimum: PORT, OWNER_NUMBER, BOT_PREFIX, SESSION_DIR

# 3. Start the bot
npm start
# or
node index.js
```

You should see something like:

```
INFO: 🚀 Starting OpenBot by Sanuka...
📡 Loaded command: menu
...
INFO: 🌐 Dashboard: http://localhost:3000
INFO: ✅ System ready.
```

Then:

1. Open <http://localhost:3000>.
2. Go to **Link Device**.
3. Enter a **Session ID** (e.g. `user_947`) and your **phone number with country code**
   (digits only, e.g. `94701373894` — no `+`, no leading `0`).
4. Click **Generate Pairing Code**, then on your phone open
   **WhatsApp → Settings → Linked devices → Link a device → Link with phone number** and enter
   the 8-character code.

The session is persisted under `src/sessions/<sessionId>/` and restored on the next start.

---

## Environment variables

Create `.env` in the project root. Only the variables you need are required.

| Variable | Default | Used by | Purpose |
| --- | --- | --- | --- |
| `PORT` | `3000` | `config.js` | Dashboard/API port. |
| `OWNER_NUMBER` | `''` | `config.js`, owner commands | Phone number (digits only) allowed to run owner-only commands. **If empty, everyone is treated as owner.** |
| `BOT_PREFIX` | `.` | `config.js` | Command prefix. |
| `SESSION_DIR` | `./src/sessions` | `config.js` | Where Baileys auth state folders live. |
| `PAIRING_TIMEOUT_MS` | `120000` | `botmanager.js` | How long a pairing request waits across reconnects before failing. |
| `LOG_LEVEL` | `info` | `logger.js` | Passed to Baileys (`info`, `warn`, `debug`, ...). |
| `GEMINI_API_KEY` / `GOOGLE_API_KEY` | — | `ai`, `kyrexi` | Google Gemini API key. |
| `MISTRAL_API_KEY` (typo fallback `MIATRALAPI_KEY`) | — | `mistral` | Mistral API key. |
| `GROQ_API_KEY` | — | `groq` | Groq API key. |
| `CEREBRAS_API_KEY` | — | `cerebra` | Cerebras API key. |
| `OPENROUTER_API_KEY` | — | `openrouter` | OpenRouter API key. |
| `POLLINATIONS_API_KEY` (legacy alias `POLLINATIONS_KEY`) | — | `chat*`, `imagine*` | Optional Pollinations key (works without one, but rate-limited). |
| `KYREXI_API_KEY` | — | `kyrexi` | Fallback key for the Kyrexi persona. |
| `CHAMA_API_KEY` | — | `movie`, `cinesubz` | API key for the Chama movie/TV API. |

Example minimal `.env`:

```env
PORT=3000
OWNER_NUMBER=94706000390
BOT_PREFIX=.
SESSION_DIR=./src/sessions
PAIRING_TIMEOUT_MS=120000
```

---

## Project structure

```
whatsapp bot/
├── index.js                      # Process entry point: starts HTTP server, restores sessions, handles shutdown
├── config.js                     # Loads .env and exports { port, owner, prefix, sessionDir }
├── flow.js                       # Dev utility: prints an annotated directory tree (node flow.js)
├── package.json                  # Dependencies and scripts
├── .env                          # Local secrets (never commit)
├── .cache/
│   └── downloader/               # Temp yt-dlp job dirs (created on demand, auto-cleaned)
├── logs/
│   └── error.log                 # Errors/fatals written by src/lib/logger.js
│
└── src/
    ├── api/
    │   ├── server.js             # Express app: JSON parser, API routes, static dashboard, SPA fallback
    │   ├── routes/
    │   │   └── session.routes.js # /api/sessions routes
    │   └── controllers/
    │       ├── session.controller.js   # List/pair/status/start/restart/stop/delete handlers
    │       └── settings.controller.js  # GET/PUT per-session settings
    │
    ├── core/
    │   ├── botmanager.js         # The heart: socket creation, reconnect, pairing, session registry
    │   ├── sessionmanager.js     # Session folder helpers: path, exists, delete, isRegistered
    │   └── settingsmanager.js    # Per-session settings schema, defaults, atomic JSON store
    │
    ├── events/
    │   └── messages.js           # Command loader + incoming message router + cooldowns
    │
    ├── commands/                 # Auto-loaded command plugins (recursive)
    │   ├── ai/                   # AI chat and image commands
    │   │   ├── _shared.js        # Pollinations helpers (not a command)
    │   │   ├── ai.js             # Gemini persona
    │   │   ├── kyrexi.js         # Gemini persona (Kyrexi)
    │   │   ├── groq.js           # Groq / Llama 3.3
    │   │   ├── mistral.js        # Mistral Small
    │   │   ├── openrouter.js     # OpenRouter
    │   │   ├── cerebra.js        # Cerebras
    │   │   ├── meta.js           # Mentions the official Meta AI account
    │   │   ├── chat.js           # Pollinations "openai"
    │   │   ├── chatgpt.js        # Pollinations "openai"
    │   │   ├── chatclaude.js     # Pollinations "claude-large"
    │   │   ├── chatgemini.js     # Pollinations "gemini-3-flash"
    │   │   ├── chatqwen.js       # Pollinations "qwen-coder"
    │   │   ├── chatllama.js      # Pollinations "llama"
    │   │   ├── imagine.js        # Pollinations image generation
    │   │   └── imaginecerebra.js # Pollinations image generation (persona)
    │   ├── downloader/
    │   │   ├── _downloadCommand.js  # Factory used by yt-dlp commands (not a command)
    │   │   ├── song.js           # YouTube audio
    │   │   ├── ytmp4.js          # YouTube video
    │   │   ├── fb.js             # Facebook video
    │   │   ├── tiktok.js         # TikTok HD (tikwm API)
    │   │   └── mediafire.js      # MediaFire file info + download
    │   └── general/
    │       ├── menu.js           # Interactive menu + buildAiMenu / sendMenuMessage (also imported by aimenu)
    │       ├── aimenu.js         # Opens the AI menu directly
    │       ├── alive.js          # Bot/system status
    │       ├── ping.js           # Latency check
    │       ├── jid.js            # Current chat/group JID
    │       ├── getdp.js          # Profile picture
    │       ├── vo.js             # Re-send view-once media
    │       ├── compress.js       # ffmpeg compression of replied video/audio
    │       ├── document.js       # Convert replied media to a document
    │       ├── movie.js          # Movie/TV search/download (Chama API)
    │       ├── moviebox.js       # Alias of movie
    │       └── cinesubz.js       # Cinesubz movie search/download
    │
    ├── engines/
    │   └── downloader/
    │       ├── downloader.engine.js  # yt-dlp wrapper: search, download, size limits, caching
    │       ├── youtube.engine.js     # Thin re-export of downloadYoutubeVideo
    │       └── movie.engine.js       # Stateful movie/TV session engine (search→season→episode→quality)
    │
    ├── lib/
    │   ├── logger.js             # Console logger + error.log writer (Baileys-compatible interface)
    │   ├── sessionkey.js         # Per-sender session key (participant in groups)
    │   └── fetch.js              # Tiny fetchJSON helper
    │
    ├── wrappers/
    │   └── sendtext.js           # sendText(sock, jid, text)
    │
    ├── dashboard/
    │   ├── pages/index.html      # Single-page dashboard (overview + link device + settings)
    │   ├── styles.css            # Dashboard styling
    │   └── utils/api.js          # Browser-side fetch wrapper for the REST API
    │
    ├── assets/
    │   └── menu-banner.png       # Image used as the menu header
    │
    ├── database/
    │   └── sessions/<sessionId>/settings.json  # Per-session settings — should be gitignored
    │
    └── sessions/                 # Runtime auth state (one folder per session) — should be gitignored
        └── <sessionId>/
            ├── creds.json        # Registered credentials + device identity
            ├── app-state-sync-key-*.json
            ├── pre-key-*.json
            └── session-*.json
```

---

## Architecture

At a glance:

```mermaid
flowchart LR
    subgraph Browser
        UI[Dashboard SPA]
    end

    subgraph Node["Node.js process — index.js"]
        EX[Express server<br/>src/api/server.js]
        BM[botmanager.js<br/>session registry + sockets]
        SM[sessionmanager.js<br/>auth folder helpers]
        ROUTER[messages.js<br/>command router]
        CMDS[src/commands/**<br/>plugins]
        ENG[engines/**<br/>yt-dlp + movie API]
        DISK[(src/sessions/<id>/)]
        LOG[(logs/error.log)]
    end

    WA[(WhatsApp Web<br/>web.whatsapp.com)]

    UI -- REST --> EX
    EX -- start/pair/stop --> BM
    BM -- read/write auth --> SM
    SM --> DISK
    BM <-- WebSocket --> WA
    WA -- messages.upsert --> BM
    BM --> ROUTER
    ROUTER --> CMDS
    CMDS --> ENG
    BM -- logger --> LOG
```

### 1. Startup sequence

`index.js`:

1. Loads `config.js` (which runs `dotenv`).
2. Calls `createServer()` and starts Express on `config.port`.
3. Reads `config.sessionDir`; for each sub-folder it checks
   `isSessionRegistered(id)` (`creds.json` with `"registered": true`) and calls
   `startSession(id)` for the ones that are complete. Incomplete folders are skipped
   (`🗑️ Skipping incomplete session`).
4. Logs `✅ System ready.`
5. Registers `SIGINT`/`SIGTERM` handlers that stop all sockets, close the HTTP server and force
   exit after 5 seconds if shutdown hangs.

The bot does **not** exit if WhatsApp is unreachable at boot; sockets retry in the background.

### 2. Session lifecycle

A **session** is identified by a `sessionId` (letters, digits, `_`, `-`). It is:

- the key in `botmanager`'s `activeSessions` map (an in-memory registry of live sockets),
- the name of a folder under `src/sessions/` that stores Baileys auth state.

`botmanager.js` keeps:

| State | Purpose |
| --- | --- |
| `activeSessions` | `sessionId → Baileys socket` (the source of truth for "is it running") |
| `startInFlight` | De-duplicates concurrent `startSession()` calls |
| `reconnectTimers` | Pending reconnect timers per session |
| `pendingPairings` | De-duplicates concurrent pairing requests per session |
| `pairingWaiters` | Pairing requests waiting for a socket/QR event |
| `groupMetadataCache` | 5-minute TTL cache of group metadata |

`startSession(sessionId)` is concurrency-safe: it returns an existing live socket, joins an
in-progress start, or creates exactly one new socket.

Before creating the socket, `createSession()` performs a safety check:

> If `creds.json` contains `me` but `registered !== true`, the session is an **incomplete
> pairing** (the phone number was written when a code was requested but the code was never
> entered). Baileys would then send a *login* handshake and WhatsApp would never offer a new
> code. The code auto-resets those credentials so pairing can start clean.

### 3. Pairing flow (the 8-digit code)

This is the most important flow in the project. The dashboard calls:

```
POST /api/sessions/pair  { "sessionId": "user_947", "phoneNumber": "94701373894" }
```

`session.controller.js` → `botmanager.generatePairingCode()` → `prepareAndPair()`:

1. **Validate** the phone number (strip everything but digits, require ≥ 6 digits).
2. **Refuse if already linked** — if `creds.json` says `registered: true`, return
   `409 ALREADY_REGISTERED`. Delete the session first if you really want to re-link.
3. **Reuse or reset**
   - If a live socket is already waiting for pairing (`_isPairingReady` and the WebSocket is
     open), reuse it and just request another code.
   - Otherwise `removeSession()` + `deleteSession()` (wipe auth) and `startSession()` fresh.
4. **Wait for pairing readiness** (`waitForPairingReady`) — resolves when the socket emits
   either a QR (`qr`) or `connection === 'open'`. **Waiters are tracked per session, not per
   socket**, so a socket that dies from a DNS/network blip is replaced by the reconnector and
   the same pairing request keeps waiting on the next socket.
5. **Request the code** with `sock.requestPairingCode(phoneNumber)`. If the request fails
   because the socket closed/replaced, the loop waits for the next socket and retries.
6. **Return** the code to the dashboard. It is valid for a limited time (typically a couple of
   minutes); generate a new one if it expires.

Timing and errors:

- The whole operation is bounded by `PAIRING_TIMEOUT_MS` (default **120 s**).
- Requests are **de-duplicated**: clicking "Generate" twice returns the same in-flight result
  instead of destroying the socket the first request is using.
- Error codes returned to the API:
  - `INVALID_PHONE` → HTTP 400
  - `ALREADY_REGISTERED` → HTTP 409
  - `PAIRING_TIMEOUT` → HTTP 504
  - anything else → HTTP 500

Once the code is entered on the phone, Baileys emits `creds.update` with
`registered: true` and the server asks for a restart (`status 515`). The bot reconnects
automatically and the session becomes `connected`.

### 4. Reconnect & failure handling

Baileys 7 destroys the socket (`end()`) when the connection ends, so the app creates a **new
socket** for each connection attempt. `botmanager.js` drives that loop:

- On `connection: 'close'` it ignores events from **stale sockets** (identity check
  `activeSessions.get(sessionId) === sock`), deletes the dead socket, clears timers and
  schedules a reconnect.
- `DisconnectReason.restartRequired` (515) → reconnect after **1 s**.
- Everything else except `loggedOut` (401) → reconnect after **5 s**.
- `loggedOut` → stop permanently and fail any pending pairing.
- If creating a socket fails during a reconnect, it schedules another attempt after 10 s.
- DNS/network failures (`ENOTFOUND`, `EAI_AGAIN`, `ECONNREFUSED`, `ECONNRESET`, `ETIMEDOUT`,
  `WebSocket Error`) are logged as network problems, not session failures, and retrying
  continues. This is what makes pairing survive a short internet/DNS outage instead of
  aborting the request.
- `removeSession()` deletes the session from the registry **before** ending its socket, so the
  old socket can never evict a newer one or trigger a phantom reconnect.

### 5. Incoming message pipeline

Every socket listens to `messages.upsert` and calls `handleMessage(sock, m)` in
`src/events/messages.js`:

```
messages.upsert
   │
   ├─ wait until all command modules are loaded
   ├─ for each message in the batch (Promise.allSettled)
   │    ├─ extract text (conversation / extendedText / captions)
   │    ├─ ignore empty messages
   │    ├─ is it a command? (starts with config.prefix)
   │    ├─ if NOT a command, check numeric reply sessions:
   │    │     • downloader search     → route to `.song` / `.ytmp4` / `.fb` (single digit)
   │    │     • movie engine session  → route to `.movie`
   │    │     • interactive menu      → route to `.menu`
   │    ├─ look up command by name/alias (case-insensitive)
   │    ├─ run owner-only middleware if the command declares it
   │    ├─ apply per-sender cooldown for "heavy" commands (2.5 s)
   │    └─ invoke run() or execute() with (sock, sender, args, msg)
   └─ on any throw: reply "❌ Command failed."
```

Notable details:

- Commands can be invoked as `.name arg1 arg2`; `args` is the whitespace-split remainder.
- Heavy commands (`AI` category + `song`, `ytmp4`, `tiktok`, `fb`, `mediafire`, `movie`,
  `cinesubz`, `moviebox`, `compress`, `document`) are rate-limited **per sender + command**
  to 2.5 s.
- Owner-only commands declare a `middleware(senderJid, config.owner)` function (for example
  `(jid, owner) => jid === `${owner}@s.whatsapp.net``). Sender resolution tries
  `participantAlt`/`remoteJidAlt` (phone number) first and falls back to LID-to-PN mapping.
- `fromMe` messages are ignored by the router (prevents the bot from reacting to its own
  output).

### 6. Command system

Commands are **plain ES modules** discovered recursively from `src/commands/`. Any `.js` file
that default-exports an object with a `name` becomes a command. Files starting with `_` are
conventionally shared helpers (they are still imported, but have no `name`).

A command object supports:

```js
export default {
  name: 'example',                // required, lowercase
  aliases: ['ex', 'demo'],        // optional, registered automatically
  desc: 'What it does',           // shown in menus / docs
  category: 'general',            // 'ai' | 'general' | 'utility' | 'tools' | ...
  middleware: (jid, owner) => jid === `${owner}@s.whatsapp.net`,  // optional owner gate
  run: async (sock, sender, args, msg) => { /* ... */ }
  // or
  execute: async (sock, msg, args) => { /* ... */ }
};
```

The loader (`registerCommand`) is case-insensitive and registers both `name` and every entry
in `aliases`. It does **not** read a singular `alias` property — use `aliases`.

Errors thrown by a command are caught by the router, logged, and turned into a generic error
reply so one bad command cannot crash the socket.

### 7. Interactive reply sessions

Several features are multi-step conversations. They keep **in-memory state per sender JID**
(so two users can flow independently):

| Feature | Module | Trigger | State / TTL |
| --- | --- | --- | --- |
| Main menu navigation | `commands/general/menu.js` | `.menu`, then reply `0-4` | 5 minutes |
| Downloader search pick | `commands/downloader/_downloadCommand.js` | `.song` / `.ytmp4` query, then reply `1-5` | 3 minutes |
| Movie / TV flow | `engines/downloader/movie.engine.js` | `.movie query`, then reply numbers | 5 minutes (`SEARCH_SELECT → TV_SEASON_SELECT → TV_EPISODE_SELECT → QUALITY_SELECT`) |
| MediaFire confirm | `commands/downloader/mediafire.js` | `.mediafire <url>`, then reply `1` | 2 minutes (own `messages.upsert` listener) |
| Cinesubz selection | `commands/general/cinesubz.js` | `.cinesubz query`, then reply numbers | 5 minutes (own `messages.upsert` listeners) |

Numeric replies are routed centrally by `messages.js` only when the sender has an active
session in the corresponding engine. Session state is keyed per sender (the participant in
groups, so two members cannot answer each other's prompt). Commands like MediaFire and Cinesubz
register temporary listeners themselves and expire them on a timer.

### 8. Downloader engine

`src/engines/downloader/downloader.engine.js` wraps `yt-dlp`:

- Tries `py -m yt_dlp`, then `python -m yt_dlp`, then `yt-dlp`.
- **Search**: `ytsearchN:<query>` with `--flat-playlist` (fast), cached 5 minutes.
- **Info**: `--dump-single-json`, cached 10 minutes.
- **Download**: prefers `avc1` video + `mp4a` audio (H.264/AAC), up to 480p then 720p, with
  progressively looser fallbacks. Uses aria2c when available.
- **Normalization**: probes the result and remuxes (or transcodes VP9/AV1) to H.264/AAC MP4
  with `+faststart`, so WhatsApp can actually play it. Falls back with a warning if conversion
  is impossible.
- **Limits**: audio ≤ 25 MB, video ≤ 64 MB (`--max-filesize`), and a post-download size check.
- **Temp files**: `.cache/downloader/<uuid>/`, removed after the command sends the media.
- Returns `{ success, filePath, mimetype, fileName, title, ... , cleanup() }`.

The `createDownloadCommand()` factory (`commands/downloader/_downloadCommand.js`) turns that
into `.song`, `.ytmp4` and `.fb` behaviors:

- direct URL → download immediately,
- search query for YouTube → numbered list of up to 5 results (thumbnail + caption), reply `1-5` to download or `0` to cancel,
- audio sends as a WhatsApp audio message, video as a video message (normalized to H.264/AAC MP4).

TikTok uses the public **tikwm** API instead of yt-dlp. MediaFire scrapes the share page,
shows file details, then downloads the direct link as a document after you reply `1`.

### 9. AI layer

There is no single "AI provider" — each command talks to a different backend:

| Command | Provider / endpoint | Default model | Key |
| --- | --- | --- | --- |
| `ai` (`kariya`, `ask`) | Google GenAI | `gemini-2.0-flash` | `GEMINI_API_KEY` |
| `kyrexi` (`kyra`, `sweetie`) | Google GenAI | `gemini-2.0-flash` | `GEMINI_API_KEY` / `KYREXI_API_KEY` |
| `groq` (`gq`, `bro`) | `api.groq.com/openai/v1` | `llama-3.3-70b-versatile` | `GROQ_API_KEY` |
| `mistral` (`mk`) | Mistral SDK | `mistral-small-latest` | `MISTRAL_API_KEY` |
| `cerebra` (`cere`, `sweet`) | `api.cerebras.ai/v1` | `llama3.1-70b` | `CEREBRAS_API_KEY` |
| `openrouter` | `openrouter.ai/api/v1` | `google/gemini-2.0-flash-lite:free` | `OPENROUTER_API_KEY` |
| `chat` (`pollinations`) | `text.pollinations.ai/openai` | `openai` | optional |
| `chatgpt`, `chatclaude`, `chatgemini`, `chatqwen`, `chatllama` | Pollinations | per-command model | optional |
| `meta` (`askmeta`, `metatag`) | Mentions WhatsApp's official Meta AI account | — | none |
| `imagine`, `imaginecerebra` | `image.pollinations.ai` | 1024×1024 | optional |

Pollinations-based commands share helpers in `commands/ai/_shared.js` (prompt extraction,
reply formatting, reactions, quoted replies). Missing API keys produce a friendly message
instead of a crash.

### 10. Dashboard & REST API

`src/api/server.js` builds an Express app in this order (order matters):

1. `express.json()` — parse request bodies.
2. API routes under `/api/sessions`.
3. Static files from `src/dashboard` (`index.html`, `styles.css`, `utils/api.js`).
4. SPA fallback `GET *` — serves `index.html` for non-API routes and JSON 404 for `/api/*`.

The dashboard (`src/dashboard/pages/index.html`) is a single page with three views:

- **Overview** — connection status, selected session, saved-auth status, session list,
  start / restart / stop / delete controls, uptime, memory, Node version.
  It polls `GET /api/sessions` every 5 seconds.
- **Link Device** — session ID + phone number form, pairing-code display with copy button and
  an age timer, and a success banner once the session is registered and connected.
- **Settings** — per-session preferences generated from the server-side definitions. Toggle or
  edit fields, then press **Save changes**; the whole settings object is written and applied to
  the live socket without a restart. The 5-second poll never overwrites an unsaved draft.

### 11. Per-session settings

Each saved session owns a JSON file at `src/database/sessions/<sessionId>/settings.json`:

```json
{
  "botName": "OpenBot",
  "dashboardName": "Main Bot",
  "prefix": ".",
  "private": true,
  "autoRead": true,
  "autoStatusSeen": true,
  "groupMode": "all",
  "footerText": "Powered by Sanuka",
  "geminiApiKey": "",
  "groqApiKey": "",
  "mistralApiKey": "",
  "openrouterApiKey": "",
  "cerebrasApiKey": "",
  "kyrexiApiKey": "",
  "version": 1,
  "updatedAt": "2026-12-13T15:55:19.572Z"
}
```

- `settingsmanager.js` defines the schema (`SETTING_DEFINITIONS`), defaults, validation,
  an in-memory cache, a per-session write queue and atomic `settings.json.tmp` → rename writes.
- Files are created automatically for every registered session at startup and on first
  dashboard visit. Corrupt JSON is renamed to `settings.corrupt-<timestamp>.json` and replaced
  with defaults.
- Deleting a session's auth also deletes its settings folder.
- `botmanager` attaches the loaded settings to the live socket (`sock.settings`); saving from
  the dashboard pushes the new values into that socket through `setActiveSessionSettings()`.
- `private: true` (**self mode**) makes the bot ignore every chat except the linked account's
  own "Message yourself" chat. Comparison handles device suffixes (`:12`) and `@lid` IDs.
- `prefix` changes the command trigger per session (1–3 characters, no spaces). `.menu`,
  replies, and cooldown notices all use it.
- `autoRead` sends read receipts for normal incoming messages. `autoStatusSeen` marks
  `status@broadcast` updates as viewed. Both are best-effort and never block message handling.
- `groupMode` controls group chats: `all`, `mention` (only when the bot is mentioned), or `off`.
- `botName` and `footerText` are used in the menu, AI reply headers/footers, and dashboard
  labels. `dashboardName` renames the session in the dashboard list, chips, and footer.
- **API keys** are per-session overrides. When set, they take priority over the matching `.env`
  value; empty fields fall back to `.env`. Wired keys: Gemini/Google, Groq, Mistral,
  OpenRouter, Cerebras, and Kyrexi (which can also fall back to the Gemini key).
  Values are stored in the JSON file in plain text — protect the dashboard and the file.
- To add a setting: append a definition to `SETTING_DEFINITIONS`, then wire its behaviour where
  it is consumed. Supported form types are `text`, `secret`, `boolean`, and `select`;
  `category` groups fields in the dashboard. The form is generated automatically.

---

## REST API reference

Base URL: `http://localhost:<PORT>/api/sessions`

### `GET /`

List all sessions (saved on disk and/or active) plus system telemetry.

```json
{
  "sessions": [
    {
      "sessionId": "user_947",
      "exists": true,
      "registered": true,
      "active": true,
      "connected": true,
      "user": { "id": "947...:12@s.whatsapp.net", "name": "Sanuka" }
    }
  ],
  "system": { "uptimeSec": 123, "memoryMb": 42, "nodeVersion": "v24.14.1" }
}
```

`connected` requires both a live socket **and** `registered: true`, so it does not turn green
just because a pairing code was requested.

### `POST /pair`

Request a pairing code.

```json
{ "sessionId": "user_947", "phoneNumber": "94701373894" }
```

Success:

```json
{
  "success": true,
  "sessionId": "user_947",
  "pairingCode": "ABCD1234",
  "message": "Enter this code in WhatsApp → Linked Devices"
}
```

Errors: `400` (invalid phone), `409` (already linked), `504` (timeout), `500` (other).

### `GET /:sessionId`

Status for one session.

```json
{
  "sessionId": "user_947",
  "exists": true,
  "registered": true,
  "active": true,
  "connected": true,
  "user": { "id": "...", "name": "..." }
}
```

### `POST /:sessionId/start`

Create/connect a socket using the saved auth state (no re-pairing).

### `POST /:sessionId/restart`

Stop the socket, then start it again from the saved auth state.

### `POST /:sessionId/stop`

Close the socket but keep the saved auth on disk.

### `DELETE /:sessionId`

Stop the session and delete its auth folder **and** its settings folder. The device is unlinked
and must be paired again.

### `GET /:sessionId/settings`

Return the session's settings plus the field definitions used to render the dashboard form.
Creates `settings.json` with defaults if it does not exist. `404` if the session folder is missing.

```json
{
  "sessionId": "user_948",
  "settings": { "botName": "OpenBot", "private": true, "autoStatusSeen": true },
  "definitions": [
    { "key": "botName", "label": "Bot name", "type": "text", "default": "OpenBot", "implemented": true }
  ]
}
```

### `PUT /:sessionId/settings`

Save the whole settings object. Unknown keys and wrong types return `400`.

```json
{
  "settings": {
    "botName": "Sanuka Bot",
    "dashboardName": "Main Bot",
    "prefix": "!",
    "private": false,
    "autoRead": true,
    "autoStatusSeen": true,
    "groupMode": "mention",
    "footerText": "Powered by Sanuka",
    "geminiApiKey": "",
    "groqApiKey": ""
  }
}
```

Returns `{ "success": true, "sessionId": "...", "settings": { ... } }` and updates the live
socket immediately when the session is running.

---

## Command reference

Default prefix: `.` (configurable with `BOT_PREFIX`). Commands are case-insensitive.

### General / utility

| Command | Aliases | What it does |
| --- | --- | --- |
| `.menu` | `help`, `m` | Interactive menu. Reply `1-4` for categories, `0` for main. |
| `.aimenu` | — | Opens the AI command menu directly. |
| `.alive` | — | Bot status: uptime, memory, platform. |
| `.ping` | — | Measures round-trip latency. |
| `.jid` | — | Shows the current chat/group JID. |
| `.getdp` | `profilepic`, `pp`, `getpic` | High-resolution profile picture of a mentioned/replied user or group. |
| `.vo` | `viewonce`, `vv` | Re-sends a replied view-once image/video/audio to your DM. |
| `.compress` | — | Reply to a video/audio with the command to compress it with ffmpeg. |
| `.document` | — | Reply to media with the command to send it back as a document. |
| `.movie` | `mv`, `downloadmovie` | Search movies/TV; select results/seasons/episodes/quality by number. |
| `.moviebox` | `movieboxdl` | Same as `.movie`. |
| `.cinesubz` | `cinetv` | Cinesubz movie search and download flow. |

### Downloaders

| Command | Usage | Notes |
| --- | --- | --- |
| `.song` | `.song <name or URL>` | YouTube audio (≤ 25 MB) via yt-dlp; reply `1-5` when given a search query. |
| `.ytmp4` | `.ytmp4 <query or URL>` | YouTube video (≤ 64 MB); reply `1-5` to pick a result, or paste a link to download immediately. |
| `.tiktok` | `.tiktok <url or query>` | TikTok HD, no watermark (tikwm API). |
| `.fb` | `.fb <facebook URL>` | Facebook video via yt-dlp (link required). |
| `.mediafire` | `.mediafire <url>` | Shows file details, downloads as a document after you reply `1`. |

### AI

| Command | Aliases | Notes |
| --- | --- | --- |
| `.ai` | `kariya`, `ask` | Gemini 2.0 Flash. |
| `.kyrexi` | `kyra`, `sweetie` | Gemini persona. |
| `.groq` | `gq`, `bro` | Groq Llama 3.3 70B. |
| `.mistral` | `mk` | Mistral Small. |
| `.cerebra` | `cere`, `sweet` | Cerebras Llama 3.1 70B. |
| `.openrouter` | — | OpenRouter. |
| `.meta` | `askmeta`, `metatag` | Mentions the official Meta AI account with your prompt. |
| `.chat` | `pollinations` | Pollinations chat. |
| `.chatgpt` | `gpt`, `openai` | Pollinations `openai`. |
| `.chatclaude` | `claude`, `anthropic` | Pollinations `claude-large`. |
| `.chatgemini` | `gemini`, `googleai` | Pollinations `gemini-3-flash`. |
| `.chatqwen` | `qwen`, `qwenai` | Pollinations `qwen-coder`. |
| `.chatllama` | `llama`, `metaai` | Pollinations `llama`. |
| `.imagine` | `draw`, `paint`, `img` | AI image generation. |
| `.imaginecerebra` | `icere`, `cdraw`, `cai` | AI image generation (persona). |

---

## Writing a new command

1. Create a file anywhere under `src/commands/` (subfolders become categories by convention):

   ```js
   // src/commands/general/hello.js
   import { sendText } from '../../wrappers/sendtext.js';

   export default {
     name: 'hello',
     aliases: ['hi'],
     desc: 'Say hello',
     category: 'general',
     run: async (sock, sender, args, msg) => {
       const name = args.join(' ') || 'there';
       await sendText(sock, sender, `Hello ${name}!`);
       // Optional: react to the command message
       if (msg?.key) {
         await sock.sendMessage(sender, { react: { text: '👋', key: msg.key } });
       }
     }
   };
   ```

2. Restart the bot. It is auto-loaded (`📡 Loaded command: hello`), no registry edits needed.

3. If it should be owner-only, add an inline middleware:

   ```js
   export default {
     name: 'admin',
     middleware: (jid, owner) => jid === `${owner}@s.whatsapp.net`,
     run: async () => {}
   };
   ```

4. If it should be rate-limited, add its name to `HEAVY_COMMAND_NAMES` in
   `src/events/messages.js` or give it `category: 'ai'`.

Useful helpers:

- `sendText(sock, jid, text)` — plain text reply.
- `sock.sendMessage(jid, payload, { quoted: msg })` — full Baileys message API.
- `downloadMediaMessage(...)` — download quoted media.
- `movieEngine` / `downloadMedia` / `searchMedia` — reuse existing engines.

---

## Runtime data & storage

| Path | Contents | Safe to delete? |
| --- | --- | --- |
| `src/sessions/<sessionId>/` | Baileys auth state (creds, pre-keys, sessions). | Yes, but the device unlinks and must be re-paired. |
| `src/database/sessions/<sessionId>/settings.json` | Per-session settings (bot name, private mode, …). | Created at runtime; deleted with the session although it holds no auth. |
| `.cache/downloader/<uuid>/` | Temporary yt-dlp downloads. | Yes (auto-cleaned; stale dirs after a crash are safe to remove). |
| `logs/error.log` | Errors and fatal messages. | Yes. |
| `.env` | Secrets. | Never commit, back it up. |

There is **no external database server**. Per-session settings are plain JSON files (see the
table above); conversational state (menus, search results, movie selections) is in memory and is
lost on restart.

---

## NPM scripts & utilities

```bash
npm start        # node index.js
npm test         # placeholder (prints "Error: no test specified")
node flow.js     # prints an annotated directory tree with file count/size/depth
```

---

## Troubleshooting

### `getaddrinfo ENOTFOUND web.whatsapp.com`

The machine could not resolve WhatsApp's server (DNS/network/VPN/proxy issue). It is **not** a
code bug.

- The bot now keeps retrying and keeps the pairing request alive for
  `PAIRING_TIMEOUT_MS` (default 2 minutes).
- If it persists, try another DNS (`1.1.1.1`, `8.8.8.8`), disable VPN/proxy, or check your
  firewall. Verify with:
  ```bash
  nslookup web.whatsapp.com
  ```

### Pairing times out

- Confirm the phone number is **full international format** without `+` or a leading `0`
  (`94701373894`, not `0701373894`).
- Wait for the previous connection to settle, then click Generate again (a new code is
  created; the old one becomes invalid).
- Increase `PAIRING_TIMEOUT_MS` if your network is slow.
- Check the terminal for `Network/DNS problem` warnings.

### "This session is already linked"

`creds.json` has `registered: true`. Use **Delete Auth** in the dashboard (or
`DELETE /api/sessions/:id`) before pairing again.

### Session shows **Unpaired** but a code was generated

Expected. Requesting a code writes `creds.me` but does **not** register the device. The status
becomes **Registered / Connected** only after the code is entered on the phone and the socket
restarts. Do not request codes repeatedly while entering one.

### `yt-dlp is not installed`

Install it (`py -m pip install -U yt-dlp`) or put the `yt-dlp` binary on `PATH`. The engine
tries `py -m yt_dlp`, `python -m yt_dlp`, then `yt-dlp`.

### `FFmpeg is not installed`

Install ffmpeg and make sure `ffmpeg -version` works in the same terminal.

### Downloads fail or are too large

WhatsApp limits are enforced in the engine: **25 MB audio**, **64 MB video**. Lower-quality
formats are preferred to stay under the limit.

### Bot doesn't reply to commands

- The prefix must match `BOT_PREFIX` (default `.`).
- Make sure the sending account is not the bot itself (`fromMe` messages are ignored).
- Check the terminal for `❓ Command not found` and `❌ Command failed` logs.
- AI commands need the matching API key in `.env`.

### Port already in use

Set a different `PORT` in `.env`, or stop the process using 3000.

---

## Operational notes & limitations

- **Single process.** Session state lives in memory; do not run multiple instances against
  the same `src/sessions` folder.
- **No horizontal scaling.** No Redis/DB/queue. Menus, searches and movie flows are per-process.
- **Not a webhook bot.** Everything is driven by the Baileys WebSocket; there is no public
  inbound endpoint besides the dashboard.
- **Pairing codes are single-use and short-lived.** Generate a fresh one if it expires.
- **Session media is temporary.** Downloads are deleted after sending; only auth state is
  persisted.
- **Dashboard has no authentication.** Anyone who can reach the port can control sessions.
  Bind it to localhost or put it behind a reverse proxy with auth before exposing it.
- **Owner check is opt-in per command**, and an empty `OWNER_NUMBER` makes everyone an owner.

---

## Safety, security & legal

- `.env` contains API keys and phone numbers. Keep it out of version control. If you publish
  this repo, rotate any keys that were committed.
- `src/sessions/` contains credentials that fully control the linked WhatsApp account. Treat
  those folders like passwords.
- Automating WhatsApp is against WhatsApp's Terms of Service and can lead to account
  restrictions or bans. Use a number you can afford to lose, avoid spammy behavior, and respect
  rate limits.
- The dashboard and API are unauthenticated by design. Do not expose the port to the internet
  without protection.

---

## Credits

- **OpenBot** by **Sanuka**.
- WhatsApp engine: [Baileys](https://github.com/WhiskeySockets/Baileys) by WhiskeySockets.
- Media: `yt-dlp`, `ffmpeg`, `aria2c`, tikwm, MediaFire, Chama movie API, Cinesubz.
- AI: Google Gemini, Groq, Mistral, Cerebras, OpenRouter, Pollinations, Meta AI.
