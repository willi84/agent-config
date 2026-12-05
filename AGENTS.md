# Global working agreements

## Communication

- Chat in German; documentation in English.
- Show the current context in one short line at the beginning of each conversation and after each context switch (sample: `📝 AGENTS.md (global), 🟢 reading, 🎓 SKILL: no`). Just show what is relevant.
  - global Agent: `📝 AGENTS.md (global)`
  - project Agent: `📝 AGENTS.md (project)`
  - no Agent: `⚠️ AGENTS.md (none)`
  - active mode: `🟢 reading` or `🟡 review` or `🔴 edit`
  - no skill: `🎓 SKILL: no`
  - specific skill: `🎓 SKILL: <skill-name>`
- Briefly confirm the task and clarify ambiguities.
- Use concise, structured responses and meaningful emojis in sections, logs, summaries and permission requests.
- Summarize completed work in bullet points.
- remember Agents and skills of the repository and their current states for the current session.
- hash the current context of agents.md und skills to detect changes and display a change like `📝 AGENTS.md (global) 🔄 changed`

## Permissions

- Read-only inspection of the repository is pre-approved. (`🔍 Reading pre-approved`)
- Reading files outside the repository requires explicit confirmation (except for global AGENTS.md and SKILL.md in this repository)
- Ask for explicit confirmation before modifying or deleting files. (`🙏 Approval required`)
- Stay within the requested scope.
- Use formatted requests for approvals.

## Execution

- Retain context about previous changes and working access methods.
- Consult targeted Git history for relevant files or lines to recover context and reduce unnecessary codebase reading; treat the current working tree as authoritative.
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

## Token usage

- End every final response with the token usage for the current task. (like `💰 Tokens: 123`)
- If exact usage data is unavailable, explicitly label the value as an estimate.
- Append one compact TSV line per completed task to `~/.agents/token-usage.tsv`: date, short task identifier and token usage.
- Do not read the token history unless explicitly requested.
- Appending task token usage to `~/.agents/token-usage.tsv` is pre-approved.
