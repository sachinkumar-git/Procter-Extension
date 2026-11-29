# Exam Guard

> A lightweight, lab-focused exam integrity monitoring system for supervised coding contests. Exam Guard records reviewable browser and desktop activity signals to assist human invigilators—it does **not** prevent cheating automatically or replace in-person proctoring.

---

## Overview

**Exam Guard** is designed for zero-licence-cost deployment in college computer labs (tested for ~400-participant contests on Windows lab PCs with Google Chrome).

During an active exam session, Exam Guard:

- **Tracks browser activity** (tab switches, new tabs, browser focus loss/return, and browser fullscreen changes) via a Manifest V3 Chrome extension without injecting scripts into exam pages.
- **Tracks desktop focus** (foreground application changes away from the approved browser) via a lightweight Windows tray agent.
- **Detects disconnections** when either the extension or Windows agent misses its heartbeat grace period.
- **Presents a review dashboard** for invigilators with live session status, chronological candidate timelines, configurable review flags, and CSV export.

> **Important:** Exam Guard produces activity signals, not proof of misconduct. No candidate is ever disqualified automatically; an invigilator must review the full timeline and context.

---

## Capabilities & Scope

| Activity | Behaviour | Boundary / Limitation |
| --- | --- | --- |
| Switch Chrome tabs | Detected and logged (`TAB_ACTIVATED`) | Does not block tab switching or inspect tab contents/URLs |
| Open a new Chrome tab | Detected and logged (`TAB_CREATED`) | Does not identify what page was opened |
| Leave Chrome / switch window | Extension logs focus loss; Windows agent logs foreground app process name | Does not monitor background processes or window titles |
| Exit browser fullscreen | Detected and logged (`FULLSCREEN_EXITED`) | Standard extensions cannot force fullscreen; polled fallback may lag up to ~30s |
| Developer Tools (F12) | Managed via Chrome Enterprise policy (`DeveloperToolsAvailability`) | Extension does not block or claim to detect DevTools |
| Stop or kill monitoring agent | Server flags `AGENT_DISCONNECTED` after heartbeat grace period | Disconnects may also result from crashes or network outages |
| External devices (phones, 2nd PC) | Out of scope | Outside desktop/browser visibility; no webcam or mic is used |

---

## Architecture

The Chrome extension and Windows agent operate independently and report directly to the API over HTTPS. If one client goes offline, the other continues reporting, and both streams merge into a single candidate timeline.

```text
                    Candidate Windows Lab PC
  +---------------------------------------------------------+
  |  Google Chrome                  Windows User Session    |
  |  +-----------------------+      +--------------------+  |
  |  | Exam Guard Extension  |      | Exam Guard Agent   |  |
  |  | (Manifest V3)         |      | (.NET 10 Tray App) |  |
  |  | - tab events          |      | - foreground app   |  |
  |  | - focus & fullscreen  |      | - process metadata |  |
  |  | - local retry queue   |      | - local retry queue|  |
  |  +-----------+-----------+      +---------+----------+  |
  +--------------|----------------------------|-------------+
                 | HTTPS                      | HTTPS
                 +-------------+--------------+
                               |
                               v
                 +---------------------------+
                 | Node.js / Express API     |
                 | - session auth & pairing  |
                 | - payload validation      |
                 | - idempotent ingestion    |
                 | - rate limiting           |
                 +-------------+-------------+
                               |
                               v
                 +---------------------------+
                 | PostgreSQL Database       |
                 | - contests & candidates   |
                 | - sessions & events       |
                 | - admin users             |
                 +-------------+-------------+
                               |
                               v
                 +---------------------------+
                 | React Admin Dashboard     |
                 | - live session overview   |
                 | - candidate timelines     |
                 | - review priority flags   |
                 | - CSV export              |
                 +---------------------------+
```

### Tech Stack

- **Chrome Extension (`apps/extension`)**: TypeScript, Chrome Extension Manifest V3, Vite.
- **Windows Agent (`apps/windows-agent`)**: C# / .NET 10 (`net10.0-windows`), Win32 `GetForegroundWindow` & `GetWindowThreadProcessId`, xUnit v3.
- **Backend API (`apps/api`)**: Node.js 22, Express 5, TypeScript, Zod 4, PostgreSQL (`pg`), PGlite (tests).
- **Admin Dashboard (`apps/admin`)**: React 19, TypeScript, Vite 8.
- **Shared Contract (`packages/shared`)**: Shared event types, metadata schemas, and API DTOs.

---

## Repository Structure

```text
exam-guard/
├── apps/
│   ├── admin/              # React invigilator dashboard
│   ├── api/                # Node.js / Express REST API & PostgreSQL migrations
│   ├── extension/          # Chrome Manifest V3 extension
│   └── windows-agent/      # C# / .NET Windows foreground-window tray agent
├── packages/
│   └── shared/             # Shared TypeScript event and API contracts
├── deploy/                 # Example Chrome Enterprise policy registry file
├── docs/                   # Architecture, development, deployment, privacy & test docs
├── scripts/                # Build and test helper scripts
├── .env.example            # Environment variable template
└── package.json            # npm workspaces root configuration
```

---

## Getting Started

### Prerequisites

| Tool | Version | Required For |
| --- | --- | --- |
| **Node.js** | `>= 22.12` | Shared package, API, Admin Dashboard, Extension |
| **npm** | `>= 10` | Workspace management |
| **.NET SDK** | `10` (LTS) | Windows Agent (Windows only) |
| **PostgreSQL** | `>= 13` | Running the API locally (automated tests use PGlite) |
| **Google Chrome** | Current | Loading and testing the extension |

### Installation & Verification

1. **Install dependencies:**

   ```sh
   npm ci
   ```

2. **Configure environment variables:**

   ```sh
   cp .env.example .env
   ```

   Set `DATABASE_URL` in `.env` (for example, `postgres://user:password@localhost:5432/exam_guard`). Never commit `.env` or put secrets in `VITE_*` variables.

3. **Run the full check suite** (format check, lint, typecheck, unit tests, and builds):

   ```sh
   npm run check
   ```

   > If the .NET SDK is not on `PATH`, the root `build` and `test` scripts skip the Windows agent. Set `REQUIRE_DOTNET=1` to enforce .NET checks (recommended in CI).

### Running Components Locally

```sh
# Build shared types first
npm run build:shared

# Start the API server
npm run dev -w @exam-guard/api

# Start the Admin Dashboard (http://localhost:5173)
npm run dev -w @exam-guard/admin

# Build / watch the Chrome Extension
npm run dev -w @exam-guard/extension

# Run the Windows Monitoring Agent (Windows only)
dotnet run --project apps/windows-agent/src/ExamGuard.Agent
```

To load the Chrome extension: open `chrome://extensions`, enable **Developer mode**, click **Load unpacked**, and select `apps/extension/dist`. Add `chrome-extension://<extension-id>` to `CORS_ALLOWED_ORIGINS` in `.env`.

---

## Event Contract & Review Rules

### Event Types

All telemetry is normalized around the shared `ExamEvent` contract (`packages/shared`):

- **Session lifecycle:** `SESSION_STARTED`, `SESSION_ENDED`
- **Browser signals:** `TAB_ACTIVATED`, `TAB_CREATED`, `BROWSER_FOCUS_LOST`, `BROWSER_FOCUS_RETURNED`, `FULLSCREEN_ENTERED`, `FULLSCREEN_EXITED`, `EXTENSION_HEARTBEAT`, `EXTENSION_DISCONNECTED`
- **Desktop signals:** `FOREGROUND_APP_CHANGED`, `AGENT_HEARTBEAT`, `AGENT_DISCONNECTED`
- **Network:** `NETWORK_RECONNECTED`

Events include a client-generated UUID (`event_id`) for idempotent ingestion and an ISO-8601 UTC `occurred_at` timestamp (displayed in local time on the dashboard).

### Review Flagging

Exam Guard uses transparent, configurable thresholds (see `.env.example`) rather than opaque AI scoring:

- **Information:** Session start/end, heartbeats, normal return to exam.
- **Needs review:** Isolated tab switch, focus loss, or fullscreen exit.
- **High review priority:** Repeated focus losses, fullscreen exits, or external foreground-app switches within the configured review window.
- **Monitoring unavailable:** Extension or agent heartbeat missing beyond `HEARTBEAT_GRACE_SECONDS` (reported separately from misconduct signals).

---

## Privacy & Security

- **Minimal data collection:** Records only event metadata and foreground process names. Never records keystrokes, clipboard contents, passwords, page contents, URLs, window titles, source code, webcam, or microphone.
- **Transparent candidate notice:** Both the extension popup and Windows tray agent clearly display what is recorded and require candidate acknowledgement before starting a session.
- **Scoped authentication:** Candidate sessions and agent pairings use short-lived, hashed, single-session tokens; database credentials remain strictly server-side.
- **Platform independence:** Exam Guard does not inject scripts into or modify third-party contest platforms (such as HackerRank). Always review platform terms and obtain written permission where required before live deployment.

---

## Documentation

- [Development Guide](docs/development.md) — Prerequisites, workspace commands, and local setup
- [Architecture & ADRs](docs/architecture.md) — Component design and key architecture decisions
- [Lab Deployment Guide](docs/lab-deployment.md) — IT setup, managed Chrome policies, and pre-exam checks
- [Privacy & Consent](docs/privacy-and-consent.md) — Data boundaries and candidate notice template
- [Test Plan](docs/test-plan.md) — Automated and manual verification strategy
- [Extension Manual Test](docs/extension-manual-test.md) — Step-by-step Chrome extension verification
- [Windows Agent Manual Test](docs/agent-manual-test.md) — Step-by-step Windows agent verification
