# Gmail Bulk Sender — Full Documentation

> **Version:** Current (July 2026)  
> **Platform:** Replit (NixOS / pnpm monorepo)  
> **Default login:** `Black4824` / `4824`

---

## Table of Contents

1. [What This App Does](#1-what-this-app-does)
2. [Architecture Overview](#2-architecture-overview)
3. [Project Structure](#3-project-structure)
4. [UI Design & Workflow](#4-ui-design--workflow)
5. [API Reference](#5-api-reference)
6. [Authentication System](#6-authentication-system)
7. [Google OAuth Flow](#7-google-oauth-flow)
8. [Campaign Engine](#8-campaign-engine)
9. [Attachment Generation](#9-attachment-generation)
10. [Database Schema](#10-database-schema)
11. [Environment Variables](#11-environment-variables)
12. [All Dependencies](#12-all-dependencies)
13. [Known Bugs, Issues & Fixes](#13-known-bugs-issues--fixes)
14. [Security Patches Applied](#14-security-patches-applied)
15. [Deployment & Production Setup](#15-deployment--production-setup)
16. [Running Locally on Replit](#16-running-locally-on-replit)

---

## 1. What This App Does

Gmail Bulk Sender is a self-hosted web application that lets you send bulk personalised emails through **your own Gmail accounts** using the official Gmail API — not SMTP. Key capabilities:

- Upload Google Cloud OAuth credentials (`credentials.json`) per workspace
- Connect one or more Gmail accounts via OAuth
- Upload a recipient list (CSV or JSON) with per-row merge variables
- Compose an HTML email body with `{{variable}}` placeholders
- Auto-generate file attachments (PDF, DOCX, XLSX, or PPTX) from the email body HTML
- Launch a multi-worker campaign that sends in parallel with configurable concurrency (1–5 workers)
- Watch real-time send logs via Server-Sent Events (SSE) in a terminal-style log viewer
- Pause, resume, or stop a running campaign mid-flight
- Scan the inbox for bounce / NDR (Non-Delivery Report) emails

---

## 2. Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        Browser                              │
│  React 19 + Vite 7 + TailwindCSS 4 + TanStack Query 5      │
│  Route /  →  Login → Dashboard (home.tsx)                   │
│  Route /callback  →  oauth-callback.tsx (popup window)      │
└────────────────────┬────────────────────────────────────────┘
                     │ HTTP / SSE  (path-proxied via Replit)
┌────────────────────▼────────────────────────────────────────┐
│                   Express 5 API Server                       │
│  JWT auth middleware  →  /api/auth/*  /api/gmail/*           │
│  Puppeteer (Chromium) · html-to-docx · ExcelJS · pptxgenjs  │
│  googleapis (Gmail API v1)                                   │
└────────────────────┬────────────────────────────────────────┘
                     │ Drizzle ORM
┌────────────────────▼────────────────────────────────────────┐
│              PostgreSQL (Replit managed)                     │
│  users table  (id, username, passwordHash, tokenVersion …)   │
└─────────────────────────────────────────────────────────────┘
```

**Monorepo packages:**

| Package | Path | Role |
|---|---|---|
| `@workspace/gmail-tester` | `artifacts/gmail-tester` | React frontend |
| `@workspace/api-server` | `artifacts/api-server` | Express backend |
| `@workspace/db` | `lib/db` | Drizzle schema + migrations |
| `@workspace/api-spec` | `lib/api-spec` | OpenAPI 3.1 spec |
| `@workspace/api-client-react` | `lib/api-client-react` | Generated React Query hooks |
| `@workspace/api-zod` | `lib/api-zod` | Generated Zod validators |
| `@workspace/mockup-sandbox` | `artifacts/mockup-sandbox` | UI prototyping (internal) |

---

## 3. Project Structure

```
/
├── artifacts/
│   ├── api-server/
│   │   ├── src/
│   │   │   ├── app.ts              # Express app setup, body-parser config
│   │   │   ├── index.ts            # Server entrypoint, PORT binding
│   │   │   ├── routes/
│   │   │   │   ├── index.ts        # Mounts /api/auth and /api/gmail routers
│   │   │   │   ├── auth.ts         # POST /api/auth/login, register, /me
│   │   │   │   └── gmail.ts        # All Gmail routes (~1300 lines)
│   │   │   └── middlewares/
│   │   │       └── auth.ts         # requireAuth JWT middleware + 15s cache
│   │   ├── build.mjs               # esbuild bundler script
│   │   └── package.json
│   │
│   └── gmail-tester/
│       ├── src/
│       │   ├── main.tsx            # React root, QueryClientProvider, Router
│       │   ├── App.tsx             # Route definitions (wouter)
│       │   ├── pages/
│       │   │   ├── home.tsx        # Main dashboard (~800 lines)
│       │   │   ├── login.tsx       # Login form
│       │   │   ├── oauth-callback.tsx  # OAuth popup handler
│       │   │   └── not-found.tsx   # 404 page
│       │   ├── context/
│       │   │   └── auth.tsx        # AuthContext (JWT token storage)
│       │   └── components/         # Shared UI components (shadcn/ui)
│       └── package.json
│
├── lib/
│   ├── db/
│   │   ├── src/
│   │   │   ├── schema/
│   │   │   │   ├── users.ts        # users table definition
│   │   │   │   └── index.ts        # exports all schemas
│   │   │   └── index.ts            # Drizzle client export
│   │   └── drizzle.config.ts
│   ├── api-spec/
│   │   └── openapi.yaml            # Full OpenAPI 3.1 spec
│   ├── api-client-react/
│   │   └── src/generated/          # Auto-generated TanStack Query hooks
│   └── api-zod/
│       └── src/generated/          # Auto-generated Zod schemas
│
├── pnpm-workspace.yaml             # Monorepo config, catalog, overrides
├── package.json                    # Root (prettier, typescript)
└── README.md                       # This file
```

---

## 4. UI Design & Workflow

### Design System

- **Framework:** React 19 with [shadcn/ui](https://ui.shadcn.com/) components built on Radix UI primitives
- **Styling:** TailwindCSS 4 with `tw-animate-css` for transitions and `framer-motion` for complex animations
- **Icons:** `lucide-react` + `react-icons`
- **Theme:** Dark/light mode via `next-themes`
- **Routing:** `wouter` (lightweight, ~1.5 kB alternative to React Router)
- **State:** TanStack Query v5 for server state; React Context for auth token

### Page Flow

```
/login
  │  User enters username + password
  │  POST /api/auth/login → receives JWT
  ▼
/ (home.tsx — main dashboard)
  │
  ├── [Tab: Credentials]
  │     Upload credentials.json from Google Cloud Console
  │     See current auth status (connected / disconnected)
  │     View the exact Redirect URI to register in Google Console
  │
  ├── [Tab: Campaign]
  │     ┌─ Sender config
  │     │    Gmail account (auto-populated from OAuth)
  │     │    Subject line
  │     │    Delay between sends (ms)
  │     │    Worker count (1–5 parallel senders)
  │     │
  │     ├─ Recipients
  │     │    Paste CSV or JSON list
  │     │    Each row becomes merge variables for {{placeholders}}
  │     │
  │     ├─ Email body (HTML textarea)
  │     │    Supports full HTML + {{variable}} merge tags
  │     │
  │     ├─ Attachment options
  │     │    None / PDF / DOCX / XLSX / PPTX
  │     │    Filename customisable
  │     │
  │     └─ [Start Campaign] → [Pause] / [Resume] / [Stop]
  │
  ├── [Tab: Logs]
  │     Terminal-style SSE log viewer
  │     Real-time per-email status (sent / failed / retrying)
  │     Campaign stats: total / sent / failed / queued
  │
  └── [Tab: Bounce Checker]
        Scans inbox for NDR/bounce messages
        Returns list of bounced addresses

/callback (oauth-callback.tsx)
  Opens as a popup window during OAuth
  Exchanges the code via POST /api/gmail/auth/exchange
  Posts result to window.opener and self-closes
```

### Login Page (`login.tsx`)

Simple centered card with username/password fields. On success stores the JWT in `localStorage` via `AuthContext` and redirects to `/`.

### Home Dashboard (`home.tsx`)

The most complex page (~800 lines). Key UI sections:

- **Header bar:** App title, connected account badge, logout button
- **Credentials panel:** File upload for `credentials.json`, OAuth connect button (opens popup), disconnect button, redirect URI display (copy-to-clipboard)
- **Campaign form:** All send parameters, recipient list textarea with format toggle (CSV/JSON), HTML body editor, attachment picker
- **Control bar:** Start / Pause / Resume / Stop buttons with live status badge
- **Log terminal:** Fixed-height scrollable dark panel, auto-scrolls to bottom, colour-coded log lines (info=white, success=green, error=red, warn=yellow)
- **Stats row:** Sent / Failed / Queued / Total counters updated via SSE

### OAuth Callback Page (`oauth-callback.tsx`)

Runs inside a small popup window. On mount it reads the `?code=` and `?state=` query params, calls `POST /api/gmail/auth/exchange`, then uses `window.opener.postMessage` to signal success or failure back to the main window, and calls `window.close()`.

The main window listens for this message and updates auth state without a full page reload.

---

## 5. API Reference

**Base path:** `/api`  
**Auth:** All routes except `/auth/login` and `/auth/register` require `Authorization: Bearer <JWT>` header.

### Auth Routes `/api/auth`

| Method | Path | Body | Response | Description |
|---|---|---|---|---|
| POST | `/auth/register` | `{username, password}` | `{token}` | Create a new user account |
| POST | `/auth/login` | `{username, password}` | `{token}` | Login, returns JWT |
| GET | `/auth/me` | — | `{id, username, status}` | Get current user info |

### Gmail Routes `/api/gmail`

| Method | Path | Body / Params | Description |
|---|---|---|---|
| GET | `/gmail/redirect-uri` | — | Returns the OAuth redirect URI to register in Google Console |
| POST | `/gmail/credentials` | `{credentials: {...}}` | Save `credentials.json` content for this workspace |
| GET | `/gmail/auth/status` | — | Check if OAuth tokens exist and are valid |
| GET | `/gmail/auth/start` | — | Generate Google OAuth consent URL, returns `{url, redirectUri}` |
| POST | `/gmail/auth/exchange` | `{code, workspaceId, redirectUri?}` | Exchange auth code for tokens, saves `token.json` |
| POST | `/gmail/auth/logout` | — | Delete saved token, disconnect account |
| GET | `/gmail/token/info` | — | Return token metadata (scopes, expiry, email) |
| POST | `/gmail/test` | `{to, subject, body}` | Send a single test email |
| POST | `/gmail/send` | `{to, subject, body, attachment?}` | Send one email with optional attachment |
| POST | `/gmail/campaign/start` | See Campaign Payload below | Launch a bulk campaign |
| GET | `/gmail/campaign/:id/stream` | — | SSE stream for real-time campaign events |
| POST | `/gmail/campaign/:id/pause` | — | Pause a running campaign |
| POST | `/gmail/campaign/:id/resume` | — | Resume a paused campaign |
| POST | `/gmail/campaign/:id/stop` | — | Stop and discard a campaign |
| POST | `/gmail/bounces` | `{maxResults?}` | Scan inbox for bounce/NDR emails |

#### Campaign Payload

```json
{
  "recipients": [
    { "email": "alice@example.com", "name": "Alice", "company": "ACME" }
  ],
  "subject": "Hello {{name}}",
  "body": "<h1>Hi {{name}}</h1><p>Welcome to {{company}}.</p>",
  "senderEmail": "you@gmail.com",
  "delayMs": 1000,
  "workers": 2,
  "attachment": {
    "type": "pdf",
    "filename": "document.pdf"
  }
}
```

#### SSE Campaign Stream Events

Each event is a JSON object:

```json
{ "type": "log",   "level": "info|success|error|warn", "message": "..." }
{ "type": "stats", "sent": 10, "failed": 1, "queued": 89, "total": 100 }
{ "type": "done",  "sent": 100, "failed": 0 }
{ "type": "error", "message": "fatal error text" }
```

---

## 6. Authentication System

### User Auth (JWT + bcrypt)

- Passwords are hashed with **bcryptjs** (12 salt rounds) on registration
- On login a **JWT** is signed with `SESSION_SECRET` (env var), payload: `{ userId, username, tokenVersion }`
- Token expiry: **7 days**
- `tokenVersion` is stored in the database — incrementing it immediately invalidates all existing tokens for that user (logout / revocation)

### `requireAuth` Middleware

Located at `artifacts/api-server/src/middlewares/auth.ts`:

1. Reads JWT from `Authorization: Bearer <token>` header
2. Verifies signature with `SESSION_SECRET`
3. Checks a 15-second in-memory cache (keyed by token) to avoid a DB round-trip on every request
4. On cache miss, fetches user from DB and checks `tokenVersion` matches
5. Attaches `req.user = { id, username, status, tokenVersion }` for downstream handlers
6. Returns `401` for missing/invalid/expired tokens, `403` for disabled accounts

---

## 7. Google OAuth Flow

### Setup (one time per Google Cloud project)

1. Go to [Google Cloud Console](https://console.cloud.google.com/) → **APIs & Services** → **Credentials**
2. Create an **OAuth 2.0 Client ID** of type **Web application**
3. In the app, click **"Show Redirect URI"** — copy the exact URL displayed
4. Paste that URL into **Authorized redirect URIs** in Google Console and save
5. Download the resulting `credentials.json`
6. In the app's **Credentials** tab, upload `credentials.json`

### OAuth Dance (runtime)

```
User clicks "Connect Gmail"
       │
       ▼
GET /api/gmail/auth/start
  → builds Google consent URL (offline, prompt:consent)
  → returns { url, redirectUri }
       │
       ▼
App opens consent URL in a POPUP window
  → User logs into Google, grants permissions
  → Google redirects to /callback?code=xxx&state=yyy
       │
       ▼
/callback page (oauth-callback.tsx)
  → POST /api/gmail/auth/exchange { code, redirectUri }
  → API exchanges code for access_token + refresh_token
  → Saves tokens to /tmp/gmail-sender/token.json
  → popup posts "oauth:success" to window.opener
  → popup closes itself
       │
       ▼
Main window receives message
  → Updates connected account badge
  → Campaign controls become active
```

### Important OAuth Notes

- `redirect_uri` used in `auth/start` and `auth/exchange` **must be identical** — even a trailing slash difference causes `redirect_uri_mismatch`
- The app uses `APP_URL` env var as the base for the redirect URI in production (set to `https://attachment-size-extender--wilsonsm994.replit.app`)
- In development it falls back to `REPLIT_DEV_DOMAIN` — this will **not** work unless that dev domain is also registered in Google Console
- Token files are stored at `/tmp/gmail-sender/token.json` — **these are lost on container restart** (see Known Issues)

---

## 8. Campaign Engine

Located in `artifacts/api-server/src/routes/gmail.ts` → `runCampaign()`.

### How It Works

1. **Queue:** Recipients are shuffled into a `QueueItem[]` array with merge-variables resolved per row
2. **Workers:** N workers (1–5) run concurrently, each pulling from the shared queue
3. **Merge tags:** `{{variable}}` in subject and body is replaced with the recipient's row data
4. **Delay:** `delayMs` pause between each send per worker (rate-limit friendly)
5. **Error handling:**
   - **Quota / 429:** Exponential back-off, re-queues the item
   - **Permanent errors** (invalid address, auth failure): marks item as failed, skips
   - **Transient errors:** retries up to 3 times then fails
6. **Pause/Resume:** Workers check a shared `paused` flag; they sleep-poll until resumed or stopped
7. **SSE:** Every event (sent, failed, retry, stats) is pushed to all connected SSE clients for that campaign ID

### Campaign Lifecycle

```
POST /campaign/start  →  campaignId returned immediately
GET  /campaign/:id/stream  →  SSE connection opened by frontend
                               events flow in real time
POST /campaign/:id/pause   →  workers pause after current send
POST /campaign/:id/resume  →  workers resume
POST /campaign/:id/stop    →  workers abort, campaign deleted from memory
```

### Rate Limit Strategy

- `isQuotaError(err)` — detects HTTP 429 and `userRateLimitExceeded` / `rateLimitExceeded` error codes
- On quota hit: worker waits `backoffMs` (starts at 5 s, doubles each retry, max 60 s), then retries
- `isPermanentError(err)` — detects invalid recipient, bad credentials, or 5xx Gmail errors that won't resolve on retry

---

## 9. Attachment Generation

All attachment generation happens server-side before the email is sent. The HTML email body is used as the source content for all formats.

### PDF (Puppeteer + Chromium)

```
HTML body → Puppeteer.newPage() → setContent() → page.pdf({ format: 'A4' }) → Buffer
```

- Chromium is installed via **Nix** (system package), NOT bundled with Puppeteer
- `PUPPETEER_SKIP_CHROMIUM_DOWNLOAD=true` prevents Puppeteer from trying to download its own Chromium
- `PUPPETEER_EXECUTABLE_PATH` points to the Nix Chromium binary
- Launch flags: `--no-sandbox --disable-dev-shm-usage --disable-gpu` (required in Replit's container)

### DOCX (html-to-docx)

```
HTML body → htmlToDocx(html, null, { table: { row: { cantSplit: true } } }) → Buffer
```

### XLSX (ExcelJS)

```
HTML body → html-to-text (strips tags) → split by newlines → 
each line = one row in column A → ExcelJS workbook → xlsx Buffer
```

Note: XLSX generation is a simple text extraction — it does not attempt to parse HTML tables into proper columns.

### PPTX (pptxgenjs)

```
HTML body → html-to-text (strips tags) → 
pptxgenjs slide with text box (full page, 14pt font) → pptx Buffer
```

Note: PPTX is a single slide with all text content as a text box.

### Attachment in Email

Generated attachment buffers are Base64-encoded and added to the Gmail API message as a `raw` RFC 2822 MIME message with the appropriate `Content-Type` and `Content-Disposition: attachment; filename="..."` headers.

---

## 10. Database Schema

Managed by **Drizzle ORM** with **PostgreSQL**.

### `users` table

| Column | Type | Notes |
|---|---|---|
| `id` | serial (PK) | Auto-increment |
| `username` | text | Unique, not null |
| `passwordHash` | text | bcrypt hash |
| `status` | text | `'active'` or `'disabled'` |
| `tokenVersion` | integer | Default 0; increment to invalidate all JWTs |
| `createdAt` | timestamp | Default now() |

### Migrations

```bash
# Push schema changes to the database
cd lib/db
pnpm drizzle-kit push
```

---

## 11. Environment Variables

Set in Replit's Secrets / Environment Variables panel.

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | ✅ Yes | PostgreSQL connection string (auto-set by Replit DB) |
| `SESSION_SECRET` | ✅ Yes | JWT signing secret — keep this long and random |
| `APP_URL` | ✅ Yes (production) | Production base URL, e.g. `https://your-app.replit.app` — used as OAuth redirect base |
| `PUPPETEER_EXECUTABLE_PATH` | ✅ Yes | Path to system Chromium binary (set to Nix path) |
| `PUPPETEER_SKIP_CHROMIUM_DOWNLOAD` | ✅ Yes | Set to `true` — prevents Puppeteer from downloading Chromium |
| `PORT` | Auto | Set by Replit per artifact; do not hardcode |
| `REPLIT_DEV_DOMAIN` | Auto | Injected by Replit; used as OAuth redirect fallback in dev |
| `NODE_ENV` | Auto | Set to `development` by the dev script |

### Finding the Chromium Path

If the Nix Chromium path changes (after a Nix update):

```bash
which chromium
# or
find /nix/store -name chromium -type f 2>/dev/null | grep bin/chromium
```

Update `PUPPETEER_EXECUTABLE_PATH` in Replit's environment settings with the new path.

---

## 12. All Dependencies

### API Server (`@workspace/api-server`)

#### Runtime Dependencies

| Package | Version | Purpose |
|---|---|---|
| `express` | ^5.2.1 | HTTP server framework |
| `googleapis` | ^173.0.0 | Gmail API v1 client |
| `jsonwebtoken` | ^9.0.3 | JWT creation and verification |
| `bcryptjs` | ^3.0.3 | Password hashing |
| `drizzle-orm` | catalog (^0.45.2) | ORM for PostgreSQL |
| `@workspace/db` | workspace | Drizzle schema and client |
| `@workspace/api-zod` | workspace | Generated Zod validators |
| `puppeteer` | ^25.3.0 | Headless Chromium for PDF generation |
| `exceljs` | ^4.4.0 | XLSX file generation |
| `pptxgenjs` | ^4.0.1 | PPTX file generation |
| `html-to-docx` | ^1.8.0 | DOCX file generation |
| `html-to-text` | ^10.0.0 | HTML stripping for XLSX/PPTX text |
| `pdfkit` | ^0.19.1 | Alternative PDF generation (fallback) |
| `cors` | ^2.8.6 | CORS headers |
| `cookie-parser` | ^1.4.7 | Cookie parsing middleware |
| `pino` | ^9.14.0 | Structured JSON logger |
| `pino-http` | ^10.5.0 | HTTP request logging via pino |

#### Dev Dependencies

| Package | Version | Purpose |
|---|---|---|
| `esbuild` | 0.28.1 | Bundler (pinned — see security) |
| `esbuild-plugin-pino` | ^2.3.3 | Pino transport bundling fix |
| `pino-pretty` | ^13.1.3 | Human-readable log formatting in dev |
| `thread-stream` | 3.1.0 | Pino thread streaming |
| `@types/*` | various | TypeScript type declarations |

### Frontend (`@workspace/gmail-tester`)

#### UI / Framework

| Package | Version | Purpose |
|---|---|---|
| `react` | 19.1.0 (catalog) | UI framework |
| `react-dom` | 19.1.0 (catalog) | DOM renderer |
| `vite` | ^7.3.2 (catalog) | Dev server and bundler |
| `@vitejs/plugin-react` | ^5.0.4 | React fast refresh |
| `tailwindcss` | ^4.1.14 (catalog) | Utility CSS |
| `@tailwindcss/vite` | ^4.1.14 | Tailwind Vite plugin |
| `@tailwindcss/typography` | ^0.5.15 | Prose typography styles |
| `framer-motion` | ^12.23.24 | Animation library |
| `tw-animate-css` | ^1.4.0 | CSS animation utilities |
| `next-themes` | ^0.4.6 | Dark/light mode |

#### Routing & State

| Package | Version | Purpose |
|---|---|---|
| `wouter` | ^3.3.5 | Lightweight client-side router |
| `@tanstack/react-query` | ^5.90.21 | Server state / data fetching |
| `zod` | ^3.25.76 | Runtime schema validation |
| `react-hook-form` | ^7.55.0 | Form state management |
| `@hookform/resolvers` | ^3.10.0 | Zod resolver for react-hook-form |

#### Radix UI Primitives (shadcn/ui base)

accordion, alert-dialog, aspect-ratio, avatar, checkbox, collapsible, context-menu, dialog, dropdown-menu, hover-card, label, menubar, navigation-menu, popover, progress, radio-group, scroll-area, select, separator, slider, slot, switch, tabs, toast, toggle, toggle-group, tooltip

#### Other UI

| Package | Purpose |
|---|---|
| `lucide-react` | Icon set |
| `react-icons` | Additional icon sets |
| `class-variance-authority` | Component variant styling |
| `clsx` | Conditional classnames |
| `tailwind-merge` | Smart Tailwind class merging |
| `cmdk` | Command palette |
| `sonner` | Toast notifications |
| `vaul` | Drawer/sheet component |
| `embla-carousel-react` | Carousel component |
| `react-resizable-panels` | Resizable panel layout |
| `recharts` | Charts (bounce analysis) |
| `react-day-picker` | Date picker |
| `date-fns` | Date utilities |
| `input-otp` | OTP/PIN input |

---

## 13. Known Bugs, Issues & Problems

### 🔴 Issue 1: OAuth Redirect URI Mismatch

**Symptom:** Google shows `Error 400: redirect_uri_mismatch` when completing OAuth.

**Cause:** The redirect URI used to start OAuth must exactly match what is registered in Google Cloud Console AND what is sent to `auth/exchange`. Any difference — trailing slash, http vs https, dev domain vs production domain — causes this error.

**Fix:**
1. In the app, go to **Credentials tab** → click **"Show Redirect URI"**
2. Copy the exact string shown
3. Paste it into Google Cloud Console → OAuth Client → **Authorized redirect URIs**
4. Make sure `APP_URL` env var is set to your production domain (e.g. `https://your-app.replit.app`) — **no trailing slash**
5. If testing in dev, also add the `.replit.dev` redirect URI to Google Console

---

### 🔴 Issue 2: Token Files Lost on Container Restart

**Symptom:** After Replit restarts the container (sleep, deploy, reboot), all connected Gmail accounts are disconnected and users must re-authenticate.

**Cause:** OAuth tokens are saved to `/tmp/gmail-sender/token.json` which is an in-memory tmpfs cleared on every container restart.

**Workaround (current):** Re-run the OAuth flow after any container restart.

**Proper Fix (not yet implemented):** Store tokens in the PostgreSQL database (encrypted) instead of the filesystem.

---

### 🔴 Issue 3: 413 Request Entity Too Large

**Symptom:** `POST /api/gmail/campaign/start` returns HTTP 413 when the email body HTML is large (e.g. > 100 kB).

**Cause:** Express's default `express.json()` body parser limit is 100 kB.

**Fix (already applied):** Body parser limit raised to **50 MB** in `artifacts/api-server/src/app.ts`:

```typescript
app.use(express.json({ limit: "50mb" }));
app.use(express.urlencoded({ limit: "50mb", extended: true }));
```

---

### 🔴 Issue 4: Puppeteer Cannot Find Chromium

**Symptom:** PDF generation fails with `Error: Failed to launch the browser process` or `ENOENT chromium`.

**Cause:** Puppeteer by default tries to download its own bundled Chromium, which fails in Replit's sandboxed environment.

**Fix (already applied):**
1. Chromium installed as a Nix system package
2. `PUPPETEER_SKIP_CHROMIUM_DOWNLOAD=true` env var prevents Puppeteer's download
3. `PUPPETEER_EXECUTABLE_PATH` env var points to the Nix binary
4. Launch flags added: `--no-sandbox --disable-dev-shm-usage --disable-gpu`

```typescript
const browser = await puppeteer.launch({
  executablePath: process.env.PUPPETEER_EXECUTABLE_PATH ?? "chromium",
  args: ["--no-sandbox", "--disable-dev-shm-usage", "--disable-gpu"],
  headless: true,
});
```

**If Chromium path changes after a Nix update:**
```bash
which chromium
# Update PUPPETEER_EXECUTABLE_PATH in Replit Secrets to the new path
```

---

### 🟡 Issue 5: Gmail API Daily Send Quota

**Symptom:** Campaign fails with `userRateLimitExceeded` or `quotaExceeded` errors after sending ~500 emails.

**Cause:** Gmail API free tier allows ~500 emails/day per account. Google Workspace accounts get up to 2,000/day.

**Built-in mitigation:** The campaign engine auto-detects quota errors and applies exponential back-off (5 s → 10 s → 20 s → max 60 s).

**Workaround:** Use multiple Gmail accounts (add more OAuth credentials), split recipients across campaigns, or upgrade to Google Workspace.

---

### 🟡 Issue 6: XLSX/PPTX Attachments Lose Formatting

**Symptom:** XLSX and PPTX attachments contain plain text, no tables or rich formatting from the HTML body.

**Cause:** Both generators use `html-to-text` to strip HTML before writing content. True HTML → table/slide conversion is not implemented.

**Workaround:** Use PDF or DOCX for formatted output. PDF (via Puppeteer) fully renders HTML including CSS.

---

### 🟡 Issue 7: SSE Connection Drops After ~2 Minutes

**Symptom:** The real-time log terminal stops updating mid-campaign.

**Cause:** Replit's reverse proxy enforces a 2-minute idle timeout on HTTP connections. An SSE connection with no events is silently closed.

**Built-in mitigation:** The server sends a `: keepalive\n\n` SSE comment every 15 seconds to keep the connection alive.

**If it still drops:** Refresh the campaign stream by navigating away and back — the campaign continues running server-side; only the live view is interrupted.

---

### 🟡 Issue 8: Puppeteer / pnpm Build Warning

**Symptom:** After `pnpm install` shows:

```
Ignored build scripts: puppeteer@25.3.0.
Run "pnpm approve-builds" to pick which dependencies should be allowed to run scripts.
```

**Cause:** pnpm v10 requires explicit opt-in for packages that run install scripts. Puppeteer's install script normally downloads Chromium — but we skip that via env var anyway.

**This is safe to ignore.** Chromium is installed via Nix, not via Puppeteer's install script.

**To silence the warning:**
```bash
pnpm approve-builds
# Select puppeteer in the interactive prompt
```

---

### 🟢 Issue 9: Dev Domain Used as OAuth Redirect in Development

**Symptom:** When testing in the Replit workspace (not the deployed app), the redirect URI shows a `.replit.dev` domain. Google OAuth only accepts this if it's registered.

**Explanation:** In dev, `APP_URL` is not set so the fallback (`REPLIT_DEV_DOMAIN`) is used. This is expected behaviour.

**Fix:** Either register the `.replit.dev` URI in Google Console for dev testing, or always use the deployed app URL for OAuth testing.

---

## 14. Security Patches Applied

The following CVEs and vulnerabilities were patched via `pnpm-workspace.yaml` overrides:

| CVE / Advisory | Package | Patched Version | Description |
|---|---|---|---|
| GHSA-g7r4-m6w7-qqqr | `esbuild` | 0.28.1 | Arbitrary file read via dev server |
| CVE-2026-14257 | `brace-expansion` | 5.0.8 | ReDoS via unbounded brace expansion |
| GHSA-52cp-r559-cp3m | `js-yaml` | ≥4.3.0 | Quadratic CPU consumption (DoS) |
| GHSA-w5hq-g745-h8pq | `uuid` | ≥11.1.1 | Buffer bounds check bypass |

All patched via workspace overrides — no code changes required:

```yaml
# pnpm-workspace.yaml
overrides:
  esbuild: "0.28.1"
  brace-expansion: "5.0.8"
  js-yaml: ">=4.3.0"
  uuid: ">=11.1.1"
```

Verified clean with `pnpm audit` → `No known vulnerabilities found`.

**Supply-chain defense:** `minimumReleaseAge: 1440` in `pnpm-workspace.yaml` requires all packages to be at least 1 day old before install — blocks most typosquatting/hijacking attacks.

---

## 15. Deployment & Production Setup

### Deployed URL

```
https://attachment-size-extender--wilsonsm994.replit.app
```

### Required Environment Variables for Production

```
APP_URL=https://attachment-size-extender--wilsonsm994.replit.app
SESSION_SECRET=<long random string>
PUPPETEER_EXECUTABLE_PATH=<path from: which chromium>
PUPPETEER_SKIP_CHROMIUM_DOWNLOAD=true
DATABASE_URL=<auto-set by Replit PostgreSQL>
```

### Google Cloud Console Registration

For production OAuth to work, this exact URI **must** be in Authorized redirect URIs:

```
https://attachment-size-extender--wilsonsm994.replit.app/callback
```

### Workflows

| Workflow | Command | Port |
|---|---|---|
| API Server | `pnpm --filter @workspace/api-server run dev` | `$PORT` |
| Frontend | `pnpm --filter @workspace/gmail-tester run dev` | `$PORT` |
| Mockup Sandbox | `pnpm --filter @workspace/mockup-sandbox run dev` | `$PORT` |

---

## 16. Running Locally on Replit

```bash
# Install all dependencies
pnpm install

# Push database schema
cd lib/db && pnpm drizzle-kit push && cd ../..

# The API server and frontend start automatically via Replit workflows.
# To start manually:
pnpm --filter @workspace/api-server run dev
pnpm --filter @workspace/gmail-tester run dev
```

### First-Time Setup Checklist

- [ ] PostgreSQL database created in Replit (Database tab)
- [ ] `SESSION_SECRET` set in Replit Secrets
- [ ] `PUPPETEER_EXECUTABLE_PATH` set (run `which chromium` to find path)
- [ ] `PUPPETEER_SKIP_CHROMIUM_DOWNLOAD=true` set
- [ ] `APP_URL` set to production URL (after deploying)
- [ ] Schema pushed: `cd lib/db && pnpm drizzle-kit push`
- [ ] Google Cloud project created with Gmail API enabled
- [ ] OAuth 2.0 Web Client credentials created
- [ ] Redirect URI registered in Google Console
- [ ] `credentials.json` uploaded via the app's Credentials tab
- [ ] OAuth flow completed (Connect Gmail button)

### Default Credentials

The database is seeded with one user:

```
Username: Black4824
Password: 4824
```

Change this immediately in production via the `/api/auth/register` endpoint or directly in the database.
