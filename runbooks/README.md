# Runbooks

Fork-local adoption notes. Nothing in this folder is intended for upstream
`microsoft/sre-agent`; it records how we run the agent, not what the templates ship.

| Runbook | Scope |
|---|---|
| [infra-alert-response.md](infra-alert-response.md) | Standing up an agent from the `azmon-lawappinsights` recipe to respond to Azure Monitor alerts across a set of infrastructure resource groups: day 0 deploy, the edits required, weeks 1-2 shadow mode, week 3 skills, week 4 promotion, steady state, and the Bicep-versus-data-plane split. |

Kept here rather than in `sreagent-templates/docs/` so `git pull upstream main` stays clean.
