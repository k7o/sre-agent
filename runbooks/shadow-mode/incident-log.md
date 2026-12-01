# Shadow mode incident log

One row per non-trivial incident, filled in as you read threads. This file is the input to week 3
(runbook [§5](../infra-alert-response.md#5-weeks-1-2-shadow-mode-scorecard)).

Copy per deployment, keep it in the same repo as the agent config:

```bash
cp incident-log.md ../my-deployment-shadow-log.md
```

Rules that keep it useful:

- **Skip the trivial ones.** A clean 10-second investigation with the right answer needs no row.
  Fifteen rows across two weeks is a good haul.
- **Fill "my root cause" independently.** Read the thread, write your own conclusion first, then
  compare. Copying the agent's claim into both columns makes the log worthless.
- **"Where it diverged" points at a step, not a feeling.** `step 2, no activity log`, `step 4,
  queried AzureDiagnostics only`, `before step 1, scope miss`. Week 3 reads that column.
- **One gap type per row.** If there are two, log two rows or take the one that caused the failure.

## Gap types

| Type | Meaning | Where the fix goes | When |
|---|---|---|---|
| `evidence` | the data was not there, or it looked in the wrong table | Azure: diagnostic settings, DCR, VM Insights | immediately |
| `context` | the data was there but it did not know what is normal here | `data/knowledge/` | week 3 |
| `procedure` | it had the data and ran the wrong steps | `config/skills/` | week 3, after 2 occurrences |
| `routing` | right answer, wrong subagent or wrong severity | `automations/incident-filters/` | immediately |
| `permission` | it proposed something it cannot execute | RBAC scope grant, or instruction text | immediately |
| `noise` | nothing was actually wrong | your alert rule in Azure Monitor | immediately |
| `ok` | correct diagnosis, correct evidence, nothing to fix | nowhere | — |

When you cannot decide: ask whether a runbook written before the incident would have prevented it.
If yes, it is `context` or `procedure`. If no amount of prose would have helped because the data
was missing, it is `evidence`.

## Worked example

| Date | Sev | Alert | Resource | Agent root cause | My root cause | Where it diverged | Gap | Action taken | Week 3 candidate |
|---|---|---|---|---|---|---|---|---|---|
| 03-11 | 2 | `disk-percent high` | `vm-db-01` | log volume spike | log rotation stopped 4 days ago, no rotation timer | step 4, saw Perf only, never checked the guest | `procedure` | none yet | skill: linux-disk-pressure (2nd occurrence) |
| 03-12 | 2 | `AppServiceHealthCheckFailed` | `app-checkout` | cold start after scale-out | cert expiry in 6 days, health check uses HTTPS | step 1, no evidence gathered | `evidence` | enabled cert-expiry alert rule | no |

## Log

| Date | Sev | Alert | Resource | Agent root cause | My root cause | Where it diverged | Gap | Action taken | Week 3 candidate |
|---|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |

## Carried into week 3

Rows that reached two occurrences, in the order they accumulated. This table is the week-3
authoring plan; runbook [§6](../infra-alert-response.md#6-week-3-fix-the-evidence-not-the-prompt)
says which artifact each becomes.

| Gap | Occurrences | Artifact to write | Target |
|---|---|---|---|
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

## Excluded on purpose

Incidents you decided not to log, and why. Useful when someone asks in week 5 why an alert never
produced a runbook entry.

| Alert | Why excluded |
|---|---|
|  |  |
