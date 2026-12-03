---
id: PC-037
title: Audio No Sound
category: peripherals
language: en
review_status: ai-generated-draft
---

# Audio No Sound

## Symptoms
No audio from intended output.

## Possible causes
- Muted channel.
- wrong sink.
- disconnected device.
- driver.

## Diagnostic procedure
1. Check output selection and volume.
2. test known-good headphones.
3. inspect device inventory.

## Tools and evidence
Linux: `lsusb`, `journalctl -k`; Windows: Device Manager; macOS: System Information. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Select correct output; restore supported driver or connection.

## Verification
Play test audio at safe volume.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [usb not detected](../peripherals/usb-not-detected.md)
- [keyboard mouse](../peripherals/keyboard-mouse.md)
- [webcam failure](../peripherals/webcam-failure.md)

## Reference starting points
https://docs.kernel.org/

Reference links are suggested starting points, not individually verified citations.
