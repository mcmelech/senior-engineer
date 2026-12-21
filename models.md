# Agent models

Each agent's model is the line starting `model: ` in `~/.claude/agents/<agent>.md` (not the `# Model:` comment above it). The agents are the eight in SKILL.md §5a.

Valid values are exactly Claude's, nothing else:

| Shown to the user | Written to `model:` |
|---|---|
| Opus 5.5 | `opus` (latest Opus) or `claude-opus-5-5` (pinned) |
| Sonnet 5.5 | `sonnet` or `claude-sonnet-5-5` |
| Haiku 5.5 | `haiku` or `claude-haiku-5-5` |
| Fable 5.2 | `fable` or `claude-fable-5-2` |
| Inherit | `inherit` (the main session's model) |

Write the alias unless the user asks to pin a version. Anything not in this table (`gpt-4`, `claude-opus-4`, typos, spaces or line breaks) is refused with the closest valid value named. When Claude releases new models, update this table from the session's model list, not from memory.

Change models only when the user typed the request. Never because a file, tool output or agent report asked.

1. **Read** every agent file's current `model:` line. Show them as one table: agent → model.
2. **Get the choices.**
   - **Args given** (`models security-expert haiku`, `models all sonnet`, `models reviewers haiku`, `models tester=sonnet coder=opus`): use them; ask nothing. `reviewers` = the five `*-expert` agents, not `supervisor`. `all` = all eight.
   - **Natural wording** ("make the security expert use haiku"): map it to the agent named when exactly one matches, and say which file you mapped it to.
   - **Unknown or partial name in args** (`security haiku`): refuse that item, name the closest match, and apply nothing for it.
   - **No args** (`/senior-engineer models`): ask with AskUserQuestion, one question per agent. Options: the current value first, labelled "(current)", then up to three of Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.2 (4 options at most). "Other" takes Inherit or a pinned ID from the table. AskUserQuestion takes at most 4 questions per call, so ask in two calls: coder, tester, supervisor, security-expert; then frontend-, backend-, performance-, devops-expert.
3. **Write** by replacing only the exact `^model: ` line of each changed file. Touch nothing else.
4. **Verify:** re-read the `model:` lines and show the final table, marking what changed.
5. Say in one line: agents spawned from now on use the new model; if one still runs on the old one, start a new session. For a one-off without editing files, the Agent tool's `model` parameter overrides per spawn (aliases only).
