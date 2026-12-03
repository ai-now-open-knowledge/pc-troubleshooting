---
id: PC-020
title: Data Recovery
category: storage
language: en
review_status: ai-generated-draft
---

# Data Recovery

## Symptoms
Important files deleted or disk becomes unreadable.

## Possible causes
- Deletion.
- corruption.
- physical failure.

## Diagnostic procedure
1. Stop using source disk.
2. assess whether mechanical noises or disconnects indicate physical failure.

## Tools and evidence
Linux: `lsblk -f`, `df -h`, `journalctl -k`; SMART inspection requires correct device identification. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Use qualified recovery for physical failure; otherwise image readable media to separate storage before analysis.

## Verification
Validate recovered files on a separate device.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [drive not detected](../storage/drive-not-detected.md)
- [smart warning](../storage/smart-warning.md)
- [filesystem corruption](../storage/filesystem-corruption.md)

## Reference starting points
https://www.smartmontools.org/

Reference links are suggested starting points, not individually verified citations.
