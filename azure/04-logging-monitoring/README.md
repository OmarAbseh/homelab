# Visibility and Control - Rung D: Logging & Monitoring

## The idea
Previous rungs were about controlling who sees what and who has access to what.
This rung is the monitoring side: what actually happened.

## The pieces
- **Azure Monitor:** the umbrella where the monitoring happens and where we look through logs.
- **Log Analytics Workspace (LAW):** where everything is stored, a database holding all the logs and
  metrics piped in from every connected resource. It's necessary because this is what we run queries
  against to search and list those logs.
- **Diagnostic settings:** the pipeline between a resource and the workspace. It's what makes the logs
  and data move and get ingested into the workspace.
- **KQL:** the language we use to query those logs in Azure Monitor and Log Analytics.

## Metric vs log
- **Metric:** a measurement value with a timestamp, like `14:00 -> CPU 30%`.
- **Log:** a record of what happened, like someone trying to log in or access something.

KQL queries work on logs. Both metrics and logs matter for security: together they tell us what
happened, at what time, with what measurements.

## What I built
Created a new resource group just for the workspace, then the Log Analytics workspace inside it:

```bash
az monitor log-analytics workspace create -g Monitoring -n log-lab -l swedencentral
```

Set the ingestion quota to a 0.024 GB daily cap, because billing in Log Analytics is PerGB (you pay
per GB ingested), so the cap stops a forgotten workspace from quietly costing money:

```bash
az monitor log-analytics workspace update -g Monitoring --workspace-name log-lab --quota 0.024
```

Then I had to register the provider `Microsoft.Insights` by hand, because it wasn't auto-registered
the way the workspace provider (`Microsoft.OperationalInsights`) was:

```bash
az provider register --namespace Microsoft.Insights
```

## The pipe (diagnostic settings)
The diagnostic setting is the pipeline that moves a resource's logs into the workspace. I attached one
to the Key Vault so its `AuditEvent` logs flow into log-lab:

```bash
az monitor diagnostic-settings create \
  --resource <key-vault-resource-id> \
  -n kv-to-loglab \
  --workspace <log-lab-workspace-id> \
  --logs "[{category:AuditEvent,enabled:true}]"
```

Key points I learned:
- It's handled **per-resource**: I have to plug each resource I want logs from into the workspace
  individually, not by resource group or any other shortcut.
- There's **no backfill**: anything that happened before I plugged in the pipe was never collected
  and won't show up in the workspace.
- Nothing is collected unless you point it, which is why "enable logging" is control #1 in any
  security baseline.

## Firewall callback
I hit `ForbiddenByFirewall` blocks while working with the Key Vault, because of the
[03-key-vault](../03-key-vault/) firewall rules where I only put my local machine's IP on the allow
list and blocked everything else. I was running commands from Azure Cloud Shell, which uses an Azure
datacenter IP (different from mine), so the firewall blocked it. The portal worked because it came
from my whitelisted home IP. The lesson: RBAC answers "are you allowed?", the firewall answers "can
you even reach me?", and the firewall filters on **source IP**, not which tool you use.

## KQL query
```kusto
AzureDiagnostics
| where Category == 'AuditEvent'
| project Time   = TimeGenerated,
          Op     = OperationName,
          Result = ResultType,
          IP     = CallerIPAddress,
          Who    = identity_claim_http_schemas_xmlsoap_org_ws_2005_05_identity_claims_upn_s,
          Secret = requestUri_s
| sort by Time desc
| take 20
```
This query shows, for every action on the vault: when it happened, what operation it was, whether it
succeeded, who did it, and from which IP. I used `project` with renamed columns (`Time = ...`) to pull
only the fields I cared about and give them clean headers, instead of the 100+ raw columns
`AzureDiagnostics` returns by default.

Every result came back as `Success`, all from my portal access on my home IP. The Cloud Shell attempts
that got `ForbiddenByFirewall` earlier do NOT show up here, and that is the key lesson: firewall blocks
happen at the network layer, before the request reaches the Key Vault's audit engine, so the vault
never logs them. A resource's own audit log does not capture network-layer denials; to see those you
would need network logging (like NSG flow logs).

```kusto
AzureDiagnostics
| where Category == 'AuditEvent'
| summarize count() by Op = OperationName, Result = ResultType
```
provided me with the output count of all operations and results: 
| Operation | Result | Count |
|---|---|---|
| SecretResourceGet | Success | 25 |
| VaultGet | Success | 2 |
| SecretSet | Success | 1 |
| KeyList | Success | 1 |
