---
id: PC-015
title: Drive Not Detected
category: storage
language: en
review_status: ai-generated-draft
---

# Drive Not Detected

## Symptoms
Disk absent from firmware or OS.

## Possible causes
- Cable fault.
- disabled port.
- incompatible M.2 interface.
- failed drive.

## Diagnostic procedure
1. Check firmware inventory and interface compatibility.
2. inspect external connections.
3. avoid writes.

## Tools and evidence
Linux: `lsblk -f`, `df -h`, `journalctl -k`; SMART inspection requires correct device identification. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Reconnect with power off or use compatible port; prioritize recovery if failure suspected.

## Verification
Confirm stable detection and read access.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [smart warning](../storage/smart-warning.md)
- [filesystem corruption](../storage/filesystem-corruption.md)
- [disk full](../storage/disk-full.md)

## Reference starting points
https://www.smartmontools.org/

Reference links are suggested starting points, not individually verified citations.
