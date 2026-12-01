# Runbooks

Fork-local adoption notes. Nothing in this folder is intended for upstream
`microsoft/sre-agent`; it records how we run the agent, not what the templates ship.

| Runbook | Scope |
|---|---|
| [infra-alert-response.md](infra-alert-response.md) | Standing up an agent from the `azmon-lawappinsights` recipe to respond to Azure Monitor alerts across a set of infrastructure resource groups: day 0 deploy, the edits required, weeks 1-2 shadow mode, week 3 skills, week 4 promotion, steady state, and the Bicep-versus-data-plane split. |
| [infra-agent-config/](infra-agent-config/README.md) | The pruned config for that deployment: rewritten skill and subagent instructions, `azmon-sev2` route, pruned `expected-config.json`, and the delete list. Copy over a generated agent directory. |
| [shadow-mode/](shadow-mode/incident-log.md) | Fillable templates for the weeks 1-2 window: per-incident log (markdown or CSV) with the gap taxonomy, and a weekly scorecard with the exit criteria. |

Kept here rather than in `sreagent-templates/docs/` so `git pull upstream main` stays clean.
`infra-agent-config/` is an overlay, not a recipe: it is not registered with `add-recipe.sh`, has no
`roles.yaml`, and is meant to be copied into a directory that `new-agent.sh` produced.
