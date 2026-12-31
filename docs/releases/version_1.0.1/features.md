---
slug: /releases/version_1.0.1/features
title: Features
---

This release builds on v1.0.0 with regulatory country management, expanded Captive Portal and SSH service configuration, full CA chain and public TLS support, and configuration and database safeguards.

## Regulatory Country Management

### Set Regulatory Country (OWGW & OWGW-UI)
- Added a **Set Regulatory Country** option under the device **Actions** menu for physical access points
- Displays the device's current regulatory country and supported countries reported via `capabilities.country`
- Validates country codes, shows human-readable country names, and restricts selection to device-supported values
- Requires explicit confirmation before applying changes, since updating the regulatory country triggers a factory reset and reboot
- Integrates with the existing OWGW `fixedconfig` API and automatically refreshes device details and capabilities on reconnection

### Capability-Based Locale Detection (OWGW)
- Uses AP-reported `capabilities.country` as the source of device locale during connection
- Removes dependency on IP-based geolocation and prevents incorrect default country assignment when country data is unavailable
- Persists reported country values during device auto-provisioning and reconnection

---

## Captive Portal & AP Services Configuration

### Top-Level Captive Portal Service (OWGW-UI & OWPROV-UI)
- Added top-level **Captive Portal** configuration under AP **Services**, consistent with `ucentral.schema.json`
- Supports Click, RADIUS, Credentials, and UAM authentication modes across AP and switch configurations

### SSH Idle Timeout (OWGW-UI & OWPROV-UI)
- Added `idle-timeout` configuration under AP SSH services
- Supports values from `0` to `600` seconds with a default of `60` seconds

---

## TLS & Certificate Management

### Full CA Certificate Chain Loading
- Added support for loading multiple CA certificates from PEM files in `OWGW`, `OWPROV`, `OWSEC`, `OWSUB`, and `OWANALYTICS`
- Improves TLS verification compatibility with Let's Encrypt's updated certificate hierarchy and cross-signed bridge certificates for older devices and API clients

### Public TLS & Automated Certbot Deployment
- Added public TLS support for REST APIs and `FILEUPLOADER` uploads
- Added `mango-cert-deploy.sh` as a Certbot deploy hook with certificate, key, and chain validation, targeted recreation of only running REST services and UIs, and rollback recovery on handled failures
- Added `verify-public-tls.sh` to validate public TLS endpoints after startup or renewal

---

## Configuration & Database Safeguards

### Empty Configuration Protection (OWPROV)
- Prevents accidental empty configuration updates from overwriting existing configuration sections
- Explicit clearing requires passing `allowEmptyConfiguration=true`

### Non-Destructive PostgreSQL Board Rules (OWANALYTICS & Deployment)
- Added `ensure-board-rules.sh` and `ensure-board-rules.sql` to install or validate `boards_single_venue_valid` and `boards_one_primary_venue_idx` in a single transaction
- Ensures each board references one valid, unique venue UUID without deleting or rewriting existing board rows

---
