---
id: rs.01.glossary
title: Glossary
part: 01-product-overview
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 4
summary: The terms Role Studio uses, defined once for both editions.
---
# Glossary

This glossary is the single place where Role Studio terms are defined. Other pages use these words in exactly this sense and link here rather than repeating a definition.

| Term | Meaning in Role Studio |
|---|---|
| Access finding | The result of comparing intended access with observed access for one person and one entitlement: expected and present, present but not justified, or required but missing. Shown on the Access findings page. |
| Access profile | A bundle of entitlements from exactly one application. Application owners maintain the profiles of their applications; role owners link profiles to business roles. |
| Access role | What a signed-in person may do in Role Studio, such as Workbench operator, HR, IAM Product Owner, Business Role Owner, Application Owner, Governance approver or Management viewer. An access role is not a business role. |
| Approval gate | One of the seven decision steps a business role passes through: initiation, discovery, engineering, validation, approval, publication and periodic review. Each gate has an accountable governance role. |
| As-of date | See evaluation date. |
| Automatic role | A business role that people receive because they meet its eligibility rule, without a request. Birthright and many functional roles are automatic. |
| Birthright role | An automatic role in tier 1 (general birthright, for everyone) or tier 2 (organisational birthright, derived from the department or division a person belongs to). |
| Business role | A role defined in business terms, for a job or group of people, that grants access through the access profiles linked to it. Business roles are versioned and governed through the approval gates. |
| Candidate | A pattern found by role mining that could become a business role. A candidate is a recommendation and never a role in its own right. |
| Demonstration data | The fictional company Northwind Appliances, which you can load into a project to learn the product. It contains no real people or systems. |
| Design Workbook | An Excel workbook of the current role design, downloaded at a numbered design revision so it can be reviewed or edited offline and applied again. |
| Eligibility rule | A rule that says which people should hold a business role, based on HR attributes such as job function, organisation unit, legal entity or location. |
| Entitlement | A single grant in an application or directory: a group, an application role, a licence or, for SAP, a role. Entitlements are the lowest level a business role is built from, apart from fine-grained permissions. |
| Evaluation date | The date on which a project evaluates eligibility, exceptions, register validity, readiness and reconciliation. It only moves forward, and the evaluation at the previous date is recorded when it moves. |
| Governance party | A person, team or function that can hold responsibilities in the governance register. A signed-in person acts in governance only through the party their sign-in is mapped to. |
| Governance register | The record of who is accountable, responsible, consulted or informed for each business domain, application and role. Confirmed entries count. Decisions by a party whose entry is proposed or disputed count provisionally and keep the role from becoming production-ready; vacant, missing, conflicting and retired entries do not count. |
| Governance-ready role | A role is governance-ready when the governance register resolves a confirmed owner for each of the three accountabilities it requires, for the role's business domain or the role itself on today's date: Business Role Owner, Business Authority Owner and Risk & Compliance. If any of them is proposed, disputed, vacant, missing or in conflict, the role is not governance-ready and the Blocking column names which. Governance-ready is about ownership only; it is not approval and not production readiness. |
| IGA package | The vendor-neutral export of the role model (role definitions, eligibility rules, profiles, entitlements and segregation-of-duties rules) for implementation in an identity governance platform. |
| Local operator | The person signed in to Role Studio macOS. The sign-in belongs to the Mac's user account and is not a corporate identity. |
| Observed access | Access that people hold according to the account and entitlement extracts imported from applications and directories. |
| On-demand role | A business role that a person receives only through an approved request. Specialist roles are always on demand. |
| Outlier | A person whose access differs markedly from the people they are compared with. Outliers are findings for review, not errors. |
| Production-ready role | A business role that passes every readiness check: completed approval gates with verified evidence, confirmed owners, no unresolved segregation-of-duties conflict and reconciled access. Approval alone does not make a role production-ready. |
| Project | A self-contained piece of work with its own imported sources, design, governance register, decisions, history, audit trail and results, isolated from every other project. |
| Quarantine | Where rows that cannot be trusted are kept when a file is imported. They are listed with the reason and are never silently corrected. What is shown of the row depends on the edition, as described below the table. |
| Readiness check | One of the checks a business role must pass before it can be published as production-ready. The dashboard counts the roles failing each check. |
| Reconciliation | The comparison of intended access with observed access that produces access findings. |
| Segregation of duties (SoD) | The rule that certain combinations of access must not be held by one person. Role Studio reports conflicts within roles and between the access people hold. |
| Technical role | A role that exists in an application or IGA platform, such as an SAP role. Technical roles are imported as observed objects and are never business roles; they can be mapped to access profiles. |
| Tier | The four-level classification of business roles: tier 1 general birthright, tier 2 organisational birthright, tier 3 functional business role and tier 4 specialist role. Tiers classify roles; they do not decide which access wins. |

On a Mac the quarantine keeps each row as it was delivered.

