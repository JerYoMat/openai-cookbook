# Deployment Manager UI feature inventory

This document inventories the browser UI implemented by the Agents SDK
Deployment Manager. It describes the data shown, its presentation, the
interactions available, and the conclusions a user can reasonably draw from
each view.

This inventory describes the current React implementation, not every capability
listed in the project README or exposed by the Flask API and command-line
workflow.

Verification baseline: source commit `e65bbfc45403`, reviewed on July 25, 2026.

## UI structure

The UI has four global pages:

- Apps
- Traces
- Logs
- System

It also has four logical per-app detail states:

- Overview
- Runs/Traces
- Logs
- System

The per-app states are not presented as a conventional tab bar. Clicking an app
row opens Overview, while the Traces, Logs, and System row actions open the
corresponding detail state. The app table remains visible above the selected
detail content. Internally, the Runs state is serialized in the URL as
`tab=traces`.

Implementation: `frontend/src/main.jsx` (`views`, `appTabs`, `AgentsList`, and
`App`).

## Features available throughout the UI

| Feature | Presentation and behavior | What it establishes |
| --- | --- | --- |
| Global navigation | Sidebar links for Apps, Traces, Logs, and System | The manager domain currently being inspected |
| Sidebar collapse | Expand/collapse button with the preference stored in browser local storage | A wider workspace for inspection |
| Manager state | Green or neutral status dot with “Manager online” or “Manager offline” | Whether the frontend received a successful response from the manager health endpoint |
| Theme | Cycles through Auto, Dark, and Light; the preference is stored in browser local storage; Auto follows operating-system theme changes | Display preference only |
| Context header | Page title plus contextual counts or a selected deployment ID | The current scope and high-level totals |
| Deep links | URL state for page, app, per-app detail state, trace or session, event, and run range | A selected view can be bookmarked and restored |
| Background refresh | Manager reachability, projects, deployments, container snapshots, sessions, and the selected timeline refresh every four seconds | Near-current control-plane state |
| Responsive layout | Icon rail on tablet, sticky horizontal navigation and stacked content on smaller screens, and compact controls on phones | The major views remain usable at different viewport sizes |
| Keyboard support | App and trace rows accept Enter or Space; the trace-detail divider supports arrow keys, Home, End, Shift increments, and double-click reset | Basic keyboard operation for primary inspection controls |
| Setup fallback | If the frontend bundle is absent, Flask displays a “Frontend not built yet” card with the required build commands | The API is running but the React application has not been built |

The four-second refresh does not refresh visible log content. Logs reload when
the user enters a log view, selects another app, or presses **Refresh logs**.

The manager online indicator proves only that the frontend received a successful
HTTP response from `/api/health`. It does not assess deployed-app readiness,
Docker availability, or trace-export health.

Implementation: `frontend/src/main.jsx` (`readUrlState`, `writeUrlState`, the
theme and refresh effects, and `refreshAll`); responsive behavior is defined in
`frontend/src/styles.css`.

## Apps page

### Deployment list

The Apps page presents a deployment table with:

- A status dot and status badge.
- The deployment display name.
- The imported project folder basename.
- Detected orchestrator and executor filenames.
- The app URL.
- An **Open app** control.
- Traces, Logs, System, and Remove actions.
- A total row count.

Clicking an app row opens its Overview. Clicking the URL opens the app in a new
browser tab. Clicking **Open app** navigates the current manager tab to the app.

**Remove** requests confirmation, stops the deployment, deletes its captured
traces and manager-owned deployment directory, and removes the deployment
record. It does not delete:

- The imported project record.
- The project source directory.
- A Docker image built for the deployment.
- A `Dockerfile` or `.dockerignore` generated in the project source.

The list supports the following conclusions:

- Which deployment records exist.
- Their recorded runtime statuses.
- Their local URLs.
- The entrypoint filenames detected during project import.
- Which per-app inspection state is active.

The deployment model permits `draft`, `starting`, `running`, `stopped`, and
`failed`; the UI presents the status value recorded on each deployment.

The following limitations apply:

- Rows are built from deployment records, not imported project records. An
  imported project without a deployment does not appear.
- The Apps header’s app count therefore equals its deployment count in the
  current implementation.
- A populated app URL does not prove that the service is reachable. The link
  remains available for stopped and failed deployments.
- Deployment error text, dependencies, required environment variables, and
  most project-inspector metadata are not displayed.
- Orchestrator detection recognizes only a root-level `main.py`.
- Executor detection selects the first root-level Python filename containing
  `agent`; it does not prove that this file is the only or primary executor.

Implementation: `frontend/src/main.jsx` (`AgentsList`, `buildAgentRows`, and
`removeDeployment`); deletion behavior is implemented by
`app/main.py::remove_deployment`.

### Recent runs

The Apps page includes a run-activity timeline below the deployment list. It
shows:

- One lane per deployed app.
- All, 7-day, and 1-day ranges; 1 day is the default.
- A count of runs that have a trace ID.
- Seven time-axis ticks.
- Run markers positioned using `updated_at`, falling back to `started_at`.
- Marker text containing the time, run ID, and event count.
- Different marker styling for traced and untraced sessions.

Available interactions include:

- Mouse-wheel zoom from 1× to 8×.
- Pointer drag-to-pan.
- A browser-native resize grip for changing the timeline’s height and, on wider
  screens, its width.
- Click-through from a run marker to the global Traces page.

The timeline helps compare run frequency, timing, and trace coverage by app.
However:

- There is no visible legend for traced and untraced marker colors.
- The All range uses time-of-day labels rather than full dates, which can make
  runs spanning multiple days visually ambiguous.
- Overlapping markers cycle through three vertical positions, so dense activity
  can still overlap.

Implementation: `frontend/src/main.jsx` (`RecentRunsSummary` and
`buildTraceTimeline`); timeline resizing is defined in
`frontend/src/styles.css`.

## Per-app Overview

The Overview state shows:

- Deployment status.
- Latest run ID.
- Runtime target and sandbox backend.
- Latest-run status and event count.
- An **Open run** action.
- An optional agent-interactions image.
- An optional agent-sequence image.
- The contents of `docs/prompt.md`.
- Dockerfile text.

### Presentation

- Deployment and runtime fields appear as summary cards.
- The latest run appears as a callout.
- Diagrams appear as clickable images that open in a new tab.
- Prompt content uses a custom Markdown renderer.
- Dockerfile content appears as preformatted plain text.

The Markdown renderer supports:

- Headings from level 1 through level 4.
- Lists.
- Paragraphs.
- Fenced code blocks.
- Inline code.

It is not a complete GitHub-flavored Markdown renderer. Links, emphasis, tables,
and other constructs are not rendered specially.

### What can be learned

The page can reveal:

- The app’s broad runtime configuration.
- Its latest observed activity.
- App-supplied architecture and sequence documentation.
- Its app-supplied prompt contract.
- The container recipe the manager would generate.

The diagrams and prompt are not generated by the manager. They must exist under
the exact project-relative paths:

- `docs/agent-interactions.png`
- `docs/agent-sequence.png`
- `docs/prompt.md`

The Dockerfile endpoint always returns text produced by the manager’s
`dockerfile_text()` template. If the imported project already contains a custom
`Dockerfile`, the displayed path can refer to that file while the displayed text
differs from its actual contents.

Implementation: `frontend/src/main.jsx` (`AppOverviewPanel`, `MarkdownView`, and
`DocImage`); project-document handling is in `app/main.py`; Dockerfile handling
is in `app/dockerfile_writer.py`.

## Per-app Runs/Traces

This state limits the run list to the selected deployment.

### Run selection and summary

The page provides:

- A run-selection dropdown.
- Horizontally scrollable run cards.
- The deployment name, run ID, project name, status, and event count on each
  card.
- A seven-field run summary:
  - Agent
  - Environment
  - Date
  - Duration
  - Events
  - Status
  - Trace ID

Interpret the summary labels carefully:

- **Agent** is the project name, falling back to the deployment name. It is not
  necessarily the name of the currently executing SDK agent.
- **Environment** is the deployment name or ID. It does not describe the host
  environment or environment variables.
- **Duration** is calculated from the first and last returned timeline-event
  timestamps. It may differ from authoritative trace wall-clock duration when
  events are missing or out of order.
- **Trace ID** falls back to the manager session ID when a run has no trace ID,
  even though the label remains “Trace ID.”

### Trace visualization

The page provides:

- A color-coded event rail.
- A parent-child span tree reconstructed from span and parent IDs.
- Expand and collapse controls for nested spans.
- Span names and durations.
- Relative timing bars.
- Selectable trace rows.
- An empty state when no events are available.

The visualization can reveal:

- Agent, tool, platform, approval, decision, sandbox, session, and runtime
  activity.
- Parent-child span relationships.
- Relative latency and overlapping work.
- Spans normalized as errors.

Event colors are assigned partly from span type and source and partly from
heuristics over event type and message text. The UI does not provide a visible
color legend.

### Event details

Selecting an event opens a detail pane with:

- Event source.
- Event type.
- Event time.
- Event status.
- A summary.
- Syntax-colored JSON.
- A **Copy** action.

On wide screens, the detail pane can be resized with a pointer or keyboard. On
narrow screens it moves below the trace content and the resize handle is hidden.

Event status is binary in this pane:

- `Error` when `event.level === "error"`.
- `Complete` for every other level.

The `Complete` label does not independently prove that the containing run or
span has ended.

The section labeled **Raw event** contains the complete normalized
`TimelineEvent` sent to the frontend. It is not necessarily the original,
unmodified Agents SDK export record.

The event JSON can contain application prompts, tool data, model output, usage
metadata, and errors when those values are present in the SDK export. The
exported trace includes normalized `span_data` and can therefore also contain
application content. Copy and export actions should be treated as potentially
sensitive.

### Export and Platform link

The page offers:

- **Export JSON** when trace-like span events are available.
- **View on OpenAI platform** when a trace ID can be found.
- A **No platform trace** state when no trace ID is available.

The exported file contains normalized run metadata and normalized span fields.
It is not a complete dump of every original trace-event record.

The Platform URL is constructed from the locally stored trace ID. The manager
does not verify that the trace was successfully exported to the Platform or that
the current user can access it.

Implementation: `frontend/src/main.jsx` (`RunsPanel`, `buildTraceTree`,
`buildSpanTiming`, `EventDetailPane`, `EventDetailContent`, and
`exportRunTraceJson`).

## Per-app Logs

The per-app Logs state shows the selected deployment’s stdout and stderr as
scrollable, monospaced, preformatted text. It includes a manual
**Refresh logs** button.

Log sourcing depends on deployment target:

- Local-process deployments read the tail of the manager-owned orchestrator log.
- Docker deployments first request recent `docker logs`.
- If Docker output is unavailable or empty, the backend falls back to the
  stored build or orchestrator log.

The response is limited to approximately the final 60 KB. Docker requests use a
calculated tail of approximately 500 lines.

The view supports diagnosis from recently emitted text. It does not provide:

- Search.
- Filtering.
- Streaming or follow mode.
- Download.
- Copy.
- Structured field parsing.
- Manager-process logs.
- Per-container log selection.

Implementation: `frontend/src/main.jsx::AppLogsPanel` and
`app/runner.py::read_deployment_log`.

## Per-app System

The per-app System state is read-only.

| Section | Data shown | Presentation and defensible interpretation |
| --- | --- | --- |
| Runtime | Deployment status, process ID, target, and URL | Summary cards identify the target and recorded process state |
| Build | Project name, orchestrator, executor, and sandbox backend | Summary cards identify detected entrypoints and the selected backend |
| Health | Manager status, app deployment status, container count, and project path | Summary cards identify manager reachability and recorded runtime liveness |
| Containers | App display name, role, container ID, Docker status, image, and selected deployment or session labels | Repeating cards identify orchestrator and sandbox topology |

### System-view limitations

- The **Health / Reachability** section does not issue a live request to the
  app’s `/health` endpoint. It displays deployment status, which is refreshed
  using process-ID or Docker-container existence.
- Docker deployments display `-` for process ID.
- Container discovery uses `docker ps -a`, so stopped containers can appear.
- Container results are capped at 30 per deployment.
- Docker absence, timeout, and command failure produce the same empty result as
  genuinely having no containers.
- Container cards use the app display name instead of the individual Docker
  container name.
- Only deployment and session labels are rendered. Other labels and
  `created_at` are not shown.
- There are no start, stop, restart, inspect, log, resource, or delete-container
  controls.

Implementation: `frontend/src/main.jsx` (`SystemPanel` and `ContainerList`) and
`app/timeline.py::docker_containers`.

## Global Traces page

The global Traces page uses the same trace viewer as the per-app Runs/Traces
state, but includes reconstructed sessions from every deployment. Sessions
without a trace ID are included.

The page provides:

- Header counts for all runs and traced runs.
- A global run dropdown.
- Run cards across deployments.
- Trace export and Platform actions.
- Event rail, nested span tree, timing bars, and event details.
- Trace-, session-, and event-level deep links.

The seven-field run summary shown in the per-app Runs/Traces state is hidden on
the global Traces page by CSS.

There is no:

- App filter.
- Text search.
- Status filter.
- Time-range filter.

Despite its name, this page is a combined run and event viewer. An untraced run
can appear using app-supplied session events and will show
**No platform trace**.

Implementation: `frontend/src/main.jsx::RunsPanel`; the hidden global summary is
defined by `body[data-view="traces"] .run-overview` in
`frontend/src/styles.css`.

## Global Logs page

The global Logs page uses the same preformatted log viewer as the per-app Logs
state and adds an app selector.

It shows:

- The selected app.
- The selected deployment ID in the page header.
- Deployment stdout and stderr.
- A manual **Refresh logs** action.

The selector contains deployment rows only. An imported project without a
deployment is not selectable through the page. If such a project is reached
through a manually constructed deep link, the component can display a message
that deployment logs are unavailable.

Implementation: `frontend/src/main.jsx` (`AppLogsPanel`, `selectLogsApp`, and
`loadLogs`).

## Global System page

The global System page shows:

- Manager connectivity.
- Imported project count, labeled **Apps**.
- Deployment-record count, labeled **Active apps**.
- Total reconstructed run count.
- Count of deployments whose status is `running`.
- Count of observed, non-orchestrator containers.
- Unique sandbox-backend values.
- Unique deployment-target values.
- A read-only list of deployment names, statuses, and URLs.

The page can establish:

- Overall manager reachability.
- How many projects and deployments are registered.
- The recorded running-deployment count.
- Which execution targets and sandbox backends are in use.
- Basic per-deployment status.

Interpret the totals carefully:

- **Active apps** counts all deployment records, including draft, stopped, and
  failed deployments. **Running apps** is the running subset.
- **Apps** counts imported project records, while the Apps-page count uses
  deployment rows.
- **Registered local apps** lists deployments, not every imported project.
- Global container counts exclude orchestrators, while the per-app System count
  includes them.
- A zero container count can mean that no matching containers exist or that
  Docker discovery failed.
- Container discovery is capped at 30 results per deployment.

Implementation: `frontend/src/main.jsx::ManagerSystemPanel`; aggregate container
counts are calculated in `refreshAll`.

## Empty, fallback, and error states

The UI defines the following reader-facing fallback states:

- **Frontend not built yet** when Flask cannot find the compiled React bundle.
- **No apps deployed** with guidance to deploy an app through Codex.
- **No runs recorded** for the selected activity range.
- **No runs** in the run selector.
- **No events recorded for this run** in the trace tree.
- **Select an event** in the event-detail pane.
- **No platform trace** when the selected run has no trace ID.
- **No image found** for a missing app diagram.
- **No `docs/prompt.md` found for this app** when prompt documentation is
  absent.
- **No Dockerfile loaded for this app** when Dockerfile text is unavailable.
- **No logs yet** when the deployment log response is empty.
- A message explaining that logs are unavailable for an imported project
  without a deployment.
- **No Docker containers observed** for an empty or failed Docker-discovery
  result.

The frontend does not implement a global toast or error banner. Its general
`showError()` helper writes error text to the shared detail state, which is
rendered directly by log views but is not guaranteed to be visible in every
other current view.

Implementation: fallback strings and `showError` in
`frontend/src/main.jsx`; the unbuilt-frontend page is defined in
`app/main.py`.

## Data presentation and interpretation summary

| Data domain | Source | UI format | What can safely be inferred | What should not be inferred |
| --- | --- | --- | --- | --- |
| Projects and deployments | Manager JSON store and project inspector | Table rows, summary cards, and counts | Recorded identity, path, URL, target, backend, and detected entrypoints | Complete project configuration or actual HTTP reachability |
| Deployment status | Process-ID or Docker-container liveness refresh | Status dot, badge, and text | Whether the recorded process or container still appears to exist | `/health` readiness, functional correctness, or dependency health |
| Runs and sessions | Local SDK traces, `task_state/*.events.jsonl`, `expenses.json`, or `runs.json` | Timeline markers, cards, and dropdowns | Run identity, recency, source-specific status, and approximate event volume | Uniform event or timestamp semantics across app types |
| Trace spans | Manager-owned SQLite trace capture | Event rail, nested tree, timing bars, and detail pane | Parent-child structure, recorded duration, normalized errors, and exported span metadata | Completeness or successful Platform export |
| Event status | Normalized timeline level | Complete or Error badge | Whether the normalized event was explicitly marked as an error | Whether a non-error event or run has actually finished |
| Logs | Process log file or Docker logs | Monospaced plain text | What the application or Docker emitted recently | Complete history, structured fields, or guaranteed chronological merging |
| App documentation | Exact files under the imported project’s `docs/` directory | Clickable images and limited Markdown | The app author’s documented architecture and prompt | Generated or validated architecture |
| Dockerfile | Manager template function | Preformatted code | The recipe the manager would generate | The contents of an existing custom Dockerfile |
| Containers | Label-filtered `docker ps -a` and Docker inspect output | Summary counts and container cards | Container ID, role, Docker status, image, and selected labels | A complete Docker inventory, resource usage, or Docker availability |

## Run and event data semantics

The manager reconstructs runs from several source formats:

1. Locally captured Agents SDK traces.
2. `task_state/*.events.jsonl` plus optional status data from `expenses.json`.
3. App-specific records in `runs.json`.

Run IDs, statuses, timestamps, and event counts therefore do not have one
universal meaning.

### Run IDs

For captured traces, the manager derives the run key in this order:

1. `expense_id` trace metadata.
2. `run_id` trace metadata.
3. `session_id` trace metadata.
4. Trace `group_id`.
5. Trace ID.

The `SessionInfo` model exposes this generalized key through a field named
`expense_id`, even for runs that are not expense workflows.

### Status

- A captured trace is `completed` when a trace-end record has been captured;
  otherwise it is `running`.
- Task-state status can come from `expenses.json`, a `review_running` flag, or
  an error heuristic over the final event messages.
- A `runs.json` record supplies its own status, defaulting to `completed`.

These statuses describe the available source data. They are not equivalent to
deployment health.

### Timestamps

- Captured traces use captured start and end times.
- Task-state sessions use the event file’s modification time for the session
  summary.
- `runs.json` sessions use their `created_at` and `updated_at` values.

Recent-run position and ordering can therefore reflect different timestamp
semantics for different app types.

### Event counts

- Captured traces count reconstructed span events. A captured trace without
  spans is represented by one trace-level event.
- Task-state events are semantically compacted:
  - Consecutive assistant deltas become one model-response event.
  - Matching tool-call and tool-output records become one tool action.
- `runs.json` session cards count the event list and can add one trace marker.
  The expanded timeline can also show a separate summary event, so its visible
  event total can differ from the card count.

Event counts are useful within one source convention but should not be treated
as a uniform cross-app workload metric.

Implementation: `app/timeline.py` and `app/trace_store.py`.

## Trace completeness

The local trace processor:

- Adds a second trace destination without replacing the default Agents SDK
  Platform processor.
- Uses a background worker.
- Holds at most 1,000 queued records.
- Posts with a one-second timeout.
- Silently drops records when the queue is full.
- Silently ignores HTTP-post failures.

Missing local spans do not prove that the app never produced them. The UI reads
the manager-owned local trace database and app state files; it does not fetch
spans from the OpenAI Platform dashboard API.

Implementation: `runtime/trace_capture/agents_sdk_trace_capture.py`,
`app/trace_store.py`, and the tracing section of `README.md`.

## Capabilities not exposed in the browser UI

The following capabilities exist in the API, command-line workflow, or project
model but are not available as current UI controls or views:

- Importing a project.
- Creating a deployment.
- Selecting deployment name, target, port, or sandbox backend.
- Starting, stopping, or restarting a deployment.
- Editing environment variables.
- Displaying detected dependencies.
- Displaying required or optional environment variables.
- Displaying framework, package manager, run command, or sandbox-detection
  flags.
- Displaying deployment error text directly.
- Displaying the contents of an existing custom Dockerfile.
- Per-container log controls, despite the presence of a container-log API
  endpoint.
- Direct use of the trace-summary and raw-span API endpoints.
- Container resource metrics.
- Deleting an imported project record.

The only deployment mutation exposed by the current React client is
**Remove**. Import, create, and start are performed through `make deploy`,
`scripts/local_deploy.py`, or direct API calls.

Implementation: compare the frontend API calls in `frontend/src/main.jsx` with
the lifecycle routes in `app/main.py` and the workflow in
`scripts/local_deploy.py`.

## Verification scope and uncertainty

This inventory was verified against:

- `README.md`.
- The complete React implementation in `frontend/src/main.jsx`.
- The responsive and theme rules in `frontend/src/styles.css`.
- The Flask routes and models.
- Project inspection, runtime, log, session, container, and trace-capture code.
- All three checked-in screenshots:
  - `docs/screenshots/deployments.png`
  - `docs/screenshots/app-details.png`
  - `docs/screenshots/traces.png`
- A separate independent review of the same implementation.

The source and screenshots agree on the Apps list, per-app Overview, and global
Traces views. The independent review confirmed the UI/API lifecycle boundary,
the differing count semantics, the generated-Dockerfile behavior, the
heterogeneous event counts, and the hidden global run-summary grid.

The checkout does not include:

- A built `dist/` frontend.
- Installed frontend dependencies.
- Manager runtime state.
- Automated tests for this example.

Consequently, exact runtime payloads, Docker behavior, log contents, and
Platform-link success were not validated against a live deployment. Logs,
System, responsive behavior, and empty or error states were verified from their
deterministic source implementation rather than from a running manager.
