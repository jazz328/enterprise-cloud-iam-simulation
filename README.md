# Enterprise Cloud Identity & Access Management (IAM) Simulation

**Microsoft Entra ID | Jira Service Management | Identity & Access Management | RBAC | MFA | ITSM**

## Project Overview

This project involved simulating enterprise IT support and Identity & Access Management (IAM) workflows using Microsoft Entra ID and Jira Service Management.

The simulation focused on user provisioning, access management, authentication security, troubleshooting, and IT incident management. Through these exercises, I practiced administering user identities, applying role-based access controls, investigating authentication activity, and managing technical support incidents through structured ticketing workflows.

The objective was to gain hands-on experience with cloud identity administration and common IT support operations in a simulated enterprise environment.

## Technologies & Tools

| Technology | Purpose |
|---|---|
| Microsoft Entra ID | Cloud identity and user account management |
| Security Groups | Group-based access management and RBAC |
| Multi-Factor Authentication (MFA) | Authentication security |
| Entra ID Sign-in Logs | Authentication monitoring and troubleshooting |
| Jira Service Management | IT service management and incident tracking |

## Project Implementation

### 1. User Provisioning & Access Management

Configured employee identity attributes in Microsoft Entra ID as part of a simulated Day 1 employee onboarding workflow.

**Activities performed:**
- Configured internal user identity attributes, including first name, last name, job title, and department.
- Practiced employee account provisioning and onboarding procedures.
- Created the `SG-Finance-Users` Security Group.
- Used group-based access management to demonstrate Role-Based Access Control (RBAC) and least-privilege access principles.

**User Onboarding**
<img width="1920" height="912" alt="01-entra-user-onboarding" src="https://github.com/user-attachments/assets/6d137f8a-e1c9-4702-aa49-5d89619c64dd" />




**RBAC Security Group**
<img width="1920" height="916" alt="02-entra-rbac-security-group" src="https://github.com/user-attachments/assets/d7e15f73-9a42-408d-a6eb-db7d0da67de7" />



### 2. Authentication Monitoring & MFA Troubleshooting

Investigated authentication activity and practiced managing user authentication methods within Microsoft Entra ID.

**Activities performed:**
- Reviewed interactive Entra ID Sign-in Logs to investigate authentication attempts.
- Examined failed and interrupted sign-in statuses and associated error codes.
- Practiced MFA troubleshooting through user authentication method management.
- Worked with the **Require re-register MFA** administrative control.
- Practiced the **Revoke sessions** action to invalidate existing authentication sessions.

**Sign-in Log Audit**
<img width="1920" height="917" alt="03-entra-signin-log-audit" src="https://github.com/user-attachments/assets/6787035f-c7b8-4fc0-918d-4b6e305e6100" />


**MFA Management & Troubleshooting**
<img width="1920" height="919" alt="04-entra-mfa-reset" src="https://github.com/user-attachments/assets/eadbf320-fd5c-49a8-9191-6174a360e238" />


### 3. IT Service Management & Incident Handling

Used Jira Service Management to simulate end-to-end IT support ticket workflows, including incident documentation, prioritization, troubleshooting, and escalation.

**Activities performed:**
- Created and documented simulated IT support incidents.
- Prioritized incidents based on urgency, business impact, and SLA considerations.
- Applied structured diagnostic workflows to investigate reported technical issues.
- Documented troubleshooting findings and support actions.
- Escalated a simulated VPN/DNS connectivity incident to Tier 2 Network Engineering.
- Monitored incident statuses through the Jira Service Management ticket queue.

**Simulated incidents included:**

| Incident | Support Activity |
|---|---|
| Day 1 Employee Onboarding | Account provisioning and initial access support |
| MFA / Account Lockout | Authentication troubleshooting and account recovery |
| VPN / DNS Failure | Connectivity troubleshooting and Tier 2 escalation |

**VPN/DNS Incident Escalation**
<img width="1920" height="783" alt="05-jira-vpn-incident-escalation" src="https://github.com/user-attachments/assets/ed9c8fa2-9a3b-4a9e-85d6-6e1f219eabae" />


**ITSM Ticket Queue**
<img width="1917" height="922" alt="06-jira-itsm-ticket-queue" src="https://github.com/user-attachments/assets/5367e271-ef3d-4258-87fa-3c34bcce466c" />


## Skills Demonstrated

**Identity & Access Management**
- Microsoft Entra ID Administration
- User Provisioning and Account Management
- Role-Based Access Control (RBAC)
- Security Group Management
- Least-Privilege Access Principles

**Authentication & Security**
- Multi-Factor Authentication (MFA)
- Authentication Method Management
- Sign-in Log Monitoring
- Authentication Troubleshooting
- Session Revocation

**IT Support & Service Management**
- IT Service Management (ITSM)
- Jira Service Management
- Incident Documentation
- Ticket Prioritization
- SLA and Business Impact Awareness
- Technical Troubleshooting
- Incident Escalation
- VPN and DNS Troubleshooting

## Project Outcome

Completed a simulated enterprise IAM and IT service management workflow covering employee onboarding, identity provisioning, group-based access management, MFA administration, authentication monitoring, and IT incident handling.

The project provided hands-on experience working across Microsoft Entra ID and Jira Service Management while developing practical skills relevant to enterprise IT support, identity administration, and cybersecurity operations.

## Future Enhancements

Potential improvements and additional capabilities to explore:

- Incorporate AI-assisted IT incident classification and ticket triage.
- Explore AI-assisted analysis of Microsoft Entra ID authentication logs.
- Develop AI-assisted troubleshooting recommendations for common IAM incidents.
- Explore Python and API integrations to automate repetitive IT support workflows.

*These enhancements are planned areas for future development and are not part of the current implementation.*
