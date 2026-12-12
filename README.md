# SM-T560 LineageOS 19.1 Preview 2

This repository supplies `packages/apps/Settings` for the Wi-Fi Samsung Galaxy Tab E SM-T560 (gtelwifi), Android 12L. Skip the missing vendor dumpstate HAL lookup on gtelwifi so Developer options can load.

The `lineage-19.1-preview2` branch starts from upstream commit `3794ac65095e46dcb7a7ec6016b3e01aeea9ac30`. Credit remains with the upstream authors and the Preview 2 port contributors. [Upstream project](https://github.com/LineageOS/android_packages_apps_Settings).

Use the project in the pinned manifest at the checkout path above. From the Android checkout, source `build/envsetup.sh`, run `lunch lineage_gtelwifi-userdebug`, then `m bacon` after the host tools, GCC 4.8 and vendor inputs are in place. [Pinned setup and build instructions](https://github.com/NikeDudeeGAMER/android_manifest_gtelwifi_preview2).

Preview 2 uses permissive SELinux and the Android test OTA key. This branch represents the source-equivalent inputs prepared for the released package. A fresh build and hardware test of these commits remain pending. [Preview 2 release](https://github.com/NikeDudeeGAMER/lineage-19.1-gtelwifi/releases/tag/preview-2).

Upstream licensing files retained at this revision include `NOTICE`. Individual files retain their notices.
