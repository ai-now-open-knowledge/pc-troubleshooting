---
id: PC-030
title: No Network
category: network
language: en
review_status: ai-generated-draft
---

# No Network

## Symptoms
Computer cannot reach local network or internet.

## Possible causes
- Disconnected link.
- missing address.
- router outage.

## Diagnostic procedure
1. Check link, IP address, gateway and reachability in that order.

## Tools and evidence
Linux: `ip addr`, `ip route`, `nmcli device status`; Windows: `ipconfig /all`; macOS: `networksetup -listallhardwareports`. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Restore link or DHCP; correct confirmed configuration; contact provider if upstream outage.

## Verification
Reach gateway and intended internet service.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [dns failure](../network/dns-failure.md)
- [wifi disconnects](../network/wifi-disconnects.md)
- [slow network](../network/slow-network.md)

## Reference starting points
https://networkmanager.dev/docs/

Reference links are suggested starting points, not individually verified citations.
