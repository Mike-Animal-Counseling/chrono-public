# Chrono

A project workspace for software teams with a replayable timeline, delivery
forecasts, and built-in AI workers you can assign to tickets.

Scrub the Temporal Rail to see how the plan changed, compare two points in time,
and try a different plan in a scenario before applying it. In the live board,
people and AI workers can share a ticket, with work and results visible to the team.

**Pre-launch.** A public deployment is pending. Follow the
[engineering status and launch gates](docs/PROJECT_STATUS.md).

## Launch demo

Replay the Harbor Release board, compare two points in time, jump from a
delivery risk to Forecast, and approve a result from an AI worker. The demo
uses synthetic project data in a local Chrono build.

[![Chrono launch demo showing the board, timeline, delivery forecasts, and AI worker review](assets/chrono-launch-demo.gif)](assets/chrono-launch-demo.mp4)

[Full-resolution demo (26 sec, MP4)](assets/chrono-launch-demo.mp4)

[AI workers](#ai-workers) · [Project team](#project-team) ·
[Replay and compare](#replay-and-compare) ·
[Forecast and scenarios](#forecast-and-scenarios) ·
[Give feedback](https://github.com/Mike-Animal-Counseling/chrono-public/issues)

## AI workers

Open **Workers**, choose one of 12 professions, and assign the worker from a
live ticket. Each role comes with a playbook, skill modules and tool selection.
Workers load skills as needed and report progress and written results.

- **Assign and review work.** Assign a ticket directly, or use **Suggest
  schedule** to review skill and capacity matches in a scenario. Proposed
  assignments reach Live when a teammate applies the scenario. Human review
  can hold results in Waiting until a teammate accepts them.
- **Use connected context.** Built-in workers can read, search and analyze
  authorized sources. Connection availability depends on workspace setup and
  provider acceptance.

**AI Explain** answers questions about project changes, with references to the
event trail and a deterministic fallback when an AI provider is unconfigured.
[See the worker setup, roles and connection limits](docs/AI_WORKERS.md).

## Project team

Open **Messages** to chat alongside project tasks. Use **Globe** to see
who is online. Filter the globe
by team and move the clock forward to preview daylight and local working
hours. Each person chooses whether to share a time zone.

- **Start a conversation.** DM a teammate or a built-in AI worker, or bring
  both into a group. Search the conversation, reply to a message, share a
  file or record a voice note. Read progress follows you across devices.
- **Give a worker context.** Save notes with **Remember**. Choose whether
  to include your notes, recent exchanges and linked task details when
  asking the configured AI service a question.
- **Delegate a handoff.** Review a brief and select up to three built-in
  workers in order. Chrono creates linked tickets and shares the brief
  with the chosen conversation. With a configured runner, each worker
  can use the previous result once the preceding step is complete.
- **Find a time to meet.** Look for a shared half hour in the next seven
  days, then draft a message or save a tentative calendar event. Suggestions
  use shared working hours and do not check personal calendars.

## Replay and compare

Set A and B on the comparison rail to inspect two recorded snapshots. Overlay
shows moved, added and removed tasks on one board. On wide screens you can
view the snapshots side by side. Choose Changes to filter the differences,
inspect an event or jump back to its recorded moment. Filter the event stream
by task, actor, or event type across the entire selected range.

## Forecast and scenarios

- **Forecast delivery.** See the projected completion date, critical path and
  risk. The forecast uses task dependencies and remaining estimates, flags assignments
  that exceed capacity, and gives the same result for the same inputs. The
  adjustable forecast drawer compares Main with the active scenario.
- **Trace delivery risks.** Open a critical-path, capacity or blocking risk
  from Delivery to jump to Forecast and highlight the affected Board cards.
- **Rehearse a change.** Branch from the main plan, try changes in scope,
  staffing or estimates, then compare the result before applying the scenario
  to the live project.

## Day-to-day collaboration

Switch between Board, Table, Calendar and Dependencies. Sort across columns
and group tasks in Table, or open the week and agenda views in Calendar.
Filter and collapse board columns, edit task titles inline, and follow
prerequisites in the dependency graph. Queued edits are marked on existing
cards and appear in local recovery if they need attention. Restore deleted
tasks from Trash. Open the command palette with Ctrl+K or ⌘K to find a task, switch
views, or jump to a date or sequence. Shift-click or press X on board cards
to select several tasks. A bulk edit can change their status, priority or
assignees, or move them to trash. Undo appends reversing edits to the history.

The private application also implements team invitations, verified-email
signup and recovery, workspace data controls and billing. The hosted service
still needs email, payment and deployment acceptance.

## Built with

Next.js, React, TypeScript, PostgreSQL, Prisma, and Vitest.

An append-only event log drives board snapshots, diffs and scenario replay.
The application source is private. This repository publishes the MIT-licensed
[type and validation contract](packages/shared) and
[Prisma data model](prisma/schema.prisma) alongside the showcase.

See the [security policy](SECURITY.md),
[production security requirements](docs/PRODUCTION_SECURITY.md) and
[engineering status](docs/PROJECT_STATUS.md).
