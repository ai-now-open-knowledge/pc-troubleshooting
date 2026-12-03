---
id: PC-032
title: Wifi Disconnects
category: network
language: en
review_status: ai-generated-draft
---

# Wifi Disconnects

## Symptoms
Wireless connection repeatedly drops.

## Possible causes
- Weak signal.
- interference.
- driver.
- power saving.

## Diagnostic procedure
1. Compare signal and another device.
2. inspect connection logs.
3. test near access point.

## Tools and evidence
Linux: `ip addr`, `ip route`, `nmcli device status`; Windows: `ipconfig /all`; macOS: `networksetup -listallhardwareports`. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Improve placement; use supported driver or approved channel configuration.

## Verification
Observe stable connection over representative period.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [no network](../network/no-network.md)
- [dns failure](../network/dns-failure.md)
- [slow network](../network/slow-network.md)

## Reference starting points
https://networkmanager.dev/docs/

Reference links are suggested starting points, not individually verified citations.
