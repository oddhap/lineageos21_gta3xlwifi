# LineageOS 21 ARM64 for SM-T510

Unofficial Android 14 for Samsung Galaxy Tab A 10.1 (2019), **SM-T510 / gta3xlwifi only**, with ARM32 app support. SM-T515 is unsupported.

[Download the latest LineageOS 21 release](https://github.com/oddhap/lineageos21_gta3xlwifi/releases/tag/lineage-21.0-arm64-20261222) · [Installation](INSTALL.md)

The 22 December 2026 release fixes a system restart when a client joins a Wi-Fi Direct group created by the tablet (issue 7) and syncs the official LineageOS 21 sources. The security patch level is unchanged.

The 8 December 2026 release updates the Android security patch to 2026-12-01 (official LineageOS 21 sync, unattended build); nothing else changes.

The 5 December 2026 release updates the Android security patch to 2026-11-01 (official LineageOS 21 sync, unattended build); nothing else changes.

**Looking for TWRP?** All SM-T510 TWRP images, and which one goes with which ROM, are in [oddhap/twrp_gta3xlwifi](https://github.com/oddhap/twrp_gta3xlwifi).

This repository hosts LineageOS 21 ARM64 downloads separately from LineageOS 24.
The first release includes the signed ROM, ARM64 TWRP image and Odin AP archive,
vbmeta, installation instructions and checksums. Stock vendor and its guarded
restore helper are included for rollback. Optional Google apps are linked in
the installation guide.

The second 28 November 2026 release fixes data loss after an unclean shutdown
([#6](https://github.com/oddhap/android_build_samsung_gta3xlwifi/issues/6)): the
boot-time `e2fsck` no longer moves encrypted files to `lost+found`. It was
physically tested with MindTheGapps and Magisk 31.1.

The first 28 November 2026 release shipped TWRP with corrected colours (blue accent)
and a build whose installer keeps that TWRP in step with future updates. Since
the 27 November build, LineageOS 21 adds built-in updates from this repository
(Settings → System → Updater; install this build once manually), ports the ART,
touch-boost and SD card (exFAT, adoptable storage) fixes from LineageOS 24, and
keeps the 24 November Bluetooth headphone support. All 13 offline checks pass;
physical confirmation on LineageOS 21 is pending.
Framework security patch: **2026-12-01**.

## Sources

- [Build manifests, patches and tools](https://github.com/oddhap/android_build_samsung_gta3xlwifi/tree/lineage-21.0-arm64)
- [Device tree](https://github.com/oddhap/android_device_samsung_gta3xlwifi/tree/lineage-21.0-arm64)
- [Kernel](https://github.com/oddhap/android_kernel_samsung_gta3xlwifi/tree/lineage-21.0)
- [Validation reports](https://github.com/oddhap/android_build_samsung_gta3xlwifi/tree/lineage-21.0-arm64/reports/release-20261222)

[Historical LineageOS 21 releases](https://github.com/oddhap/android_build_samsung_gta3xlwifi/releases) remain at their existing URLs. New LineageOS 21 releases are published here.
