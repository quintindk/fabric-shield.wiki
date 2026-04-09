# Problem Statement

Microsoft Fabric is a SaaS platform. Its internal objects — workspaces, semantic models, lakehouses, notebooks, pipelines — are **not ARM resources**. Azure Policy has no visibility into them.

## Azure Policy vs Fabric: The Governance Gap

| Capability                        | Fabric Equivalent |
| --------------------------------- | ----------------- |
| Policy definitions (JSON)         | ✗ Nothing         |
| Policy assignments (scope)        | ✗ Nothing         |
| Compliance evaluation (periodic)  | ✗ Nothing         |
| Deny effect (block deployment)    | ✗ Nothing         |
| Audit effect (log non-compliance) | ✗ Nothing         |
| Remediation tasks (auto-fix)      | ✗ Nothing         |
| Compliance dashboard              | ✗ Nothing         |
| Exemptions                        | ✗ Nothing         |
| Initiative (bundle of policies)   | ✗ Nothing         |

This is a **significant governance gap** for regulated industries (banking, insurance, government) that rely on Azure Policy for compliance.

## What Azure Policy CAN Do for Fabric

Fabric capacities **are** ARM resources (`Microsoft.Fabric/capacities`). Azure Policy can enforce:

- **Location restrictions** — restrict to approved regions
- **SKU restrictions** — limit to approved capacity sizes
- **Tag requirements** — cost centre, owner, environment
- **Naming conventions**
- **Resource group placement**

But this only governs the **compute container** — not its contents.

## Why This Gap Exists

Fabric's internal object model is managed by the Fabric service, not Azure Resource Manager. Azure Policy's evaluation engine talks to ARM — it has no visibility into Fabric's internal object graph. The Fabric Admin APIs, Scanner APIs, and Purview integration are building blocks, but they are not a policy engine. Today, you must assemble them yourself. Fabric Shield fills that gap.

---

→ See [[Architecture]] for how Fabric Shield solves this, or [[Policy Rules Schema]] for how to define your governance rules.
