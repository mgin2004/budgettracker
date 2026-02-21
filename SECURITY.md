# Information Security Policy

**Last updated:** February 2026

## Purpose

This Information Security Policy describes the security principles and practices used to protect information processed by this application. The application is a **personal, non-commercial budgeting and financial tracking tool** operated by a single individual.

The purpose of this policy is to identify, mitigate, and monitor information security risks in a manner proportional to the scope, scale, and risk profile of the application.

---

## Scope

This policy applies to all systems, data, and processes associated with the application, including:

- Application source code
- Application database
- Financial data accessed via Plaid
- Credentials, access tokens, and configuration secrets

---

## Security Governance

- The application is developed, operated, and maintained by a single individual.
- Security decisions are reviewed and implemented directly by the application owner.
- Changes to data handling or infrastructure are reviewed for security impact prior to deployment.

---

## Risk Identification

Information security risks are identified through:

- Review of application architecture and data flows
- Awareness of common web application security risks
- Consideration of third-party dependencies and integrations (e.g., Plaid)

---

## Risk Mitigation Controls

The following controls are implemented to mitigate identified risks:

### Access Control
- Access to the application, database, and infrastructure is restricted to the application owner.
- No public or shared user accounts exist.
- Administrative access is protected by strong authentication mechanisms.

### Credential Management
- Sensitive credentials (API keys, access tokens) are stored using environment variables.
- Secrets are not hard-coded or committed to source control.
- Access tokens are limited to the minimum scope required.

### Data Protection
- Financial data is stored locally and is not shared with third parties.
- Data access is limited to the application itself.
- HTTPS is used where applicable to protect data in transit.

### Third-Party Risk Management
- Plaid is used as the sole third-party financial data provider.
- Plaid’s security and compliance documentation is relied upon for bank connectivity and data transmission.

---

## Monitoring and Review

- Application behavior and data usage are monitored during regular use.
- Errors or unexpected behavior are reviewed promptly.
- Security practices are reviewed periodically during development and ongoing use.

---

## Incident Response

Given the personal, single-user nature of the application:

- Security incidents would be handled directly by the application owner.
- Actions may include revoking access tokens, resetting credentials, and deleting stored data.
- No external users or customer notifications are required.

---

## Policy Review

- This policy is reviewed periodically to ensure it remains appropriate for the application’s scope and functionality.
- Updates may be made to reflect changes in technology or data handling practices.

---

## Intended Use

This application is intended for **personal use only** and is not offered as a public or commercial service.

---

## Contact

For questions regarding this policy, contact:

**Email:** mgin2004@yahoo.com
