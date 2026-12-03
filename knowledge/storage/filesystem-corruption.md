---
id: PC-017
title: Filesystem Corruption
category: storage
language: en
review_status: ai-generated-draft
---

# Filesystem Corruption

## Symptoms
Files inaccessible or filesystem reports errors.

## Possible causes
- Unsafe shutdown.
- failing media.
- software defect.

## Diagnostic procedure
1. Stop writes.
2. inspect device health.
3. obtain image or backup before repair.

## Tools and evidence
Linux: `lsblk -f`, `df -h`, `journalctl -k`; SMART inspection requires correct device identification. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Run filesystem-specific repair only on unmounted volume or supported recovery environment.

## Verification
Verify filesystem and restored files.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [drive not detected](../storage/drive-not-detected.md)
- [smart warning](../storage/smart-warning.md)
- [disk full](../storage/disk-full.md)

## Reference starting points
https://www.smartmontools.org/

Reference links are suggested starting points, not individually verified citations.
