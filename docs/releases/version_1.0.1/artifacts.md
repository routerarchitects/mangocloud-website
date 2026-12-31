---
slug: /releases/version_1.0.1/artifacts
title: Artifacts
---

This section provides the source code repositories for Mango Cloud services in this release, along with a high-level view of their components and interactions.

## Source Code Repositories

| Service Name | Description                     | Version | Repository Link |
|--------------|---------------------------------|---------|-----------------|
| OWGW         | Controller Service              | v1.0.1  | [ra-wlan-cloud-ucentralgw](https://github.com/routerarchitects/ra-wlan-cloud-ucentralgw/releases/tag/v1.0.1) |
| OWGW-UI      | Gateway UI                      | v1.0.1  | [ra-wlan-cloud-ucentralgw-ui](https://github.com/routerarchitects/ra-wlan-cloud-ucentralgw-ui/releases/tag/v1.0.1) |
| OWPROV       | Provisioning Service            | v1.0.1  | [ra-wlan-cloud-owprov](https://github.com/routerarchitects/ra-wlan-cloud-owprov/releases/tag/v1.0.1) |
| OWPROV-UI    | Provisioning UI                 | v1.0.1  | [ra-wlan-cloud-owprov-ui](https://github.com/routerarchitects/ra-wlan-cloud-owprov-ui/releases/tag/v1.0.1) |
| OWSEC        | Security Service                | v1.0.1  | [ra-wlan-cloud-ucentralsec](https://github.com/routerarchitects/ra-wlan-cloud-ucentralsec/releases/tag/v1.0.1) |
| OWSUB        | Subscriber Service              | v1.0.1  | [ra-wlan-cloud-userportal](https://github.com/routerarchitects/ra-wlan-cloud-userportal/releases/tag/v1.0.1) |
| OWFMS        | Firmware Management Service     | v1.0.0  | [ra-wlan-cloud-ucentralfms](https://github.com/routerarchitects/ra-wlan-cloud-ucentralfms/releases/tag/v1.0.0) |
| OWANALYTICS  | Analytics Service               | v1.0.1  | [ra-wlan-cloud-analytics](https://github.com/routerarchitects/ra-wlan-cloud-analytics/releases/tag/v1.0.1) |
| NW-TOPOLOGY  | Network Topology Service        | v1.0.0  | [ra-openlan-nw-topology](https://github.com/routerarchitects/ra-openlan-nw-topology/releases/tag/v1.0.0) |

`OWFMS` and `NW-TOPOLOGY` remain at `v1.0.0`. Kafka (`3.7-debian-12`) and PostgreSQL (`15.0`) versions are unchanged.

For the full deployment manifest and upgrade notes, see [mango-cloud-deployment (`release-mango/v1.0.1`)](https://github.com/routerarchitects/mango-cloud-deployment/tree/release-mango/v1.0.1).

## Component Summary

Release 1.0.1 retains the Mango Cloud service architecture, along with its APIs, user interfaces, and Kafka-based integration.

![Services Overview Diagram](/img/services_overview.png "Services Overview")
