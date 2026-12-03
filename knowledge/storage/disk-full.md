---
id: PC-018
title: Disk Full
category: storage
language: en
review_status: ai-generated-draft
---

# Disk Full

## Symptoms
Writes fail or OS reports low space.

## Possible causes
- Logs.
- caches.
- large files.
- snapshots.

## Diagnostic procedure
1. Inspect filesystem usage and inode availability.
2. identify large directories without deleting.

## Tools and evidence
Linux: `lsblk -f`, `df -h`, `journalctl -k`; SMART inspection requires correct device identification. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Remove approved expendable files using OS tools; manage snapshots carefully.

## Verification
Confirm sufficient free space and application operation.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [drive not detected](../storage/drive-not-detected.md)
- [smart warning](../storage/smart-warning.md)
- [filesystem corruption](../storage/filesystem-corruption.md)

## Reference starting points
https://www.smartmontools.org/

Reference links are suggested starting points, not individually verified citations.
