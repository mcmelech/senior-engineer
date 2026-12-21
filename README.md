# senior-engineer

A [Claude Code](https://claude.com/claude-code) skill that makes Claude work like a senior software engineer / architect: understand the codebase first, then deliver simple, production-grade changes with root-cause fixes, tests and honest verification. It never commits or pushes without explicit permission.

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The skill: task sizing, orientation, gates, principles, agent pipeline, verification, git rules, reporting, handoff |
| `quality.md` | The quality bar every diff must pass (design, correctness, cost, security, cryptography, backend, UI, tests) |
| `comment-style.md` | How every code comment is written |
| `models.md` | How to view or change the model each agent runs on |

## Install

```sh
git clone https://github.com/mcmelech/senior-engineer ~/.claude/skills/senior-engineer
```

Claude Code picks it up automatically; it triggers on any engineering task, or invoke it with `/senior-engineer`.
## Agents

The pipeline in `SKILL.md` §5a uses eight subagents, included in `agents/`: `coder`, `tester`, `security-expert`, `frontend-expert`, `backend-expert`, `performance-expert`, `devops-expert` and `supervisor`. Install them where Claude Code looks for user agents:

```sh
mkdir -p ~/.claude/agents
cp ~/.claude/skills/senior-engineer/agents/*.md ~/.claude/agents/
```

Each defaults to `model: opus`; change it with `/senior-engineer models` (see `models.md`).
