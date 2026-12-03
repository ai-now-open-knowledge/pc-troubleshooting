---
id: PC-035
title: Usb Not Detected
category: peripherals
language: en
review_status: ai-generated-draft
---

# Usb Not Detected

## Symptoms
USB device does not enumerate.

## Possible causes
- Cable.
- insufficient power.
- port.
- device failure.

## Diagnostic procedure
1. Test known-good data cable and direct port.
2. inspect OS USB logs.

## Tools and evidence
Linux: `lsusb`, `journalctl -k`; Windows: Device Manager; macOS: System Information. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Replace confirmed faulty cable or use supported powered hub.

## Verification
Confirm enumeration and functional transfer.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [keyboard mouse](../peripherals/keyboard-mouse.md)
- [audio no sound](../peripherals/audio-no-sound.md)
- [webcam failure](../peripherals/webcam-failure.md)

## Reference starting points
https://docs.kernel.org/

Reference links are suggested starting points, not individually verified citations.
