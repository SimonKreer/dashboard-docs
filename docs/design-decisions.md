# Design decisions

## 1. Everything in one Cloudflare Worker

The app has to keep working when no personal computer is switched on: the timetable sync, the exam schedule, the Google sync and push notifications all run on their own. A serverless platform with built-in cron triggers covers that without a server to maintain.

Static assets, API, OAuth, MCP and cron jobs are in one Worker. There is one deploy, one configuration and one set of bindings. The MCP server can call the API in-process, and there is no cross-origin setup between frontend and backend. For a single-user app this is enough.

## 2. D1 and Hono

The data is small, relational and mostly read (timetable, grades, graph edges), so SQLite fits. D1 is SQLite next to the Worker without connection management. Migrations are plain numbered SQL files and are applied automatically on deploy.

Hono is a small router built for the Workers runtime and Web standard `Request`/`Response`. It brings cookies and middleware without pulling in Node-specific code.

## 3. Pure logic in `src/shared`

All rules (grade weighting, timetable diff, exam feed parsing, calendar mapping, push planning, goal graph calculations) are plain functions without database or network access. Worker, MCP server, client and tests use the same code, and the tricky parts can be unit-tested with fixed inputs, including dates and times.

## 4. MCP tools call the REST API internally

Every MCP tool sends an internal request to the existing REST API using the API token, instead of querying the database directly. Validation, defaults and side effects (such as marking rows for the Google sync) stay in one place. Claude can never do something the dashboard itself would not allow. The tools translate German parameter names into API fields and return compact JSON.

## 5. Three separate access paths

- **Browser:** password plus a long-lived session cookie, because it is used daily on personal devices.
- **API token:** for scripts and Claude Code, where an interactive login is impractical.
- **OAuth 2.1:** for the Claude apps, because custom connectors there expect it. The consent step reuses the dashboard password, so there is no second account.

Widgets get their own **read-only key**. Widget apps often store the URL including the key in plain text, and some can only pass it as a query parameter. A leaked widget key therefore only exposes upcoming exams and open tasks, not grades or write access.

## 6. Login protected against guessing

The login is a single shared password, so it is protected against brute force. Session tokens are stored only as hashes, and comparisons run in constant time. Failures are throttled per IP with growing lock times, and a global hourly limit catches distributed attempts. Data privacy of the content was not a priority; the aim is that nobody else can write.

## 7. Web Push without a library

Common Web Push libraries depend on Node's `crypto` module. The Workers runtime has the Web Crypto API, which covers everything needed (ECDH, HKDF, AES-GCM, ECDSA). So RFC 8291 encryption and RFC 8292 VAPID are implemented directly in about one file. This avoids a dependency and compatibility shims. Correctness is checked against the official test vector from RFC 8291, Appendix A.

## 8. Push only for what changes plans

Pushes are sent only for new timetable changes from today to the day after tomorrow: one message per day, nothing for lessons already over, and nothing between 21:00 and 06:00. Already reported changes are remembered by key, so a change is not reported twice even though the sync runs every 30 minutes.

## 9. Two-way Google sync with a dirty flag

Instead of comparing everything on every run, local changes are marked `dirty` and written to Google immediately if possible, otherwise at the next run. Deletions go into a queue so they are not lost when Google is unreachable. ETags prevent needless updates when reading back. Google event types that cannot be changed through the API are locked in the UI, and a rejected delete is dropped so one bad item cannot block the whole queue.

## 10. Exam schedule matched by exact course code

The shared exam feed lists every course of the year group, and advanced and basic courses differ only by upper or lower case in their code. Matching is therefore case-sensitive and also checks the teacher, so other students' exams are never imported. Exams that disappear from the feed are marked as cancelled, not deleted, so the history stays visible.

## 11. A graph instead of a flat to-do list

A flat list sorted by priority does not say what to do next when tasks depend on each other, differ in size and need different places or tools. The goal graph separates outcomes (goals), deliverables with a definition of done (packages) and executable actions (steps), and stores dependencies explicitly. The method combines ideas from several sources: next actions and contexts from *Getting Things Done*, a work-in-progress limit from Kanban, and the critical path from project scheduling.

Consequences in the code:

- *Ready* and *blocked* are always computed, never stored, so they cannot drift out of sync.
- Cycles are rejected on insert, so the graph can be processed in topological order.
- The recommendation weighs what a step unlocks, how tight its deadline is and whether its package is already in progress. Each suggestion shows a short reason, so the order can be understood.
- Steps are kept short (hint above 90 minutes) and tied to a context, so a suggestion is actually doable right now.
- Purchases and loose ideas are separate modules (wish list, inbox, back of mind) and do not clutter the step list.
- The old to-do API and its MCP tools stay compatible, which is why step IDs start at 1000.

## 12. Offline: app shell only

The service worker caches only the app shell. API data is always fetched live. Cached timetable or grade data could be wrong after a sync, and showing nothing with an offline banner is clearer than showing stale data as if it were current. Widgets keep their own last state.

## 13. Visual design

The interface follows Apple's dark-mode conventions: semantic iOS system colours, system fonts and safe-area insets. Colour has strict roles. Each subject has one colour, and that is the only colour system in the content. Red and orange are reserved for signals: exams, cancellations and overdue items. A high-contrast media query raises the contrast of secondary text and separators.

## 14. Deploy only through CI

There is exactly one way to production: a merge to `main` runs type check, tests and build, then applies D1 migrations and deploys. The live system therefore always matches the main branch, and no schema change is ever left out. Changes go through branches and pull requests.
