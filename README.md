# License Renewal & Approval Automation

## Project Overview

This project demonstrates an automated license renewal,
escalation, and approval management system developed
using n8n.

The solution consists of two interconnected workflows
designed to monitor license expiration dates, send
renewal notifications, process approval or rejection
decisions, and maintain audit records.

The project aims to reduce manual administrative work,
improve license tracking, and support transparent
approval processes.

## Project Type

Business Process Automation Project

## Technologies Used

- n8n Workflow Automation
- Google Sheets
- Gmail
- JavaScript
- Webhooks
- HMAC-Based Request Signing
- Cloudflare Tunnel
- Power BI (Related Compliance Dashboard)

## System Architecture

The solution consists of two connected workflows.

### Workflow 1: License Escalation & Renewal Request

This workflow monitors license records and initiates
renewal and escalation activities.

Main operations:

1. Trigger a scheduled license check.
2. Retrieve license records from Google Sheets.
3. Evaluate expiration dates and renewal stages.
4. Generate signed approval and rejection links.
5. Send renewal notifications through Gmail.
6. Update license processing stages.
7. Record activities in an audit log.

### Workflow 2: Signed License Approval Webhook

This workflow processes approval and rejection decisions
received through signed webhook requests.

Main operations:

1. Receive a license decision request.
2. Validate the request signature and parameters.
3. Identify the corresponding license record.
4. Process the approval or rejection decision.
5. Update the license status in Google Sheets.
6. Record the decision.
7. Write an audit log entry.
8. Return a confirmation response.

## Key Features

- Automated license expiration monitoring
- Renewal stage evaluation
- Email notifications and escalation
- Signed approval and rejection links
- Webhook-based decision processing
- License status updates
- Approval and rejection tracking
- Audit logging
- Integration with Google Sheets and Gmail

## Workflow Integration

The two workflows operate together.

Workflow 1 identifies licenses requiring attention
and generates signed decision links.

When a recipient selects an approval or rejection
link, the request is sent to Workflow 2.

Workflow 2 validates the request, processes the
decision, updates the corresponding records,
and logs the result.

This integration demonstrates an end-to-end
business process automation scenario.

## Testing & Validation

The workflows were tested using sample license
records and documented execution results.

### Renewal and Escalation Testing

The testing evidence includes:

- License renewal notification
- Workflow execution
- Renewal and escalation processing

### Approval Testing

The testing evidence includes:

- Approval confirmation
- Successful approval workflow execution
- Updated license status
- Approval decision records
- Approval audit log

### Rejection Testing

The testing evidence includes:

- Rejection request email
- Rejection workflow preparation
- Rejection confirmation
- Successful rejection workflow execution
- Updated license status
- Rejection decision records
- Rejection audit log

The screenshots demonstrate the documented
approval and rejection test scenarios.

## Project Structure

### Workflows

The `workflows` directory contains sanitized
JSON exports of the two connected n8n workflows.

- `01_License_Escalation_Public.json`
- `02_License_Approval_Public.json`

### License Escalation Screenshots

The `screenshots-license-escalation` directory
contains evidence of renewal notifications
and escalation workflow execution.

### License Approval Screenshots

The `screenshots-license-approval` directory
contains evidence of approval and rejection
processing, workflow execution, license status
updates, decision records, and audit logs.

## Security Considerations

The publicly shared workflow files have been
sanitized to avoid exposing environment-specific
configuration and sensitive information.

The public versions use configuration placeholders
or environment variables for:

- Request signing secrets
- Webhook URLs
- Google Sheets identifiers
- External service credentials

Users must configure their own credentials,
environment variables, and data sources before
running the workflows.

The published JSON files are intended as
portfolio examples and require configuration
before deployment.

## Related Power BI Dashboard

A related Licenses & Contracts Compliance Dashboard
was developed using Power BI.

The dashboard presents indicators related to:

- License compliance
- Upcoming license expirations
- Pending approvals
- Renewal budgets
- License status distribution

The dashboard complements the automation workflows
by providing a visual overview of license and
contract information.

## Project Outcomes

This project demonstrates practical experience in:

- Business process automation
- Workflow integration
- API and webhook concepts
- JavaScript-based business logic
- Data validation
- Email automation
- Approval workflow management
- Audit logging
- Integration between automation and reporting tools

The solution provides a practical example of
automating administrative processes using n8n.

## Author

Mohammed Sumaili

Management Information Systems Graduate

GitHub:
https://github.com/MohammedSumaili-beep

## Disclaimer

This project is presented for educational and
portfolio demonstration purposes.

Sample data and sanitized workflow configurations
are used in the public repository.
