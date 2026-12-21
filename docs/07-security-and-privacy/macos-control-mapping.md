---
id: rs.07.macos-control-mapping
title: Security and compliance control mapping for Role Studio macOS 1.4.0
part: 07-security-and-privacy
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: 1.4.0
nav_order: 4
summary: Which ISO/IEC 27001:2022 Annex A controls Role Studio macOS 1.4.0 supports, what remains your responsibility, and how they relate to the GDPR, NIS2 and NIST CSF 2.0.
topics: security, controls, Annex A, GDPR, NIS2, NIST CSF, responsibility, compliance mapping
---
# Security and compliance control mapping for Role Studio macOS 1.4.0

| | |
|---|---|
| Product | Role Studio macOS (IG Role Studio for Mac) |
| Version | 1.4.0, build 1400020 (Mac with Apple silicon, macOS 11 Big Sur or later) |
| Date | 14 December 2026 |
| Release status | Release in acceptance. The release passed independent qualification. Its formal acceptance is not complete. This mapping is reissued when the release is accepted or when a later version is released. |
| Prepared by | IntentGate information security management |

## 1. What this document is

This document is for an organisation, or a consultant, that is assessing Role Studio macOS against its own security and privacy requirements. It shows which controls of ISO/IEC 27001:2022 Annex A the product supports, how it supports them, and what remains your responsibility. It then relates those controls to the GDPR, the NIS2 Directive and the NIST Cybersecurity Framework 2.0.

**What it is not.**
- It is not a certificate, an attestation or a statement of conformity. IntentGate is not certified to ISO/IEC 27001 or any other standard. Role Studio has not been audited by a certification body.
- Using Role Studio does not make your organisation compliant with any standard or law. Compliance depends on your own controls, of which this product is a small part.
- The statements describe the product as documented for version 1.4.0 (build 1400020). The documentation was reviewed against that version's source code. The statements are not an independent assessment of how effectively any control operates in your environment.

## 2. How Role Studio macOS works, in short

Role Studio macOS runs entirely on one Mac. It has no server that you connect to and it does not need an internet connection to work. When you open it, it starts its own service on the Mac. That service listens only on the Mac's internal loopback address and cannot be reached from the network. The person using the Mac is signed in automatically as the local operator.

You import extracts of HR, directory, application and SAP role data yourself. The data stays in a private folder in your user Library. It leaves the Mac only when you take it out: by downloading or publishing a report or package, copying files, or sending a log file to someone. IntentGate does not receive the data you import.

This shapes the responsibility model. Most protection of the data depends on the Mac, its account and its backups, and those are your responsibility.

## 3. Reading the tables

| Term | Meaning |
|---|---|
| **Supported** | The product provides a function that addresses the control within the product's boundary. You still operate the control. |
| **Partly supported** | The product addresses part of the control. The limitation is stated. |
| **Not provided** | The product has no function for this control. You need another measure. |
| **Your control** | The control belongs to your organisation, or to the person using the Mac. The product neither provides nor needs a function for it. |
| **IntentGate (supplier)** | IntentGate operates the control in its own organisation when it develops and releases the product. |
| **Not applicable** | The control concerns an environment that does not exist in the macOS edition, such as a hosted server or network. |

## 4. Controls the product supports

| Control | Extent | How Role Studio macOS supports it | Your responsibility |
|---|---|---|---|
| A.5.3 Segregation of duties | Supported (product function) | Analyses role models for segregation-of-duties conflicts. Refuses to record an approval decision by a person who designed the role. On a Mac, the single local operator has no approval authority and approvals are not recorded; the design prepared on the Mac is approved by the responsible people in your own process. | Define your SoD rules. Review the conflicts the product reports. |
| A.5.12 Classification of information | Partly supported | People are identified by a person key, and no HR category has a name field. Imported originals are kept read-only. Classification labels are not applied. | Classify the extracts and the reports under your own scheme. Leave out names and special categories of personal data. |
| A.5.14 Information transfer | Supported | Data leaves the Mac only through a user action: download, publication to a folder you choose, or copying files. Publishing to a OneDrive-synchronised folder copies reports to that cloud service, and the product shows the target before publishing. | Choose publication targets deliberately. Control where reports and log files are sent. |
| A.5.15 Access control | Supported | Permissions are enforced by access role in the application. On a Mac, one local operator holds the operator roles. Access to the Mac account is the boundary. | Make sure only the intended person uses the macOS account in which Role Studio runs. |
| A.5.16 Identity management | Supported | The identity is the local operator of the Mac. There are no separate Role Studio accounts to manage. | Manage the macOS user accounts. |
| A.5.17 Authentication information | Supported | No passwords exist in Role Studio. The window and the local service use an encrypted local connection that only that window can use. | Protect the macOS account with a strong password and screen lock. |
| A.5.18 Access rights | Supported (product function) | Validates birthright access rules and analyses who holds which access, to support your own access-rights reviews of other systems. | Run your access reviews and act on the findings. |
| A.5.21 ICT supply chain security | Supported | The application is signed with IntentGate's Apple Developer ID, notarised by Apple and runs with the macOS hardened runtime, so macOS can confirm its origin and integrity. | Install only from the official download. Keep Gatekeeper enabled. |
| A.5.30 ICT readiness for business continuity | Partly supported | All work is kept in one data folder that can be backed up by copying it while the application is closed, and restored by replacing it. There is no built-in backup scheduler. | Back up the data folder regularly and before every upgrade. Test a restore. |
| A.5.33 Protection of records | Supported | Each project keeps an append-only, hash-chained audit log and decision log. The audit page shows whether each chain is intact and where a break occurs. Imported originals are kept read-only with their SHA-256 checksums. | Retain exported reports and audit evidence under your record policy. |
| A.5.34 Privacy and protection of PII | Partly supported | Few personal details are needed: a person key, no names. The documentation tells you which data to leave out. The macOS edition does not pseudonymise identifiers. Rows that fail an import check are kept as delivered. | Act as controller, or follow your client's instructions as processor. Establish the lawful basis, perform any DPIA, minimise the extracts and handle data-subject requests. |
| A.5.37 Documented operating procedures | Supported | Customer documentation covers installation, upgrade, backup, restore, data removal and operation. | Follow the procedures. Keep your own records of operation. |
| A.6.7 Remote working | Supported | Works offline on the Mac. The local service is not reachable from the network. | Secure the Mac wherever it is used. |
| A.8.1 User endpoint devices | Partly supported | Refuses to start if the data folder is accessible to other users, or if its path contains the name of a known synchronisation service. That second check reads only the path and does not detect every synchronised folder. | Turn on FileVault, use a short screen lock, keep macOS up to date, and keep the data folder outside synchronised folders. |
| A.8.3 Information access restriction | Supported | Work is separated into projects. Permissions decide which pages and data each access role can see. On a Mac, the local operator sees all projects on that Mac. | Keep different clients' data on separate Mac accounts or Macs if your contracts require it. |
| A.8.5 Secure authentication | Supported | Automatic sign-in of the local operator. The local service accepts only the window it started, over the loopback address. | Authenticate to macOS securely. |
| A.8.7 Protection against malware | Partly supported | Imported files are validated, and rows that fail a check are quarantined with the reason. The product does not scan files for malware. | Run anti-malware on the Mac. Import only extracts from known sources. |
| A.8.8 Management of technical vulnerabilities | IntentGate (supplier) and your control | IntentGate fixes vulnerabilities in new releases. | Install new releases promptly. |
| A.8.9 Configuration management | Supported | The application uses a fixed configuration. There are no security settings for you to configure. One project setting changes how data is interpreted ("Recognise a valid self-parent organisational root"). It is off by default, needs a stated reason, and every change is audited. | Keep the Mac's own configuration under your control. |
| A.8.10 Information deletion | Not provided | There is no action that deletes a single project. A project can be archived, which makes it read-only. Data is removed by deleting the data folder, the reports folder, downloaded reports and backups, as documented. | Delete or return data at the end of an engagement following the documented steps. |
| A.8.11 Data masking | Not provided | The macOS edition does not mask or pseudonymise data. | Minimise the extracts before import. |
| A.8.12 Data leakage prevention | Partly supported | Outputs are created only by a user action, and are listed by type with what they contain. Log files can contain identifiers from your data. | Control where reports, packages and log files go. Do not paste data into online services or AI assistants without the data owner's authorisation. |
| A.8.13 Information backup | Your control | The data folder can be copied and restored, see A.5.30. | Back up to an encrypted destination, not to a synchronised cloud folder unless the data owner agreed. |
| A.8.15 Logging | Supported | Audit trail of sign-ins, refused actions, design changes, decisions, downloads and publications. Daily technical log files on the Mac. | Retain or remove logs under your policy. Check log files for identifiers before sharing them. |
| A.8.17 Clock synchronisation | Your control | Event times come from the Mac's clock. | Keep the Mac's automatic time setting on. |
| A.8.19 Installation of software on operational systems | Supported | Signed and notarised installer. Upgrades keep the data folder. | Install only official releases. Back up before upgrading. |
| A.8.24 Use of cryptography | Partly supported | The connection between the window and the local service is encrypted. Data at rest is not encrypted by the application. It relies on the Mac's disk encryption. Audit records are protected by hash chaining. | Turn on FileVault. Encrypt backups. |

## 5. Controls IntentGate operates as supplier

These controls concern how IntentGate develops and releases the product. IntentGate operates them in its information security management system. That system is not certified.

| Control | What IntentGate does |
|---|---|
| A.5.8 Information security in project management | Security requirements are part of every work package. Accepted releases are protected from unauthorised change. |
| A.8.4 Access to source code | Source code is kept in private repositories with restricted access. |
| A.8.25 Secure development life cycle | Documented secure-development rules apply. The person who builds a change does not verify it. Each release candidate is verified by an independent verifier before release. |
| A.8.26 Application security requirements | Security requirements are recorded for each release and verified before acceptance. |
| A.8.27 Secure system architecture | Local-only design; access in the application is denied unless a permission grants it. |
| A.8.28 Secure coding | Typed code with static checks. Defects are fixed with tests that first reproduce them. |
| A.8.29 Security testing in development and acceptance | Negative and adversarial tests, and qualification of the installed application on a Mac. |
| A.8.31 Separation of environments | Development and test use synthetic data only. |
| A.8.32 Change management | Releases are versioned and accepted under change control. Accepted releases are never altered: corrections come as a new release. |
| A.8.33 Test information | No real workforce data is used in development or testing. |
| A.5.7 Threat intelligence | Security findings from independent reviews are fed into the product's remediation. |

## 6. Controls that are your organisation's

The following controls are organisational, people or physical controls. Role Studio neither provides nor needs a function for them. They apply to your organisation, and to the Mac on which Role Studio runs.

| Kind of control | Controls and notes |
|---|---|
| Organisational | A.5.1, A.5.2, A.5.4, A.5.5, A.5.6, A.5.9, A.5.10, A.5.11, A.5.13, A.5.19, A.5.20, A.5.22, A.5.24 to A.5.29, A.5.31, A.5.32, A.5.35, A.5.36. A.5.9 (asset inventory): record the extracts you import and where the data folder is. A.5.13 (labelling): label reports under your own scheme. A.5.24 to A.5.28 (incidents): your incident process covers the Mac and its data. |
| People | A.6.1 to A.6.6, A.6.8. |
| Physical | A.7.1 to A.7.14. The relevant ones for a Mac are clear screen (A.7.7), assets off-premises (A.7.9), storage media (A.7.10) and secure disposal (A.7.14). |
| Technical, on your Mac | A.8.2 (privileged access to the Mac), A.8.6 (capacity of the Mac), A.8.18 (privileged utilities on the Mac), A.8.30 (outsourced development, if any), A.8.34 (protection during your own audit testing). |

## 7. Controls not applicable to the macOS edition

These controls concern a hosted deployment, a server network or cloud services that the macOS edition does not have: A.5.23 (cloud services), A.8.14 (redundancy), A.8.16 (monitoring of a hosted service), A.8.20 to A.8.23 (network security, network services, segregation of networks, web filtering).

## 8. Relation to other frameworks

The table relates requirements of other frameworks to the Annex A controls above. It shows where Role Studio macOS can contribute. It does not show that a requirement is met.

| Framework requirement | Related Annex A controls | Role Studio macOS contribution |
|---|---|---|
| GDPR Art. 5 (principles) | A.5.34 | Supports minimisation: person key, no names. Your control: lawful basis, purpose and storage limitation. |
| GDPR Art. 25 (data protection by design and by default) | A.5.34, A.8.25 | Local-only processing. No data to IntentGate. Few personal details needed. |
| GDPR Art. 28 (processors) | A.5.20, A.5.34 | IntentGate does not receive the data, so the macOS edition creates no processing by IntentGate. A consultant who processes a client's data follows the client's instructions. |
| GDPR Art. 30 (records of processing) | none | Your control. |
| GDPR Art. 32 (security of processing) | A.5.34, A.8.24, A.8.13 | Partly supported: integrity of records (hash chain) and a private data folder. Encryption at rest and backups are your control. |
| GDPR Art. 33 and 34 (breach notification) | A.5.5, A.5.24, A.5.26 | Your control. The audit trail and log files help you establish what happened. |
| GDPR Art. 35 (DPIA) | none | Your control. The data handling page of the documentation describes the data flows. |
| NIS2 Art. 21(2)(c) (business continuity, backup) | A.5.29, A.5.30, A.8.13 | Partly supported: one data folder to back up and restore. |
| NIS2 Art. 21(2)(d) (supply chain security) | A.5.19, A.5.20, A.5.21 | Signed and notarised application. |
| NIS2 Art. 21(2)(e) (secure development, vulnerability handling) | A.8.8, A.8.25 | IntentGate (supplier). You install updates. |
| NIS2 Art. 21(2)(h) (cryptography) | A.8.24 | Partly supported. See A.8.24. |
| NIS2 Art. 21(2)(i) (access control, asset management) | A.6.1, A.5.15, A.5.9 | Access roles in the application. Supports your access-rights analysis. |
| NIS2 Art. 21(2)(j) (MFA, secured communications) | A.8.5, A.5.14 | Local sign-in only. MFA belongs to the macOS account and is your control. |
| NIS2 Art. 20, 21(2)(a), (b), (f), (g), Art. 23 | A.5.1, A.5.24, A.5.26, A.5.35, A.6.3 | Your control. |
| NIST CSF 2.0 PR.AA (identity, authentication, access control) | A.5.15 to A.5.18, A.8.5 | Supported. See section 4. |
| NIST CSF 2.0 PR.DS (data security) | A.5.12, A.8.13, A.8.24 | Partly supported. |
| NIST CSF 2.0 PR.PS (platform security) | A.8.9, A.8.19, A.8.25 | Supported: fixed configuration, signed installer, supplier development practices. |
| NIST CSF 2.0 GV.SC (supply chain) | A.5.19 to A.5.22 | Signed and notarised application. |
| NIST CSF 2.0 ID.AM (asset management) | A.5.9 | Your control. |
| NIST CSF 2.0 RC.RP (recovery) | A.5.29, A.5.30 | Partly supported: restore from a copy of the data folder. |
| NIST CSF 2.0 GV, DE, RS functions | A.5.1, A.5.2, A.5.24 to A.5.28, A.8.16 | Your control. |

**EU AI Act.** This mapping makes no statement on the classification of Role Studio under the EU AI Act.

## 9. Before you use real data

The documentation lists what should be in place on the Mac before real workforce data is imported:
1. FileVault on.
2. A short screen lock, and a Mac account used only by you.
3. macOS up to date.
4. Encrypted backups.
5. The data folder and extracts outside synchronised folders.
6. Only the data the work needs.

The approval of your organisation, or of your client, is required before real workforce data is used.

Related pages: [Security and privacy on a Mac](macos-security-and-privacy.md), [Data handling](data-handling.md), [Data folder and backup on a Mac](../06-administration/macos-data-folder-and-backup.md), [Install Role Studio on a Mac](../02-installation-and-deployment/macos-installation.md).
