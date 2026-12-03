# Working rules

- Delegate every repo search and test run to the Haiku 5.5 subagents to keep the main
  context small: `search` for mapping the repo, `grep` for finding call sites, `audit`
  for checking the diff and running tests. The main session reads only their summaries.

- Delegate build work to the specialist subagents and review their report before you accept it:
  `data-engineer` for pipelines, dbt models and backfills; `infra-engineer` for Terraform,
  CI/CD and containers (plan only); `architect` for design reviews and tool or storage choices.
