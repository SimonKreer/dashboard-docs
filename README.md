# Life Dashboard – Documentation

> **Kurzfassung (Deutsch)**
> Das Life Dashboard ist eine selbst gehostete Web-App (PWA) für die Schul- und Lebensorganisation einer einzelnen Person in der gymnasialen Oberstufe. Es führt Stundenplan mit Vertretungen (WebUntis), Klausurplan, Google Kalender, Noten, Hausaufgaben und persönliche Vorhaben an einem Ort zusammen. Vorhaben werden als Abhängigkeitsgraph (Ziele → Pakete → Schritte) gespeichert; daraus berechnet die App, was gerade sinnvoll ist. Alles läuft in einem einzigen Cloudflare Worker mit D1, R2 und KV, gleicht sich per Cron im Hintergrund ab, schickt Push-Benachrichtigungen, liefert Daten an Home-Screen-Widgets und ist über einen MCP-Connector für Claude zugänglich. Der Quellcode liegt in einem privaten Repository; diese Dokumentation beschreibt ihn.

---

## What it is

Life Dashboard is a single-user progressive web app that combines school organisation and general life planning. It is built for a student in the upper secondary level (German *Oberstufe*) and replaces a set of separate apps: timetable app, grade calculator, homework notes and to-do list.

The source code lives in a private repository. This repository only documents it.

## Features at a glance

- **Today** – the current day including substitutions and cancellations, upcoming exams, open homework and a computed "what now?" recommendation.
- **Plan** – week view on a time axis (like WebUntis), month view and school-year view, with filters.
- **Timetable sync** – pulls the personal timetable from WebUntis every 30 minutes and derives cancellations, substitutions, room changes and extra lessons.
- **Exam schedule** – imports exams from a shared iCal feed and keeps them in sync.
- **Google Calendar, both directions** – appointments, exams and short tests created in the dashboard go to Google; Google events appear in the dashboard.
- **Grades** – points 0–15 with the official weighting rules, average per subject and per half-year.
- **Homework** – with photo attachments and a suggested due date.
- **Goal graph** – goals, work packages and steps connected by dependencies, plus inbox, wish list, "back of mind" notes, routines and a weekly review.
- **Push notifications** – timetable changes and appointment reminders via Web Push.
- **Widgets** – iPad (Scriptable), Mac (Übersicht) and Android (KWGT) through a read-only endpoint.
- **MCP connector** – 40 tools so Claude can read and edit the data from any chat.

Details: [docs/features.md](docs/features.md)

## Architecture overview

```mermaid
flowchart LR
  subgraph Clients
    PWA["PWA<br/>(browser, phone, tablet)"]
    W["Widgets<br/>Scriptable · Übersicht · KWGT"]
    C["Claude<br/>(claude.ai, Claude Code)"]
  end

  subgraph CF["Cloudflare Worker"]
    A["Static assets<br/>(React SPA)"]
    API["REST API<br/>Hono /api/*"]
    O["OAuth 2.1 provider"]
    M["MCP server /mcp"]
    CR["Cron triggers<br/>every 5 / 30 min"]
  end

  D1[("D1<br/>SQLite")]
  R2[("R2<br/>attachments")]
  KV[("KV<br/>OAuth tokens")]

  WU["WebUntis<br/>JSON-RPC"]
  TU["Exam schedule<br/>iCal feed"]
  GC["Google Calendar API"]
  WP["Web Push services"]

  PWA --> A
  PWA --> API
  W --> API
  C --> O --> M
  M -- "internal call" --> API
  API --> D1
  API --> R2
  O --> KV
  CR --> WU
  CR --> TU
  CR <--> GC
  CR --> WP
  API --> WP
```

Details: [docs/architecture.md](docs/architecture.md)

## Documentation

| Page | Content |
|---|---|
| [Features](docs/features.md) | What each part of the app does |
| [Architecture](docs/architecture.md) | Components, data flow, background jobs, data model, auth, CI/CD |
| [Tech stack](docs/tech-stack.md) | Languages, frameworks, platform services, tooling |
| [Design decisions](docs/design-decisions.md) | Important choices and the reasoning behind them |
