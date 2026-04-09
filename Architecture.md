# Architecture

Fabric Shield is a timer-triggered Azure Function that scans the Fabric Admin APIs, evaluates policy rules, and reports violations to Log Analytics and Microsoft Sentinel.

## System Diagram

```
┌──────────────────────────────────────────────────────────────┐
│                       Fabric Shield                          │
│                                                              │
│  ┌───────────────────┐      ┌─────────────────────┐          │
│  │  Azure Function   │─────►│  Fabric Admin APIs  │          │
│  │  (Timer Trigger)  │      │  • Tenant Settings  │          │
│  │  Runs daily 02:00 │      │  • Scanner API      │          │
│  └────────┬──────────┘      │  • Workspaces API   │          │
│           │                 └─────────────────────┘          │
│           ▼                                                  │
│  ┌───────────────────┐                                       │
│  │  Policy Rules     │  ← JSON config (blob storage / repo)  │
│  │  (desired state)  │                                       │
│  └────────┬──────────┘                                       │
│           │                                                  │
│     Compare actual vs desired                                │
│           │                                                  │
│     ┌─────┴──────┬──────────────┐                            │
│     ▼            ▼              ▼                            │
│  ┌────────┐ ┌──────────┐ ┌────────────┐                      │
│  │Log     │ │Power BI  │ │Teams/Email │                      │
│  │Analyt. │ │Dashboard │ │Alerts      │                      │
│  └───┬────┘ └──────────┘ └────────────┘                      │
│      ▼                                                       │
│  ┌──────────┐                                                │
│  │ Sentinel │                                                │
│  │ Rules    │                                                │
│  └──────────┘                                                │
└──────────────────────────────────────────────────────────────┘
```

## Core Loop

1. **Timer trigger** fires (default: daily 02:00 UTC)
2. **Authenticate** via managed identity (Fabric Administrator role or consented service principal)
3. **Read policy rules** from JSON configuration (blob storage or embedded in repo)
4. **Scan** — call Fabric Admin APIs for current state (tenant settings, workspaces, users, items)
5. **Compare** actual state against desired state (policy evaluation)
6. **Report** — log results to Log Analytics / Sentinel, send alerts for violations

## Components

```
fabric-shield/
├── infra/                            # Azure infrastructure (Bicep)
│   ├── main.bicep                    #   All resources — single deployment
│   ├── main.parameters.json          #   Parameter values
│   └── modules/
│       ├── app-insights.bicep        #   Application Insights
│       ├── function-app.bicep        #   Azure Function App (Python)
│       ├── keyvault.bicep            #   Key Vault (optional)
│       ├── log-analytics.bicep       #   Log Analytics Workspace
│       ├── log-ingestion.bicep       #   DCE + DCR for Logs Ingestion API
│       └── storage.bicep             #   Storage Account
├── src/
│   ├── function_app.py               # Azure Function entry point (timer trigger)
│   ├── host.json                     # Function host configuration
│   ├── requirements.txt              # Python dependencies
│   ├── scanners/
│   │   ├── tenant_settings.py        #   Tenant settings drift detection
│   │   └── workspace_scanner.py      #   Workspace compliance scanning
│   └── shared/
│       ├── auth.py                   #   Authentication helpers
│       ├── log_ingestion.py          #   Log Analytics ingestion client
│       └── policy_loader.py          #   Policy JSON loader + validator
├── policy/
│   ├── fabric-policy.schema.json     # JSON Schema for policy rules
│   └── examples/
│       ├── banking-baseline.json     #   Regulated industry baseline
│       ├── minimal.json              #   Minimal starter policy
│       └── full-lockdown.json        #   Maximum restriction policy
├── sentinel/
│   ├── analytics-rules/              # Exportable Sentinel analytics rules
│   └── workbook/                     # Compliance workbook template
├── tests/                            # Unit tests
│   ├── conftest.py
│   ├── test_tenant_settings.py
│   ├── test_workspace_scanner.py
│   ├── test_policy_loader.py
│   └── test_log_ingestion.py
├── azure.yaml                        # Azure Developer CLI config
├── pyproject.toml                    # Python project metadata
└── README.md
```

### Component Descriptions

| Component                           | Purpose                                                                       |
| ----------------------------------- | ----------------------------------------------------------------------------- |
| `src/function_app.py`               | Azure Function entry point — orchestrates the scan cycle on a timer           |
| `src/scanners/tenant_settings.py`   | Reads Fabric tenant settings via Admin API and compares against policy        |
| `src/scanners/workspace_scanner.py` | Scans all workspaces for guest users, missing labels, unapproved data sources |
| `src/shared/auth.py`                | Acquires tokens via managed identity for Fabric API calls                     |
| `src/shared/log_ingestion.py`       | Sends scan results to Log Analytics via the DCR-based Logs Ingestion API      |
| `src/shared/policy_loader.py`       | Loads and validates the policy JSON against the schema                        |
| `policy/fabric-policy.schema.json`  | JSON Schema defining the structure of policy rule files                       |
| `infra/main.bicep`                  | Bicep template — deploys all Azure resources in one shot                      |
| `sentinel/`                         | Pre-built Sentinel analytics rules and compliance workbook                    |

### Azure Resources Deployed

| Resource                                 | Purpose                                              |
| ---------------------------------------- | ---------------------------------------------------- |
| Azure Function App (Python, Consumption) | Hosts the scanner                                    |
| Storage Account                          | Function runtime + policy JSON                       |
| Application Insights                     | Function monitoring                                  |
| Log Analytics Workspace                  | Scan results destination                             |
| Data Collection Endpoint + Rule          | Logs Ingestion API                                   |
| Key Vault                                | Secrets storage (optional — prefer managed identity) |

---

→ See [[Policy Rules Schema]] for how to write policy rules, or [[Home]] for quick start.
