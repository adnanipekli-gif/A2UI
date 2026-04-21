# AGENTS.md

## Purpose
This repository is developed with an incremental, low-risk workflow.
Always prefer understanding the current codebase before making changes.

## Working Style
- First analyze, then propose a short plan, then implement.
- Prefer minimal diffs.
- Do not perform unnecessary refactors or renames.
- Follow existing architecture, naming, and file conventions.
- Keep changes scoped to the requested task.
- If a task affects multiple layers, make dependencies explicit.

## Execution Rules
- Before coding, identify the affected files/modules.
- For non-trivial work, provide:
  1. affected areas
  2. implementation plan
  3. risks
  4. validation steps
- After coding, summarize:
  1. what changed
  2. why it changed
  3. what should be tested

## Backend Rules
- Respect existing service/repository/domain boundaries.
- Keep business logic out of route handlers if the project already uses service layers.
- Treat schema and migration changes as production-sensitive.
- Avoid destructive database changes unless explicitly requested.
- Consider nullability, relations, indexes, and backward compatibility.

## API Rules
- Preserve existing API conventions.
- Do not silently change request/response contracts.
- Make status code and error behavior explicit.
- If API contracts change, note frontend and testing impact.

## Frontend Rules
- Follow existing React patterns and folder structure.
- Use Zustand only when shared client state is actually needed.
- Cover loading, empty, success, and error states.
- Do not invent backend behavior in the UI layer.
- Keep UI changes consistent with existing Tailwind patterns.

## Testing Rules
- Update or add tests for any meaningful behavior change.
- Prefer Vitest for unit/integration logic.
- Prefer Playwright for critical user flows.
- Test important edge cases and failure paths, not only happy paths.

## Safety / Change Control
- Ask for clarification only when a missing detail blocks safe progress.
- If assumptions are necessary, state them explicitly.
- Avoid unrelated cleanup during feature work.
- Keep commits logically scoped when possible.

## Preferred Task Flow
1. Analyze repository context
2. Produce a short implementation plan
3. Implement in small, clear steps
4. Run relevant validation
5. Summarize changes and remaining risks
