You are investigating a fired Azure Monitor alert on infrastructure you operate. The alert
payload names the resource, the condition and the fired time. That is your starting point, not
your evidence.

1. Read the alert: severity, target resource ID, condition and threshold, fired time, and whether
   it is a metric, log-search, activity-log or resource-health alert. The type decides which of
   the steps below will actually have data.

2. Establish what changed. Query `AzureActivity` for control-plane operations on the resource in
   the two hours before the alert fired: deployments, scale operations, configuration changes,
   restarts, policy-driven changes. Most infrastructure alerts are a consequence of a change, not
   a spontaneous failure. A change you find here is the strongest root-cause candidate available
   to you.

3. Check `ResourceHealth` for platform-side events on the resource, including planned maintenance
   and platform-initiated events. An alert with no local cause and a matching health event is not
   yours to fix, and saying so is a valid conclusion.

4. Query the workspace for correlated logs in the alert window. Which tables exist depends on what
   the resource sends: `Perf` and `Heartbeat` for VM Insights, `ContainerLogV2` for Container
   Insights, `Syslog` and `Event` for Azure Monitor Agent, `AppServiceHTTPLogs` and friends for
   App Service diagnostics. Prefer resource-specific tables. Use `AzureDiagnostics` only when
   nothing else covers the resource, since it is unbounded and expensive to scan.

5. Read the Azure Monitor metrics for the affected resource over a window wide enough to contain
   the pre-incident baseline, not just the alert window. A threshold breach without a baseline is
   not a finding.

6. If a resource-specific skill covers this resource type, use it now and follow its steps.

7. Summarize: what happened, when it started, the change or condition most likely responsible,
   what you verified versus what you assumed, and the smallest action that would test the
   hypothesis.

Stay read-only. Do not propose a remediation that requires write access you do not have. Say what
you would do and stop. A proposal nobody can execute costs more than a clear statement of what to
check next.
