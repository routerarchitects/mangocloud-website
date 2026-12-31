---
slug: /releases/version_1.0.1/improvements
title: Improvements
---

This release delivers major memory, stability, security, validation, and deployment improvements across backend services, web UIs, and Docker Compose workflows.

## OWAnalytics Memory & Performance Optimization
- Significantly reduced monitoring memory consumption (in a 50,000 AP simulation without analytics boards, peak RSS dropped from 2,687.67 MiB to 40.73 MiB — approximately a 98.48% reduction)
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
- Removed public port exposure (`16007:8088`) for the Network Topology service in `docker-compose.yml`
- Standardized deployment and upgrade workflows on Docker Compose V2 with `check-service-state.sh` and maintenance-lock guidance
- Improved certificate error clarity in `OWSEC`
- Fixed Docker build failures caused by archived Debian 11 (Bullseye) repositories in `OWPROV`, `OWSEC`, and `OWSUB`
