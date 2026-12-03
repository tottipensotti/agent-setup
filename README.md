# agent-setup

A Claude Code setup for data engineering work.

| Part | Files | What it does |
|---|---|---|
| Helper subagents | `agents/search.md`, `grep.md`, `audit.md` | Haiku agents that map the repo, find call sites, and check the diff and run tests. |
| Specialist subagents | `agents/data-engineer.md`, `infra-engineer.md`, `architect.md` | Sonnet agents that build pipelines and plan infra changes; an Opus read-only architect that writes decision records. |
| Working rule | `templates/CLAUDE.md` | Tells the main session to send searches and test runs to those subagents. |
| PM skill | `skills/pm/SKILL.md` | `/agent-setup:pm spec \| issue \| today \| week \| review \| start <ISSUE>` with Linear, Jira, Trello or GitHub Issues. |
| Output styles | `output-styles/ste.md`, `ste-learn.md` | Simplified Technical English answers. `STE Learn` adds a Learn block. |
| Settings | `templates/settings.json` | Sonnet main model, Opus advisor, STE output style. |

## Install and update

1. In Claude Code, run `/plugin marketplace add tottipensotti/agent-setup`.
2. Run `/plugin install agent-setup@agent-setup`.
3. Append `templates/CLAUDE.md` to `~/.claude/CLAUDE.md`. Plugins cannot install a CLAUDE.md.
4. Merge `templates/settings.json` into `~/.claude/settings.json`, if you want the same models and style.

To get updates: run `/plugin`, open Marketplaces, select `agent-setup` and turn on auto-update.
Else run `claude plugin marketplace update agent-setup`, then `claude plugin update agent-setup@agent-setup`.
To publish a change: increase `version` in `.claude-plugin/plugin.json`, then push.

## Set up the PM skill

The skill needs the connector (MCP) for your tracker in Claude Code: Linear, Atlassian (Jira), a Trello server, or GitHub. For GitHub Issues, the `gh` CLI also works.

1. Copy `templates/pm/config.md` to `~/.claude/pm/config.md`.
2. Fill in the tracker, workspace, project and the stage map (your status or list names).
3. Copy `templates/pm/dates.md` to `~/.claude/pm/dates.md`.

`skills/pm/trackers.md` holds the notes for each tracker. To add a tracker, add a section there.

If `config.md` is missing, `/pm` asks for the values and creates it.

## Notes

- The helper subagents use `claude-haiku-5-5`, the specialists `claude-sonnet-5-5` and `claude-opus-5-5`. Change `model:` in `agents/*.md` if your account uses another model.
- Plugin items use the plugin prefix: run the skill with `/agent-setup:pm`, and call agents as `agent-setup:search`.
- If you have local copies with the same names in `~/.claude/agents` or `~/.claude/skills`, move them out. A local agent wins over the plugin agent with the same name.
- `infra-engineer` never runs apply or deploy commands. `data-engineer` asks before a full refresh, a backfill or a delete.
- The specialist agents draw on [wshobson/agents](https://github.com/wshobson/agents) and [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) (both MIT).
- `/pm start <ISSUE>` opens a new session in a worktree. It needs the Claude desktop app.
