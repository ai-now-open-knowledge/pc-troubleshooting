---
id: PC-039
title: Printer Failure
category: peripherals
language: en
review_status: ai-generated-draft
---

# Printer Failure

## Symptoms
Print jobs stall or fail.

## Possible causes
- Offline printer.
- queue error.
- network.
- driver.

## Diagnostic procedure
1. Check printer status and connectivity.
2. inspect queue and test page.

## Tools and evidence
Linux: `lsusb`, `journalctl -k`; Windows: Device Manager; macOS: System Information. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Clear only approved stuck jobs; restore supported driver or network configuration.

## Verification
Print test page and intended document.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [usb not detected](../peripherals/usb-not-detected.md)
- [keyboard mouse](../peripherals/keyboard-mouse.md)
- [audio no sound](../peripherals/audio-no-sound.md)

## Reference starting points
https://docs.kernel.org/

Reference links are suggested starting points, not individually verified citations.
