# Mona's Project Pulse dashboard — implementation plan

## Context and scope

Build a lightweight static dashboard that lets contributors scan active projects, owners, status, recent activity, priority or risk, and a short contributor-friendly summary. The repository currently has no `app/` directory or `.vscode/launch.json`; `.vscode/tasks.json` already exists and is out of scope.

This plan was drafted from the repository brief and agent instructions after the configured Planner agent could not be invoked because its model was unsupported. The Planner did not author or review this plan.

## File ownership

| File | Owner | Responsibility |
| --- | --- | --- |
| `app/styles.css` | Designer | Define the dashboard's visual system, responsive layout, card and badge treatments, focus states, and accessible contrast. Establish and communicate the selectors the HTML should use, including `.dashboard` and `.project-card`. |
| `app/index.html` | Coder | Build semantic, accessible page structure and render project data loaded from `project-data.json`. Match the Designer's agreed selector and layout contract. |
| `app/project-data.json` | Coder | Supply representative, realistic project records as a top-level `projects` array. Include `name`, `owner`, `status`, `recentActivity`, `priority`, and a short `summary` to meet the brief. |
| `.vscode/launch.json` | Coder | Add a strict-JSON `Run Project Pulse Dashboard` configuration that serves from `${workspaceFolder}/app` and opens `index.html`, rather than exposing a directory listing. |

The Designer owns visual and interaction decisions, not the HTML or data implementation. The Coder owns implementation and launch support, not design direction. Keep changes within these four assigned files; do not alter the existing task, workflow, or agent files.

## Agent responsibilities

- **Designer:** Set information hierarchy and visual direction; specify card content order, status and priority treatments, responsive behavior, semantic/accessibility expectations, and the CSS hooks needed by the HTML. Implement and validate `app/styles.css`, and report any assumptions to the Coder.
- **Coder:** Implement `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`. Integrate the Designer's agreed contract, handle data-loading and display states, verify the local run flow, and report validation results and remaining assumptions.
- **Orchestrator/learner:** Coordinate the handoff, keep file ownership non-overlapping, resolve open questions that block implementation, and run the integrated checks. This plan is not a substitute for the unavailable Planner agent.

## Pre-implementation checkpoint

Before implementation starts, the contract, dependencies, task order, and validation expectations must be checked and confirmed. Work remains ordered as contract → independent implementation → HTML integration → integrated validation. The shared contract must precede implementation; dependent work must wait for required hooks or files. Validation coverage is required for every deliverable: `app/styles.css` must cover layout, responsive, focus, and contrast checks; `app/index.html` must cover semantic structure, states, keyboard navigation, and JSON integration; `app/project-data.json` must pass JSON parsing and schema/content checks; and `.vscode/launch.json` must pass strict-JSON checks and confirm a successful served run at `index.html`.

## Dependency order and parallelism

1. **Agree on the shared contract (sequential, before implementation).** Designer and Coder confirm the data fields, status/priority labels, HTML-to-CSS hooks, and intended loading/empty/error states. This prevents mismatched markup and styling.
2. **Independent preparation (parallel).** Once the contract is agreed, the Designer can implement `app/styles.css` while the Coder creates `app/project-data.json` and investigates the available VS Code/browser launch support for `.vscode/launch.json`. These tasks have separate file ownership. The launch configuration must satisfy the brief without changing `.vscode/tasks.json`.
3. **HTML integration (sequential after the contract; can overlap with step 2 only if the hooks are fixed).** The Coder creates `app/index.html` using the agreed classes and data shape. CSS integration depends on those agreed hooks; if the Coder changes them, pause and coordinate with the Designer rather than silently diverging.
4. **Integrated validation (sequential after all four files exist).** Coder and Orchestrator/learner verify the UI, data, responsive/accessibility basics, and actual launch behavior together. Fix integration issues with the owning agent.

Parallelize only work with stable interfaces: Designer styling and Coder data/launch setup. Keep design-contract decisions, markup integration, and final verification sequential where one output is needed by the next.

## Implementation and validation checklist

- Create the `app/` directory and the three assigned app files; keep the dashboard static and avoid adding unassigned runtime or tooling files.
- Use semantic headings and landmarks, readable labels, keyboard-visible focus, and status/priority treatments that do not rely on color alone. Ensure cards reflow without horizontal scrolling on narrow screens.
- Load the top-level `projects` array and display each required field plus `summary`. Provide understandable loading, empty-list, and data-load failure states. Avoid inserting data as raw HTML.
- Keep sample records internally consistent and representative; do not imply that sample activity or project status is live.
- In `.vscode/launch.json`, use the exact configuration name **Run Project Pulse Dashboard**, set `cwd` to `${workspaceFolder}/app`, serve that directory, and navigate to `index.html`. Select a serving/debug method supported by the Codespace rather than assuming a browser extension is installed. Preserve strict JSON syntax.
- Validate the JSON data with a JSON parser and validate `launch.json` syntax. Open the dashboard through the launch configuration and confirm it shows the UI at `index.html`, not a directory listing; verify that the JSON loads when served.
- Inspect desktop and narrow/mobile viewport layouts; check keyboard navigation, focus visibility, text readability, and status/priority distinction. Confirm empty and failed data loading produce useful feedback.
- Confirm `git status --short` reports only `docs/project-pulse-plan.md` for this planning task. During the later implementation, changes should be limited to the four assigned paths.

## Edge cases and open questions

- **Vocabulary:** The brief does not define allowed `status` or `priority` values. Agree a small, consistent set before styling badges; decide how unknown values should render with a neutral fallback.
- **Summary field:** The required schema list omits `summary`, but the product brief also calls for a short contributor-friendly summary. Include `summary` as an additional field unless Mona clarifies otherwise.
- **Data loading:** A browser opened directly with `file://` may block `fetch()` of JSON. The app must be served over HTTP by the launch flow. Confirm the selected command is available in the Codespace and that its startup output/URL handling works.
- **Launch support:** The repository provides no existing launch configuration and does not establish which browser debugger is installed. Coder should check the environment and choose a deterministic supported approach; if a task is unavoidable, raise that scope change instead of editing `.vscode/tasks.json` without approval.
- **Missing or malformed data:** Handle unavailable JSON, invalid JSON, a missing/non-array `projects` value, an empty array, absent optional text, and unrecognized status/priority values gracefully.
- **Project content and interactions:** No authoritative project records, filtering, sorting, or editing behavior are specified. Use clearly illustrative sample data and do not add unrequested interactions or imply a live data source.
