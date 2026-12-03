# Tracker notes

Read only the section for the tracker in `~/.claude/pm/config.md`.
In each tracker, use the connector's tools. List them first. Do not guess tool names.
If no connector for the tracker is connected, say so and stop. The one exception: the `gh` CLI for GitHub. Do not write with a script or an API token.

## linear
- Connector: Linear MCP.
- Issue ID: team key + number, e.g. `ABC-123`.
- Stages: workflow statuses of the team.
- Branch name: the issue's `gitBranchName` field.
- Blockers: "blocked by" relations.
- Estimate: put the hours in the description. Do not use the estimate field unless the team uses it.
- Project status update: a Linear project update.

## jira
- Connector: Atlassian MCP (Jira).
- Issue ID: project key + number, e.g. `ABC-123`. Search with JQL.
- Stages: workflow statuses. Change a status with a transition. Get the allowed transitions first.
- Branch name: `<ISSUE-ID>-<short-title-in-kebab-case>`. The key in the name links the branch to the issue.
- Blockers: issue links of type "is blocked by".
- Estimate: the "Original estimate" field, in hours.
- Project: if the config names an epic, set it as the parent of each new issue.
- Project status update: a comment on the epic. If there is no epic, give the update in chat only.

## trello
- Connector: a Trello MCP server.
- Issue ID: the card short ID, e.g. `#42`, with the card link.
- Stages: lists on the board. Move the card to change its stage.
- Branch name: `card-<short ID>-<short-title-in-kebab-case>`.
- Blockers: Trello has no relations. Use a `blocked` label and a line "Blocked by: <card link>" in the description.
- Estimate: put the hours in the card title suffix, e.g. `(3 h)`, or in the description.
- Acceptance criteria: a checklist named "Acceptance criteria".
- Project status update: a comment on a card named "Status", if it exists. Else give the update in chat only.

## github
- Connector: GitHub MCP, or the `gh` CLI if no connector is connected.
- Issue ID: `owner/repo#123`.
- Stages: the Status field of the GitHub Project (v2). Use the "Closed" state for Done and Canceled (reason "not planned").
- Branch name: `<number>-<short-title-in-kebab-case>`, e.g. with `gh issue develop`.
- Blockers: the issue's "blocked by" dependencies. If not available, a line "Blocked by #N" in the body.
- Estimate: put the hours in the body, or a number field in the Project if one exists.
- Project status update: a GitHub Project status update. Else give the update in chat only.
