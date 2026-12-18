# Azure Monitor network isolation: Log Analytics and Application Insights

How to disable public ingestion and public query access on Log Analytics workspaces and Application Insights components, while keeping telemetry and log queries working.

Commands and portal labels can change between releases, so check each step against the current Microsoft documentation before using it.

## 1. Purpose and scope

**In scope**

- Log Analytics workspaces
- Application Insights components
- App Services and Function apps that send telemetry to them
- Azure resources that send logs through diagnostic settings

**Out of scope:** SQL Server and other PaaS resources that use diagnostic settings only, since they are not affected (see section 3).

**Outcome:** no public network path to ingest or query data, apart from explicitly allowed IP ranges on the workspace. Applications send telemetry over a private endpoint, and the instrumentation key alone can no longer send data.

## 2. Target design

Applications reach Application Insights over a private endpoint, and the workspace is protected by a Network Security Perimeter. Diagnostic settings from Azure resources are not affected by either.

```mermaid
flowchart LR
    apps["Apps in the VNet<br/>App Service, Functions"] -->|telemetry| pe["Private endpoint<br/>AMPLS, 5 DNS zones"]
    pe -->|private link| ai["App Insights<br/>public access off"]
    ai -->|stores data| law["Log Analytics<br/>perimeter, allowed IPs"]
    support["Support staff<br/>VPN or virtual desktop"] -->|App Insights blades| pe
    azure["Azure resources<br/>diagnostic settings"] -->|secure channel| law
    office["Office and VPN IPs<br/>inbound rules"] -->|allowed IPs| law

    style pe fill:#e8f0fe,stroke:#3b6fd4,stroke-width:2px
```

Apps reach Application Insights only through the private endpoint. People read logs from the workspace, from allowed IPs; support staff use the Application Insights blades from inside the VNet.

## 3. Risk and impact analysis

Disabling public ingestion breaks every sender that does not have a private path, and disabling public query breaks the portal for anyone outside the private network. Diagnostic settings are not affected.

| Area | What happens when public access is disabled | Risk |
| --- | --- | --- |
| Apps using the Application Insights SDK or auto-instrumentation (App Service, Functions) | Telemetry is rejected unless the app has VNet integration and resolves the ingestion host to a private IP | High |
| Browser (JavaScript) SDK telemetry | Comes from users' browsers over the internet and is blocked | High |
| Azure Monitor Agent, Logs Ingestion API, Logic Apps, scripts, Sentinel connectors | Rejected unless on a private path or allowed through the perimeter | High |
| Application Insights blades in the portal (Logs, Failures, Performance, Live Metrics) | Work only from a machine that can reach the private endpoint (VPN, jump box, virtual desktop) | Medium to High |
| Workspace Logs blade | Works from IP ranges allowed in the Network Security Perimeter | Medium |
| Azure resources using diagnostic settings (Key Vault, Storage, SQL and so on) | Continue to work: they use a secure Microsoft channel and are not controlled by these settings ([Microsoft docs](https://learn.microsoft.com/azure/azure-monitor/logs/private-link-design)). Verify once with the perimeter in Enforced mode | Low |
| Log search alerts | Expected to keep working. Verify in a test environment | Low |
| Wrong or missing private DNS zones | Silent ingestion failure: the app resolves a public IP | Medium |
| Network Security Perimeter on a workspace with Microsoft Sentinel | Not supported: analytic rules are disabled | High if Sentinel is used |
| Rollback | Property flip on each resource, takes minutes | Low |

Notes:

- Network Security Perimeter is not available on Application Insights resources. Application Insights is protected with Azure Monitor Private Link (AMPLS) instead.
- Queries sent through the Resource Manager API cannot use Azure Monitor private links, so some portal experiences can fail even from inside the VNet.

## 4. Prerequisites and decisions

- [ ] List every app, VM, connector and script that sends to each Application Insights component and workspace. Search the connection string across resources to find them.
- [ ] Confirm each component is workspace-based (Application Insights, Properties, Workspace).
- [ ] Confirm the hosting plan supports VNet integration: App Service Basic or higher; Functions on Premium, Flex Consumption or Dedicated (Consumption Functions cannot).
- [ ] Confirm the VNet has a free subnet for the private endpoint that is not delegated to App Service.
- [ ] Confirm whether the VNet uses custom DNS. If it does, the `privatelink` zones must be forwarded to Azure DNS (168.63.129.16).
- [ ] Confirm whether the workspace has Microsoft Sentinel enabled (perimeter not supported).
- [ ] Confirm no front-end app uses the Application Insights JavaScript SDK, or accept that it will be blocked.
- [ ] Decide how support staff reach the Application Insights blades after public query is disabled (VPN, Azure Virtual Desktop, or a VM with Bastion).
- [ ] Roles needed: Contributor on the resources, Network Contributor on the VNet and perimeter, and permission to create private DNS zones.

Decisions:

| Resource | Public ingestion | Public query |
| --- | --- | --- |
| Log Analytics workspace | Secured by perimeter (inbound rules for allowed IPs and subscriptions) | Secured by perimeter |
| Application Insights | Disabled, apps use the private endpoint (AMPLS) | Disabled, data queried through the workspace tables or from inside the VNet |

## 5. Implementation steps (test environment first)

Order matters: build the private path first, then disable public access. Doing it the other way round stops telemetry and queries immediately.

### A. Baseline

1. Note current Network Isolation settings on the workspace and each Application Insights component.
2. Record normal telemetry volume per app:

```kusto
union AppRequests, AppTraces
| where TimeGenerated > ago(1h)
| summarize LastSeen = max(TimeGenerated) by AppRoleName
```

### B. Log Analytics workspace: Network Security Perimeter

1. Portal, **Network Security Perimeters**, **Create**. Use the same region as the workspace.
2. Add the workspace under **Resources**, in **Transition** mode first (violations are logged, not denied).
3. Under **Profiles, Inbound access rules**, add the allowed sources: office and VPN IP ranges in CIDR format (`/32` for a single IP), and the subscription for Azure resources.
4. Perimeter, **Diagnostic settings**: send access logs to a workspace outside the perimeter or to a Storage account.
5. Workspace, **Network Isolation**, **Manage**: set both Ingestion and Query to **Secured by perimeter**.
6. Workspace, **Identity**: turn on the system-assigned managed identity (clears the MissingIdentityConfiguration warning).
7. After 2 to 3 days, review the denied-request logs, add any missing sources, then switch the association to **Enforced**.

### C. Application Insights: Azure Monitor Private Link Scope (AMPLS)

1. Portal, **Azure Monitor Private Link Scopes**, **Create**. Leave both access modes as **Open** for now.
2. In the scope, **Azure Monitor Resources**, add the workspace, every Application Insights component and any data collection endpoints.
3. In the scope, **Private Endpoint connections**, create a private endpoint with target sub-resource `azuremonitor`, placed in a free, non-delegated subnet of the app VNet. Accept the proposed DNS integration.
4. Confirm these private DNS zones exist and are linked to the app VNet. Reuse an existing blob zone rather than creating a second one:

| Zone | Used for |
| --- | --- |
| `privatelink.monitor.azure.com` | Application Insights ingestion and query, Live Metrics, data collection endpoints |
| `privatelink.oms.opinsights.azure.com` | Log Analytics workspace |
| `privatelink.ods.opinsights.azure.com` | Log Analytics data ingestion |
| `privatelink.agentsvc.azure-automation.net` | Agent service |
| `privatelink.blob.core.windows.net` | Agent packs and custom log storage |

5. Make sure every App Service and Function app uses regional VNet integration into that VNet (see section 6, step 2).
6. Wait about 10 minutes for the endpoint to propagate.

### D. Application Insights: stop key-only sending

1. Turn on the app's system-assigned managed identity.
2. On the Application Insights component, **Access control (IAM)**, give that identity **Monitoring Metrics Publisher**.
3. Add the app setting `APPLICATIONINSIGHTS_AUTHENTICATION_STRING` with value `Authorization=AAD`. Code-based SDKs need a token credential configured in code. Check the SDK documentation for your language and version.
4. Test that telemetry still arrives.
5. Component, **Properties**, **Local Authentication**, **Disabled**.
6. Test again. If telemetry stops, set it back to Enabled and recheck steps 1 to 3.

### E. Application Insights: disable public query, then ingestion

1. Component, **Network Isolation**, **Manage**: set **Query access** to the restricted option (public query disabled). Check that people can still read data through the workspace `App` tables.
2. Complete the validation checks, then set **Ingestion access** to the restricted option.
3. After a successful soak, set the AMPLS access modes to **Private Only** for both ingestion and query. Add every Azure Monitor resource used from the VNet to the scope first: Private Only blocks traffic from the VNet to resources outside it.

## 6. Validation

1. **Private endpoint DNS.** From a VM in the VNet, `nslookup <workspace-id>.ods.opinsights.azure.com` returns a private IP, not a public one.
2. **Each app resolves privately.** In the app's Kudu console (App, Development Tools, Advanced Tools, Go, Debug console, CMD), run `nameresolver <ingestion host>`. Take the host from `IngestionEndpoint` in the `APPLICATIONINSIGHTS_CONNECTION_STRING` setting, without `https://` and the trailing slash. A private IP in the private-endpoint subnet range means the app reaches Application Insights privately. `tcpping <host>:443` confirms the connection.
3. **Telemetry is fresh for every app**, after triggering requests:

```kusto
union AppRequests, AppTraces, AppExceptions
| where TimeGenerated > ago(1h)
| summarize Rows = count(), LastSeen = max(TimeGenerated) by Type, AppRoleName
```

4. **Data from every resource in the workspace** (use a short window, this scans all tables):

```kusto
union withsource=TableName *
| where TimeGenerated > ago(1h)
| summarize LastSeen = max(TimeGenerated), Rows = count() by TableName, _ResourceId
| order by LastSeen asc
```

5. **Machines using agents:**

```kusto
Heartbeat
| summarize LastSeen = max(TimeGenerated) by Computer
| where LastSeen < ago(15m)
```

6. **Diagnostic settings.** Generate activity on a diagnostic-enabled resource (for example read a secret in Key Vault), then check its table appears in the workspace. Repeat with the perimeter in Enforced mode.
7. **Public access is blocked.** From a network that is not allowed (for example a phone on mobile data), the workspace and Application Insights Logs blades are denied.
8. **Workspace queries work from an allowed IP.** `AppRequests | take 10` returns rows in the workspace Logs blade.
9. **Alerts.** Confirm a log search alert still fires.

## 7. Rollback

Every step is a setting change and can be reversed within minutes. Record the original values before starting.

| Symptom | Rollback |
| --- | --- |
| An app stops sending telemetry | Application Insights, Network Isolation, Ingestion access: set back to **Enabled from all networks**. Then fix that app's VNet integration or DNS and retry |
| Nobody can query Application Insights | Query access: set back to **Enabled from all networks**, or query through the workspace tables |
| Telemetry stops after turning off local authentication | Properties, Local Authentication: **Enabled**. Remove `APPLICATIONINSIGHTS_AUTHENTICATION_STRING` if it is wrong, then recheck the managed identity and role assignment |
| Agents or connectors stop sending to the workspace | Workspace, Network Isolation, Ingestion access: **Enabled from all networks** until the perimeter rules are complete, or switch the perimeter association back to **Transition** |
| Traffic from the VNet to another Azure Monitor resource fails after Private Only | AMPLS, Access modes: set to **Open**, add the missing resource to the scope, then set Private Only again |

## 8. Troubleshooting and known issues

| Problem | Cause | Fix |
| --- | --- | --- |
| Application Insights Logs blade fails after Private Link is set up | The portal sends queries from the user's browser, so the user's machine must reach the private endpoint | Test from a VM or VPN inside the VNet. From other machines, query the workspace `App` tables instead |
| Cannot attach Application Insights to the perimeter | Perimeter is not available on Application Insights resources | Use AMPLS for the component. Use the workspace perimeter for the workspace |
| Application Insights blades return an error even from inside the VNet | Queries sent through the Resource Manager API cannot use Azure Monitor private links | Query the workspace tables, or allow public query on the target if the risk is accepted |
| Portal queries fail on a workspace in the perimeter | The user's egress IP is not in an inbound rule, or Query access is not set to **Secured by perimeter** | Check the perimeter's denied-request logs for the source IP and add it. Check the Network Isolation setting. Allow a few minutes for propagation. Check the browser is not using IPv6 where the rule has only IPv4 |
| Perimeter shows MissingIdentityConfiguration | The workspace has no managed identity | Workspace, Identity, System assigned: On |
| No perimeter access logs | No log categories enabled on the perimeter | Perimeter, Diagnostic settings: send access logs to a workspace outside the perimeter or to Storage |
| App resolves a public IP for the ingestion host | Private DNS zones are not linked to the app VNet, the app has no VNet integration, or the VNet uses custom DNS that does not forward to Azure DNS | Link the zones to the VNet, enable regional VNet integration, add DNS forwarders |
| Apps stop sending after AMPLS is set to Private Only | The component or workspace is not in the scope | Add it to the scope, or set the mode to Open until it is |
| Function app runtime error after upgrading to .NET 10 | .NET 10 on Azure Functions needs the isolated worker model, current worker and SDK packages, and a supported hosting plan ([supported versions](https://learn.microsoft.com/azure/azure-functions/supported-languages)) | Check the project targets `net10.0` with the isolated worker packages (Worker 2.50.0 or later, Worker.Sdk 2.0.5 or later), update the Durable Task extension if used, confirm the stack setting and `FUNCTIONS_WORKER_RUNTIME = dotnet-isolated`, redeploy, then read the host log in Kudu under `LogFiles\Application\Functions\Host` |
| Workspace ingestion is restricted but data seems to stop | Workspace-based Application Insights data may be affected by the workspace ingestion setting | Compare last-data times per component. As a test in a non-production environment only, set workspace ingestion back to Enabled and see whether telemetry resumes |

## 9. Rollout and checklist

Repeat sections 5 and 6 per environment, in the order development, test, production. Do test and production in a change window with the rollback steps ready, and only after the earlier environment has run cleanly for several days.

Per-environment checklist:

- [ ] Baseline recorded (settings and telemetry volume)
- [ ] Every sender listed and confirmed to have a private path
- [ ] AMPLS created with all components and the workspace added
- [ ] Private endpoint approved, five DNS zones linked to the app VNet
- [ ] `nameresolver` returns a private IP on every app
- [ ] Managed identity and Monitoring Metrics Publisher set on every app
- [ ] Local authentication disabled on every component
- [ ] Workspace perimeter rules complete and association set to Enforced
- [ ] Public query disabled on every component
- [ ] Public ingestion disabled on every component
- [ ] AMPLS access modes set to Private Only
- [ ] Validation queries run, all apps showing fresh telemetry
- [ ] Diagnostic settings tested
- [ ] Support access path (VPN or virtual desktop) confirmed

Things to verify:

- Behaviour of diagnostic settings with the perimeter in Enforced mode (documented for Private Link, to be verified for the perimeter).
- Exact SDK configuration for Entra authentication per language, from the Microsoft documentation for the version in use.
- Any front-end apps using the JavaScript SDK.
