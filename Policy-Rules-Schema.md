# Policy Rules Schema

Policy rules are defined in a JSON configuration file — the **desired state** that Fabric Shield evaluates against. You define what settings should be enabled/disabled, which security groups should have access, and what workspace-level governance rules to enforce.

## Schema Structure

```json
{
  "$schema": "fabric-policy/v1",
  "metadata": {
    "name": "...",
    "version": "1.0.0",
    "lastUpdated": "2025-01-15"
  },
  "tenantSettingPolicies": [ ... ],
  "workspacePolicies": [ ... ]
}
```

## Field Reference

### Top-Level Fields

| Field                   | Type   | Description                                        |
| ----------------------- | ------ | -------------------------------------------------- |
| `$schema`               | string | Schema version identifier. Use `fabric-policy/v1`. |
| `metadata.name`         | string | Human-readable name for this policy set            |
| `metadata.version`      | string | Semantic version of this policy file               |
| `metadata.lastUpdated`  | string | ISO 8601 date of last update                       |
| `tenantSettingPolicies` | array  | Rules for Fabric tenant-level settings             |
| `workspacePolicies`     | array  | Rules for workspace-level governance               |

### Tenant Setting Policy Fields

| Field                    | Type     | Required | Description                                            |
| ------------------------ | -------- | -------- | ------------------------------------------------------ |
| `settingName`            | string   | ✓        | Fabric tenant setting name (from Admin API)            |
| `expectedEnabled`        | boolean  | ✓        | Whether the setting should be enabled or disabled      |
| `expectedSecurityGroups` | string[] |          | Security groups that should have access (when enabled) |
| `severity`               | string   | ✓        | `Critical`, `High`, `Medium`, or `Low`                 |
| `description`            | string   | ✓        | Human-readable explanation of why this rule exists     |

### Workspace Policy Fields

| Field         | Type   | Required | Description                                       |
| ------------- | ------ | -------- | ------------------------------------------------- |
| `rule`        | string | ✓        | Unique rule identifier                            |
| `description` | string | ✓        | Human-readable explanation                        |
| `severity`    | string | ✓        | `Critical`, `High`, `Medium`, or `Low`            |
| `check`       | string | ✓        | Pseudo-expression describing the compliance check |

## Example: Banking Baseline

A policy set for regulated industries — disables external sharing, enforces sensitivity labels, and restricts workspace access.

```json
{
  "$schema": "fabric-policy/v1",
  "metadata": {
    "name": "Banking Baseline Policy",
    "version": "1.0.0",
    "lastUpdated": "2025-01-15"
  },
  "tenantSettingPolicies": [
    {
      "settingName": "ExternalDataSharing",
      "expectedEnabled": false,
      "severity": "Critical",
      "description": "External data sharing must be disabled to prevent data leakage outside the organization."
    },
    {
      "settingName": "PublishToWeb",
      "expectedEnabled": false,
      "severity": "Critical",
      "description": "Publish-to-web exposes reports publicly and must be disabled in regulated environments."
    },
    {
      "settingName": "ServicePrincipalAccess",
      "expectedEnabled": true,
      "expectedSecurityGroups": ["FabricServicePrincipals-Prod"],
      "severity": "High",
      "description": "Service principal access must be restricted to the approved security group."
    },
    {
      "settingName": "GuestUserAccess",
      "expectedEnabled": false,
      "severity": "High",
      "description": "Guest (external) user access must be disabled to protect sensitive data."
    },
    {
      "settingName": "CertifiedContent",
      "expectedEnabled": true,
      "expectedSecurityGroups": ["FabricContentCertifiers"],
      "severity": "Medium",
      "description": "Only the designated certification group should be able to certify content."
    }
  ],
  "workspacePolicies": [
    {
      "rule": "NoExternalUsers",
      "description": "Workspaces must not contain guest or external user principals.",
      "severity": "Critical",
      "check": "workspace.users.all(u => u.principalType != 'Guest')"
    },
    {
      "rule": "SensitivityLabelRequired",
      "description": "All datasets in the workspace must have a sensitivity label applied.",
      "severity": "High",
      "check": "workspace.datasets.all(d => d.sensitivityLabel != null)"
    },
    {
      "rule": "WorkspaceInDomain",
      "description": "Every workspace must be assigned to a Fabric domain for governance grouping.",
      "severity": "Medium",
      "check": "workspace.domainId != null"
    }
  ]
}
```

## More Examples and Schema

| Resource         | Path                                                                                   |
| ---------------- | -------------------------------------------------------------------------------------- |
| JSON Schema      | [`policy/fabric-policy.schema.json`](../../policy/fabric-policy.schema.json)           |
| Banking baseline | [`policy/examples/banking-baseline.json`](../../policy/examples/banking-baseline.json) |
| Minimal starter  | [`policy/examples/minimal.json`](../../policy/examples/minimal.json)                   |
| Full lockdown    | [`policy/examples/full-lockdown.json`](../../policy/examples/full-lockdown.json)       |

---

→ See [[Architecture]] for how the engine evaluates these rules, or [[Home]] for quick start.
