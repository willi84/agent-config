# Agent Config

Reusable instructions and skills for Codex.

## 🚀 Setup

* 🗂️ local path: `~/<my-config>/agent-config`
* Leave `~/.codex/skills/.system/` untouched.

1. create folder: `mkdir -p ~/<my-config>`
2. clone repository: `git clone git@github.com:willi84/agent-config.git ~/<my-config>/agent-config`
3. create .agents folder: `mkdir -p ~/.agents`
4. backup existing codex directories: `cp -r ~/.codex ~/.codex.bak`
5. symlink AGENTS.md: `ln -sT ~/<my-config>/agent-config/AGENTS.md ~/.codex/AGENTS.md`
6. symlink skills: `ln -sT ~/<my-config>/agent-config/skills ~/.agents/skills`


## 🔍 Verification

```bash
readlink -f ~/.codex/AGENTS.md
ls ~/.agents/skills/
```

Start a new Codex session and check `/skills`.

## 🧩 Creating a skill

Create `skills/typescript/SKILL.md`:

```markdown
---
name: typescript
description: Apply when writing or refactoring TypeScript code.
---

# TypeScript

- Prefer arrow functions.
- Keep types simple.
- Prefer ES modules over namespaces.
```

* Global skills belong in `skills/<name>/SKILL.md` in this repository.
* Project-specific skills belong in `.agents/skills/<name>/SKILL.md` in the respective project repository.
* Keep mandatory rules in `AGENTS.md` and task-specific instructions in skills. 

## 🔄 Update

```bash
cd ~/<my-config>/agent-config
git pull --ff-only
```

Symlinks remain valid. Start a new Codex session to reload the configuration.
