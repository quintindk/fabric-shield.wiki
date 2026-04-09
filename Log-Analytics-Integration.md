# Log Analytics Integration

Fabric Shield writes all compliance scan results to a custom Log Analytics table. Sentinel analytics rules and workbook queries run against this table.

---

## Custom Table: `FabricPolicyCompliance_CL`

| Column          | Type     | Description                                                                  |
| --------------- | -------- | ---------------------------------------------------------------------------- |
| `TimeGenerated` | datetime | Scan timestamp                                                               |
| `RuleName`      | string   | Policy rule identifier (e.g., `NoExternalUsers`, `SensitivityLabelRequired`) |
| `Severity`      | string   | `Critical` · `High` · `Medium` · `Low`                                       |
| `Status`        | string   | `Compliant` · `NonCompliant` · `NotFound`                                    |
| `Description`   | string   | Human-readable rule description                                              |
| `Expected`      | string   | Expected value from the policy file                                          |
| `Actual`        | string   | Actual value found in the tenant                                             |
| `WorkspaceName` | string   | Workspace name _(workspace rules only)_                                      |
| `WorkspaceId`   | string   | Workspace GUID _(workspace rules only)_                                      |
| `Detail`        | string   | Specific finding text _(workspace rules only)_                               |

---

## Ingestion Method

Fabric Shield uses the **DCR-based Logs Ingestion API** — the modern replacement for the deprecated HTTP Data Collector API (retiring September 2026).

### Components

| Component                          | Role                                                                       |
| ---------------------------------- | -------------------------------------------------------------------------- |
| **Data Collection Endpoint (DCE)** | HTTPS endpoint that receives log data                                      |
| **Data Collection Rule (DCR)**     | Defines the target table, schema transformation, and workspace destination |
| **`azure-monitor-ingestion` SDK**  | Python SDK used by the Function App to send records to the DCE             |

### How It Works

1. The scanner produces a list of compliance-record dicts.
2. The ingestion module authenticates via managed identity.
3. Records are posted to the DCE using the `azure-monitor-ingestion` Python SDK.
4. The DCR routes and transforms the data into `FabricPolicyCompliance_CL`.

Both the DCE and DCR are provisioned automatically by `azd up` (see [Deployment Guide](Deployment-Guide)).

---

## Reference

- [Logs Ingestion API overview — Microsoft Learn](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview)
- [azure-monitor-ingestion SDK — PyPI](https://pypi.org/project/azure-monitor-ingestion/)

---

## See Also

- [Scanner Implementations](Scanner-Implementations) — what produces the records
- [Sentinel Analytics Rules](Sentinel-Analytics-Rules) — alerting on this data
- [Deployment Guide](Deployment-Guide) — provisioning the DCE/DCR
