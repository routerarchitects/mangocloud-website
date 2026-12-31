---
slug: /releases/version_1.0.1/improvements
title: Improvements
---

This release delivers major memory, stability, security, validation, and deployment improvements across backend services, web UIs, and Docker Compose workflows.

## OWAnalytics Memory & Performance Optimization
- Significantly reduced monitoring **process** memory consumption (see [Performance and Scalability Validation](#performance-and-scalability-validation) below)
- Eliminated unbounded state queue buildup and reduced unnecessary JSON copying and allocation
- Added bounded history requests and duplicate board prevention
- Improved thread safety, shared object synchronization, database retention, pagination, and board-specific data isolation

## OWGW Stability, Logging & Connection Lifecycle
- Introduced bounded WebSocket message accumulation, frame sequence validation, control frame handling, and backpressure management
- Prevented duplicate connection teardown callbacks and improved session cleanup and Kafka teardown synchronization
- Improved AP session replacement, device identity validation, and session-aware RADIUS accounting cleanup
- Improved UI WebSocket handling, incomplete-read timeouts, shutdown synchronization, and skipped unnecessary notification serialization when no UI clients are connected
- Introduced bounded asynchronous logging with message/memory limits, severity-based reserves, message-size limits, and verbose rate limiting
- Fixed a race condition affecting `TRACE` and `SCRIPT` file uploads

## Performance and Scalability Validation

### OWAnalytics

Engineering tests evaluated the analytics optimizations using **50,000 simulated APs with no configured analytics boards**:

| Metric | Before optimization | After optimization |
| --- | ---: | ---: |
| Peak observed process RSS | 2,687.67 MiB | 40.73 MiB |
| Post-simulation RSS | 2,322.74 MiB | 31.91 MiB |
| Peak state queue depth | 233,732 | 0 |
| Peak accounted state queue memory | 2.45 GiB | 0 |

Observed peak **process RSS** was reduced by **98.48%** in this scenario. See [OWAnalytics PR #55](https://github.com/routerarchitects/ra-wlan-cloud-analytics/pull/55) for engineering details, validation results, and scope.

### OWGW

Gateway optimizations were exercised with **10,000 and 50,000 simulated APs**. In documented 50,000-AP simulations on a **6-vCPU, 16 GB RAM server**, the team observed:

- Successful large-scale AP connection and disconnection handling
- Peak observed OWGW **process RSS** of approximately **4.59–4.72 GiB**
- Complete cleanup of tracked AP sessions and established TCP connections after disconnection
- Bounded asynchronous logging and complete logging queue drainage after disconnection
- No observed OWGW crash or out-of-memory (OOM) termination during the completed simulations

See [OWGW PR #71](https://github.com/routerarchitects/ra-wlan-cloud-ucentralgw/pull/71) for details.

:::note
These figures are observed engineering simulation results, not production capacity guarantees. Actual resource consumption and deployment sizing depend on active analytics boards, telemetry frequency, network configuration, traffic, and other workloads.
:::

## UI Validation & Usability Enhancements (OWGW-UI & OWPROV-UI)
- Fixed a UI crash (blank screen) in OWGW-UI when switching Captive Portal authentication modes by supporting `allOf` schema lookups
- Removed the `"All"` (`*`) option from device type selection in OWPROV-UI configuration forms to prevent unsupported device groups and potential configuration data loss
- Removed hardcoded deployment-specific values from Captive Portal authentication settings
- Improved validation for UAM URLs, RADIUS authentication/accounting hosts, IPv6, hostnames, MAC addresses, ports, and timeouts
- Preserved shared settings when switching authentication modes and aligned accounting port defaults with AP and switch firmware schemas
- Updated OWPROV-UI object name validation (`testObjectName`) from `<= 30` to `< 50` characters to align with the existing validation error message
- Improved form layouts, labels, placeholders, field explanations, and WebSocket event feedback

## Provisioning & Persistence Fixes (OWPROV)
- Persisted inventory `deviceType` updates during `PUT` requests, updated `SerialNumberCache()`, and returned the persisted record (`NewObjectCreated`)
- Allowed empty `location` values during venue `PUT` updates, matching `POST` behavior

## Deployment, Security & Build Improvements
- Disabled public host-port exposure (`16007:8088`) for the Network Topology service **by default in the v1.0.1 fresh-installation `docker-compose.yml` manifest**.
  - **Existing v1.0.0 upgrades:** Upgrading service image tags alone does **not** automatically remove an existing `16007:8088` mapping, because the canonical [v1.0.1 upgrade guide](https://github.com/routerarchitects/mango-cloud-deployment/blob/v1.0.1/release-notes/v1.0.1.md#upgrade-an-existing-deployment) retains the live `docker-compose.yml` and does not include Network Topology (which stays on `v1.0.0`) in the application recreation list. The canonical upgrade guide does not yet include an automated migration step for this mapping.
  - **Recommended action for existing installations:** During the maintenance window (with the remote maintenance lock where applicable), inspect the live `docker-compose.yml` and back it up before editing. Do not blindly overwrite a custom Compose manifest. If public port `16007` is not required, remove the default `16007:8088` mapping and validate with `docker compose config -q`; if a custom mapping is intentionally required, document it and restrict access to authorized sources. If Network Topology was previously running and its configuration changed, perform a targeted recreation without starting an intentionally stopped service or changing its `v1.0.0` image, volumes, or internal network settings. Verify that port `16007` is not published by default and that internal consumers remain able to reach Network Topology; keep the Compose backup available for rollback.
- Standardized deployment and upgrade workflows on Docker Compose V2 with `check-service-state.sh` and maintenance-lock guidance
- Improved certificate error clarity in `OWSEC`
- Fixed Docker build failures caused by archived Debian 11 (Bullseye) repositories in `OWPROV`, `OWSEC`, and `OWSUB`
