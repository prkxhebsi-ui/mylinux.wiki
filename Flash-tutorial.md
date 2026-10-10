# MyLinux Flash Tutorial

This guide explains how to prepare for testing MyLinux on
the Samsung Galaxy Tab A 8.0 (SM-T295, codename gto).

> WARNING: Flashing an incompatible image can make the device
> unbootable or cause data loss. Do not flash experimental
> images until device compatibility and recovery procedures
> have been verified.

## 1. Current project status

MyLinux is under development. Device-tree source files and
hardware metadata do not, by themselves, make a bootable
kernel or system image.

Before attempting to flash, confirm that a complete image
has been built and tested for the exact device variant.

## 2. Preparation

- Identify the exact model and device variant.
- Back up important files.
- Keep a copy of the correct stock firmware.
- Confirm that the device can enter its supported recovery
  or download mode.
- Use a reliable USB cable and computer.
- Ensure the battery is sufficiently charged.
- Read the applicable bootloader and device-specific
  flashing requirements.

Do not assume that a generic Android image or another
device's image is compatible with the SM-T295.

## 3. Verify the build

Before flashing, verify:

- The kernel targets the correct ARM64 platform.
- The device tree matches the exact hardware revision.
- The boot image format matches the device's bootloader.
- Required drivers and firmware are available.
- The image's origin and integrity are known.
- A recovery plan is available if booting fails.

A DTS or DTSI file is source code, not a flashable image.
A DTB is compiled device-tree data, not a complete OS.

## 4. Flashing status

Do not flash MyLinux to the tablet until a device-specific
boot image and verified installation procedure are available.

The flashing method must be chosen based on the actual
bootloader, partition layout, image format, and verified
device requirements. Do not guess partition names or use
commands copied from unrelated devices.

## 5. First boot checks

After a verified installation procedure is available,
check the following:

- Does the device boot?
- Is the serial console available, if supported?
- Is memory detected correctly?
- Does the display initialize?
- Do storage and USB work?
- Can the system recover from a failed boot?

Record errors and logs before changing more components.

## 6. Recovery

If the device fails to boot:

1. Stop repeated flashing attempts.
2. Follow the documented recovery procedure for the exact
   model and bootloader state.
3. Use only verified stock firmware and trusted recovery
   tools appropriate to the device.
4. Do not erase additional partitions to experiment.

## 7. Readiness checklist

- [ ] Exact device variant confirmed
- [ ] Important data backed up
- [ ] Stock recovery firmware available
- [ ] Kernel build completed successfully
- [ ] Device tree verified against stock sources
- [ ] Boot image format verified
- [ ] Installation and recovery procedures tested
- [ ] Image integrity checked

## Project status

This page is a preparation guide, not confirmation that
MyLinux is currently safe or ready to flash.