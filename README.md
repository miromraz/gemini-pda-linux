# Debian on the Planet Computers Gemini PDA

The **MediaTek MT6797** Gemini boots to the SDDM sign-in screen on its own display. Wi-Fi, Bluetooth, accelerated graphics, hardware video and suspend work on Linux 7.4. The internal camera streams, but nobody has taken a well-lit photo with it yet. The last physical typing test was on 7.1.3. **There’s no cellular service.**

This repo documents a development unit. There’s no installer or recovery image. [Read the recovery notes](#installation-and-recovery) before changing either bootloader stage.

## Hardware support · 22 December 2026

The default extlinux entry starts `7.4.0-mt6797-g15`. Keep `7.4.0-mt6797-review6` and `7.1.3-mt6797-next75` as fallbacks.

[All hardware tests](FEATURES.md) · [Keyboard and display](FEATURES.md#screen-and-keyboard) · [Cameras](#cameras) · [MT6797](FEATURES.md#processor-and-buses) · [Stock Android](STOCK.md) · [Status key](FEATURES.md#stage-definitions)

| Feature | Support&nbsp;on&nbsp;Linux | What works on this Gemini |
| --- | --- | --- |
| Physical keyboard | ![Worked earlier] | Typing worked with polling on next22. All 52 keymap entries matched the reference on next75. |
| Keyboard and lid wake | ![Unverified] | No confirmed wake from a keypress or from opening the lid. |
| Touchscreen | ![Worked earlier] | A physical tap registered on next22. Touch after wake still needs testing. |
| Login screen | ![Working] | KWin ran the SDDM greeter on the internal display. |
| Plasma desktop | ![Working] | Signing in works and the desktop is drawn by the GPU. Daily use has not been tried. |
| Mali-T880 graphics | ![Working] | Panfrost draws 54 fps on the panel, scales its clock with the load and switches off at idle. |
| Video decoding | ![Working] | H.264, HEVC, VP8 and VP9 matched software. Short 4K clips decode at 30 to 50 fps. |
| CPU power management | ![Partial] | All ten cores and three frequency policies work. Powering down the two Cortex-A72 cores is still a problem. |
| Wi-Fi | ![Working] | Wi-Fi connects at boot with power saving on and returns after sleep. |
| USB networking | ![Working] | The connection survives sleep with the cable connected. |
| Bluetooth | ![Working] | Pairing worked and 57 one-megabyte transfers arrived intact. Headset audio is untested. |
| Main microphone | ![Working] | Recording works and continues across sleep. |
| Speaker | ![Partial] | Playback runs correctly with silence, also across sleep. The last listening check was in October. |
| Suspend-to-idle | ![Working] | Twenty consecutive sleep cycles passed with storage, display, Wi-Fi and USB checked each time. |
| Charger on wake | ![Working] | The charger stays readable after wake. |
| Calls, SMS and data | ![Unavailable] | ModemManager found no modem. |
| Cameras | ![Partial] | The internal 5 MP camera takes photos and records 720p video through a patched libcamera. It has only been tried in a dark room. This unit lacks the optional external module. |

### How the keyboard differs from Android

The [Android driver](STOCK.md#soc-and-board) waits for an interrupt. The Linux build that accepted typing polled the keys instead. The next physical test is to put the Gemini to sleep, press a key and check that the first keystroke wakes it.

## Cameras

**1.5 of 3 stock camera functions demonstrated on this Gemini (50%).** All three run on the hardware. Each counts half because the room was dark and nobody has judged a picture. The next useful result is one photo in daylight.

[Planet lists a 5 MP internal camera](https://store.planetcom.co.uk/collections/devices/products/gemini-pda-1). A [review of the Android camera](https://www.coolsmartphone.com/2018/06/12/gemini-from-planet-computers-review/) includes a front-camera video. The optional external 5 MP module was absent on this unit, so it’s outside the estimate.

| Stock function | Points | Linux result |
| --- | ---: | --- |
| Live viewfinder | 0.5 | 1280 × 720 at 30 fps through PipeWire and GStreamer. |
| 5 MP photo | 0.5 | 2592 × 1944 JPEG files from the hardware encoder. |
| 720p recording | 0.5 | A 10-second H.264 file at 30 fps from the hardware encoder. No sound track yet. |

Each function earns a point for a complete result on g15 or half for partial operation on hardware. Host tests and unbooted drivers earn no points. HDR, autofocus and night modes have no confirmed stock baseline for this module. The sensor model assumes a fixed lens.

### What has run so far

| Stage | Support&nbsp;on&nbsp;Linux | Result |
| --- | --- | --- |
| Hi-556 sensor and interface (SENINF) | ![Working] | The sensor identifies itself as Hi-556. The receiver delivers consecutive frames. |
| Raw DMA (CAMSV) | ![Working] | Raw frames arrive in sequence and the sensor test bars are correct. |
| First ISP pass (CAM_A) | ![Working] | Live frames with metering statistics. A rare damaged first frame is marked as bad. |
| Second pass (DIP) | ![Working] | Ten hardware checks against the reference passed. It processes every live frame. |
| Exposure, white balance and flicker | ![Partial] | Automatic exposure settles on the device in a dark room. The algorithms matched 4,610 reference cases offline. |
| Shading, color and effects | ![Offline only] | The host checked shading tables, 2,496 color cases and 2,682 effect cases. |
| Denoising and frame blending | ![Unverified] | No live sequence to compare with Android. |

[Sensor and processing tests](FEATURES.md#cameras) · [Stock camera comparison](STOCK.md#cameras)

## Source and build status

A watchdog test returned the Gemini to next75 before the upgrade. Whether it can do that automatically if the new default hangs is still unknown.

- **Linux** · [Source for the recorded next75 kernel](https://github.com/miromraz/linux/tree/d8129aa8de8c43bf5c98d99f645a5bbb6df934ed). The suffix identifies a local build. Its device support includes downstream patches. The 7.4 source behind g15 is not published yet.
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
