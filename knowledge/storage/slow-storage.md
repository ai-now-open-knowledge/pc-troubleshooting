---
id: PC-019
title: Slow Storage
category: storage
language: en
review_status: ai-generated-draft
---

# Slow Storage

## Symptoms
File access or boot becomes unusually slow.

## Possible causes
- Media errors.
- thermal throttling.
- background I/O.
- low free space.

## Diagnostic procedure
1. Inspect I/O latency, health and temperature.
2. identify busy processes.

## Tools and evidence
Linux: `lsblk -f`, `df -h`, `journalctl -k`; SMART inspection requires correct device identification. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Address confirmed workload or cooling issue; replace unhealthy media after backup.

## Verification
Compare representative workload latency.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [drive not detected](../storage/drive-not-detected.md)
- [smart warning](../storage/smart-warning.md)
- [filesystem corruption](../storage/filesystem-corruption.md)

## Reference starting points
https://www.smartmontools.org/

Reference links are suggested starting points, not individually verified citations.
