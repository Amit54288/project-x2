# Employee-IT-Self-Service-Knowledge-Recommendation-Portal


## 1. Project Overview

The **Employee IT Self-Service & Knowledge Recommendation Portal** is a ServiceNow-based application designed to simplify IT support operations within an organization.

The portal allows employees to search for IT troubleshooting solutions, read knowledge articles, report technical issues, request hardware and software, and track their submitted requests without directly contacting the IT support team for every problem.

The application also helps IT support agents manage incidents and enables IT managers to monitor and approve service requests.

**Project Type:** ServiceNow ITSM Project  
**Platform:** ServiceNow Personal Developer Instance (PDI)  
**Application Area:** IT Service Management (ITSM)

---

## 2. Problem Statement

In many organizations, employees depend on the IT support team for common technical problems such as:

- Microsoft Outlook not opening.
- VPN connection failures.
- Slow laptop performance.
- Password reset requirements.
- Wi-Fi and network connectivity issues.
- Hardware and software requirements.

Handling every issue manually increases the workload of IT support teams and delays issue resolution.

This project addresses these challenges by providing a centralized self-service portal where employees can find solutions, report incidents and submit service requests.

---

## 3. Project Objectives

- Develop a centralized IT self-service portal for employees.
- Provide a knowledge base containing IT troubleshooting articles.
- Enable employees to report technical issues through a Record Producer.
- Automate software request approvals using Flow Designer.
- Provide hardware and software request functionality through Service Catalog.
- Allow employees to track their incidents and service requests.
- Provide role-based access for employees, IT agents and IT managers.
- Improve IT support efficiency through automation and self-service.

---

## 4. User Roles

| User Role | Responsibilities |
|---|---|
| Employee | Search knowledge articles, report incidents, submit service requests and track requests. |
| IT Support Agent | Handle incidents, update ticket status and assist employees. |
| IT Manager | Approve software requests and monitor IT support activities. |
| Administrator | Configure users, roles, tables, workflows and portal components. |

---

## 5. Technologies and ServiceNow Concepts

| Technology / Concept | Purpose |
|---|---|
| ServiceNow Platform | Main application development platform |
| ITSM | Incident and service request management |
| Knowledge Management | Store and manage troubleshooting articles |
| Service Catalog | Provide hardware and software request forms |
| Record Producer | Create incidents through employee-facing forms |
| Flow Designer | Automate approvals and task creation |
| Service Portal | Build the employee-facing interface |
| ACLs and User Criteria | Control access to records and knowledge articles |

---

# 6. Project Implementation – Phase-wise

## Phase 1 – Prepare ServiceNow PDI

**Objective:** Prepare the ServiceNow development environment.

Activities:
- Set up and access the ServiceNow Personal Developer Instance.
- Explore the Application Navigator.
- Verify availability of Service Portal, Knowledge Management, Incident Management, Service Catalog, Flow Designer and Reports.
- Verify administrative access.
- Create a local project folder for screenshots, configuration notes and documentation.

**Outcome:** ServiceNow development environment prepared for implementation.

## Phase 2 – Design Users and Roles

**Objective:** Establish the different users and responsibilities in the application.

Activities:
- Create test users for Employee, IT Support Agent and IT Manager.
- Configure appropriate roles and permissions.
- Create an IT Support Team group.
- Add the IT support agent to the support group.
- Prepare users for testing different application functionalities.

**Important ServiceNow tables:**
- `sys_user`
- `sys_user_group`
- `sys_user_grmember`
- `sys_user_has_role`

**Outcome:** User structure and support group established for the project.

## Phase 3 – Configure Knowledge Management

**Objective:** Provide employees with a centralized knowledge base containing troubleshooting solutions.

### Knowledge Base

Created a Knowledge Base named:

**Employee IT Help Center**

### Knowledge Categories

- Email Support
- Network Support
- Hardware Support
- Software Support
- Account Support

### Knowledge Articles

| Article | Category | Purpose |
|---|---|---|
| Outlook Not Opening | Email Support | Troubleshoot Outlook startup problems |
| VPN Connection Failed | Network Support | Resolve VPN connectivity issues |
| Laptop Running Slowly | Hardware Support | Improve laptop performance |
| How to Reset Your Password | Account Support | Guide employees through password reset |

Activities:
- Create a Knowledge Base.
- Configure knowledge categories.
- Create and publish troubleshooting articles.
- Configure knowledge access and permissions.
- Test article visibility for employees.

**Important table:** `kb_knowledge`

**Outcome:** Employees can access published troubleshooting articles to resolve common IT problems.

## Phase 4 – Incident Management and Record Producer

**Objective:** Allow employees to report IT problems through a structured portal form.

### Record Producer

Created a Record Producer named:

**Report an IT Issue**

**Target table:** `incident`

### Variables

| Variable | Type | Purpose |
|---|---|---|
| Issue Summary | Single Line Text | Capture issue title |
| Issue Description | Multi Line Text | Capture issue details |
| Issue Category | Select Box | Select issue category |
| Issue Urgency | Select Box | Select urgency |

### Record Producer Script

```javascript
current.short_description = producer.issue_summary;
current.description = producer.issue_description;
current.category = producer.issue_category;
current.urgency = producer.issue_urgency;
current.caller_id = gs.getUserID();
current.contact_type = 'self-service';
```

Activities:
- Use the existing Incident table.
- Create the Record Producer.
- Configure variables for issue details.
- Map submitted variables to Incident fields.
- Automatically populate the caller with the logged-in user.
- Test incident creation through the form.

**Important table:** `incident`

**Outcome:** Employees can report technical problems through a self-service form, creating incident records in ServiceNow.

## Phase 5 – Service Catalog

**Objective:** Allow employees to request IT hardware and software through the Service Catalog.

### 1. Software Installation Request

Created a catalog item named:

**Software Installation Request**

Variables:

| Variable | Type |
|---|---|
| Requested For | Reference – User |
| Software Name | Select Box |
| Business Justification | Multi Line Text |
| Required Date | Date |
| Other Software | Single Line Text |

Software choices:
- Microsoft Office
- Visual Studio Code
- Google Chrome
- Adobe Reader
- Other

Implemented Catalog Client Scripts to show the Other Software field only when the employee selects the Other option.

### 2. Hardware Request

Created a catalog item named:

**Hardware Request**

Variables:

| Variable | Type |
|---|---|
| Requested For | Reference – User |
| Hardware Type | Select Box |
| Quantity | Integer |
| Business Justification | Multi Line Text |
| Required Date | Date |

Hardware choices:
- Laptop
- Keyboard
- Mouse
- Monitor
- Headset

Activities:
- Create catalog items.
- Configure catalog variables.
- Configure mandatory fields.
- Implement conditional field visibility.
- Test catalog item submissions.

**Important ServiceNow tables:**
- `sc_cat_item`
- `sc_request`
- `sc_req_item`
- `sc_item_option`

**Outcome:** Employees can submit hardware and software requests through the Service Catalog.

## Phase 6 – Flow Designer Automation

**Objective:** Automate software request approvals and incident assignment.

### Flow 1 – Software Request Approval Flow

**Trigger:** Service Catalog submission for Software Installation Request.

Workflow:

1. Employee submits a software installation request.
2. Flow Designer starts the approval process.
3. Approval is requested from the IT Manager.
4. The flow checks the approval result.
5. If approved, an IT Catalog Task is created and assigned to the IT Support Team.
6. If rejected, the request follows the rejection path and the employee is notified.

**Actions used:**
- Ask for Approval
- If
- Create Catalog Task
- Send Email
- Update Record, where applicable

### Flow 2 – Incident Auto Assignment Flow

**Trigger:** New Incident record is created.

Workflow:

1. Employee submits an IT issue.
2. A new incident is created.
3. Flow Designer checks the incident category.
4. The incident is assigned to the appropriate support group.
5. The IT support team can process the incident.

Example assignment logic:

| Incident Category | Assignment Group |
|---|---|
| Software | IT Support Team |
| Hardware | IT Support Team |
| Network | Network Support Team |
| Other supported categories | Appropriate support group |

Activities:
- Create flows using Flow Designer.
- Configure record and Service Catalog triggers.
- Configure approval actions.
- Use data pills to access trigger information.
- Create catalog tasks after approval.
- Configure conditional assignment logic.
- Test approval and rejection scenarios.

**Outcome:** Software approvals and incident assignment are automated using Flow Designer.

## Phase 7 – Employee Service Portal

**Objective:** Build a centralized employee-facing portal for accessing IT services.

### Portal Configuration

Portal Name: **Employee IT Help Center**

URL Suffix: `ithelp`

Homepage ID: `it_home`

Menu Name: `Employee IT Menu`

### Portal Navigation

The portal menu is designed to provide access to:

- Home
- Knowledge Base
- Report an Issue
- Request Software
- Request Hardware
- My Incidents
- My Requests

### Homepage Components

| Component | Purpose |
|---|---|
| Welcome Message | Introduce the employee portal |
| Knowledge Search | Search troubleshooting articles |
| Popular Articles | Display useful knowledge articles |
| Report an Issue | Open the Incident Record Producer |
| Request Software | Open the software catalog item |
| Request Hardware | Open the hardware catalog item |
| My Incidents | Display the employee's incidents |
| My Requests | Display submitted service requests |
| SC Categories | Allow employees to browse catalog categories |

Activities:
- Create the Service Portal.
- Configure the portal URL suffix.
- Create the employee navigation menu.
- Create the homepage.
- Add and arrange portal widgets.
- Configure links to knowledge articles, incidents and catalog items.
- Configure employee request tracking.
- Test portal access and functionality.

**Important ServiceNow concepts:**
- Service Portal
- Portal Pages
- Widgets
- Containers
- Rows and Columns
- Service Portal Menus

**Outcome:** A centralized employee-facing portal is configured to access IT knowledge, report incidents and submit service requests.

---

# 7. System Architecture

The application follows a layered architecture in which the employee-facing Service Portal interacts with ServiceNow application modules, automation components and database tables.

```mermaid
flowchart TB
    A["Employees / IT Agents / IT Managers"]

    B["Employee IT Self-Service Portal"]

    C["Knowledge Management"]
    D["Incident Management"]
    E["Service Catalog"]

    F["Flow Designer"]
    G["Business Rules / Client Scripts"]
    H["ACLs / User Criteria"]

    I[("ServiceNow Database")]

    A --> B

    B --> C
    B --> D
    B --> E

    D --> F
    E --> F

    F --> I
    C --> I
    D --> I
    E --> I

    G --> C
    G --> D
    G --> E

    H --> B
    H --> I
```

### Architecture Components

| Layer | Components | Responsibility |
|---|---|---|
| User Layer | Employee, IT Agent, IT Manager | Interact with the application |
| Presentation Layer | Service Portal | Provide employee-facing interface |
| Application Layer | Knowledge, Incident, Service Catalog | Handle core ITSM functionality |
| Automation Layer | Flow Designer, Business Rules, Client Scripts | Automate workflows and validations |
| Security Layer | ACLs, User Criteria, Roles | Control access |
| Data Layer | ServiceNow Tables | Store application records |

### Important Database Tables

| Table | Purpose |
|---|---|
| `sys_user` | Stores user information |
| `sys_user_group` | Stores support groups |
| `kb_knowledge` | Stores knowledge articles |
| `incident` | Stores IT incidents |
| `sc_cat_item` | Stores catalog items |
| `sc_request` | Stores service requests |
| `sc_req_item` | Stores requested items |
| `sysapproval_approver` | Stores approval records |

---

# 8. Application Workflow

The following workflow explains how an employee uses the application.

```mermaid
flowchart TD
    A["Employee Logs In"]
    B["Opens Employee IT Help Center"]
    C["Searches for IT Problem"]
    D{"Solution Found?"}

    E["Reads Knowledge Article"]
    F["Follows Troubleshooting Steps"]
    G{"Problem Resolved?"}

    H["Submits Incident"]
    I["Incident Created"]
    J["Assigned to IT Support Team"]
    K["IT Agent Works on Incident"]

    L["Submits Software / Hardware Request"]
    M{"Software Request?"}
    N["IT Manager Approval"]
    O{"Approved?"}
    P["Create IT Catalog Task"]
    Q["Notify Employee of Rejection"]
    R["Track Request Status"]

    S["Problem Resolved"]

    A --> B --> C --> D

    D -->|Yes| E --> F --> G
    G -->|Yes| S
    G -->|No| H

    D -->|No| H
    H --> I --> J --> K

    B --> L --> M
    M -->|Yes| N --> O
    O -->|Yes| P --> R
    O -->|No| Q
    M -->|No| R
```

### Workflow Explanation

1. Employee logs into the Employee IT Help Center.
2. Employee searches for a technical problem.
3. If a relevant article exists, the employee follows the troubleshooting steps.
4. If the issue remains unresolved, the employee submits an incident.
5. The incident is assigned to the appropriate IT support group.
6. Employees can also submit hardware and software requests.
7. Software requests go through IT Manager approval.
8. Approved software requests generate an IT Catalog Task.
9. Employees can track their submitted incidents and requests.












This project is developed as a practical learning and portfolio project to demonstrate ServiceNow administration, configuration, automation and development concepts.
