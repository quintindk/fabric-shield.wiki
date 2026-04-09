# Deployment Guide

Deploy Fabric Shield with a single `azd up` command or the **Deploy to Azure** button. The entire stack — Function App, Log Analytics, Sentinel integration — is provisioned via Bicep.

---

## Prerequisites

| Requirement                                                                                     | Notes                     |
| ----------------------------------------------------------------------------------------------- | ------------------------- |
| [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/) | v1.0+                     |
| [Azure CLI (`az`)](https://learn.microsoft.com/cli/azure/)                                      | For manual steps          |
| Python 3.11+                                                                                    | Function runtime          |
| Microsoft Fabric tenant                                                                         | With Admin API access     |
| Azure subscription                                                                              | Owner or Contributor role |

---

## Deploy Steps

```bash
# 1. Authenticate
azd auth login

# 2. Provision infrastructure and deploy the function
azd up
```

`azd up` prompts for a subscription, region, and environment name. It then provisions all infrastructure and deploys the scanner function.

### Deploy to Azure Button

You can also deploy directly from the repository:

```
[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/<encoded-template-url>)
```

Replace `<encoded-template-url>` with the URL-encoded path to the main Bicep/ARM template in your fork.

---

## Infrastructure Provisioned

| Resource                                                    | Purpose                                                                   |
| ----------------------------------------------------------- | ------------------------------------------------------------------------- |
| Azure Function App (Python, Consumption plan)               | Hosts the timer-triggered scanner                                         |
| Storage Account                                             | Function runtime storage + policy JSON                                    |
| Application Insights                                        | Function execution monitoring                                             |
| Log Analytics Workspace                                     | Stores scan results (`FabricPolicyCompliance_CL`)                         |
| Data Collection Endpoint (DCE) + Data Collection Rule (DCR) | DCR-based Logs Ingestion API (replaces the deprecated Data Collector API) |
| Key Vault                                                   | Stores secrets (optional — prefer managed identity)                       |

All resources are defined in the `infra/` directory as Bicep templates.

---

## Required Permissions (Manual Step)

After deployment, the Function App's **managed identity** must be granted one of:

- **Fabric Administrator** role in Microsoft Entra ID, _or_
- Membership in a security group that has Admin API access via Fabric tenant settings

> **This step cannot be automated** — it requires a Global Admin or Fabric Administrator to assign the role in the Entra ID portal.

---

## Timer Schedule

The scanner runs daily at **00:00 UTC** (configurable via the `schedule` property in the function trigger). On each run it:

1. Calls `check_tenant_settings()` — evaluates tenant-level settings
2. Calls `scan_all_workspaces()` — evaluates workspace-level rules
3. Ingests all compliance records into Log Analytics

---

## Teardown

```bash
# Remove all provisioned Azure resources
azd down
```

**Manual cleanup required:** Delete the Entra ID role assignment (Fabric Administrator) that was granted to the Function App's managed identity. `azd down` does not remove Entra ID configurations.

---

## See Also

- [Scanner Implementations](Scanner-Implementations) — what the scanners check
- [Log Analytics Integration](Log-Analytics-Integration) — where results land
- [Sentinel Analytics Rules](Sentinel-Analytics-Rules) — alerting on findings
