# on7xelte Halium 9 port notes

## Stage 1: Pie manifest and BSP precedence

- `halium/.repo/local_manifests/on7xelte.xml` selects the 11 reviewed `lineage-16.0` projects. The user completed their sync and approved the manifest.
- Commit `1271177` puts the five on7xelte BSP copies ahead of the common vendor. The LineageOS 16 Make rules selected all five device blobs without changing the other `system/lib` selections.
- Hardware behavior is unverified. The [earlier Pie common tree](https://github.com/halium-exynos/android_device_samsung_exynos7870-common/blob/4996394495d8183e4d7bdec11976045de6897502/device-common.mk) omitted the common-vendor inherit; no public test result establishes where that port stopped.
