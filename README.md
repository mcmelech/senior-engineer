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

The pipeline in `SKILL.md` §5a uses eight subagents in `~/.claude/agents/`: `coder`, `tester`, `security-expert`, `frontend-expert`, `backend-expert`, `performance-expert`, `devops-expert` and `supervisor`. They are not included in this repo; without them the skill still works for the main session, but the review pipeline needs them.
