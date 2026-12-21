# IntentGate Role Studio documentation

Customer documentation for **IntentGate Role Studio macOS**, a role engineering and access governance desktop application
that keeps all data on one Mac.

| | |
|---|---|
| Edition | Role Studio macOS |
| Product version | 1.4.0 |
| Pages | 73 (73 accepted) |
| Website | https://github.com/IntentGate-app/role-studio-docs/blob/main/ |

Every page states its edition, product version and acceptance status. A page marked "Release in acceptance" or "Not yet
generally available" describes functions whose release has not completed acceptance; do not plan production use on them.

## How this library is organised

- `docs/` holds one Markdown page per topic, in ten parts: product overview, installation, getting started, the user manual
  (one page per application page), integration and import reference, administration, security and privacy, operations and
  troubleshooting, technical reference, and release documentation. Each page starts with a front-matter block with a stable
  page `id` (for example `rs.04.role-mining`); ids are never reused.
- `docs/images/` holds the screenshots. Every screenshot has alternative text and a caption, and no instruction depends on
  an image.
- `txt/<page-id>.txt` is a plain-text export of every page.

## For AI assistants and other tools

- `llms.txt`: a short index of every page with a one-line summary, edition and status.
- `llms-full.txt`: every page as plain text in one file.
- `docs-index.json`: a machine-readable index of page ids, titles, URLs, editions, statuses and navigation paths.
- `sitemap.xml`: the page URLs of the documentation website.

Use the page status when answering: do not present a function that is not accepted as available.

## Source and changes

This repository contains generated output only. It is produced from the maintained documentation source by a build that
checks every page and every generated file for internal or confidential information before anything is placed here. Do not
edit files in this repository by hand; corrections are made in the source and published with the next build. See
`CHANGELOG.md` and `MANIFEST.json`.

## Terms of use

The terms of use of this documentation are not yet set. Until they are published here, all rights are reserved by
IntentGate B.V.
