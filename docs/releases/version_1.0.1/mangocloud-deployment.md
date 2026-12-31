---
slug: /releases/version_1.0.1/mangocloud-deployment
title: MangoCloud Deployment
---

To deploy Mango Cloud v1.0.1 (released 18 December 2026), use the official [Mango Cloud v1.0.1 deployment repository](https://github.com/routerarchitects/mango-cloud-deployment/tree/release-mango/v1.0.1) (release tag [`v1.0.1`](https://github.com/routerarchitects/mango-cloud-deployment/releases/tag/v1.0.1)).

## Fresh Installation

For a new deployment, follow the [fresh installation guide](https://github.com/routerarchitects/mango-cloud-deployment/blob/v1.0.1/README.md) step-by-step using Docker Compose V2:

- Set up the Mango Cloud stack, required certificates, and service environment configuration (remote deployments use public TLS and automated Certbot renewal via mango-cert-deploy.sh).
- After OWAnalytics initializes the `boards` table on PostgreSQL, complete the required non-destructive board rules check (`ensure-board-rules.sh`) with board writers paused before admitting users.
- Verify service health, UI/API access, and remote TLS endpoints (if applicable) before opening traffic.

## Upgrading an Existing v1.0.0 Deployment

:::warning Not a simple image-tag replacement
Follow the canonical [v1.0.1 upgrade guide](https://github.com/routerarchitects/mango-cloud-deployment/blob/v1.0.1/release-notes/v1.0.1.md#upgrade-an-existing-deployment) in full. Do not run `docker compose down -v` or perform destructive automatic migrations.
:::

- **Prepare:** Use a maintenance window, block external users/writers, acquire the remote [maintenance lock](https://github.com/routerarchitects/mango-cloud-deployment/blob/v1.0.1/release-notes/v1.0.1.md#maintenance-lock), keep the existing Compose directory/project/config/volumes, and verify a recovery backup first.
- **PostgreSQL board migration (before tag changes):** Applies to PostgreSQL only. For bundled PostgreSQL, keep it running, stop OWAnalytics, and apply/verify the rules without altering existing board rows; for external PostgreSQL, apply the [v1.0.1 board rules SQL](https://github.com/routerarchitects/ra-wlan-cloud-analytics/blob/v1.0.1/docs/board-venue-uniqueness-postgresql.sql). Halt the upgrade on any failure or conflict until resolved or recovered.
- **Network Topology port:** Image-tag upgrades alone do not remove an existing `16007:8088` mapping (see [Improvements](/docs/releases/version_1.0.1/improvements#deployment-security--build-improvements)).
- **Verify before resuming traffic:** Check service health, versions, preserved board records, UI/API access, AP reconnection (if applicable), and remote TLS.
- **Rollback:** Follow the [rollback instructions](https://github.com/routerarchitects/mango-cloud-deployment/blob/v1.0.1/release-notes/v1.0.1.md#rollback); obtain database owner approval before restarting v1.0.0 writers if the new board constraint was committed.

## Key Notes

- The repository includes all core services such as controller, provisioning, analytics, and UI components
- Ensure Docker and **Docker Compose V2** (`docker compose`) are installed before starting (Ubuntu 22.04+ recommended; remote hosts need at least 8 GB RAM)
- **Service versions:**
  - **Updated to v1.0.1:** OWGW, OWGW-UI, OWPROV, OWPROV-UI, OWSEC, OWSUB, and OWANALYTICS
  - **Unchanged at v1.0.0:** OWFMS and NW-TOPOLOGY
- **Remote TLS scripts:** configure public DNS and TLS certificates using the updated scripts:
  - update_openwifi_public_certs.sh
  - mango-cert-deploy.sh
  - verify-public-tls.sh
- On remote deployments, acquire the maintenance lock before changing live configuration, pulling images, or rolling back
