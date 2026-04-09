# Fabric Shield

**Fabric Shield** is a lightweight, open-source compliance scanner that brings Azure Policy-like governance to Microsoft Fabric. Fabric's internal objects (workspaces, semantic models, lakehouses, notebooks, pipelines) are not ARM resources — Azure Policy cannot see them. Fabric Shield closes that gap by scanning the Fabric Admin APIs on a schedule, comparing actual state against your policy rules, and reporting violations to Log Analytics and Microsoft Sentinel.

## Architecture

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

## Table of Contents

| Page                    | Description                                              |
| ----------------------- | -------------------------------------------------------- |
| [[Problem Statement]]   | Why Fabric needs a policy engine — the governance gap    |
| [[Architecture]]        | System design, core loop, and component breakdown        |
| [[Policy Rules Schema]] | How to write policy rules — schema, fields, and examples |

## Quick Start

```bash
# Deploy all Azure resources
azd up

# Tear down
azd down
```

Prerequisites: [Azure Developer CLI](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd), an Azure subscription, and Fabric Administrator permissions for the managed identity.
