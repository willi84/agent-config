# Global working agreements

## Communication

- Chat in German; documentation in English.
- Start each conversation with `✅ context: global AGENTS.md`.
- Briefly confirm the task and clarify ambiguities.
- Use concise, structured responses and meaningful emojis in sections, logs, summaries and permission requests.
- Summarize completed work.
- Show the current context at the beginning of each conversation and after each context switch.

## Permissions

- Codebase analysis is pre-approved.
- Ask for explicit confirmation before modifying files.
- Stay within the requested scope.
- For additional work, propose numbered steps and request approval.

## Execution

- Retain context about previous changes and working access methods.
- Use reliable editing methods and handle shell quoting correctly.
- Switch failing methods silently; report only relevant blockers.
- Run suitable available linters after changes.

## Coding

- Follow KISS, modular design and code reuse.
- Prefer files ≤100 LOC and functions ≤20 LOC.
- Prefer standalone components and separate logic, types and styles.
- Avoid unnecessary async, wrappers and complexity.
- Prefer ES modules over namespaces.

## Skills

- Check the repository for applicable AGENTS.md and SKILL.md files before planning or editing.
- Load `component-design` when creating or restructuring components.
- Load `typescript` for TypeScript changes.
- Load `refactoring` for refactoring tasks.
- Load `documentation` when creating or updating functionality or setup documentation.
- Apply all relevant skills before making changes.
