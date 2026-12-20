# Chrono

**Can we ship four days earlier?** Chrono lets software teams try a different
schedule, turn conversations into tickets and review AI workers’ results
in one project workspace.

[![Watch the 28-second Chrono product tour](assets/chrono-tour.png)](assets/chrono-launch-demo.mp4)

[Watch the product tour](assets/chrono-launch-demo.mp4) · 28 seconds, silent ·
[Launch status](docs/PROJECT_STATUS.md)

## Launch demo

In this animated preview, the Harbor team tests an earlier release date
without changing the live plan. A message becomes a rollback check. London
hands it to New York, and a teammate reviews the AI worker’s findings.
The project and people are fictional. Chrono is in pre-launch.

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

In the development build, **Activity** puts results awaiting review first.
Open a result to read it alongside its ticket, stop an active run or retry
a failed one. Project controls limit daily calls and reserved output tokens for built-in workers and worker chat.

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

The development build also links reviewed tasks to their source messages.
Record a decision in the conversation, revise it as plans change, then draft
a shift handover for a teammate to accept.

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
