# Agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard build with the following custom agent team:

- **Orchestrator** (`Claude Opus 5.5 (copilot)`) — Coordinates the Planner, Coder, and Designer, turns the Planner's recommendations into phased tasks, assigns non-overlapping file scopes, and verifies the integrated result. Its definition is at `.github/agents/orchestrator.agent.md`.
- **Planner** (`Claude Opus 5.5 (copilot)`) — Researches the repository and requirements, identifies edge cases and dependencies, and produces a practical implementation plan with file assignments and validation expectations. Its definition is at `.github/agents/planner.agent.md`.
- **Designer** (`Gemini 3.7 Flash (copilot)`) — Owns UI/UX, accessibility, information hierarchy, responsive styling, visual design, and the polished Project Pulse dashboard experience. Its definition is at `.github/agents/designer.agent.md`.
- **Coder** (`GPT-5.5 (copilot)`) — Implements the dashboard logic and code within assigned files, creates required runnable-app support such as launch configuration, and validates behavior and testability. Its definition is at `.github/agents/coder.agent.md`.
