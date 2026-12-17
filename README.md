# CAE CRM

[![Tests](https://github.com/Collinalitics-Ltd/cae-crm/actions/workflows/tests.yml/badge.svg)](https://github.com/Collinalitics-Ltd/cae-crm/actions/workflows/tests.yml)

A CRM built for UK businesses by [Collinalitics Ltd](https://www.collinalitics.co.uk). It covers sales, customer service and invoicing in one place, with VAT, HMRC and Xero built in.

**Live app:** [cae.collinalitics.co.uk](https://cae.collinalitics.co.uk)

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Running the tests](#running-the-tests)
- [Deployment](#deployment)
- [Repository structure](#repository-structure)
- [Security](#security)
- [Legal and licence](#legal-and-licence)

## Features

Each business signs up for its own workspace, and no business can see another's records.

| Area | What it does |
| --- | --- |
| **Sales** | Contacts, companies, deals with products and line items, quotes and email campaigns |
| **Service** | Help desk with service levels, email-to-ticket, a help centre and website chat |
| **Money** | VAT invoices, part payments, credit notes, recurring invoices, aged debt and card payments through Stripe |
| **UK details** | GBP, UK dates, VAT, Companies House lookups, bank holidays for each nation, Making Tax Digital and UK GDPR tools |
| **Connections** | Gmail, Outlook, Xero, HMRC, a public API, signed webhooks, workflows and Power BI feeds |
| **AI assistant** (optional) | Uses Claude to answer questions about your records, write summaries and draft replies, and triage tickets |

The [app README](cae-crm/README.md) documents every feature and setting.

## Tech stack

- **Backend:** Python 3.12 and Flask
- **Database:** SQLite for local development, PostgreSQL in production
- **Frontend:** server-rendered templates and plain JavaScript, with no build step
- **Hosting:** Docker, deployed with Coolify
- **CI:** GitHub Actions runs the full test suite on SQLite and PostgreSQL and builds the Docker image

## Getting started

You need Python 3.12 or later.

```bash
git clone https://github.com/Collinalitics-Ltd/cae-crm.git
cd cae-crm/cae-crm
pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000, choose **Create a workspace**, and tick the sample data box to explore with made-up UK companies.

Settings are read from environment variables. The [app README](cae-crm/README.md) lists them all. Never commit real keys or passwords.

## Running the tests

```bash
cd cae-crm
pip install -r requirements-dev.txt
python -m pytest -q
```

To run the same tests against PostgreSQL, as CI does, set `CAE_TEST_POSTGRES_URL` to a test database before running pytest.

## Deployment

- The app runs in Docker on a Hetzner server in Nuremberg, managed with Coolify.
- PostgreSQL and attached files live on the same server. The database has no public port; only the app connects to it.
- The database is backed up every night, and Hetzner backs up the whole server.
- Merging into `main` deploys automatically.

The [deployment guide](cae-crm/README.md#deploy-to-coolify-or-any-docker-host) explains how to set it up from scratch on Coolify or any Docker host.

## Repository structure

| Folder | What it holds |
| --- | --- |
| [`cae-crm/`](cae-crm/) | The app: Python modules, templates, tests and the `Dockerfile` |
| [`brand/`](brand/) | Logo, icons and favicon. See the [brand README](brand/README.md) |
| [`docs/`](docs/) | Planning documents, including the business roadmap |
| [`video/`](video/) | Source for the product video. See the [video README](video/README.md) |
| [`.github/workflows/`](.github/workflows/) | Automated tests and the Docker build check |

## Security

Please don't report security issues in public issues. Email **info@collinalitics.co.uk** with the details and we'll reply as soon as we can.

## Legal and licence

The terms, privacy notice, data processing agreement, cookie policy and accessibility statement are published at [cae.collinalitics.co.uk/legal](https://cae.collinalitics.co.uk/legal). They are drafts awaiting a solicitor's review.

Copyright © Collinalitics Ltd. All rights reserved. The code is public so it can be reviewed, but it is not open source: no licence is granted to copy, modify or redistribute it without written permission.
