---
id: PC-034
title: Bluetooth Failure
category: network
language: en
review_status: ai-generated-draft
---

# Bluetooth Failure

## Symptoms
Device fails to pair or disconnects.

## Possible causes
- Radio disabled.
- stale pairing.
- interference.
- unsupported profile.

## Diagnostic procedure
1. Check radio state and supported profiles.
2. test another known-good device.

## Tools and evidence
Linux: `ip addr`, `ip route`, `nmcli device status`; Windows: `ipconfig /all`; macOS: `networksetup -listallhardwareports`. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Remove and re-pair approved device; update supported driver.

## Verification
Verify stable intended function.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [no network](../network/no-network.md)
- [dns failure](../network/dns-failure.md)
- [wifi disconnects](../network/wifi-disconnects.md)

## Reference starting points
https://networkmanager.dev/docs/

Reference links are suggested starting points, not individually verified citations.
