---
slug: /releases/version_1.0.1/mangocloud-deployment
title: MangoCloud Deployment
---

To deploy Mango Cloud v1.0.1 (released 18 December 2026), go through the official deployment repository and follow the README instructions to complete the setup.

## Deployment Guide

- Visit the deployment repository:  
  https://github.com/routerarchitects/mango-cloud-deployment/tree/release-mango/v1.0.1

- For a **fresh installation**, follow the README step-by-step to set up the Mango Cloud stack using Docker Compose V2

- For an **existing v1.0.0 deployment**, follow the [v1.0.1 upgrade guide](https://github.com/routerarchitects/mango-cloud-deployment/blob/release-mango/v1.0.1/release-notes/v1.0.1.md#upgrade-an-existing-deployment) to retain data and configuration

- Update certificates as required for secure communication (remote deployments use public TLS and automated Certbot renewal via `mango-cert-deploy.sh`)

- Start the stack, complete the required PostgreSQL board rules check (`ensure-board-rules.sh`), and verify that all services are up and accessible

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
