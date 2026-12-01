# Week N scorecard

Copy once per week, name it for the week, fill it on the same weekday each time:

```bash
cp week-scorecard.md week-1.md   # runbook §5, weeks 1-2
```

Keep it short. Numbers you cannot defend are worse than blanks. The deliverable of the window is
the [incident log](incident-log.md), not this file — this is the summary you read before deciding
to leave shadow mode.

Week of: `____-__-__` to `____-__-__`

## 1. Volume

| Metric | This week | Last week |
|---|---|---|
| Incidents total |  |  |
| Sev0-1 |  |  |
| Sev2-3 |  |  |
| Sev4+ |  |  |
| Threads read in full |  |  |
| Rows added to the log |  |  |

## 2. Gap mix

Count from the log, this week only.

| Gap | Count | Of which fixed already | Still open |
|---|---|---|---|
| `evidence` |  |  |  |
| `context` |  |  |  |
| `procedure` |  |  |  |
| `routing` |  |  |  |
| `permission` |  |  |  |
| `noise` |  |  |  |
| `ok` |  |  |  |

## 3. The four questions

| # | Question | Answer | Evidence |
|---|---|---|---|
| 1 | Did its root cause match yours? | `__ / __ correct` |  |
| 2 | How much was noise? | `__ %` |  |
| 3 | One cause, one thread — or many? | worst: `__ threads` for `1` cause on `____` |  |
| 4 | Proposals it cannot execute? | `__` incidents |  |

Scope misses (incidents whose resource is outside `targetRGs`): `__`. Each one is an RG to add.

## 4. Fixes applied this week

Only the `immediately` rows belong here. Anything deferred is in section 5.

| Gap row | Fix | Where | Verified |
|---|---|---|---|
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

## 5. Deferred to week 3

Candidates, not commitments. A row needs a second occurrence before it is worth authoring.

| Gap | Occurrences so far | Proposed artifact | Knowledge or skill |
|---|---|---|---|
|  |  |  |  |
|  |  |  |  |

## 6. Cost

| Metric | This week | Note |
|---|---|---|
| AAU consumed |  | portal → consumption threads |
| Limit set (`monthlyAgentUnitLimit`) |  |  |
| Threads with no useful evidence |  | cheapest thing to fix first |

## 7. Telemetry gaps found in the infrastructure

Things to fix in Azure, not in the agent. This list usually matters more than anything else in
this file.

| Resource / RG | What is not collected | Consequence | Ticket |
|---|---|---|---|
|  |  |  |  |
|  |  |  |  |

## 8. Exit criteria

- [ ] every thread in this week classified, nothing left "unclear"
- [ ] no open permission loops
- [ ] no unclassified scope misses
- [ ] three or more gaps with two occurrences each, listed in
      [the log](incident-log.md#carried-into-week-3)

Decision after week 2 (runbook §5):

- [ ] **proceed to week 3** — criteria met, authoring plan exists
- [ ] **extend the window** — one week more, because: `________________`
- [ ] **stop and fix telemetry first** — the workspace has no usable data for the resources that
      actually alert; go to runbook [§6](../infra-alert-response.md#6-week-3-fix-the-evidence-not-the-prompt)
      and come back

## 9. Notes

Anything you learned that does not fit a column: an alert rule that should not exist, a resource
nobody remembers owning, a runbook that needs writing for humans rather than the agent.

