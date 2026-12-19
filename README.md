# Linux on the Planet Computers Gemini PDA (MediaTek MT6797)

The Gemini PDA boots a patched mainline Linux kernel into Debian, with a working internal display, touch input, hardware keyboard and accelerated graphics. This development port has no public installer yet. Cellular service and cameras are unavailable.

## Hardware support · 19 December 2026

The last recorded default kernel on 18 December was **`7.1.3-mt6797-next75`**. This table summarises device tests on that setup and identifies earlier results separately. It applies to the tested MT6797 unit. Other hardware variants remain unverified.

| Feature | Status | What has been demonstrated |
| --- | --- | --- |
| Boot | Working | The existing bootloader starts Linux via extlinux. The new U-Boot candidate below has only been cross-compiled. |
| Display and touch | Working | Internal panel, backlight and touchscreen input. |
| Physical keyboard | Partial | Polled input works. Interrupt mode and keyboard wake still need validation. |
| GPU | Working | Panfrost renders OpenGL ES on the internal display. |
| CPU and thermal control | Partial | Ten CPUs, frequency scaling and thermal control. Powering down the Cortex-A72 cores remains unresolved. |
| Storage | Partial | Internal eMMC runs in HS200 mode. Resume reliability needs more work. The microSD slot needs a physical card test. |
| Wi-Fi | Working | Connectivity requires an out-of-tree driver and firmware. The public kernel alone is insufficient. |
| Bluetooth | Partial | Controller and Low Energy operations tested. Transport corruption remains open. Headset audio is unverified. |
| USB | Partial | NCM networking works. Connected USB suspend and host storage transfers need further testing. |
| Charging and battery | Partial | Charging and fuel-gauge readings work. Full-cycle accuracy is unverified. |
| Suspend | Partial | Suspend-to-idle and RTC wake work under tested conditions. Deep suspend remains experimental. |
| Speakers and microphone | Partial | Earlier playback and recording worked. Current routing, microphone and headset paths need listening tests. |
| Sensors | Partial | Accelerometer, gyroscope, ambient light and proximity readings work. Magnetometer unavailable on the tested unit. |
| Video | Partial | Hardware H.264 decoding works with limits on supported streams and CPU use. |
| Cameras | Unavailable | No working capture pipeline on the default kernel. |
| Cellular and GPS | Unavailable | No working calls, SMS or mobile data. No verified GPS fix. |
| HDMI, FM radio, lid and vibration | Unverified | No confirmed external display, audible FM reception, lid wake or physical vibration on this setup. |

## Source and build status

- **Linux** · [Source for the recorded next75 kernel](https://github.com/miromraz/linux/tree/d8129aa8de8c43bf5c98d99f645a5bbb6df934ed). The suffix identifies a local build. Its device support includes downstream patches.
- **U-Boot** · [Two-stage review candidate](https://github.com/miromraz/u-boot/tree/cd8971e835607c1971eebb20c5a50bf02fb37e4a) based on [U-Boot next](https://github.com/u-boot/u-boot/commit/b322dc679d72bbfb5c7fb2690ef198c880054a66). Both stages compiled. The new pair has yet to boot on the device.
- **Build from source** · Follow the [Gemini cross-build instructions](https://github.com/miromraz/mobile-linux/blob/main/verification/README.md#gemini-pda) to build the two U-Boot stages. Compare their configurations and device trees against the [recorded checksums](https://github.com/miromraz/mobile-linux/blob/main/verification/SHA256SUMS). Binary hashes can vary with build metadata.

## Installation and recovery

**Do not flash the raw U-Boot outputs.** This repository does not distribute a recovery image, firmware or a ready-to-install BengalOS image. The development setup uses a device-specific storage layout. A public installation guide still needs a verified partition map, image packaging steps and a tested recovery procedure.

On an existing development installation, preserve the known-working extlinux default and fallback entries. Keep both bootloader stages together as a matched pair for upgrades and rollback. Different versions can interpret the same RTC data differently when handling boot attempts and alarms. A Linux fallback entry cannot recover a failure that occurs before U-Boot reaches the menu.

## Upstream work and credits

The [patch review and test results](https://github.com/miromraz/mobile-linux/blob/main/verification/shared-fixes.md) cover framebuffer stride, MMC completion errors, device-tree cell indexing and separate MT6797 I²C and MMC changes. The MMC binding still needs coordination with Linux. Sandbox tests cover the shared fixes. Device-level checks remain necessary for the new bootloader.

This port builds on the work of Linux, U-Boot, Mesa/Panfrost and Debian contributors. The linked Git histories record individual changes and include AI-assisted development. Review branches are proposals and do not imply upstream acceptance.

[More mobile Linux ports and source trees](https://github.com/miromraz/mobile-linux)
