# Features

The UI is in German. Navigation has five sections: **Heute** (Today), **Plan**, **Noten** (Grades), **Aufgaben** (Homework) and **Ziele** (Goals). On phones it is a bottom tab bar, on larger screens a sidebar.

## Today

The start page shows:

- today's lessons with their changes (cancelled, substitute, room change, extra lesson, notes),
- the next exams and short tests,
- open homework,
- **"Jetzt" (Now)**: up to three recommended next steps from the goal graph (see below),
- device settings: enable push notifications, connect Google Calendar, set up widgets.

## Plan

- **Week view** modelled on WebUntis: a time axis with start time, period number and end time. Double periods are merged into one block. Appointments sit at their actual time; if something is after the last period, the axis grows. A "now" line is always visible.
- The header button shows the current range (for example "16.11.–22.11. · this week"); tapping it jumps back to today.
- **Month view** and **school-year view** (August to July) with report-card days marked.
- **Filters** (stored per device) apply to all views: exams of the current or other half-year, short tests and appointments, family calendar and birthdays.

## Timetable sync (WebUntis)

A background job logs in as the student every 30 minutes and loads the personal timetable from yesterday to 14 days ahead, plus the day's messages. Pure logic compares it with the regular timetable stored in the database:

| WebUntis | Dashboard |
|---|---|
| `code: cancelled` | cancellation (also partial, for example only one period of a double) |
| `code: irregular` | substitute, room change or extra lesson |
| room with an original room set | room change |
| regular lesson with a text | note on the lesson |
| lesson that is not in the regular timetable | extra lesson, also reported in the sync status |
| event without a subject | note for the whole day |

Consecutive single periods with the same content are merged. The sync can also be started by hand.

## Exam schedule

Exams come from a shared iCal feed that lists all exams of the year group. The importer:

- keeps only the student's own courses, matched by course code **with exact case** (upper case = advanced course, lower case = basic course) and the matching teacher,
- derives start and end time from the period numbers in the title ("5-6" becomes the time range of periods 5 and 6),
- marks future exams that disappeared from the feed as cancelled.

Exams and short tests (*HÜ*) can also come from Google Calendar. Titles in the form `Klausur: <subject> <LK/GK>` or `HÜ: <subject> <LK/GK>` are recognised, and so are short informal titles such as "Physik hü". Topics are taken from a `Themen:` line in the description.

## Appointments and Google Calendar (two-way)

- Appointments can be created in the dashboard with a category: appointment, driving lesson (90 minutes, 1 h reminder), short test, exam or birthday. Short tests and exams become assessments.
- Birthdays are all-day yearly series in a separate calendar; editing or deleting applies to the whole series.
- **Writing:** appointments, exams and short tests from the dashboard go to the main Google calendar immediately, or at the next sync if Google is not reachable. Exams are written in red with a fixed title and description format.
- **Reading:** every 30 minutes, main, family and birthday calendars from 14 days back to about 400 days ahead. Family and birthdays are read-only.
- Events deleted in Google disappear from the dashboard. Exams from the school schedule are then marked as cancelled instead.
- Special Google events that the API cannot modify (for example birthdays from the Google account) are locked in the dashboard.

## Grades

Points from 0 to 15. The weighting follows the rules for the upper secondary level in Rhineland-Palatinate:

$$\bar P = w \cdot \bar P_{\text{exam}} + (1-w)\cdot \bar P_{\text{other}}$$

| Half-year | Advanced course (LK) | Basic course (GK) |
|---|---|---|
| 11/1 | $w = \tfrac13$ | $w = \tfrac13$ |
| from 11/2 | $w = \tfrac12$ (mean of two exams) | $w = \tfrac13$ |

- "Other" means participation and short written tests; every single grade counts equally.
- If one of the two parts is still missing, the average is shown as provisional.
- The half-year average is the mean of all subject averages that already have a grade. The conversion to a school grade is approximately $(17 - P)/3$.

Courses: three advanced courses (mathematics, physics, social studies) and seven basic courses (German, English, computer science, history, ethics, drama, physical education).

## Homework

- Fields: subject, task, due date, status, priority and attachments (photos stored in R2).
- When you add homework, the app **suggests the subject**: the lesson running now, or one that ended at most 15 minutes ago. Cancelled lessons are skipped, substitutes count.
- It also **suggests the due date**: the next day with a lesson in that subject that is not cancelled.

## Goal graph

The to-do list was replaced by a dependency graph. The old to-do API still works.

### Objects

| Object | Meaning |
|---|---|
| **Goal** | An outcome weeks or months away. Type *main* or *companion*, weight 1–3, optional target date, status active / paused / reached / dropped. |
| **Package** | A finished partial result with a definition of done. Belongs to one or more goals. |
| **Step** | A concrete action with context, duration and an optional due date. The UI hints (without blocking) if a step title contains no verb or the step is longer than 90 minutes, and steps can be split. |
| **Dependency** | "A blocks B" between steps, packages and wish-list items. |
| **Context** | Where or with what a step can be done. Defaults: MacBook, Windows PC, workshop, phone, desk, anywhere. Editable. |

Whether an item is *ready* or *blocked* is never set by hand. It is computed: an item is ready when all its predecessors are done. A step implicitly blocks its package, and whatever blocks a package also blocks the package's steps. New dependencies that would create a cycle are rejected (depth-first search over the full blocking graph).

### "Now" recommendation

Input: available minutes, current contexts and the time of day. Candidates are ready, open steps that fit the time and context, plus school work (studying for exams, homework). Each step gets a score:

$$\text{score} = w_F \cdot \frac{F}{F_{\max}} + \frac{w_P}{1 + \max(P, 0)} + w_A \cdot A$$

- $F$ (unlock value): sum of the goal weights of all open successors.
- $P$ (buffer): days until the earliest deadline reachable through the step, minus the remaining work on the longest open path to it divided by the daily capacity. The capacity is a weighted average of weekday and weekend minutes.
- $A$ = 1 if the step's package is already in progress, otherwise 0.
- Default weights are $w_F = 3$, $w_P = 4$ and $w_A = 1$. The work-in-progress limit is 3. All of these can be changed in the settings.

Some items are ranked before the score. Studying for an exam that is at most 3 days away comes first, then homework due within one day. Each suggestion shows a short reason, for example "unlocks 2 follow-up steps", "deadline …, buffer 4 days" or "target date not reachable like this". While a routine block is running, no suggestions are shown. Steps can be postponed, and steps postponed three times or more show up in the weekly review.

### Around the graph

- **Inbox:** quick capture from anywhere with the `N` key or a floating "+" button, clarified later.
- **Wish list:** purchases with a status (idea / decided / ordered / arrived), optionally linked to a package. An item can block a step.
- **Back of mind:** notes with a resubmission date. They stay hidden until then. A helper can set the date relative to the next school holidays.
- **Routines:** fixed time blocks on given weekdays.
- **Weekly review:** open inbox items, due notes, steps completed in the last 7 days with minutes per goal, packages that are stuck, packages to check as done, and frequently postponed steps.
- **Views:** goal graph (layered layout, columns by longest path, rows ordered by barycentre) and a tree view.
- **Import:** old to-dos can be moved into the graph with a preview before anything is written.

## Push notifications

- After every timetable sync, new changes for today up to the day after tomorrow are sent: one message per day, and none for lessons already over. Quiet hours are 21:00–06:00.
- Reminders for appointments are checked every 5 minutes. The window covers a missed run, and a key per reminder prevents duplicates.
- Push is enabled per device. Expired subscriptions (404/410) are removed.

## Widgets

`GET /api/widget` returns the next exams, open homework and to-dos, each with a relative date ("today", "tomorrow", "Wed 02.12."). It also returns three ready-made lines and one multi-line text block, so simple widget apps can show it without logic. Access uses a separate read-only key, sent as a header or as a query parameter.

| Device | App | Content |
|---|---|---|
| iPad | Scriptable | small to extra-large home-screen widgets, lock-screen widgets |
| Mac | Übersicht | small exam widget, large homework/to-do widget in macOS style |
| Android | KWGT | one text element bound to the JSON response |

## MCP connector

A Model Context Protocol server at `/mcp` with 40 tools in these groups:

- daily overview and weekly plan,
- exams: list, add, change,
- appointments: list, add, change, delete,
- grades: list, add,
- homework: list, add, change,
- to-dos (compatibility layer), areas and projects,
- goals, packages, steps and dependencies, the full graph,
- "now" recommendation, inbox, wish list, back-of-mind notes, weekly review, goal-graph settings,
- start a sync.

Tools are annotated as read-only or writing. The server instructions tell Claude to show a proposed breakdown first and create items only after confirmation.
