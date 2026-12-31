---
slug: /releases/version_1.0.1/known-issues
title: Known Issues
---

The following issues are identified in this release and may impact usability or expected behavior.

#### Manual page refresh required after add or delete operations
- A manual page refresh is required after adding or deleting a subscriber, device, or operator
- Updated information does not appear automatically in the UI

#### Configuration request fails when another command is already in progress
- If a device is executing a command (e.g., WiFi Scan), new configuration requests are rejected
- Error shown: "Device is already executing a command. Please try later"

#### Device entry created even when Add Device operation fails
- If Add Device fails due to an ongoing command, the device still appears in the subscriber’s device list
- No configuration is actually applied to the device in this case
