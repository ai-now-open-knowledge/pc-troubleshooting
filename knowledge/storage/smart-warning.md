---
id: PC-016
title: Smart Warning
category: storage
language: en
review_status: ai-generated-draft
---

# Smart Warning

## Symptoms
Drive reports health warning or media errors.

## Possible causes
- Wear.
- bad sectors.
- controller fault.

## Diagnostic procedure
1. Back up immediately.
2. inspect SMART or NVMe health data.
3. avoid stressful tests on failing media.

## Tools and evidence
Linux: `lsblk -f`, `df -h`, `journalctl -k`; SMART inspection requires correct device identification. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Replace failing drive; recover important data before repair attempts.

## Verification
Verify backup restoration and replacement health.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [drive not detected](../storage/drive-not-detected.md)
- [filesystem corruption](../storage/filesystem-corruption.md)
- [disk full](../storage/disk-full.md)

## Reference starting points
https://www.smartmontools.org/

Reference links are suggested starting points, not individually verified citations.
