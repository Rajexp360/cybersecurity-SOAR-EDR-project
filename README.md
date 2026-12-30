# SOC Automation Lab – Endpoint Detection & Response

## Project Overview

This project demonstrates an automated Security Operations Center (SOC) workflow using LimaCharlie EDR and Tines SOAR.
The objective was to detect suspicious endpoint activity, forward security events to an automation platform, generate alerts, and perform automated endpoint isolation.

## Tools & Technologies

- LimaCharlie: Endpoint Detection and Response (EDR)
- Tines: Security Orchestration, Automation and Response (SOAR)
- Slack: Security alert notifications
- Webhooks: Communication between LimaCharlie and Tines
- LaZagne: Simulated credential-access activity for detection testing

## Workflow

1. Configured LimaCharlie and deployed an endpoint sensor.
2. Executed LaZagne in the lab environment for detection testing.
3. Configured detection and response (D&R) rules in LimaCharlie.
4. Forwarded detection events to Tines through a webhook.
5. Processed incoming security events in Tines.
6. Generated automated Slack notifications.
7. Implemented an endpoint isolation option.
8. Sent HTTP requests to LimaCharlie to isolate the endpoint.
9. Verified the isolation status.
10. Tested network access restoration.

## Architecture

LaZagne Execution
       ↓
LimaCharlie Detection
       ↓
Webhook Integration
       ↓
Tines SOAR
       ↓
Security Alert (Slack)
       ↓
Response Action
       ↓
Endpoint Isolation
       ↓
Isolation Verification
       ↓
Network Restoration

## Screenshots

Screenshots documenting the lab setup, detection events, automation workflow, alerting, and endpoint response are available in the `screenshots/` directory.

## Key Learning Outcomes

- Understanding endpoint detection and response.
- Configuring detection and response rules.
- Integrating EDR with SOAR using webhooks.
- Processing security events through automation workflows.
- Building automated security alerting.
- Implementing endpoint isolation and network restoration.
- Understanding practical SOC incident response operations.

## Project Status

Core detection, webhook integration, Slack alerting, and endpoint isolation workflows were implemented and tested.

Email notification delivery requires further configuration due to tenant-level email restrictions.

## Disclaimer

This project was conducted in a controlled home lab environment for educational and cybersecurity learning purposes.

---

 ## Project Screenshots

<details>
<summary><b>1. LimaCharlie Dashboard & Tines Workflow</b></summary>

![LimaCharlie Dashboard](screenshots/01-limacharlie-dashboard.png)

![Tines Workflow](screenshots/02-tines-workflow.png)

![Workflow Architecture](screenshots/Workflow.jpg)

</details>

<details>
<summary><b>2. LaZagne Detection & Webhook Events</b></summary>

![LaZagne Detection Details](screenshots/03-lazagne-detection-details.png)

![Webhook Receiving Events](screenshots/04-webhook-receiving-events.png)

</details>

<details>
<summary><b>3. Slack Alert & Email Notification</b></summary>

![Slack Alert](screenshots/05-slack-alert.png)

![Email Notification](screenshots/10-email-notification.png)

</details>

<details>
<summary><b>4. Detection Rules & Automated Response</b></summary>

![Detection and Response Rule](screenshots/06-detection-and-respond-rule.png)

![Automated Response](screenshots/07-automated-response.png)

</details>

<details>
<summary><b>5. Sensor Isolation & Network Restoration</b></summary>

![Isolation Confirmation](screenshots/08-isolation-confirmation%20.png)

![Sensor Isolation](screenshots/09-sensor-isolation.png)

![Network Restoration](screenshots/11-network-restoration.png)

![Isolation Status 200](screenshots/12-isolation-status-200.png)

</details>
