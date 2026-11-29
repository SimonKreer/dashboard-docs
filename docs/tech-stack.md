# Tech stack

## Languages

- **TypeScript** everywhere: worker, client, shared logic, tests, scripts.
- **SQL** (SQLite dialect) for migrations.
- **JavaScript / JSX** for the widget scripts (Scriptable, Übersicht).

## Runtime and platform

| Part | Technology |
|---|---|
| Hosting | Cloudflare Workers (one Worker with static assets) |
| Database | Cloudflare D1 (SQLite) |
| File storage | Cloudflare R2 (homework photos) |
| Key-value store | Cloudflare KV (OAuth grants and tokens) |
| Scheduling | Cloudflare Cron Triggers (`*/5` and `*/30` minutes) |
| Logs | Workers Observability |

## Backend

| Library | Use |
|---|---|
| [Hono](https://hono.dev) | routing, cookies and middleware for the REST API |
| [Zod](https://zod.dev) | input schemas for the MCP tools |
| [@modelcontextprotocol/sdk](https://github.com/modelcontextprotocol/typescript-sdk) | MCP server, Streamable HTTP transport (web standard variant) |
| [@cloudflare/workers-oauth-provider](https://github.com/cloudflare/workers-oauth-provider) | OAuth 2.1 authorisation server for the MCP endpoint |
| Web Crypto API | session hashing, constant-time compare, Web Push encryption (RFC 8291) and VAPID signing (RFC 8292) |

There are no other runtime dependencies. WebUntis (JSON-RPC), the iCal feed and the Google Calendar REST API are called with plain `fetch`.

## Frontend

| Technology | Use |
|---|---|
| React 19 | UI |
| Vite + `@cloudflare/vite-plugin` | dev server and build for client and worker |
| Plain CSS | dark design based on Apple's semantic iOS dark-mode colours, no UI framework |
| Service worker | offline app shell, push handling |
| Web App Manifest | installable PWA |

## Testing and tooling

| Tool | Use |
|---|---|
| Vitest | unit tests for the shared logic, push encryption (with the RFC 8291 test vector), throttling and sync status |
| Playwright | end-to-end tests on phone, tablet and desktop viewports |
| `tsc` | type checking (strict) |
| Wrangler | local D1, migrations, deploy |
| esbuild | bundling the one-off import script |
| GitHub Actions | CI on pull requests, deploy on merge to `main` |

## Widget apps

Scriptable (iPadOS), Übersicht (macOS) and KWGT (Android) read the JSON endpoint.
