# Sentinel Analytics Rules

Fabric Shield includes five pre-built Microsoft Sentinel analytics rules that alert on Fabric security events. Each rule is shipped as a deployable ARM/JSON template in [`sentinel/analytics-rules/`](../../sentinel/analytics-rules/).

---

## Rules Summary

| #   | Rule                                   | Severity | Frequency      | Trigger            |
| --- | -------------------------------------- | -------- | -------------- | ------------------ |
| 1   | Tenant Setting Changed                 | High     | Every 1 hour   | Any matching row   |
| 2   | External Sharing Enabled on Workspace  | High     | Every 1 hour   | Any matching row   |
| 3   | Workspace Created by Unauthorized User | Medium   | Every 1 hour   | Any matching row   |
| 4   | Policy Scan Violations Detected        | High     | Every 24 hours | ViolationCount > 0 |
| 5   | Publish to Web Attempted               | High     | Every 1 hour   | Any matching row   |

---

## Rule Details

### 1. Tenant Setting Changed

Detects any modification to a Fabric tenant-level setting. Changes can weaken security posture or disable compliance controls.

**Source:** `OfficeActivity` table

```kql
OfficeActivity
| where TimeGenerated > ago(1h)
| where OfficeWorkload == "PowerBI"
| where Operation == "UpdateFabricTenantSetting"
| extend SettingName = tostring(ItemName)
| extend ChangedBy = UserId
| project TimeGenerated, SettingName, ChangedBy, ClientIP
```

**File:** `sentinel/analytics-rules/tenant-setting-changed.json`

---

### 2. External Sharing Enabled on Workspace

Flags when sharing scope is changed to allow external access on a workspace or app.

**Source:** `OfficeActivity` table

```kql
OfficeActivity
| where TimeGenerated > ago(1h)
| where OfficeWorkload == "PowerBI"
| where Operation in ("UpdateFolder", "UpdateApp")
| where tostring(parse_json(tostring(AdditionalProperties)).sharingScope) == "External"
| project TimeGenerated, UserId, Operation, OrganizationId
```

**File:** `sentinel/analytics-rules/external-sharing-enabled.json`

---

### 3. Workspace Created by Unauthorized User

Alerts when a workspace is created by a user not on the approved creators list. Update the `!in` list with your organization's approved creator accounts.

**Source:** `OfficeActivity` table

```kql
OfficeActivity
| where TimeGenerated > ago(1h)
| where OfficeWorkload == "PowerBI"
| where Operation == "CreateFolder"
| where tolower(UserId) !in (
    "approved.creator1@example.com",
    "approved.creator2@example.com"
)
| project TimeGenerated, UserId, Operation, FolderDisplayName = ItemName
```

**File:** `sentinel/analytics-rules/unauthorized-workspace-creation.json`

---

### 4. Policy Scan Violations Detected

Surfaces Critical and High violations from the Fabric Shield scanner's own compliance data.

**Source:** `FabricPolicyCompliance_CL` custom table (see [Log Analytics Integration](Log-Analytics-Integration))

```kql
FabricPolicyCompliance_CL
| where TimeGenerated > ago(24h)
| where Status == "NonCompliant"
| where Severity in ("Critical", "High")
| summarize ViolationCount = count() by RuleName, Severity
| where ViolationCount > 0
```

**File:** `sentinel/analytics-rules/policy-scan-violations.json`

---

### 5. Publish to Web Attempted

Fires whenever someone attempts to publish a report to the public web — a critical data exfiltration risk.

**Source:** `OfficeActivity` table

```kql
OfficeActivity
| where TimeGenerated > ago(1h)
| where OfficeWorkload == "PowerBI"
| where Operation == "PublishToWebReport"
| project TimeGenerated, UserId, ItemName, ClientIP
```

**File:** `sentinel/analytics-rules/publish-to-web-attempted.json`

---

## Importing the Rules

Each JSON file in `sentinel/analytics-rules/` is a deployable ARM template. Import via:

```bash
az deployment group create \
  --resource-group <your-resource-group> \
  --template-file sentinel/analytics-rules/tenant-setting-changed.json \
  --parameters workspaceName=<your-log-analytics-workspace>
```

Repeat for each rule file, or deploy all at once by wrapping them in a parent template.

---

## Compliance Workbook Queries

For dashboard and reporting queries that run against `FabricPolicyCompliance_CL`, see [`sentinel/workbook/compliance-queries.kql`](../../sentinel/workbook/compliance-queries.kql). Includes:

- Violation summary by severity
- Compliance trend over 30 days
- Most violated rules (top 10)
- Per-workspace compliance status
- Overall compliance score
- Tenant settings drift history

---

## See Also

- [Log Analytics Integration](Log-Analytics-Integration) — the table these rules query
- [Scanner Implementations](Scanner-Implementations) — what generates compliance data
- [Deployment Guide](Deployment-Guide) — deploying the full stack
