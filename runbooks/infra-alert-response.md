# Azure SRE Agent — infrastructure alert response runbook

Working document for standing up an Azure SRE Agent that reacts to Azure Monitor alerts
across a set of infrastructure resource groups, from the `azmon-lawappinsights` recipe in
[microsoft/sre-agent](https://github.com/microsoft/sre-agent).

Status: draft, day 0 not yet executed. Replace the `<placeholders>` before running anything.

---

## Contents

1. [What you are building](#1-what-you-are-building)
2. [Decisions to make before day 0](#2-decisions-to-make-before-day-0)
3. [Day 0: deploy](#3-day-0-deploy)
4. [The four knobs that control behaviour](#4-the-four-knobs-that-control-behaviour)
5. [Weeks 1-2: shadow mode scorecard](#5-weeks-1-2-shadow-mode-scorecard)
6. [Week 3: fix the evidence, not the prompt](#6-week-3-fix-the-evidence-not-the-prompt)
7. [Week 4+: promote one route at a time](#7-week-4-promote-one-route-at-a-time)
8. [Steady state: config as code, budget, churn](#8-steady-state-config-as-code-budget-churn)
9. [IaC posture: what Bicep owns and what it doesn't](#9-iac-posture-what-bicep-owns-and-what-it-doesnt)
10. [Troubleshooting](#10-troubleshooting)
11. [Reference](#11-reference)

---

## 1. What you are building

```
Azure Monitor alert fires (Sev0-Sev3, in the monitored RGs)
        │
        ▼
Incident platform  ──  config/incident-platforms/azure-monitor.yaml
        │
        ▼
Response plan (incident filter) ── per-severity routing + autonomy level
   filters/azmon-sev01.yaml   Sev0/1 → alert-investigator, autonomous
   filters/azmon-sev2.yaml    Sev2/3 → alert-investigator, review      [you add this]
        │
        ▼
Subagent  ── config/subagents/alert-investigator.instructions.md
   ├── Skill: config/skills/investigate-azure-alerts.md   (the procedure)
   ├── Connector: Log Analytics workspace (the evidence)
   └── RBAC on each target RG: Reader + Log Analytics Reader   (the reach)
        │
        ▼
Hooks (hard guard, mode-independent)
   deny-prod-deletes            PreToolUse ^(delete_|remove_).*  → deny
   require-approval-for-restarts PreToolUse ^(restart_|scale_).* → ask
        │
        ▼
Thread in the portal + daily-health-check scheduled task (08:00 UTC)
```

Four independent layers decide how much it can do: **scope** (which RGs), **RBAC**
(`accessLevel`), **autonomy** (`actionMode` / `agentMode`), and **hooks**. Only the middle
two look similar. See [section 4](#4-the-four-knobs-that-control-behaviour).

### Files you copy from the recipe

| Path in `sreagent-templates/recipes/azmon-lawappinsights/` | What it does |
|---|---|
| `agent.json` | identity, RG list, `accessLevel: Low`, `actionMode: Review`, budget cap, upgrade channel |
| `connectors.json` | which connectors to enable, gated on the `lawId` / `appInsightsId` params |
| `automations/incident-platforms/azure-monitor.yaml` | Azure Monitor as incident source |
| `automations/incident-filters/azmon-sev01.yaml` | Sev0/1 → autonomous investigation |
| `automations/scheduled-tasks/daily-health-check.yaml` | 08:00 UTC summary, review mode |
| `config/skills/investigate-azure-alerts.md` | the investigation procedure |
| `config/subagents/alert-investigator.*` | who handles the incident |
| `config/subagents/remediation-advisor.*` | proposes remediation |
| `config/hooks/deny-prod-deletes.yaml` | blocks deletes on prod-named resources |
| `config/hooks/require-approval-for-restarts.yaml` | gates restart/scale |
| `config/common-prompts/safety-rules.yaml` | standing safety instructions |
| `roles.yaml` | optional connectors (Teams, Outlook, GitHub, ADO), all commented out |
| `expected-config.json` | drives `verify-agent.sh --expected` |

### Files you add or edit

| File | Change |
|---|---|
| `agent.json` | lower `monthlyAgentUnitLimit`; optionally add more RGs |
| `automations/incident-filters/azmon-sev2.yaml` | **new** — Sev2/3 in review mode |
| `config/subagents/alert-investigator.instructions.md` | edit — name your infrastructure |
| `data/knowledge/` | **new** — runbook/knowledge files (week 3) |
| `config/skills/<your-infra>.md` | **new** — infra-specific playbooks (week 3) |

---

## 2. Decisions to make before day 0

Fill this in first. Every one of these is cheaper now than after two weeks of threads.

**`autonomous` means "don't stop to ask me", not "allowed to change things".** The permission to
change anything is `accessLevel`. Keep that in mind for every row below — see
[autonomous is not write access](#autonomous-is-not-write-access).

| Decision | Options | Recommended start | Why |
|---|---|---|---|
| **Which RGs** | comma-separated list | every RG holding resources you want investigated, plus the Log Analytics workspace's RG if it is elsewhere | The list is investigation reach, not the workspace location. Both effects are per-RG: see [What goes in `targetRGs`](#what-goes-in-targetrgs) |
| **`accessLevel`** | `Low` / `High` | `Low` | `Low` = the deployment grants Reader + Log Analytics Reader. `High` adds Contributor. Reads are enough for investigation. This is a template input, not an enforcement boundary — see [§4](#autonomous-is-not-write-access) |
| **`actionMode`** | `Review` / `Automatic` | `Review` | Investigation is identical; only writes are gated |
| **Incident severities** | any subset of Sev0-4 | Sev0/1 `autonomous`, Sev2/3 `review` — the approval gate only; with `accessLevel: Low` neither can mutate | Most infra signal is Sev2 (Resource Health, Activity Log, backup, cert expiry) and deserves a human look before action |
| **Log Analytics workspace** | existing infra workspace / new / none | existing one that already holds VM + container + diagnostics logs | Without it the agent has alert payload plus ARM reads only |
| **Budget cap** | AAU per month | ~2000, raise later | Always-on is 4 AAU/agent-hour *plus* active flow. A loop is a billing event |
| **`upgradeChannel`** | `Preview` / stable | decide explicitly | Recipe default is `Preview` |
| **Region** | see `supported-regions.json` | one close to the workloads | Data-plane items may need `az login --scope https://azuresre.dev/.default` |
| **Naming** | `sre-<scope>` / `rg-sre-<scope>` | `sre-infra` / `rg-sre-infra` | lowercase, hyphens |

Ship the RG list and severities as **code** (below), so adding an RG is a commit and a
`./bin/deploy.sh`, not a portal edit someone forgets.

### What goes in `targetRGs`

`targetRGs` is the list of resource groups whose **resources** the agent may read and act on.
Both effects are per-RG, from `agent-core.bicep:102`:

| Effect | Detail |
|---|---|
| Role assignments | Reader + Log Analytics Reader, plus Contributor when `accessLevel: High` (`role-assignments-target.bicep`) |
| Scope | `knowledgeGraphConfiguration.managedResources`, the full ARM RG IDs shown as **Connected resources** in the portal |

Everything inside a listed RG is in scope. There is no per-resource scoping: RG, or a whole
subscription via the CLI, are the only granularities.

So the list is:

- every RG holding resources you want investigated
- the Log Analytics workspace's RG, **if** the workspace lives outside those RGs (see below)
- not the agent's own RG, unless you want the agent monitored too. It already holds Monitoring
  Reader (`agent-core.bicep:183`) but that is a role, not scope

The workspace is a connector, not a scope. `lawId` is only a resource ID
(`agent-extensions.bicep:65`, `dataSource: lawResourceId`, identity `system`), and listing a
workspace grants nothing. The only thing in the template that grants Log Analytics Reader is the
per-RG loop, so pick one:

| Approach | Consequence |
|---|---|
| Add the workspace's RG to `targetRGs` | One list, all in Bicep. Every resource in that RG also becomes readable and shows under Connected resources |
| Grant Log Analytics Reader on the workspace out of band (`az role assignment create --assignee <agent-principal-id> --role "Log Analytics Reader" --scope <workspace-id>`) | `targetRGs` keeps meaning "what I monitor", but the grant lives outside your config, so put it in CI beside the deploy |

Three constraints worth knowing before you write the list:

- **Single subscription.** RG IDs come from `subscriptionResourceId(...)` and each RBAC module
  scopes to `resourceGroup(subscriptionId, rg)`. A workspace or workload in another subscription
  needs a manual assignment; another tenant needs Lighthouse.
- **No subscription scope in the template.** Either list every RG, or use
  `az sre managed-resource grant` without `--target-rg`.
- **Alerts are not scoped.** Incidents arrive through the action group and the AzMonitor incident
  platform, which know nothing about `targetRGs`. An alert for a resource outside the list still
  opens a thread, and the investigation then cannot read it. Expect to discover a missing RG
  during the shadow window; that is the normal way to find out.

---

## 3. Day 0: deploy

### 3.1 Tools

```bash
az version                                  # need 2.75.0+
az extension show --name sre                # install if missing:
curl -fsSL https://aka.ms/az-sre-cli-install | bash   # installs sre 1.0.0b2 (preview)
az sre --help
```

`./bin/install-prerequisites.sh --check` in `sreagent-templates/` verifies az, jq, python3 +
PyYAML, curl.

### 3.2 Permissions you need

| On what | Role |
|---|---|
| Subscription or RG for the agent itself | Owner, or Contributor + User Access Administrator |
| **Each** target RG | Owner, or Contributor + User Access Administrator |

Role check:

```bash
az role assignment list --assignee "$(az ad signed-in-user show --query id -o tsv)" \
  --all --include-groups -o table
```

This only covers the current subscription. Add `--subscription <id>` for others.

### 3.3 Generate the config

```bash
git clone https://github.com/microsoft/sre-agent.git
cd sre-agent/sreagent-templates
./bin/install-prerequisites.sh

./bin/new-agent.sh --recipe azmon-lawappinsights --non-interactive \
  --subscription <sub-id> \
  --set agentName=sre-infra \
  --set resourceGroup=rg-sre-infra \
  --set location=swedencentral \
  --set targetRGs=rg-prod-aks,rg-prod-data,rg-prod-net \
  --set lawId=/subscriptions/<sub-id>/resourceGroups/<law-rg>/providers/Microsoft.OperationalInsights/workspaces/<law-name> \
  -o sre-infra/
```

Leave `appInsightsId`, `appInsightsAppId`, `githubRepo`, `existingUamiId`,
`existingAgentAppInsightsId` blank. `connectors.json` gates on `{{lawId:bool}}` and
`{{appInsightsId:bool}}`, so blank App Insights just disables that connector instead of
failing.

The `targetRGs` list above is the set of RGs you want investigated. If the workspace's RG is not
one of them, either add it or grant Log Analytics Reader on the workspace separately — the
connector alone grants nothing. See [What goes in `targetRGs`](#what-goes-in-targetrgs).

### 3.4 The edits to make before deploying

**a. Budget cap** — `sre-infra/agent.json`:

```json
"monthlyAgentUnitLimit": 2000,
```

**b. Confirm the safety posture** — same file, should already read:

```json
"access": {
  "accessLevel": "Low",
  "actionMode": "Review"
}
```

**c. Add the Sev2 route** — `sre-infra/automations/incident-filters/azmon-sev2.yaml`:

```yaml
metadata:
  name: azmon-sev2
spec:
  incidentPlatform: AzMonitor
  isEnabled: true
  priorities:
  - Sev2
  - Sev3
  handlingAgent: alert-investigator
  agentMode: Review
  deepInvestigationEnabled: false
  maxAutomatedInvestigationAttempts: 2
```

`agentMode` is **not optional here**. `apply-extras.sh` forwards the incident-filter spec
verbatim (`props=$(echo "$spec" | jq -c '. + {incidentPlatform, handlingAgent, isEnabled: true}')`)
and the service default is autonomous. Omitted means it acts without asking.

Repeat this step for any other filter you add, including future narrow ones.

**d. Edit the investigator instructions** — `sre-infra/config/subagents/alert-investigator.instructions.md`.
The shipped version talks about a generic web app. Replace it with what your RGs actually
contain: which resource types live where, which alerts are routine, which are never routine.
The first draft can be a paragraph; week 3 makes it real.

**e. Skim the hooks** — `sre-infra/config/hooks/*.yaml`. Both match on tool name, not resource,
so `deny-prod-deletes` only bites resources whose name contains `prod` or `prd`. If your prod
resources are not named that way, widen the prompt text. This is the only layer that holds
when something runs autonomously.

**f. Trim the shipped skill to the connectors you actually enabled** —
`sre-infra/config/skills/investigate-azure-alerts.md` opens with:

```
2. Query Application Insights for exceptions and failed requests in the same time window
3. Check Log Analytics for correlated error logs
```

and `investigate-azure-alerts.yaml` lists `QueryAppInsightsUsingAppId` under `spec.tools`. With
`appInsightsId` blank there is no App Insights connector, so step 2 is a dead end on **every**
investigation and you pay for it each time. Delete the step and the tool entry; keep the metrics
and Log Analytics steps. Do the same for anything else the skill names that you did not wire up.

This is the only skill edit that belongs before week 3. It removes a known-impossible step rather
than guessing at a procedure.

**g. Prune the config folder for infrastructure-only** — the recipe ships application material you
do not need, and part of it the agent will act on. Verdict per path:

| Path | Verdict | Why |
|---|---|---|
| `config/skills/investigate-azure-alerts.*` | keep, edit in f | the core procedure |
| `config/subagents/alert-investigator.*` | keep, edit | `handlingAgent` for every plan; drop `QueryAppInsightsUsingAppId` from its `tools` |
| `config/common-prompts/*.yaml` | keep | standing safety and investigation guidance |
| `config/hooks/*.yaml` | keep | the only guard that survives autonomy |
| `config/skills/triage-app-errors.*` | **delete** | App-only: exception grouping, stack traces, deployment correlation |
| `config/repos/github-repo.yaml` | **delete** | `url: "{{githubRepo}}"`; empty URLs are filtered out by `apply-extras.sh`, so it is inert either way |
| `config/github-domains/github-com.yaml` | **delete** | skipped at deploy when `authType: GitHubApp` has no `clientId` |
| `config/subagents/remediation-advisor.*` | **delete, or make read-only** | nothing routes to it (`handoffs: []`, both plans use `alert-investigator`), and it holds `RunAzCliWriteCommands` plus `allowedSkills: [triage-app-errors]` — with `accessLevel: Low` that is the blocked-proposal loop from [§4](#when-a-proposal-can-never-be-executed) |

Two references break if you delete a file without editing its holder:

```yaml
# remediation-advisor.yaml
allowedSkills:
- triage-app-errors     # dies with the skill

# alert-investigator.yaml
allowedSkills:
- investigate-azure-alerts   # keep in sync with the skills you keep
```

**`expected-config.json` must change in the same commit.** It lists the App Insights connector and
`triage-app-errors`, so `verify-agent.sh --expected` otherwise reports FAIL for items you removed
on purpose, and your §3.6 gate becomes noise you learn to ignore.

Ready-made files for all of this: [`runbooks/infra-agent-config/`](../infra-agent-config/README.md)
in this fork — the rewritten skill, both subagents, `azmon-sev2.yaml`, the pruned
`expected-config.json`, and a delete list. Copy it over the generated directory as its README
describes, or treat its table as the diff to apply by hand.

### 3.5 Deploy

```bash
./bin/diff-agent.sh <sub-id> rg-sre-infra sre-infra sre-infra/   # preview (exit 2 = will create)
./bin/deploy.sh sre-infra/                                        # ~3 min
```

Data-plane items (hooks, incident platform, scheduled tasks, plans) need a token:

```bash
az login --scope "https://azuresre.dev/.default"
```

Without it, `deploy.sh` prints `⚠ skipped (no data-plane token)` for those items and names
them. In Cloud Shell the core deployment works on built-in auth, the rest does not.

### 3.6 Verify all four halves

```bash
# 1. Config landed (connectors, skills, subagents, plans, tasks) — exits non-zero on failure
./bin/verify-agent.sh <sub-id> rg-sre-infra sre-infra --expected sre-infra/

# 2. RBAC actually landed on each RG
az sre managed-resource list -g rg-sre-infra --agent-name sre-infra -o table

# 3. Plans are on, with the modes you intended
az sre response-plan list -g rg-sre-infra --agent-name sre-infra -o table

# 4. Workspace grant — only needed if the LAW's RG is not in targetRGs
az role assignment list --scope <workspace-resource-id> -o table
```

"Connected" in the portal only means the connector was saved. A Log Analytics connector
queries with the agent's identity, and shows `Connected` while every query fails with a
permission error if the grant is missing. `verify-agent.sh` and a manual test query are the
real check.

If `verify-agent.sh` fails on an item you deliberately removed — `app-insights`,
`triage-app-errors` — your `expected-config.json` is still upstream's. Edit it to match the
pruned config (§3.4 g); the expected file is the definition of "deployed correctly" for this
deployment, not a copy of what the recipe shipped.

### 3.7 Smoke test: fire one synthetic alert

Do not wait for a real incident to find out the pipeline is miswired.

1. Portal → Monitor → **Action groups** → the group wired to the agent → **Test**. This sends
   a synthetic notification through the same path a real alert takes.
2. Portal → [sre.azure.com](https://sre.azure.com) → your agent → **Operations hub**. Confirm
   an incident appears and a thread opens.
3. Fallback if the action-group test is unavailable: create a throwaway metric alert on a
   scratch resource in one target RG, let it fire, then delete the rule.

```bash
# fallback sketch — scratch storage account, CPU-free metric that will breach immediately
az monitor metrics alert create -n test-sre-agent -g rg-sre-infra \
  --scopes <scratch-resource-id> \
  --condition "count > 0" --window-size 1m --evaluation-frequency 1m \
  --action <action-group-id>
```

Acceptance for day 0: one thread exists, it named the right resource, and its proposed action
(if any) did not execute under `actionMode: Review`.

---

## 4. The four knobs that control behaviour

Easy to conflate. They are not interchangeable.

| Knob | Where | Values | Effect |
|---|---|---|---|
| **Scope** | `agent.json` → `identity.targetResourceGroups` | list of RG names | What the agent may read at all |
| **`accessLevel`** | `agent.json` → `access.accessLevel` | `Low`, `High` | RBAC depth. `Low` = Reader + Log Analytics Reader per RG. `High` = + Contributor |
| **`actionMode`** | `agent.json` → `access.actionMode` (Bicep `actionMode` → `actionConfiguration.mode`) | `Review`, `Automatic` | Agent-wide default for writes |
| **`agentMode`** | per response plan / scheduled task / HTTP trigger | `autonomous`, `review`, `readonly` | Per-route override of the above |
| **Hooks** | `config/hooks/*.yaml` | `PreToolUse`, `PostToolUse` | Hard allow/deny/ask, independent of all of the above |

Review versus autonomous, at the level that matters:

|  | Review | Autonomous |
|---|---|---|
| Investigation (logs, metrics, ARM reads) | full | full |
| Mutating action (restart, scale, delete, setting change) | proposed, waits for approval | executed |
| Thread output | diagnosis, ranked hypotheses, proposed fix, verification step | diagnosis, what it did, result |

Investigation quality does not change. Only the write is gated.

### Autonomous is not write access

The mode decides whether the agent asks. `accessLevel` decides whether the write is possible at
all. Both have to say yes before a resource changes:

| | `Review` | `Autonomous` |
|---|---|---|
| **`Low`** | Investigates, proposes. Read-only either way | Investigates, tries to act, the ARM call fails on permissions. Safe, wasteful |
| **`High`** | Investigates, proposes, waits for approval per action | Investigates, then mutates. Only the hooks stop it |

This is why the recipe can set `azmon-sev01` to `Autonomous` while shipping
`"accessLevel": "Low"`. Sev0/1 incidents get investigated with no human step; any remediation it
settles on is blocked by RBAC, not by a prompt.

Order of hardness, hardest first:

1. `accessLevel: Low` — Contributor is not granted by the deployment, so no write path is created. Read the caveat below.
2. Hooks — `deny-prod-deletes` and `require-approval-for-restarts` fire even in autonomous mode
3. `Review` — stops the action earlier but is a prompt-level gate, the softest of the three

`accessLevel` is a **template input, not an enforcement boundary.** It describes what this
`deploy.sh` run created. If someone adds Contributor on a single resource with
`az role assignment create --scope <resource>`, the agent can write there while `accessLevel`
still reads `Low`, and nothing in the config reveals it. The real boundary is the role
assignments as they exist in Azure (`az role assignment list --scope ...`), and the config only
tells you what the deployment put there. If you make an out-of-band grant, write it down next to
the deploy, ideally in the CI job so it is visible to whoever reads the config next.

Also note what `High` grants: Contributor on each target RG, which includes delete on most
resource types. The hooks match on tool name and resource name, so a resource not named `prod` or
`prd` is not covered by `deny-prod-deletes`.

### Gotchas worth knowing on day 0

| Gotcha | Detail |
|---|---|
| **Omitted `agentMode` on an incident filter = autonomous** | `apply-extras.sh` sends the filter spec verbatim; no default is injected. The service default is autonomous. |
| **Omitted `agentMode` on a scheduled task = Review in this toolchain** | `apply-extras.sh` normalizes `agentMode: (.mode // .agentMode // "Review")`, so the template path is safe. The `az sre automation scheduled-task` CLI defaults to autonomous for the same field. Same word, opposite defaults, depending on path. |
| **The recipe's `daily-health-check.yaml` uses `mode:`, not `agentMode:`** | That is the field the normalizer reads first. Keep `mode:` if you edit it. |
| **Plan-level autonomy beats agent-level** | `azmon-sev01` is `agentMode: Autonomous` even though `actionMode` is `Review`. That is intentional and is what makes the recipe useful. |
| **`Review` mode still proposes** | A proposal it has no permission to execute is generated, shown, and then fails on approval. Wastes active-flow AAUs on every occurrence of the alert — see [when a proposal can never be executed](#when-a-proposal-can-never-be-executed) |
| **`accessLevel: Low` grants Log Analytics Reader even when you have no workspace** | Harmless, but it is a real role assignment on every target RG. |

### When a proposal can never be executed

In `Review` the agent still does the full investigation and then emits the action it wants to
take, as a concrete tool call waiting for approval. Producing that proposal is model work, billed
as active flow. With no Contributor behind it, the proposal is a dead end:

1. the diagnosis is right, the proposed fix is right
2. you approve it
3. the ARM call returns `AuthorizationFailed`
4. the agent spends more tokens explaining the failure or trying a workaround
5. tomorrow the same alert fires and step 1 begins again

The example that shows up most often is a disk-full alert on a VM whose fix is a storage change.
`Low` can neither do it nor clear the alert, so every firing pays for the same investigation and
the same unexecutable proposal. The real cost is not the AAUs, it is that you stop reading the
threads.

Two exits, and they are not equivalent:

| Exit | How | Cost |
|---|---|---|
| Grant write on that one scope | `az role assignment create --role Contributor --scope <that-one-resource>` | Narrow, but it is now a real write path despite `accessLevel: Low` — document it beside the deploy |
| Stop it proposing | Edit the skill or subagent instructions: investigate read-only, report findings, escalate, do not propose remediation that needs write access. Or put the same text in the response plan's `--instructions` | No new permissions. The agent still investigates, so you keep the diagnosis |

There is no `propose: false` setting; the instruction text is the mechanism. The shape to copy is
`labs/zava-aks-postgres/sre-config/skills/general-triage.md`, whose catch-all route says
"investigate thoroughly and PROPOSE actions for human approval — do not autonomously change
resources beyond read-only/safe inspection."

Prefer the second exit by default. A proposal you cannot execute is worth less than a runbook
step you can, and the agent's diagnosis is the part that is hard to replace.

---

## 5. Weeks 1-2: shadow mode scorecard

Leave everything in Review. `daily-health-check` (`0 8 * * *`, `mode: Review`) gives you one
thread a day with no configuration.

**This window is classification, not authoring.** You write one file that is not a skill — the
log below. Skill and knowledge text is week 3's work, driven by what the log accumulates. A skill
you rewrite after one occurrence is a guess about a problem you have seen once, and the shipped
text is a reasonable default already.

The only skill edit that belongs here is the day-0 trim in
[section 3.4](#34-the-edits-to-make-before-deploying) step f, which removes a step you know cannot
run.

### Classify every thread into one of six gaps

| Gap | What it looks like | Fix | Where | When |
|---|---|---|---|---|
| **Evidence missing** | it looked in the wrong place, or the logs are not being collected | Diagnostic settings / VM Insights / DCR on the resource | Azure, not the agent | Immediately — this blocks every future investigation |
| **Context missing** | it did not know that this alert is routine during a deploy | Knowledge file | `data/knowledge/` | Week 3 |
| **Procedure wrong** | it runs the same useless step every time | Skill | `config/skills/` | Week 3, and only after 2 occurrences |
| **Routing wrong** | right diagnosis, wrong subagent or wrong severity | Response plan filter or `--instructions` | `automations/incident-filters/` | Immediately — it misfires every time |
| **Permission blocked** | proposes an action it cannot execute | Scope-level Contributor, or stop proposing | RBAC / instructions | Immediately — it is a loop, see [§4](#when-a-proposal-can-never-be-executed) |
| **Noise** | nothing was actually wrong | Your alert rule | Azure Monitor | Immediately, and never by teaching the agent to ignore it |

Four of the six are config or platform corrections with immediate payoff. Only *procedure wrong*
waits for week 3.

### Keep four measurements on the table

| # | Question | Where to read it | What it changes |
|---|---|---|---|
| 1 | Does its root cause match yours? | thread diagnosis vs your own read | the classification above |
| 2 | Incidents per day, and how many were noise? | Operations hub incident list | **your alert rules**, or `title-not-contains` on the plan |
| 3 | One root cause, one thread — or seven? | thread count per alert storm | `mergeEnabled` + `mergeWindowHours` on the plan |
| 4 | Does it keep proposing something RBAC blocks? | repeated permission failures in threads | scope-level Contributor, or stop the proposal |

Also count **scope misses**: incidents whose resource lives outside `targetRGs`. They arrive
normally, then the investigation comes back thin or empty because it cannot read the resource.
Fix the RG list, not the skill. Symptom list in [section 10](#10-troubleshooting).

### The log is the deliverable

One file, one row per non-trivial incident. Fifteen rows across two weeks is a good haul and
enough to author three real skills.

| Alert + resource | Agent's root cause | Your root cause | Where it diverged | Gap type |
|---|---|---|---|---|
| `disk-percent high` / `vm-db-01` | log volume spike | runaway log rotation | step 4, metrics only | procedure wrong |
| `AppServiceHealthCheckFailed` / `app-checkout` | cold start | cert expiry ignored | step 1, no evidence | evidence missing |

Skip trivial incidents. The "where it diverged" column is what makes week 3 cheap: it points at
evidence versus context versus procedure, which is the difference between a platform ticket and a
runbook entry.

### Weekly ritual, about 30 minutes

1. Read every Sev0–2 thread and a random five of the rest.
2. Classify each one. Act only on the *immediately* rows that week.
3. Let the *week 3* rows pile up untouched. Do not start editing skills.

### Exit criteria for leaving shadow mode

- every thread in the last week classified, nothing left "unclear"
- no open permission loops
- no unclassified scope misses
- three or more gaps with two occurrences each — that is your week-3 authoring list, in priority
  order

If you cannot fill three gaps, the window is not finished, or the workspace has no useful
telemetry and [§6](#6-week-3-fix-the-evidence-not-the-prompt) is where to start instead.

Keep a running file of concrete failures, with the thread linked. That file is the input to
week 3 and the only artifact that makes the month worthwhile.

Cost signals to watch in the same window: AAU consumption (portal → consumption threads) and
how many threads arrived with no useful evidence. Those are the two shapes of waste. Push
notifications and batch processing are cheaper than polling; a scheduled task that re-reads
the same dashboard hourly is the classic offender.

Do not promote anything in this window, even after a good week. Two weeks of consistent
behaviour on one route is the bar, not two good days.

---

## 6. Week 3: fix the evidence, not the prompt

A recipe is five dimensions: incident platform, connectors, skills, knowledge, response plan
(per `CONTRIBUTING.md`). The templates ship the first, second and fifth. Skills and knowledge
are yours, and they are where the remaining quality is.

**Input is the classified log from [§5](#5-weeks-1-2-shadow-mode-scorecard).** Author only the gaps
that reached two occurrences, in the order they accumulated. Anything you close during weeks 1-2
should already be fixed — if you are still fixing evidence or routing problems now, you are late.

Write them in this order:

1. **Knowledge** (`data/knowledge/*.md`) — the runbooks a new on-call engineer would read on
   day one. Naming conventions, what each RG is for, which alerts are expected during
   deployments, what normal looks like. This is context the agent cannot infer from telemetry.
2. **Infra skills** (`config/skills/<name>.md`) — playbooks for the failure modes you
   actually saw in weeks 1-2. One skill per recurring scenario, not one skill for "Azure".
3. **Investigator instructions** — rewrite `alert-investigator.instructions.md` against the
   real resource inventory now that you know what it was confused by.

Wiring a knowledge file is a copy plus a redeploy, or an add onto a live agent:

```bash
./bin/add-recipe.sh --recipe <recipe-name> --agent-dir sre-infra/   # non-destructive merge
```

`add-recipe.sh` skips connectors that already exist and values already configured, so it can
pull in a trigger or platform piece later without clobbering what you tuned.

---

## 7. Week 4+: promote one route at a time

Never flip the agent. Flip one plan.

Prerequisites for promotion:

- the alert has **one** known failure mode and **one** known fix
- the fix has been correct on every occurrence for two weeks
- the fix is reversible, or the hook layer covers the irreversible part
- you can name the rollback

Procedure:

```bash
# 1. capture current state first (so rollback is a diff, not a memory)
./bin/export-agent.sh -s <sub-id> -g rg-sre-infra -n sre-infra -o tuned-before/

# 2. promote exactly one plan
az sre response-plan update -g rg-sre-infra --agent-name sre-infra \
  -n azmon-sev2 --mode autonomous

# 3. or in code: agentMode: Autonomous in that one yaml, then ./bin/deploy.sh sre-infra/

# 4. watch that route for a week before touching the next one

# 5. rollback
az sre response-plan update -g rg-sre-infra --agent-name sre-infra \
  -n azmon-sev2 --mode review
```

The shape to copy is `labs/zava-aks-postgres/AGENTS.md`: three narrow, purpose-built routes
autonomous because each has one known failure and one known fix, plus a catch-all route in
Review that handles everything else. Filters stay mutually exclusive so two plans never match
the same incident.

Keep the hooks unchanged through all of this. They are what makes a bad autonomous decision
survivable.

---

## 8. Steady state: config as code, budget, churn

Portal edits are ephemeral. They live in one agent and vanish when it is recreated. Once the
agent is tuned, the repo is the source of truth and the portal is a viewer.

```bash
# portal/CLI tuning → config dir
./bin/export-agent.sh -s <sub-id> -g rg-sre-infra -n sre-infra -o tuned/ \
  --set agentName=sre-infra --set resourceGroup=rg-sre-infra

# drift check: 0 = matches, 1 = differs, 2 = agent does not exist
./bin/diff-agent.sh <sub-id> rg-sre-infra sre-infra tuned/
```

`diff-agent.sh` returning 1 is your review gate. Wire `examples/ci-cd/github-actions-deploy.yml`
so a push to `tuned/` is the only way the agent changes, and a diff is readable before merge.

Recurring maintenance:

| Cadence | Task |
|---|---|
| On RG change | add to `targetRGs` in `agent.json`, redeploy, re-run `verify-agent.sh` |
| Monthly | review AAU consumption against `monthlyAgentUnitLimit`; review incident count per route |
| Monthly | read the week's proposed-but-rejected fixes; either grant or suppress |
| Quarterly | re-check `upgradeChannel`, region support, and whether any promoted route should go back to Review |
| On recipe upstream change | `git log` on `sreagent-templates`, then `diff-agent.sh` before deploying |

---

## 9. IaC posture: what Bicep owns and what it doesn't

`deploy.sh` is not one declarative deployment. It is two mechanisms in sequence: an ARM/Bicep
deployment, then a data-plane reconciliation script (`apply-extras.sh`). Knowing which piece is
which decides what you get for free (drift detection, `what-if`) and what you don't.

### Owned by ARM: real drift detection, `what-if`, no script

| Resource / property | Where |
|---|---|
| `Microsoft.App/agents@2025-05-01-preview`, incl. `knowledgeGraphConfiguration.managedResources` (the RG scope), `actionConfiguration.accessLevel`/`.mode`, `logConfiguration`, `monthlyAgentUnitLimit`, `upgradeChannel`, `defaultModel`, `vnetConfiguration`, `sandboxConfiguration.egress` | `bicep/agent-core.bicep` |
| `Microsoft.App/agents/connectors@2025-05-01-preview` — the **only** registered sub-resource type | `bicep/agent-extensions.bicep:150` |
| Per-RG role assignments (Reader + Log Analytics Reader, + Contributor when `High`), both identities | `bicep/role-assignments-target.bicep` |
| UAMI, App Insights, Log Analytics, Logic App webhook bridge | `bicep/main.bicep:245` |
| Incident platform (`incidentManagementConfiguration`) — ARM `PATCH` on the agent, so declarative-able even though `main.bicep` doesn't surface it | `bicep/apply-extras.sh:291` |

### Not owned by ARM: data-plane only

`agent-extensions.bicep` accepts params for `skills`, `subagents`, `tools`, `scheduledTasks`,
`incidentFilters`, `hooks`, `commonPrompts`, `pluginConfigs` and deploys **none** of them. Two are
handed straight back out of the module:

```bicep
output pendingHooks         array = allHooks
output pendingPluginConfigs array = pluginConfigs
```

The file's own header says why: only sub-resource types currently registered with the regional
SRE Agent ARM RP are deployed there. Everything else is a data-plane `PUT` to
`$AGENT_ENDPOINT/api/v2/extendedAgent/...`, covering response plans, scheduled tasks, skills,
subagents, tools, hooks, common prompts, plugin configs, tool permissions, GitHub domains, HTTP
triggers, repos and knowledge.

So the things this runbook spends weeks 3 and 4 tuning — skills, knowledge, response plans,
hooks — are exactly the objects Bicep cannot see. That is why §8 leans on `export-agent.sh` +
`diff-agent.sh` rather than `what-if`.

Two traps for anyone reading that script:

- `arm_put_subresource()` is dead code: defined at `apply-extras.sh:94`, zero call sites. The
  header comment claiming incident filters, scheduled tasks and common prompts go through the
  management plane is stale. MCP connectors (`:939`) are the only remaining ARM `PUT` there.
- The Terraform backend has the same split. `terraform/main.tf` models `azapi_resource.sre_agent`
  and `azapi_resource.connector` and nothing else, and `deploy-tf.sh:175` still shells out to
  `apply-extras.sh`. Switching backend does not close the gap.

### Three ways to close it

| Approach | How declarative | Tradeoff |
|---|---|---|
| `Microsoft.Resources/deploymentScripts` in Bicep | Declarative invocation, imperative payload: a script resource carries your JSON, `forceUpdateTag: sha256(...)` re-runs it only when content changes | Container + storage account in the RG per run, 2-5 min, no drift detection, `cleanupPreference` caveats |
| Terraform `azapi_data_plane_resource` (azapi >= 2.0, already pinned in `versions.tf`) | Fully: one resource per skill/plan/hook, with plan, apply, drift and destroy | You own preview API shapes; `main.tf` covers two resources today, so this is real work |
| Script + git as source of truth (current design) | Input is declarative, mechanism is not | No state file; drift is caught by `diff-agent.sh` in CI instead of by a plan |

### Recommendation for this deployment

Keep the split. Bicep owns the resource, connectors and RBAC; `apply-extras.sh` stays the config
reconciler; `diff-agent.sh` is the gate that makes the input declarative even though the
mechanism isn't. That is the shape the templates are built for and it costs nothing extra.

Move to `azapi_data_plane_resource` only if you need per-object state — compliance asking "who
changed this response plan and when", or wanting a pending plan change visible in `terraform plan`
before merge. For a dozen config objects that change rarely, the script plus a diff gate wins.

Revisit quarterly: "currently registered" implies the ARM surface is growing, and the day
`skills` or `incidentFilters` get sub-resource types they move into `agent-extensions.bicep` with
no change to your config layout.

---

## 10. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `⚠ skipped (no data-plane token)` during deploy | no `azuresre.dev` scope | `az login --scope "https://azuresre.dev/.default"`, redeploy |
| Connector shows Connected, queries fail | connector authenticated but RBAC grant missing; wrong identity (system vs user-assigned) | check `az sre managed-resource list`; connector defaults to the **system-assigned** identity unless `--identity` is passed |
| Incident arrives, investigation comes back thin, and it cannot read the resource | the resource's RG is not in `targetRGs`. Alerts are not scope-limited; reach is | add the RG, redeploy, confirm with `az sre managed-resource list` |
| Connector works, but the workspace is in another subscription | template builds every RG ID against one subscription | manual `az role assignment create` on the workspace, or Lighthouse for another tenant |
| No incidents in the portal | action group not wired, incident platform not applied (data-plane skipped), or severity outside every plan | check the platform entry, then the plan priorities |
| Incidents arrive, investigation is shallow | no LOG connector or workspace has no infra logs | set `lawId`, verify with a manual KQL query in the portal |
| Agent keeps proposing a fix it cannot make | `accessLevel: Low` blocks the write | grant Contributor on that scope, or remove the proposal from the skill |
| Something executed that should not have | a plan without `agentMode`, or a scheduled task created via CLI (autonomous default) | set `agentMode: Review` explicitly; hooks only cover what they match |
| Nothing fires on a plan you added | `apply-extras.sh` ran before the plan existed, or YAML key mismatch (`mode` vs `agentMode` for tasks) | redeploy; `az sre response-plan list -o table` |
| Verification fails on an item you never configured | `expected-config.json` lists it | expected file is per-recipe; update it or accept the FAIL |

---

## 11. Reference

### Command cheat sheet

```bash
# generate / deploy / verify
./bin/new-agent.sh --recipe azmon-lawappinsights --non-interactive -o dir/ --set k=v
./bin/deploy.sh dir/ [--dry-run|--what-if|--force]
./bin/deploy-tf.sh dir/            # Terraform backend, same config dir
./bin/verify-agent.sh <sub> <rg> <agent> --expected dir/
./bin/diff-agent.sh  <sub> <rg> <agent> dir/
./bin/export-agent.sh -s <sub> -g <rg> -n <agent> -o dir/ --set k=v
./bin/add-recipe.sh --recipe <name> --agent-dir dir/

# scope and identity
az sre managed-resource list   -g <rg> --agent-name <agent>
az sre managed-resource grant  -g <rg> --agent-name <agent> \
  --target-subscription <sub> --target-rg <rg>       # omit --target-rg for whole subscription
az sre managed-resource revoke -g <rg> --agent-name <agent> --target-subscription <sub> --target-rg <rg>

# response plans (incident filters)
az sre response-plan list   -g <rg> --agent-name <agent> -o table
az sre response-plan create -g <rg> --agent-name <agent> -n <name> --platform AzMonitor \
  --subagent alert-investigator --priority Sev2 Sev3 --mode review \
  --merge-enabled true --merge-window-hours 1 --max-investigation-attempts 2
az sre response-plan update -g <rg> --agent-name <agent> -n <name> --mode autonomous
#   other filters: --title-contains, --title-not-contains, --target-resource-type,
#   --target-resource, --incident-type, --alert-id, --instructions

# agent-level
az sre agent show   -g <rg> --name <agent> -o table
az sre agent update -g <rg> --name <agent> \
  --incident-management-configuration '{type:AzMonitor,connection-name:azmonitor}'
az sre access list
```

A list flag replaces the whole list. Passing an empty value (`--title-contains=""`) removes a
criterion. Omitting `--mode` on `response-plan create` gives you autonomous.

### Links

Recipe and templates:

- [sreagent-templates README](https://github.com/microsoft/sre-agent/blob/main/sreagent-templates/README.md) — backends, clone, CI/CD
- [azmon-lawappinsights recipe](https://github.com/microsoft/sre-agent/tree/main/sreagent-templates/recipes/azmon-lawappinsights)
- [CONTRIBUTING.md — recipe dimensions](https://github.com/microsoft/sre-agent/blob/main/sreagent-templates/CONTRIBUTING.md)
- [bicep/role-assignments-target.bicep](https://github.com/microsoft/sre-agent/blob/main/sreagent-templates/bicep/role-assignments-target.bicep) — the exact per-RG roles
- [bicep/apply-extras.sh](https://github.com/microsoft/sre-agent/blob/main/sreagent-templates/bicep/apply-extras.sh) — data-plane normalization and defaults
- [examples/ci-cd](https://github.com/microsoft/sre-agent/tree/main/sreagent-templates/examples/ci-cd)
- [bin/](https://github.com/microsoft/sre-agent/tree/main/sreagent-templates/bin) — deploy, diff, export, verify
- [supported-regions.json](https://github.com/microsoft/sre-agent/blob/main/sreagent-templates/supported-regions.json)

IaC:

- [bicep/agent-core.bicep](https://github.com/microsoft/sre-agent/blob/main/sreagent-templates/bicep/agent-core.bicep) — the ARM-modeled agent resource
- [bicep/agent-extensions.bicep](https://github.com/microsoft/sre-agent/blob/main/sreagent-templates/bicep/agent-extensions.bicep) — connectors only, plus the deferred `pendingHooks` outputs
- [terraform/main.tf](https://github.com/microsoft/sre-agent/blob/main/sreagent-templates/terraform/main.tf) — same surface, azapi
- [azapi_data_plane_resource](https://registry.terraform.io/providers/Azure/azapi/latest/docs/resources/data_plane_resource) — the declarative data-plane option in §9
- [deploymentScripts](https://learn.microsoft.com/azure/azure-resource-manager/templates/deployment-script-template) — the Bicep option in §9
- [`Microsoft.App/agents` ARM reference](https://learn.microsoft.com/azure/templates/microsoft.app/agents)

CLI:

- [CLI quickstart](https://github.com/microsoft/sre-agent/blob/main/cli/README.md) — create, grant, monitor, skills, plans
- [CLI command reference](https://github.com/microsoft/sre-agent/blob/main/cli/command-reference.md) — every flag, including `--mode` defaults
- [portal/CLI handoff](https://github.com/microsoft/sre-agent/blob/main/cli/portal-cli-handoff.md) — same task, both surfaces
- [CLI operations](https://github.com/microsoft/sre-agent/blob/main/cli/operations.md) — identity selection, PowerShell quoting

Labs worth reading:

- [zava-aks-postgres](https://github.com/microsoft/sre-agent/blob/main/labs/zava-aks-postgres/AGENTS.md) — route-per-scenario autonomy, the pattern for section 7
- [caldova-retail-ops](https://github.com/microsoft/sre-agent/tree/main/labs/caldova-retail-ops) — subscription-scope RBAC as Bicep, Review-mode infrastructure agent
- [deployment-compliance](https://github.com/microsoft/sre-agent/tree/main/labs/deployment-compliance) — hooks and scheduled-task YAML in a full lab

Docs and background:

- [Create and set up Azure SRE Agent](https://learn.microsoft.com/azure/sre-agent/create-and-set-up) — prerequisites
- [Supported regions](https://learn.microsoft.com/azure/sre-agent/supported-regions)
- [Product docs](https://aka.ms/sreagent/newdocs) · [Portal](https://sre.azure.com) · [Pricing](https://aka.ms/sreagent/pricing)
- [Azure Monitor in SRE Agent: autonomous alert investigation and merging](https://techcommunity.microsoft.com/blog/appsonazureblog/azure-monitor-in-azure-sre-agent-autonomous-alert-investigation-and-intelligent-/4509069) — response plans, merging, auto-resolve trade-offs
- [Agent hooks: production-grade governance](https://aka.ms/sreagent/blogs/agenthooks) — the layer that survives autonomy
- [3 ways to get more from SRE Agent](https://techcommunity.microsoft.com/blog/appsonazureblog/3-ways-to-get-more-from-azure-sre-agent/4508993) — cost shape
- [Deep context](https://aka.ms/sreagent/blogs/deepcontextblog) — memory and background intelligence
- [Log Analytics and App Insights connectors](https://techcommunity.microsoft.com/blog/appsonazureblog/new-in-azure-sre-agent-log-analytics-and-application-insights-connectors/4509649)
- [Managing multi-tenant resources with Lighthouse](https://techcommunity.microsoft.com/blog/appsonazureblog/managing-multi%E2%80%91tenant-azure-resource-with-sre-agent-and-lighthouse/4511789) — if the target RGs span tenants
- [Official plugins repo](https://github.com/Azure/sre-agent-plugins)

---

## Appendix: day 0 checklist

Copy this into the tracking issue.

- [ ] Decisions in [section 2](#2-decisions-to-make-before-day-0) filled in
- [ ] `az` 2.75.0+, `sre` extension installed
- [ ] Owner, or Contributor + User Access Administrator, on the agent RG and every target RG
- [ ] Config generated with `new-agent.sh`
- [ ] `monthlyAgentUnitLimit` lowered in `agent.json`
- [ ] `accessLevel: Low`, `actionMode: Review` confirmed
- [ ] `azmon-sev2.yaml` added with explicit `agentMode: Review`
- [ ] `alert-investigator.instructions.md` edited for real infrastructure
- [ ] Hooks reviewed against actual prod naming convention
- [ ] `az login --scope "https://azuresre.dev/.default"`
- [ ] `diff-agent.sh` previewed, `deploy.sh` run
- [ ] Scope list built: monitored RGs, workspace RG or an out-of-band Log Analytics Reader grant
- [ ] `verify-agent.sh --expected` passes
- [ ] `managed-resource list` shows every target RG
- [ ] `response-plan list` shows intended modes
- [ ] Synthetic alert fired, one thread observed end to end
- [ ] Scorecard file created for weeks 1-2
- [ ] Config committed to git
