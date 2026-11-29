# Architecture

## Overview

The whole application is **one Cloudflare Worker**. It serves the static React build, the REST API, the OAuth endpoints, the MCP server and the scheduled jobs. Requests to `/api/*`, `/mcp`, `/authorize`, `/oauth/*` and `/.well-known/*` go to the Worker code first. Everything else is served as a static asset, with single-page-app fallback.

```mermaid
flowchart TB
  subgraph Worker["Cloudflare Worker"]
    direction TB
    OP["OAuth provider<br/>(entry point for every request)"]
    APP["Hono app<br/>/api/*"]
    AUTH["requireAuth<br/>cookie or bearer"]
    MCP["MCP server<br/>Streamable HTTP, stateless"]
    SCH["scheduled()"]
    SH["src/shared<br/>pure logic"]
  end

  OP -- "/mcp (token valid)" --> MCP
  OP -- "/authorize" --> LOGIN["password page<br/>+ consent"]
  OP -- "everything else" --> APP
  APP --> AUTH
  MCP -- "internal fetch with API token" --> APP
  APP --> SH
  SCH --> SH

  APP --> D1[("D1")]
  APP --> R2[("R2")]
  OP --> KV[("KV")]
  SCH --> D1
```

## Code layout

```
src/worker/    API routes, login, OAuth, MCP, sync jobs, push
src/client/    React PWA (views/ holds one file per screen)
src/shared/    pure logic used by worker, client and tests
migrations/    D1 schema and seed data (numbered SQL files)
public/        manifest, icons, service worker
widgets/       Scriptable, Übersicht widgets and setup guide
scripts/       one-off tools (to-do import into the goal graph)
test/          Vitest unit tests, Playwright end-to-end tests (test/e2e)
```

The modules in `src/shared` have no network or database access. They hold the rules:

- grades: weighting and averages,
- untis: WebUntis periods to timetable changes,
- klausurplan: parsing the exam feed and calendar titles,
- gcal: conversion between Google events and dashboard rows, calendar roles,
- notify, reminders: what to push and when,
- suggest: subject and due-date suggestions,
- plan: week, month and school-year helpers, merging double periods, laying out overlapping blocks,
- zielgraph: blocking graph, cycle check, critical path, buffer, recommendation,
- graphlayout: layered graph layout,
- widget: data for the widget endpoint,
- zgimport: mapping old to-dos to the goal graph.

The worker modules load data, call these functions and write the results.

## Background jobs

Two cron triggers call the same `scheduled()` handler.

```mermaid
sequenceDiagram
  participant Cron
  participant W as Worker
  participant WU as WebUntis
  participant FEED as Exam iCal feed
  participant G as Google Calendar
  participant P as Push services

  Note over Cron,W: every 5 minutes
  Cron->>W: scheduled()
  W->>P: due appointment reminders

  Note over Cron,W: every 30 minutes (additionally)
  par timetable
    W->>WU: authenticate, getTimetable (yesterday … +14 days)
    W->>W: diff against regular timetable, store changes
    W->>P: new changes for today … day after tomorrow
  and calendar
    W->>FEED: fetch iCal
    W->>W: upsert own exams, cancel vanished ones
    W->>G: push dirty rows, process pending deletes
    G-->>W: read main, family, birthday calendars
  end
  W->>W: record status per source (sync_state)
```

The exam schedule runs before Google, so a newly found exam reaches the calendar in the same run. Each source records its last result. Every sync can also be triggered through the API or the MCP tool.

### Google Calendar sync

- Rows created or changed in the dashboard get `dirty = 1`. The sync writes them to Google and stores the event ID and ETag.
- Deletions go into a queue (`gcal_pending_deletes`), so they still reach Google if it was unreachable at the time of deletion.
- When reading, the ETag decides whether a row has to be updated.
- Calendars are given a role (main, family, birthdays). Only the main calendar is written to.
- Events of special Google types that the API refuses to change are stored as locked. A rejected delete is dropped instead of blocking the queue.
- OAuth with offline access; the refresh token is stored in the database.

## Data model (D1)

| Group | Tables |
|---|---|
| School basics | `semesters`, `subjects`, `periods`, `timetable` (regular timetable) |
| Synced school data | `lesson_changes`, `messages`, `assessments` (exams and short tests) |
| Personal data | `grades`, `homework`, `attachments` (metadata; files in R2) |
| Old to-dos | `areas`, `projects`, `todos` |
| Calendar | `events`, `gcal_calendars`, `gcal_pending_deletes`, `event_reminders_sent` |
| Goal graph | `ziel`, `paket`, `paket_ziel`, `schritt`, `abhaengigkeit`, `wunsch`, `eingang`, `kontext`, `routine`, `hinterkopf`, `ferien`, `einstellungen`, `jetzt_ausgeblendet` |
| Access and system | `sessions`, `login_failures`, `oauth_tokens`, `push_subscriptions`, `push_sent`, `sync_state` |

Step IDs start at 1000 so they never clash with old to-do IDs. This lets the old to-do tools keep working next to the new graph.

## Access

| Client | Method |
|---|---|
| Browser / PWA | password login, then an HTTP-only session cookie valid for one year; only the SHA-256 hash of the session token is stored |
| Scripts, Claude Code | `Authorization: Bearer <API token>` |
| claude.ai / Claude apps | OAuth 2.1 with dynamic client registration: dashboard password, then a consent screen; tokens in KV |
| Widgets | separate read-only key, valid only for `/api/widget` |

Token and password checks compare SHA-256 hashes in constant time. Failed logins are counted per IP: after 5 failures the IP is locked for 15 minutes, and the lock doubles with every further 5 failures, up to 24 hours. There is also a global limit of 30 failures per hour, and each failure is delayed a little.

## Client

- React single-page app with simple path routing and one view per section.
- The service worker caches only the app shell. API, MCP and OAuth requests always go to the network. If the network is down, the last cached shell is shown with an offline banner.
- Installable as a PWA (manifest, icons). Push is handled in the service worker; tapping a notification opens or focuses the app.

## CI/CD

```mermaid
flowchart LR
  PR["Pull request"] --> CHK["check job<br/>npm ci · tsc · vitest · build"]
  MAIN["Merge to main"] --> CHK2["check job"] --> DEP["deploy job<br/>build · D1 migrations · wrangler deploy"]
```

- GitHub Actions is the only deploy path. Database migrations are applied before every deploy.
- The deploy job runs in the GitHub environment `production`, using Cloudflare credentials stored as GitHub secrets.
- Runtime secrets are stored as Worker secrets, and locally in an untracked `.dev.vars` file. A template with empty values is in the repository.
- Before a pull request, UI changes are also checked locally with Playwright on phone, tablet and desktop viewports (not part of CI).
