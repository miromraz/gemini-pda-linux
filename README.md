# Debian on the Planet Computers Gemini PDA

The **MediaTek MT6797** Gemini boots to the SDDM sign-in screen on its own display. Wi-Fi and accelerated graphics work on Linux 7.4. The last physical typing test was on 7.1.3. **There’s no cellular service or camera capture.**

This repo documents a development unit. There’s no installer or recovery image. [Read the recovery notes](#installation-and-recovery) before changing either bootloader stage.

## Hardware support · 21 December 2026

The default extlinux entry starts `7.4.0-mt6797-review6`. Keep `7.1.3-mt6797-next75` as the fallback.

[All hardware tests](FEATURES.md) · [Keyboard and display](FEATURES.md#screen-and-keyboard) · [Cameras](#cameras) · [MT6797](FEATURES.md#processor-and-buses) · [Stock Android](STOCK.md) · [Status key](FEATURES.md#stage-definitions)

| Feature | Support&nbsp;on&nbsp;Linux | What works on this Gemini |
| --- | --- | --- |
| Physical keyboard | ![Worked earlier] | Typing worked with polling on next22. All 52 keymap entries matched the reference on next75. |
| Keyboard and lid wake | ![Unverified] | No confirmed wake from a keypress or from opening the lid. |
| Touchscreen | ![Worked earlier] | A physical tap registered on next22. Touch after wake still needs testing. |
| Login screen | ![Working] | KWin ran the SDDM greeter on the internal display. |
| Plasma desktop | ![Unverified] | The test stopped before signing in. |
| Mali-T880 graphics | ![Working] | Panfrost rendered the expected OpenGL ES pixels before and after wake. |
| H.264 decoding | ![Working] | Hardware decoding matched software for all 60 frames at 640 × 480. |
| CPU power management | ![Partial] | All ten cores came online. Powering down the two Cortex-A72 cores is still a problem. |
| Wi-Fi startup | ![Partial] | A retry recovered from a firmware error. The earlier next75 crash while preparing a beacon is still unexplained. |
| USB networking | ![Working] | Both wake tests restored the connection after deliberately disconnecting USB networking for sleep. |
| Bluetooth | ![Partial] | Earlier builds scanned and advertised over Bluetooth LE. Data corruption and headset audio still need work. |
| Main microphone | ![Working] | Restoring the missing audio route produced two 48,000-sample recordings. A package update can overwrite the fix. |
| Speaker | ![Partial] | Playback worked in October. The review6 test used silence. |
| Suspend-to-idle | ![Partial] | Two alarms woke the Gemini. The second cycle reported inconsistent elapsed time. |
| Charger on wake | ![Fault] | The driver queried the charger while its I²C bus was asleep. The reading worked again afterward. |
| Calls, SMS and data | ![Unavailable] | ModemManager found no modem. |
| Cameras | ![Unavailable] | Linux exposes no capture device for the internal 5 MP camera. This unit lacks the optional external module. |

### How the keyboard differs from Android

The [Android driver](STOCK.md#soc-and-board) waits for an interrupt. The Linux build that accepted typing polled the keys instead. The next physical test is to put the Gemini to sleep, press a key and check that the first keystroke wakes it.

## Cameras

**0 of 3 stock camera functions demonstrated on this Gemini (0%).** Debian on review6 exposes no camera to libcamera. The next useful result would be a single raw frame from the internal sensor.

[Planet lists a 5 MP internal camera](https://store.planetcom.co.uk/collections/devices/products/gemini-pda-1). A [review of the Android camera](https://www.coolsmartphone.com/2018/06/12/gemini-from-planet-computers-review/) includes a front-camera video. The optional external 5 MP module was absent on this unit, so it’s outside the estimate.

| Stock function | Points | Linux result |
| --- | ---: | --- |
| Live viewfinder | 0 | No video capture device for the SP5509 front sensor. |
| 5 MP photo | 0 | The reference mode is 2592 × 1944. No sensor frame or JPEG. |
| 720p recording | 0 | No frames to send to an encoder. The H.264 decoder test used an existing file. |

Each function earns a point for a complete result on review6 or half for partial operation on hardware. Host tests and unbooted drivers earn no points. HDR, autofocus and night modes have no confirmed stock baseline for this module. The sensor model assumes a fixed lens.

### What has run so far

| Stage | Support&nbsp;on&nbsp;Linux | Result |
| --- | --- | --- |
| SP5509 and sensor interface (SENINF) | ![Offline only] | A separate next75 build includes receiver work. It hasn’t booted on this handset. |
| Raw DMA (CAMSV) | ![Offline only] | No completed buffer or measured row layout. |
| First ISP pass (CAM_A) | ![Offline only] | The driver built. No live frame timing or metering statistics. |
| Second pass (DIP) | ![Offline only] | Software matched 6,000 selected reference outputs. No jobs ran on the hardware. |
| Exposure, white balance and flicker | ![Offline only] | 1,580 exposure replays, 1,080 white balance cases and 1,950 flicker cases matched the reference. |
| Shading, color and effects | ![Offline only] | The host checked shading tables, 2,496 color cases and 2,682 effect cases. |
| Denoising and frame blending | ![Unverified] | No live sequence to compare with Android. |

[Sensor and processing tests](FEATURES.md#cameras) · [Stock camera comparison](STOCK.md#cameras)

## Source and build status

A watchdog test returned the Gemini to next75 before the upgrade. Whether it can do that automatically if the new default hangs is still unknown.

- **Linux** · [Source for the recorded next75 kernel](https://github.com/miromraz/linux/tree/d8129aa8de8c43bf5c98d99f645a5bbb6df934ed). The suffix identifies a local build. Its device support includes downstream patches.
- **U-Boot** · [Two-stage review candidate](https://github.com/miromraz/u-boot/tree/cd8971e835607c1971eebb20c5a50bf02fb37e4a) based on [U-Boot next](https://github.com/u-boot/u-boot/commit/b322dc679d72bbfb5c7fb2690ef198c880054a66). Both stages compiled. The new pair has yet to boot on the device.
- **Build from source** · Follow the [Gemini cross-build instructions](https://github.com/miromraz/mobile-linux/blob/main/verification/README.md#gemini-pda) to build the two U-Boot stages. Compare their configurations and device trees against the [recorded checksums](https://github.com/miromraz/mobile-linux/blob/main/verification/SHA256SUMS). Binary hashes can vary with build metadata.

## Installation and recovery

**Do not flash the raw U-Boot outputs.** The [MMC device number changed between boots](FEATURES.md#boot-and-recovery). Identify the partition by label and verify the target first. The partition map, image packaging and recovery procedure still need verification. Firmware is not distributed here.

On an existing development installation, preserve the known-working extlinux default and fallback entries. Keep both bootloader stages together as a matched pair for upgrades and rollback. Different versions can interpret the same RTC data differently when handling boot attempts and alarms. A Linux fallback entry cannot recover a failure that occurs before U-Boot reaches the menu.

## Upstream work and credits

The [patch review and test results](https://github.com/miromraz/mobile-linux/blob/main/verification/shared-fixes.md) cover framebuffer stride, MMC completion errors, device-tree cell indexing and separate MT6797 I²C and MMC changes. The MMC binding still needs coordination with Linux. Sandbox tests cover the shared fixes. Device-level checks remain necessary for the new bootloader.

This port builds on the work of Linux, U-Boot, Mesa/Panfrost and Debian contributors. The linked Git histories record individual changes and include AI-assisted development. Review branches are proposals and do not imply upstream acceptance.

[More mobile Linux ports and source trees](https://github.com/miromraz/mobile-linux)

[Working]: assets/status/working.svg
[Partial]: assets/status/partial.svg
[Worked earlier]: assets/status/worked-earlier.svg
[Fault]: assets/status/fault.svg
[Unavailable]: assets/status/unavailable.svg
[Offline only]: assets/status/offline-only.svg
[Unverified]: assets/status/unverified.svg
