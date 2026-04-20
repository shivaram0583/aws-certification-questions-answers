# AWS Migration Hub

## What it is
AWS Migration Hub provides a single place to discover, plan, and track the progress of application migrations to AWS. It integrates with multiple AWS migration tools and partner solutions, giving you a unified "single pane of glass" view of your entire migration journey.

## Category
Migration & Transfer

## Core use case
Centrally tracking the progress of migrations across multiple AWS migration tools and services.

## Key features
- **Single pane of glass** — unified dashboard to track all migrations
- **Discovery** — integrates with AWS Application Discovery Service to inventory on-premises servers
- **Migration tracking** — monitors progress of migrations from multiple tools
- **Integrated tools:**
  - AWS Database Migration Service (DMS)
  - AWS Server Migration Service (SMS)
  - AWS Application Migration Service (MGN)
  - Third-party partner tools (e.g., CloudEndure, ATADATA)
- **Strategy recommendations** — suggests migration strategies (rehost, replatform, etc.)
- **Home Region** — data is stored in one selected AWS region
- **Refactor Spaces** — helps manage application refactoring during migration

## Pricing model
- **Migration Hub itself is FREE**
- You pay only for the individual migration tools used (DMS, SMS, etc.)
- No additional charge for the tracking dashboard

## Security/compliance angle
- IAM controls access to Migration Hub
- Discovery data is encrypted at rest and in transit
- Helps plan and document migrations for compliance audits
- Centralized tracking provides audit trail of migration progress

## Common exam traps
- **Migration Hub is a TRACKER, not a migration tool** — it does not perform migrations, it *monitors* them
- **Migration Hub is FREE** — the underlying migration tools have their own costs
- **Home Region** — you must select one region to store your Migration Hub data
- Don't confuse Migration Hub with individual migration tools (DMS, MGN, SMS)
- Migration Hub supports **partner tools** too, not just AWS services

## Compare with

| Service | Difference |
|---------|-----------|
| AWS DMS | DMS *migrates databases*; Migration Hub *tracks overall migration progress* |
| AWS Application Migration Service (MGN) | MGN *performs server migrations (rehost)*; Migration Hub *tracks* the migration |
| AWS Snow Family | Snow Family *physically moves data*; Migration Hub *tracks migration progress* |
| AWS Application Discovery Service | Discovery *inventories on-premises servers*; Migration Hub *uses that data to plan and track* |

## Example scenario
Your company is migrating 200 servers and 15 databases from on-premises to AWS. You use DMS for databases, Application Migration Service for servers, and a partner tool for some legacy apps. Instead of checking each tool separately, you open Migration Hub to see a single dashboard showing the status of all 215 workloads, which are in-progress, completed, or have issues.

## Quick memory hook
**"Migration Hub = Migration Control Tower"** — see everything in one dashboard. Think: *"One screen to track them all — free, just tracking, not doing."*
