---
id: PC-031
title: Dns Failure
category: network
language: en
review_status: ai-generated-draft
---

# Dns Failure

## Symptoms
IP connectivity works but names fail.

## Possible causes
- Resolver outage.
- wrong DNS settings.
- VPN policy.

## Diagnostic procedure
1. Compare gateway and known service reachability.
2. query configured resolver.

## Tools and evidence
Linux: `ip addr`, `ip route`, `nmcli device status`; Windows: `ipconfig /all`; macOS: `networksetup -listallhardwareports`. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Restore approved resolver or fix VPN configuration; avoid bypassing organizational policy.

## Verification
Resolve intended hostnames and access service.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [no network](../network/no-network.md)
- [wifi disconnects](../network/wifi-disconnects.md)
- [slow network](../network/slow-network.md)

## Reference starting points
https://networkmanager.dev/docs/

Reference links are suggested starting points, not individually verified citations.
