---
id: PC-033
title: Slow Network
category: network
language: en
review_status: ai-generated-draft
---

# Slow Network

## Symptoms
Throughput or latency is worse than expected.

## Possible causes
- Congestion.
- weak signal.
- link negotiation.
- background traffic.

## Diagnostic procedure
1. Compare wired and wireless paths.
2. inspect link speed and local throughput.

## Tools and evidence
Linux: `ip addr`, `ip route`, `nmcli device status`; Windows: `ipconfig /all`; macOS: `networksetup -listallhardwareports`. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Correct confirmed cable or radio issue; manage background traffic.

## Verification
Repeat controlled throughput and latency test.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [no network](../network/no-network.md)
- [dns failure](../network/dns-failure.md)
- [wifi disconnects](../network/wifi-disconnects.md)

## Reference starting points
https://networkmanager.dev/docs/

Reference links are suggested starting points, not individually verified citations.
