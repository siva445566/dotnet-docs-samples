# Application Insights network isolation: private ingestion, no public access

How to disable public ingestion and public query access on Application Insights components, while keeping telemetry flowing from App Services and Function apps over a private endpoint.

Commands and portal labels can change between releases, so check each step against the current Microsoft documentation before using it.

## 1. Purpose and scope

**In scope**

- Application Insights components
- App Services and Function apps that send telemetry to them

**Outcome:** no public network path to ingest or query data. Applications send telemetry over a private endpoint, and the instrumentation key alone can no longer send data.

## 2. Target design

Applications reach Application Insights only through a private endpoint on an Azure Monitor Private Link Scope (AMPLS).

```mermaid
flowchart LR
    apps["Apps in the VNet<br/>App Service, Functions"] -->|telemetry| pe["Private endpoint<br/>AMPLS, 5 DNS zones"]
    pe -->|private link| ai["App Insights<br/>public access off"]
    support["Support staff<br/>VPN or virtual desktop"] -->|App Insights blades| pe
    identity["Managed identity<br/>Monitoring Metrics Publisher"] -->|Entra token| ai

    style pe fill:#e8f0fe,stroke:#3b6fd4,stroke-width:2px
```

Apps send over the private endpoint with an Entra token. People use the Application Insights blades from inside the VNet.

## 3. Risk and impact analysis

Disabling public ingestion breaks every sender that does not have a private path, and disabling public query breaks the portal blades for anyone outside the private network.

| Area | What happens when public access is disabled | Risk |
| --- | --- | --- |
| Apps using the Application Insights SDK or auto-instrumentation (App Service, Functions) | Telemetry is rejected unless the app has VNet integration and resolves the ingestion host to a private IP | High |
| Browser (JavaScript) SDK telemetry | Comes from users' browsers over the internet and is blocked | High |
| Other senders using the connection string (API Management loggers, VMs, containers, on-premises apps) | Rejected unless they have a private path | High |
| Apps that only use the instrumentation key, after local authentication is disabled | Telemetry is rejected until the app is configured for Entra authentication | High |
| Application Insights blades in the portal (Logs, Failures, Performance, Live Metrics) | Work only from a machine that can reach the private endpoint (VPN, jump box, virtual desktop) | Medium to High |
| Wrong or missing private DNS zones | Silent ingestion failure: the app resolves a public IP | Medium |
| AMPLS access mode Private Only | Traffic from the VNet to Azure Monitor resources that are not in the scope is blocked | Medium |
| Rollback | Property flip on each component, takes minutes | Low |

Notes:

- Network Security Perimeter is not available on Application Insights resources. Application Insights is protected with Azure Monitor Private Link (AMPLS) instead.
- Queries sent through the Resource Manager API cannot use Azure Monitor private links, so some portal experiences can fail even from inside the VNet.

## 4. Prerequisites and decisions

- [ ] List every app, VM, connector and script that sends to each Application Insights component. Search the connection string across resources to find them.
- [ ] Confirm the hosting plan supports VNet integration: App Service Basic or higher; Functions on Premium, Flex Consumption or Dedicated (Consumption Functions cannot).
- [ ] Confirm the VNet has a free subnet for the private endpoint that is not delegated to App Service.
- [ ] Confirm whether the VNet uses custom DNS. If it does, the `privatelink` zones must be forwarded to Azure DNS (168.63.129.16).
- [ ] Confirm no front-end app uses the Application Insights JavaScript SDK, or accept that it will be blocked.
- [ ] Decide how support staff reach the Application Insights blades after public query is disabled (VPN, Azure Virtual Desktop, or a VM with Bastion).
- [ ] Roles needed: Contributor on the components and apps, Network Contributor on the VNet, and permission to create private DNS zones.

Decisions:

| Setting | Value |
| --- | --- |
| Public ingestion | Disabled, apps use the private endpoint (AMPLS) |
| Public query | Disabled, blades used from inside the VNet |
| Local authentication | Disabled, apps use Entra authentication |
| AMPLS access modes | Private Only, after every Azure Monitor resource used from the VNet is in the scope |

## 5. Implementation steps (test environment first)

Order matters: build the private path first, then disable public access. Doing it the other way round stops telemetry immediately.

### A. Baseline

1. Note the current Network Isolation and Local Authentication settings on each component.
2. Record normal telemetry volume per app (Application Insights, Logs):

```kusto
union requests, traces, exceptions
| where timestamp > ago(1h)
| summarize LastSeen = max(timestamp) by itemType, cloud_RoleName
```

### B. Azure Monitor Private Link Scope (AMPLS)

1. Portal, **Azure Monitor Private Link Scopes**, **Create**. Leave both access modes as **Open** for now.
2. In the scope, **Azure Monitor Resources**, add every Application Insights component. A workspace-based component also needs its linked workspace in the scope.
3. In the scope, **Private Endpoint connections**, create a private endpoint with target sub-resource `azuremonitor`, placed in a free, non-delegated subnet of the app VNet. Accept the proposed DNS integration.
4. Confirm these private DNS zones exist and are linked to the app VNet. Reuse an existing blob zone rather than creating a second one:

| Zone | Used for |
| --- | --- |
| `privatelink.monitor.azure.com` | Application Insights ingestion and query, Live Metrics, data collection endpoints |
| `privatelink.oms.opinsights.azure.com` | Linked workspace (query and management) |
| `privatelink.ods.opinsights.azure.com` | Linked workspace data ingestion |
| `privatelink.agentsvc.azure-automation.net` | Agent service |
| `privatelink.blob.core.windows.net` | Agent packs and custom log storage |

5. Make sure every App Service and Function app uses regional VNet integration into that VNet (see section 6, step 2).
6. Wait about 10 minutes for the endpoint to propagate.

### C. Stop key-only sending

1. Turn on the app's system-assigned managed identity.
2. On the Application Insights component, **Access control (IAM)**, give that identity **Monitoring Metrics Publisher**.
3. Add the app setting `APPLICATIONINSIGHTS_AUTHENTICATION_STRING` with value `Authorization=AAD`. Code-based SDKs need a token credential configured in code. Check the SDK documentation for your language and version.
4. Test that telemetry still arrives.
5. Component, **Properties**, **Local Authentication**, **Disabled**.
6. Test again. If telemetry stops, set it back to Enabled and recheck steps 1 to 3.

### D. Disable public query, then ingestion

1. Component, **Network Isolation**, **Manage**: set **Query access** to the restricted option (public query disabled). Check that the blades still work from a machine inside the VNet.
2. Complete the validation checks, then set **Ingestion access** to the restricted option.
3. After a successful soak, set the AMPLS access modes to **Private Only** for both ingestion and query. Add every Azure Monitor resource used from the VNet to the scope first: Private Only blocks traffic from the VNet to resources outside it.

## 6. Validation

1. **Private endpoint DNS.** From a VM in the VNet, `nslookup api.applicationinsights.io` returns a private IP, not a public one.
2. **Each app resolves privately.** In the app's Kudu console (App, Development Tools, Advanced Tools, Go, Debug console, CMD), run `nameresolver <ingestion host>`. Take the host from `IngestionEndpoint` in the `APPLICATIONINSIGHTS_CONNECTION_STRING` setting, without `https://` and the trailing slash. A private IP in the private-endpoint subnet range means the app reaches Application Insights privately. `tcpping <host>:443` confirms the connection.
3. **Telemetry is fresh for every app**, after triggering requests (run from a machine inside the VNet):

```kusto
union requests, traces, exceptions
| where timestamp > ago(1h)
| summarize Rows = count(), LastSeen = max(timestamp) by itemType, cloud_RoleName
```

4. **Public access is blocked.** From a network that is not connected to the VNet (for example a phone on mobile data), the Application Insights Logs blade is denied.
5. **Local authentication.** An app that still uses only the instrumentation key stops sending, and an app with a managed identity keeps sending.

## 7. Rollback

Every step is a setting change and can be reversed within minutes. Record the original values before starting.

| Symptom | Rollback |
| --- | --- |
| An app stops sending telemetry | Application Insights, Network Isolation, Ingestion access: set back to **Enabled from all networks**. Then fix that app's VNet integration or DNS and retry |
| Nobody can query Application Insights | Query access: set back to **Enabled from all networks** |
| Telemetry stops after turning off local authentication | Properties, Local Authentication: **Enabled**. Remove `APPLICATIONINSIGHTS_AUTHENTICATION_STRING` if it is wrong, then recheck the managed identity and role assignment |
| Traffic from the VNet to another Azure Monitor resource fails after Private Only | AMPLS, Access modes: set to **Open**, add the missing resource to the scope, then set Private Only again |

## 8. Troubleshooting and known issues

| Problem | Cause | Fix |
| --- | --- | --- |
| Application Insights Logs blade fails after Private Link is set up | The portal sends queries from the user's browser, so the user's machine must reach the private endpoint | Test from a VM or VPN inside the VNet |
| Cannot attach Application Insights to a Network Security Perimeter | The perimeter is not available on Application Insights resources | Use AMPLS for the component |
| Blades return an error even from inside the VNet | Queries sent through the Resource Manager API cannot use Azure Monitor private links | Allow public query on the component if the risk is accepted, or use another route to the data |
| App resolves a public IP for the ingestion host | Private DNS zones are not linked to the app VNet, the app has no VNet integration, or the VNet uses custom DNS that does not forward to Azure DNS | Link the zones to the VNet, enable regional VNet integration, add DNS forwarders |
| Apps stop sending after AMPLS is set to Private Only | The component is not in the scope | Add it to the scope, or set the mode to Open until it is |
| Telemetry stops after local authentication is disabled | The app is not using Entra authentication, or the identity lacks the role | Check the managed identity, the Monitoring Metrics Publisher role and `APPLICATIONINSIGHTS_AUTHENTICATION_STRING` |
| Function app runtime error after upgrading to .NET 10 | .NET 10 on Azure Functions needs the isolated worker model, current worker and SDK packages, and a supported hosting plan ([supported versions](https://learn.microsoft.com/azure/azure-functions/supported-languages)) | Check the project targets `net10.0` with the isolated worker packages (Worker 2.50.0 or later, Worker.Sdk 2.0.5 or later), update the Durable Task extension if used, confirm the stack setting and `FUNCTIONS_WORKER_RUNTIME = dotnet-isolated`, redeploy, then read the host log in Kudu under `LogFiles\Application\Functions\Host` |

## 9. Rollout and checklist

Repeat sections 5 and 6 per environment, in the order development, test, production. Do test and production in a change window with the rollback steps ready, and only after the earlier environment has run cleanly for several days.

Per-environment checklist:

- [ ] Baseline recorded (settings and telemetry volume)
- [ ] Every sender listed and confirmed to have a private path
- [ ] AMPLS created with all components added
- [ ] Private endpoint approved, five DNS zones linked to the app VNet
- [ ] `nameresolver` returns a private IP on every app
- [ ] Managed identity and Monitoring Metrics Publisher set on every app
- [ ] Local authentication disabled on every component
- [ ] Public query disabled on every component
- [ ] Public ingestion disabled on every component
- [ ] AMPLS access modes set to Private Only
- [ ] Validation queries run, all apps showing fresh telemetry
- [ ] Support access path (VPN or virtual desktop) confirmed

Things to verify:

- Exact SDK configuration for Entra authentication per language, from the Microsoft documentation for the version in use.
- Any front-end apps using the JavaScript SDK.
