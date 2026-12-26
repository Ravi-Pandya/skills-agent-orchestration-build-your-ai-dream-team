# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the custom agent team for Mona's Project Pulse dashboard.

## Orchestrator

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the Planner, Coder, and Designer, splits work into phases, delegates tasks with clear file scopes, and verifies the integrated dashboard.
- **Definition:** [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md)

## Planner

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and requirements, identifies implementation dependencies and edge cases, and produces an ordered technical plan without changing code.
- **Definition:** [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md)

## Coder

- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements the dashboard logic and configuration, makes bug fixes, and validates the runnable application within the assigned file scope.
- **Definition:** [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md)

## Designer

- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Defines the dashboard's UI/UX, accessibility, responsive layout, visual hierarchy, project cards, status badges, and interaction patterns.
- **Definition:** [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md)

## How the team will work together

The Orchestrator will receive the Project Pulse requirements and ask the Planner to research the repository and produce a phased implementation plan with file assignments, dependencies, risks, and validation expectations. The Orchestrator will then assign disjoint work to the Designer and Coder, keeping overlapping files in separate phases.

The Designer will create the dashboard's visual direction and responsive, accessible interface, while the Coder implements the application logic and any required runnable configuration. The Orchestrator will integrate their results, surface blockers, verify the dashboard works together, and report the completed outcome.
