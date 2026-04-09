# Scanner Implementations

Fabric Shield ships two scanners that run on a timer-triggered Azure Function. Both read a declarative policy JSON file, call the Fabric Admin APIs, and emit compliance records to [Log Analytics](Log-Analytics-Integration).

---

## Tenant Settings Scanner

**File:** `src/scanners/tenant_settings.py`

Detects drift between your desired Fabric tenant configuration and the live state. It fetches every tenant-level setting via the Admin API and compares each one against the `tenantSettingPolicies` array in your policy file.

### Key Functions

| Function                                                   | Purpose                                                                                       |
| ---------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `get_tenant_settings(headers)`                             | Calls `GET /v1/admin/tenantsettings` and returns the list of setting objects.                 |
| `evaluate_tenant_settings(current_settings, policy_rules)` | Pure function — compares live settings against policy rules and returns compliance records.   |
| `check_tenant_settings(policy_path)`                       | Orchestrator — loads policy, authenticates, fetches settings, evaluates, and returns results. |

### What It Checks

- Whether each setting is **enabled/disabled** as expected (`expectedEnabled`).
- Whether the setting is **scoped to the correct security groups** (`expectedSecurityGroups`).
- Missing settings are flagged as `NotFound`.

Each record includes: `TimeGenerated`, `RuleName`, `Severity`, `Status`, `Description`, `Expected`, `Actual`.

---

## Workspace Scanner

**File:** `src/scanners/workspace_scanner.py`

Scans every workspace in the tenant using the Fabric Scanner (getInfo) API, then evaluates each workspace against the `workspacePolicies` array in the policy file.

### Key Functions

| Function                                         | Purpose                                                                                                                        |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `get_all_workspaces(headers)`                    | Paginated retrieval of all workspaces via `GET /v1/admin/workspaces`.                                                          |
| `scan_workspace_details(headers, workspace_ids)` | Triggers `POST /v1/admin/workspaces/getInfo` (max 100 IDs), polls for completion, and returns enriched metadata.               |
| `evaluate_workspace(workspace, workspace_rules)` | Runs every registered rule checker against a single workspace and returns compliance records.                                  |
| `scan_all_workspaces(policy_path)`               | Orchestrator — loads policy, authenticates, retrieves workspaces, scans in batches of 100, evaluates, and returns all results. |

### Built-in Rule Checkers

| Rule ID                      | What It Flags                                                                                       |
| ---------------------------- | --------------------------------------------------------------------------------------------------- |
| `NoExternalUsers`            | Workspaces containing guest/external user principals.                                               |
| `SensitivityLabelRequired`   | Datasets that have no sensitivity label assigned.                                                   |
| `WorkspaceInDomain`          | Workspaces not assigned to a Fabric domain.                                                         |
| `CapacityAssignmentRequired` | Workspaces not assigned to a dedicated capacity.                                                    |
| `NamingConventionRequired`   | Workspace names that don't match the regex pattern defined in the policy rule's `check` expression. |

Each workspace record includes: `TimeGenerated`, `RuleName`, `Severity`, `WorkspaceName`, `WorkspaceId`, `Status`, `Detail`.

---

## Rule Registry

Workspace rule checkers are registered via the `_register(name)` decorator in `workspace_scanner.py`. The decorator adds the function to a `_RULE_REGISTRY` dict, keyed by the rule ID string (e.g., `"NoExternalUsers"`).

At evaluation time, `evaluate_workspace` looks up each rule's `rule` field in the registry and calls the matching checker. Unrecognised rule IDs are logged as warnings and skipped — this makes it safe to add new rules to the policy file before implementing their checkers.

---

## See Also

- [Deployment Guide](Deployment-Guide) — how to deploy the scanners
- [Log Analytics Integration](Log-Analytics-Integration) — where results are stored
- [Sentinel Analytics Rules](Sentinel-Analytics-Rules) — alerting on scan results
