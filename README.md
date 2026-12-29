# License-Renewal-Approval-Automation

An n8n-based business process automation project for license renewal monitoring, escalation notifications, and signed approval/rejection workflows integrated with Google Sheets and Gmail.

## Workflows

- `workflows/01_License_Escalation_Public.json` — Scheduled renewal check, stage evaluation (`60D`, `30D`, `7D`), signed link generation, escalation emails, stage updates, and audit logging.
- `workflows/02_License_Approval_Public.json` — Webhook decision handler with token verification (`HMAC-SHA256`), license status updates, decision logging, audit trail entries, and HTTP response.

## Google Sheets Structure

- **Licenses**: `record_id`, `title`, `category`, `expiry_date`, `renewal_cost`, `owner_email`, `manager_email`, `status`, `last_stage`
- **Approval_Requests**: `request_id`, `record_id`, `requested_at`, `decision`, `decided_at`
- **Audit_Logs**: `timestamp`, `record_id`, `action`, `actor`, `details`

## Configuration Before Import

Replace placeholders and environment-specific values before activating in n8n:
- Google Sheets Spreadsheet ID and tab names
- Gmail credentials and sender/recipient addresses
- Signing secret / webhook base URL (avoid exposing active tunnel URLs or tokens)

## Screenshots (Sanitized)

### 01 — Escalation & Renewal Notifications

![Escalation Workflow](02_License_Escalation_Workflow.png)
![Renewal Notification Email](01_License_Renewal_Notification_Email.png)
![Rejection Workflow Preparation](07_License_Rejection_Workflow_Preparation.png)
![Rejection Email Execution](06_Rejection_Email_Execution.png)
![Rejection Request Email](08_License_Rejection_Request_Email.png)

### 02 — Signed Approval & Rejection Execution

![Approval Workflow Execution](02_Approval_Workflow_Execution.jpg)
![Approval Success Confirmation](01_Approval_Success_Confirmation.png)
![Approved License Status](03_Approved_License_Status.png)
![Approval Decision Records](05_Approval_Decision_Records.png)
![Approval Audit Log](04_Approval_Audit_Log.png)
![Rejection Workflow Execution](10_Rejection_Workflow_Execution.png)
![Rejection Success Confirmation](09_Rejection_Success_Confirmation.png)
![Approved and Rejected License Status](11_Approved_Rejected_License_Status.png)
![Rejection Decision Records](12_Rejection_Decision_Records.png)
![Rejection Audit Log](13_Rejection_Audit_Log.png)
