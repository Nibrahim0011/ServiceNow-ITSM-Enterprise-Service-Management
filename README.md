# ServiceNow ITSM | Enterprise Service Management

![ServiceNow](https://img.shields.io/badge/ServiceNow-ITSM-81B5A1?style=for-the-badge)
![ITIL](https://img.shields.io/badge/Framework-ITIL-blue?style=for-the-badge)
![Business Analysis](https://img.shields.io/badge/Business-Analysis-orange?style=for-the-badge)
![Environment](https://img.shields.io/badge/Environment-Developer_Instance-green?style=for-the-badge)

## 📌 Project Overview

This hands-on project demonstrates the configuration and application of core IT Service Management (ITSM) processes within a ServiceNow Personal Developer Instance (PDI).

The project simulates an enterprise IT environment where incidents, employee service requests, infrastructure changes, and operational performance are managed through structured ITIL-aligned processes.

The objective is to demonstrate practical ServiceNow experience while connecting technical platform capabilities to business requirements, operational efficiency, process improvement, and IT service delivery.

## 🛠️ Technologies and Skills

| Technology / Skill | Application |
|---|---|
| ServiceNow ITSM | Enterprise service management |
| ServiceNow Catalog Builder | Self-service catalog configuration |
| ITIL | IT service management processes |
| Business Analysis | Requirements and process analysis |
| Change Management | Risk assessment and authorization |
| Reporting and Analytics | Operational performance monitoring |
| Workflow Management | Process execution and approval |
| Troubleshooting | Platform validation and configuration |

---

## 01 — Incident Management

### Business Scenario

An employee reported that Microsoft Outlook could not connect to the Exchange server, preventing access to email through the desktop application.

### Configuration

| Field | Value |
|---|---|
| Incident Number | INC0010003 |
| Caller | Abel Tuter |
| Category | Software |
| Subcategory | Application Error |
| Service | Email |
| Impact | 2 — Medium |
| Urgency | 2 — Medium |
| Priority | 3 — Moderate |
| State | Resolved |

### Incident Lifecycle

```mermaid
flowchart LR
    A[New] --> B[In Progress]
    B --> C[Investigation]
    C --> D[Resolved]
    D --> E[Closed]
```

### Work Notes

The simulated investigation identified a potentially corrupted Outlook profile. The employee was instructed to use Outlook Web Access as a temporary workaround while the issue was investigated.

### Resolution

The simulated remediation involved rebuilding the Outlook profile and removing and reconfiguring the Exchange account. The resolution scenario documented restored Outlook functionality and user confirmation.

### Screenshot

<!-- Insert completed incident screenshot with work notes and resolution information here. -->

### Business Value

Incident Management supports the structured identification, prioritization, assignment, investigation, and resolution of unplanned IT service interruptions. By documenting work notes and resolution information, ServiceNow creates an auditable record of technical activities and supports accountability across IT support teams. This process matters in enterprise environments because it helps minimize downtime, improve communication, maintain service continuity, and provide historical information that can support future troubleshooting and problem management.

---

## 02 — Service Catalog Management

### Catalog Item: New Laptop Request

A self-service catalog item designed to allow employees to request new or replacement laptops without manually contacting the IT help desk.

### Business Requirements

| Requirement | Description |
|---|---|
| BR-001 | Employees can submit a laptop request |
| BR-002 | Requester identification is required |
| BR-003 | Business justification is required |
| BR-004 | Required delivery date is captured |
| BR-005 | Employees can select a preferred laptop model |
| BR-006 | Request review and delivery timelines are communicated |

### Catalog Variables

| Variable | Type | Mandatory |
|---|---|---|
| Requester Name | Single-line Text | Yes |
| Business Justification | Multi-line Text | Yes |
| Required By Date | Date | Yes |
| Laptop Model Preference | Select Box | No |

### Laptop Model Options

- Standard
- Developer
- Executive

### Service Delivery Expectations

| Activity | Expected Timeline |
|---|---|
| Request review | Within 2 business days |
| Delivery after approval | 5–7 business days |

### Screenshot

![New Laptop Request configuration](screenshots/service-catalog.png)

### Business Value

Service Catalog Management provides employees with a standardized self-service interface for requesting IT products and services. The New Laptop Request catalog item translates business requirements into structured form fields, mandatory information, and predefined selection options. This process matters because it improves request accuracy, reduces repetitive help desk interactions, minimizes incomplete submissions, and supports consistent fulfillment. From a Business Analyst perspective, it demonstrates how stakeholder needs can be translated into functional platform configurations and standardized service delivery processes.

---

## 03 — Change Management and Approval

### Business Scenario

A simulated monthly security patch deployment was submitted for Windows workstations to demonstrate controlled infrastructure changes and approval governance.

### Change Configuration

| Field | Value |
|---|---|
| Change Number | CHG0030001 |
| Change Model | Normal |
| Category | Software |
| Priority | 4 — Low |
| Risk | Low |
| Impact | 3 — Low |
| Assignment Group | Help Desk |
| Approval Status | Approved |
| Final State | Scheduled |

### Change Planning

The change request was configured to address the following planning requirements:

- Business justification
- Implementation planning
- Risk and impact analysis
- Backout planning
- Testing requirements
- Maintenance scheduling
- Change authorization

### Approval Workflow

```mermaid
flowchart LR
    A[New] --> B[Assess]
    B --> C[Authorize]
    C --> D[Scheduled]
    D -.-> E[Implement]
    E -.-> F[Review]
    F -.-> G[Closed]
    style D fill:#238636,color:#ffffff
```

The change request successfully progressed through assessment and authorization and reached the Scheduled state.

Implementation, review, and closure were outside the scope of this exercise.

### Screenshot

![Approved and scheduled change request](screenshots/change-approval.png)

### Business Value

Change Management supports the controlled evaluation, authorization, and scheduling of modifications to enterprise infrastructure and applications. By documenting business justification, implementation plans, testing procedures, risks, and backout strategies, organizations can evaluate changes before they affect production services. This process matters because unauthorized or poorly coordinated changes can cause outages, security vulnerabilities, and operational disruptions. The approval workflow demonstrates the importance of governance, stakeholder accountability, risk mitigation, and auditability within enterprise IT environments.

---

## 04 — Reporting and Operational Analytics

Three ServiceNow reports were developed to demonstrate operational visibility, incident analysis, and IT service performance monitoring.

### Report 1: Incident Volume by Priority

| Configuration | Value |
|---|---|
| Data Source | Incident |
| Visualization | Bar Chart |
| Group By | Priority |
| Aggregation | Count |
| Date Filter | Created on or after November 17, 2026 |
| Report Date | December 17, 2026 |

#### Results

| Priority | Incident Count |
|---|---:|
| Priority 3 — Moderate | 1 |
| Total | 1 |

![Incident Volume by Priority](screenshots/incident-volume-by-priority.png)

[View PDF Report](reports/incident-volume-by-priority.pdf)

### Business Value

The Incident Volume by Priority report supports the monitoring and analysis of incident demand across different severity levels. By grouping incidents according to priority and applying a date filter, IT managers can identify service demand, evaluate incident severity distributions, and support resource allocation decisions. This report matters because operational visibility enables management to identify emerging trends and prioritize support resources. The lab report contains one moderate-priority incident within the selected reporting period.

---

### Report 2: Mean Time to Resolution (MTTR)

| Configuration | Value |
|---|---|
| Data Source | Incident |
| Visualization | Bar Chart |
| Group By | Assignment Group |
| Aggregation | Average |
| Metric | Resolve Time |
| Filter | State = Resolved OR Closed |

![Mean Time to Resolution](screenshots/mean-time-to-resolution.png)

[View PDF Report](reports/mean-time-to-resolution.pdf)

### Business Value

Mean Time to Resolution measures how long incidents take to resolve and allows IT organizations to compare resolution performance across support groups. This report supports the identification of operational bottlenecks, potential resource constraints, and opportunities for process improvement. Monitoring resolution performance is important because prolonged service interruptions can affect employee productivity, customer satisfaction, and business operations. The report demonstrates how ServiceNow can support performance measurement through grouped incident data and aggregation.

---

### Report 3: Open Incidents by Assigned Agent

| Configuration | Value |
|---|---|
| Data Source | Incident |
| Visualization | Bar Chart |
| Group By | Assigned To |
| Aggregation | Count |

![Incidents by Assigned Agent](screenshots/open-incidents-by-assigned-agent.png)

[View PDF Report](reports/open-incidents-by-assigned-agent.pdf)

### Business Value

The incident assignment report supports workload analysis by displaying the distribution of incidents across individual support agents. It also identifies records without an assigned agent, which may require additional review or routing. This process matters because uneven workload distribution and unassigned incidents can contribute to resolution delays, operational inefficiencies, and missed service commitments. The report demonstrates how ServiceNow reporting can assist managers with resource planning and accountability.

---

## 📊 Reporting Summary

| Report | Business Objective | Status |
|---|---|---|
| Incident Volume by Priority | Monitor incident severity and demand | Exported |
| Mean Time to Resolution | Evaluate resolution performance | Exported |
| Incidents by Assigned Agent | Analyze incident distribution | Exported |

### Reporting Validation and Limitations

- The incident priority report uses a fixed date filter rather than a dynamic rolling 30-day period.
- The MTTR report filters resolved and closed incidents. Time-unit formatting requires additional validation.
- The assigned-agent report contains 19 records with no assigned agent.
- The assigned-agent PDF does not display an active or open-state filter. Therefore, its results should not be treated as a verified count of exclusively open incidents until the filter is confirmed.
- All reporting results originate from a development instance containing simulated and demonstration data.

---

## 📚 ITIL Concepts

| Concept | Purpose |
|---|---|
| Incident Management | Restore interrupted services |
| Problem Management | Identify and address underlying causes |
| Change Management | Control and authorize IT changes |
| Service Request Management | Fulfill standardized user requests |
| Service Level Agreement | Define service performance commitments |
| CMDB | Maintain configuration item records and relationships |
| Knowledge Management | Document and share reusable solutions |
| MTTR | Measure average incident resolution time |

---

## 💼 Business Analyst Competencies Demonstrated

- Business and functional requirements definition
- Business process analysis
- ServiceNow platform configuration
- Incident lifecycle analysis
- Service request form design
- Mandatory field requirements
- Workflow and approval analysis
- Risk and impact assessment
- Operational reporting
- Data validation
- Troubleshooting and issue resolution
- Technical documentation

## 🔍 Challenges and Lessons Learned

### ServiceNow Form Views

The initial incident form opened in the Self-Service view, which limited access to administrative fields. Switching to the appropriate incident view enabled access to categorization, prioritization, assignment, and resolution fields.

### Resolution Validation

The Known Error resolution classification triggered a validation requirement for an associated knowledge article. Correcting the resolution classification demonstrated the importance of understanding business rules and platform validation.

### Change Approval Requirements

The change request required an assignment group before progressing through assessment and authorization. Resolving the mandatory field requirement enabled the request to advance to Scheduled.

### Reporting Accuracy

The reporting exercises demonstrated that appropriate filters, aggregation methods, grouping, and metric definitions are essential for producing meaningful operational reports.

---

## 📁 Repository Structure

```
ServiceNow-ITSM-Portfolio/
│
├── README.md
│
├── screenshots/
│   ├── incident-resolution.png
│   ├── service-catalog.png
│   ├── change-approval.png
│   ├── incident-volume-by-priority.png
│   ├── mean-time-to-resolution.png
│   └── open-incidents-by-assigned-agent.png
│
└── reports/
    ├── incident-volume-by-priority.pdf
    ├── mean-time-to-resolution.pdf
    └── open-incidents-by-assigned-agent.pdf
```

## 🎥 Project Demonstration

Loom video walkthrough: Coming soon.

## 🚀 Future Enhancements

- Configure automated service request approval flows.
- Develop a centralized ITSM dashboard.
- Configure SLA monitoring and escalation rules.
- Implement problem management scenarios.
- Create knowledge base articles.
- Develop requirements traceability and UAT documentation.
- Validate dynamic reporting filters and duration formatting.

## 👤 Author

**Nabil Ibrahim**

Business Analyst | ServiceNow | ITSM | Enterprise Applications | Agile

## Disclaimer

This project was developed in a ServiceNow Personal Developer Instance for educational and professional portfolio purposes. All incidents, requests, changes, and remediation activities represent simulated enterprise scenarios rather than production activities.
