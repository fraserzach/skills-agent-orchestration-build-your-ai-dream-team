# Agent team

I will use this custom agent team to build Mona's Project Pulse dashboard, orchestrated through GitHub Copilot CLI in a Codespace:

| Agent | Model | Role | Scope |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 | Breaks down complex requests into phases, delegates to specialists, coordinates work across file ownership boundaries, manages dependencies, and verifies integration. | `.github/agents/orchestrator.agent.md` |
| **Planner** | Claude Opus 5.5 | Researches the codebase and documentation, identifies edge cases and risks, produces implementation strategies, and assigns work to other agents with file ownership and sequencing details. | `.github/agents/planner.agent.md` |
| **Coder** | GPT-5.5 | Implements logic within assigned file scope, fixes bugs, creates `.vscode/launch.json` and other runnable-app support files, and validates behavior deterministically. | `.github/agents/coder.agent.md` |
| **Designer** | Gemini 3.7 Flash | Creates UI/UX direction and visual design for the dashboard, ensuring usability, accessibility, responsive layout, and polished appearance. | `.github/agents/designer.agent.md` |
