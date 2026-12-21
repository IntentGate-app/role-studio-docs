---
id: rs.09.navigation-map
title: Navigation map
part: 09-technical-reference
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 2
summary: Every page of Role Studio, where it sits in the navigation and the permission it needs.
---
# Navigation map

Role Studio macOS groups its pages in the sidebar by the kind of work they support. The table lists every page in the order of the sidebar with the access roles that can see it. On a Mac you are the local operator, who holds the Workbench operator role and therefore sees every page in the table.

"(own scope)" means that a business role owner or application owner sees the page but only the data for the business domains or applications they are responsible for in the governance register. What a person may change on a page is a separate question from whether they see it; each page in the user manual says which actions need which access role.

| Group | Page | What it is for | Access roles that see it |
|---|---|---|---|
| Home | My Work | Decisions, validations and assignments waiting for you | Approver, Operator, HR, IAM Product Owner, Management, Role Owner, Application Owner |
| Home | Dashboard | Where the role model stands and what blocks production | Approver, Operator, HR, IAM Product Owner, Management, Role Owner, Application Owner |
| Roles | Business roles | The business role catalogue; each role's page holds its definition, versions and gate decisions | Approver, Operator, HR, IAM Product Owner, Management, Role Owner, Application Owner |
| Roles | Access profiles | Entitlement bundles of one application each | Approver, Operator, HR, IAM Product Owner, Management, Role Owner, Application Owner |
| Roles | Eligibility | Job functions against roles: who holds or may request each role | Approver, Operator, HR, IAM Product Owner, Management, Role Owner, Application Owner |
| Roles | Lifecycle simulation | What the design would assign and remove for joiners, movers, leavers and other events | Operator, HR, IAM Product Owner |
| Discovery | Role mining | Candidates, outliers, sensitive access and limitations found in observed access | Operator, IAM Product Owner, Role Owner (own scope) |
| Discovery | Technical roles | Imported technical roles, such as SAP roles, and their mapping to access profiles | Approver, Operator, IAM Product Owner, Role Owner, Application Owner (own scope) |
| Assurance | Access findings | Intended against observed access, and how each finding is resolved | Operator, IAM Product Owner, Role Owner (own scope), Application Owner (own scope) |
| Assurance | Segregation of duties | Conflicting combinations of access | Approver, Operator, IAM Product Owner, Role Owner (own scope), Application Owner (own scope) |
| Assurance | Responsibilities | The governance register: who is accountable for each domain, application and role | Approver, Operator, HR, IAM Product Owner, Management, Role Owner, Application Owner |
| Data | Imports | Importing extracts, choosing the columns of your extracts, the Design Workbook and import history | Operator |
| Data | Data quality | Data quality findings and quarantined rows | Operator, HR, IAM Product Owner |
| Outputs | Reports & publishing | Excel deliverables, the IGA package, evidence verification and publication | Operator, IAM Product Owner |
| Outputs | Reports for you | Reports addressed to you | Approver, Operator, HR, IAM Product Owner, Management, Role Owner, Application Owner |
| Outputs | Audit trail | The hash-chained audit trail of the project | Operator, IAM Product Owner |

## Pages reached from elsewhere

Four pages are not in the macOS sidebar. Project & members opens from the project switcher in the toolbar (All projects and members), from Settings (Command-comma) and from File › Switch Project. Notifications opens from the bell in the toolbar. My access opens from the account menu (My access and permissions) and shows what your sign-in may see and do. RBAC mapping, which follows a business role through its access profiles and applications down to the entitlements, opens from a link on Business roles.

The menu commands and keyboard shortcuts that lead to these pages on a Mac are listed in [Menus and keyboard shortcuts on a Mac](macos-menus-and-shortcuts.md).
