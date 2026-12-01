# Infra-only config overlay for `azmon-lawappinsights`

Fork-local drop-in files for an infrastructure deployment: Azure Monitor alerts on a set of
resource groups, no application, no repository, no App Insights.

Companion to [../infra-alert-response.md](../infra-alert-response.md), specifically §3.4 step g.

## How to apply

Generate the agent first, then copy this overlay over the generated directory:

```bash
cd sreagent-templates

./bin/new-agent.sh --recipe azmon-lawappinsights --non-interactive \
  --set agentName=sre-infra \
  --set resourceGroup=rg-sre-infra \
  --set location=swedencentral \
  --set targetRGs=rg-prod-aks,rg-prod-data,rg-prod-net \
  --set lawId=/subscriptions/<sub-id>/resourceGroups/<law-rg>/providers/Microsoft.OperationalInsights/workspaces/<law-name> \
  -o sre-infra/

cp -r <this-dir>/automations sre-infra/
cp -r <this-dir>/config      sre-infra/
cp    <this-dir>/expected-config.json sre-infra/

# delete what this variant does not need
rm -rf sre-infra/config/skills/triage-app-errors.md  sre-infra/config/skills/triage-app-errors.yaml
rm -rf sre-infra/config/repos sre-infra/config/github-domains

./bin/diff-agent.sh <sub-id> rg-sre-infra sre-infra sre-infra/
./bin/deploy.sh sre-infra/
```

`agent.json` stays as generated. Two fields to change by hand before deploying, per §3.4:

- `monthlyAgentUnitLimit` — lower it from `10000` to something you would shrug at
- `access.accessLevel` / `access.actionMode` — should already be `Low` / `Review`

## What changed against the upstream recipe, and why

| File | Change | Reason |
|---|---|---|
| `config/skills/investigate-azure-alerts.md` | Rewritten | Upstream step 2 queries App Insights, which does not exist here. The replacement starts from the alert payload, then correlates against `AzureActivity`, `ResourceHealth` and workspace tables, in that order |
| `config/skills/investigate-azure-alerts.yaml` | Tools pruned | `QueryAppInsightsUsingAppId` removed. `SearchMemory` added |
| `config/skills/triage-app-errors.*` | **Deleted** (not shipped) | App-only: exception grouping, stack traces, deployment correlation |
| `config/subagents/alert-investigator.yaml` | Tools pared to read + log query + memory | No App Insights tool, no write tools. Still `handlingAgent` for both plans |
| `config/subagents/alert-investigator.instructions.md` | Rewritten for infrastructure | Names what the agent may inspect and what it must not propose |
| `config/subagents/remediation-advisor.yaml` | `RunAzCliWriteCommands` and the App Insights tool removed; `allowedSkills` no longer references the deleted skill | Write tools on a `Low`-RBAC agent produce proposals that cannot execute (§4 of the runbook). This keeps the advisor in the propose-only role its instructions already describe |
| `config/subagents/remediation-advisor.instructions.md` | Rewritten | Proposes the smallest reversible action and stops; no pretending it can apply it |
| `automations/incident-filters/azmon-sev2.yaml` | **Added** | Sev2/3 in `Review`. Most infrastructure signal (Resource Health, Activity Log, backup, cert expiry) never reaches Sev1 |
| `expected-config.json` | Pruned and extended | Drops the App Insights connector and `triage-app-errors`; adds `azmon-sev2`. Without this, `verify-agent.sh --expected` reports FAIL for items you intentionally removed |

Unchanged from upstream, deliberately: `config/hooks/*` (widen the naming match if your prod
resources are not called `prod`/`prd`), `config/common-prompts/*`, `connectors.json` (already
gates on `lawId` and leaves App Insights off when `appInsightsId` is blank), `roles.yaml`.

## Known gaps

- **`remediation-advisor` is not routed to by anything.** Both plans handle through
  `alert-investigator`, and the shape of a non-empty `handoffs` list is not demonstrated anywhere
  in `sreagent-templates` — every recipe ships `handoffs: []`. It is reachable when you name it in
  a chat thread. Wiring it automatically is a portal/plan decision, not something this overlay can
  assert.
- **The KQL in the skill is generic.** `Perf`, `Heartbeat`, `ContainerLogV2`, `Syslog` and
  `AzureDiagnostics` exist only if the resource sends them. Trim the skill to your tables during
  week 3 (runbook §6), not before.
- **This is not a recipe.** It has no `roles.yaml` of its own and is not registered with
  `add-recipe.sh`. Copy it, do not reference it.
