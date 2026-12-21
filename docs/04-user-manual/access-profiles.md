---
id: rs.04.access-profiles
title: Access profiles
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 5
summary: Bundling the entitlements of one application into a profile.
---
# Access profiles

An access profile bundles entitlements from exactly one application: for example the SAP roles a production planner needs in the SAP production system, or the Entra ID groups that give access to a plant's scheduling tool. Business roles never contain entitlements directly. They link access profiles, so the content of each application stays in the hands of the people who know that application. Application owners maintain the profiles of their applications; role owners decide which profiles a business role links.

This split matters when applications change. If the SAP team replaces two composite roles with one, the application owner changes the SAP profile once, and every business role that links it follows. Nobody has to edit the business roles.

Open the page from the sidebar under Roles. Every access role can see it. Workbench operators can create and change profiles for any application, and application owners for the applications the governance register gives them.

![Access profiles page of the fictional demonstration project listing 47 profiles with their application, owner, number of entitlements and the roles that use them](../images/macos/access-profiles-list.png)

*Figure: The Access profiles page.*

![Annotated screenshot of the Access profiles page, with 4 numbered callouts that the list below the figure explains](../images/macos/access-profiles-list-annotated.png)

*Figure: Access profiles, annotated.*

1. Columns: the column chooser adds the version, the application owner and the origin.
2. Profile list: each profile with its id, name, application, owner and entitlements.
3. Used by: the business roles that use the profile.
4. New access profile: expand it to create a profile.

## The profile list

The table lists each profile in its latest version with its profile id, name, application, owner, number of entitlements and the business roles that use it. The column chooser adds the version, the application owner resolved from the governance register and the origin of the profile. Select a row to open the side panel, which lists the current business role versions that use the profile and its entitlements; Open full details shows the profile at the top of the page.

The profile details show the profile owner and the application owner of its application, the business roles that use it with their version and status, and the entitlements with their names and owners. People who may see technical detail can follow an entitlement to its page under Technical roles.

## Create a profile

1. Expand New access profile below the table.
2. Enter a profile id that starts with `AP-`, such as `AP-SAP-PP-PLANNER`. Role Studio stores it in capitals.
3. Choose the application. Application owners see only their own applications.
4. Enter a name, such as "SAP production planning, planner".
5. Enter the owner party, the governance party that owns the profile. It is filled in with your own party if you have one.
6. Enter the entitlements, one per line, using the entitlement keys of the chosen application. The field suggests the first few keys of that application.
7. Choose Create profile. Role Studio confirms how many entitlements it saved.

To change a profile, open its details, edit the name, owner party or entitlement list, and choose Save profile. The entitlements must all belong to the profile's application; a profile cannot mix applications. As with roles, if someone else saved the profile after you opened it, your save is refused as a conflict and nothing is overwritten.

A change to a profile changes the effective access of every business role that links it. Check Used by business roles before you save, and look at the role pages afterwards: an entitlement that is missing from the catalogue or held in quarantine shows up as a design issue on the roles concerned.

## Mapping existing technical roles

When an application already has its own roles, such as SAP single and composite roles, you usually build profiles by mapping those technical roles rather than by typing entitlement keys. That is done on the Technical roles page; see [Technical roles](technical-roles.md).

Related pages: [Business roles](business-roles.md), [Role page: definition, versions and gate decisions](role-detail.md), [Technical roles](technical-roles.md), [RBAC mapping](rbac-mapping.md).
