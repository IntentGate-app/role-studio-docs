---
id: rs.04.technical-roles
title: Technical roles
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 11
summary: Exploring imported technical roles and mapping them to access profiles.
---
# Technical roles

Technical roles are the roles that already exist inside applications and identity governance platforms: SAP single and composite roles, application roles, the technical roles of an existing IGA system. Role Studio imports them as observed application objects. They never become business roles by themselves. Instead you map them into access profiles, which business roles then link, so the business design stays independent of how each application happens to be configured today.

Open the page from the sidebar under Discovery. Workbench operators, the IAM Product Owner, governance approvers and business role owners see all technical roles; application owners see those of their own applications. Imports of SAP role extracts and of technical roles from an IGA platform fill the page; see [SAP role extracts](../05-integration-guide/sap-role-extracts.md) and [Import file formats](../05-integration-guide/import-file-formats.md).

![Technical roles page of the fictional Northwind Appliances demonstration project, with figures for 3,396 technical roles, 304 composites and 2,415 unassigned roles, the search and filter fields, and a table of SAP and other application roles with their type, assignment and numbers of users](../images/macos/technical-roles-catalogue.png)

*Figure: The technical roles catalogue (3,396 roles, 304 composites in the demonstration data).*

![Annotated screenshot of the Technical roles page, with 4 numbered callouts that the list below the figure explains](../images/macos/technical-roles-catalogue-annotated.png)

*Figure: Technical roles, annotated.*

1. Search and filters: search by role id or description, filter, then choose Search.
2. Columns: the column chooser adds child roles, duplicates, overlaps, sensitivity and mapped profiles.
3. Table: each technical role with its application, type, assignment state and users.
4. Technical role: select a role and open its page.

## Before you start

The page lists the technical roles from the open project's imports. To map a role you also need an access profile of the same application, because without one the Map button cannot be used. Mapping needs the Workbench operator access role, or the Application Owner role for that application; anyone else sees "Mapping is done by the application owner of" the application "or an operator."

## Find a technical role

The search field finds roles by role id or description. The filters narrow the list by Application, by Type (Single or Composite), by Assignment (Assigned, Unassigned or Assigned via composite only), by Mapped (mapped or not mapped to a profile) and by Flag (duplicates, overlaps or sensitive). The table shows the technical role, its application, description, type, assignment state and the numbers of direct and effective users. The column chooser adds the number of child roles and permissions, the role it duplicates, roles it overlaps, sensitivity and the profiles it is mapped to.

These filters are where an SAP clean-up usually starts. Roles assigned to nobody and duplicates are candidates for retirement in SAP; roles assigned only through a composite tell you which composites really carry the access; roles that are not yet mapped show how much of the application the role design does not cover.

## The technical role page

Select a role and open its page. The heading shows the role type, its assignment state and its direct and effective users. The page lists the profiles the role is mapped to, with the profile version and whether the mapping is mandatory, and the business roles that use those profiles, with version and status. For an SAP role it also lists the assigned users with their account, the person matched to the account, the match status and whether the assignment is direct or through a composite; the child roles of a composite; and the authorisation values and transactions. Person-level data is shown only to those who may see it.

HR and management viewers who reach a technical role from the RBAC mapping get a read-only view for their own business domains: the business roles and access profiles that use the role, without assigned people, authorisations or technical details.

If a technical role is used in the design but is not in the imported entitlement catalogue, the page says that it is mapped in the design but not in the imported entitlement catalogue. Import the missing extract, or correct the mapping.

## Map a technical role to an access profile

Workbench operators, and application owners for their own applications, map technical roles into access profiles.

1. Open the technical role's page.
2. Under Map to governed access profile, choose a profile of the same application.
3. Choose whether the role is mandatory in the profile (Y or N).
4. Enter a rationale, such as "Core transaction set for production planners at all plants".
5. Choose Map.

The role then appears under Mapped to profiles, and every business role that links the profile includes it. A mapping that already exists is refused rather than duplicated. If the application has no access profile yet, create one first on [Access profiles](access-profiles.md).

## What you should see

Figures at the top count the technical roles, the composites, the unassigned roles, the exact duplicates, the roles with overlaps, the roles mapped to profiles and the sensitive markers. Below the search, a line such as "3396 roles match. Page 1 of 17." says how many roles the filters keep. The table shows 200 roles per page, with previous and next links.

## Check it worked

After Map, the technical role's page confirms "Mapped to" with the profile id, and lists the profile under Mapped to profiles with its version and whether the role is mandatory in it. On the list, the figure Mapped to profiles now counts the role, and the Mapped filter set to mapped finds it.

## If it fails

A mapping is refused, with a message that starts with "Refused:", when the role is already mapped to that profile, when the profile belongs to another application, or when the profile is used by role versions that are already governed, because a mapping into it would change approved access. In the last case create a new profile for a new role version, as [Common errors](../08-operations-and-troubleshooting/common-errors.md) explains. An application owner who opens a role of another application is told that it is outside their applications.

Related pages: [Access profiles](access-profiles.md), [Role mining](role-mining.md), [RBAC mapping](rbac-mapping.md), [SAP role extracts](../05-integration-guide/sap-role-extracts.md).
