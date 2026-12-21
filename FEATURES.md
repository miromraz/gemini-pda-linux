# Gemini PDA · Linux feature status

**Planet Computers · MediaTek MT6797 · Debian**

[Device guide](README.md) · [Stock comparison](STOCK.md) · [Camera tests](#cameras) · [SoC tests](#processor-and-buses)

On 21 December 2026 **`7.4.0-mt6797-review6`** reached the SDDM sign-in screen under KWin. The internal panel, USB network and Wi-Fi came up. Cellular service and camera capture remain unavailable.

**review6** is the installed default. **next75** is the retained `7.1.3-mt6797-next75` extlinux fallback. Earlier next builds refer to the 7.1.3 development series. Later numbered prototypes were built separately and their results do not carry over automatically.

[How to read the results](#stage-definitions) · **Working** means the operation passed on the installed setup.

[Boot and recovery](#boot-and-recovery) · [Screen and keyboard](#screen-and-keyboard) · [Graphics and media](#graphics-and-media) · [Cameras](#cameras) · [Audio and radio](#audio-and-radio) · [Connectivity](#connectivity) · [Sensors and power](#sensors-and-power) · [Processor and buses](#processor-and-buses)

## Boot and recovery

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Default start | ![Working] | review6 | The existing two-stage loader selected Linux via extlinux. Normal userspace started with no failed system services. |
| CPU cores | ![Working] | review6 | All ten cores came online during the default boot. |
| Desktop | ![Unverified] | review6 | KWin ran the Wayland greeter. A signed-in Plasma session and application workflow remain unverified on this boot. |
| Module integrity | ![Working] | review6 | All 1,590 module hashes matched the installed set. The check covered file integrity only. |
| Fallback | ![Partial] | 21 Dec trial | next75 remains selectable. A diagnostic watchdog trial returned to the older kernel before promotion. Automatic rescue of a failed permanent default remains open. |
| Boot menu | ![Worked earlier] | Earlier | Fastboot is the second entry on the tested setup. The third exposes the entire eMMC to the host. Keep both stages matched because RTC encodings differ. |
| Replacement U-Boot | ![Offline only] | Cross-build | Both public candidate stages cross-compiled. The installed loader was unchanged during the Linux upgrade. |
| Internal storage | ![Working] | review6 | An 8 MiB write, sync and direct read matched. The Linux partition changed MMC device number between boots. Identify the partition by label and verify its identity. |
| Root filesystem | ![Working] | review6 | After offline repair the review6 system reported zero recorded ext4 errors. The filesystem was 94% full. |
| HS200 mode | ![Partial] | next75 | High-speed eMMC operation passed. A separate resume failure interrupted reads. See [storage and interfaces](#storage-and-interfaces). |
| microSD | ![Blocked] | No card | Card detection, mounting, transfers and removal need a physical card. |
| Compressed swap | ![Worked earlier] | next75 | The earlier system used zram. Memory pressure behavior on review6 remains open. |

## Screen and keyboard

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Internal display | ![Partial] | review6 | The 1080 × 2160 panel and greeter were present. Offscreen pixel checks used a separate 1080 × 2400 buffer. No visual inspection on review6. |
| Brightness | ![Worked earlier] | Earlier | Earlier backlight adjustments worked. The recent diagnostic restored the previous blank state without a visual brightness check. |
| Touch input | ![Worked earlier] | next22 | The NT36772 touchscreen registered a physical tap on next22. Current alignment and multitouch after wake remain open. |
| Physical keyboard | ![Worked earlier] | next22 / next75 | Typing worked with polling on next22. Physical typing on 7.4 remains unverified. |
| Keyboard layout | ![Worked earlier] | next75 | All 52 keymap entries matched the reference. The check compared the layout without physically pressing every key. |
| Keyboard wake | ![Unverified] | — | Earlier working input used polling. Interrupt-driven typing and wake from the keyboard need physical confirmation. |
| Power key | ![Partial] | next75 | A short press reached the system login manager. Long-press shutdown and waking from sleep still need physical confirmation. |
| Lid | ![Unverified] | — | No confirmed close event, screen blanking or wake on opening. |
| Haptics | ![Unverified] | — | No physical vibration confirmed on the tested setup. |
| Notification LEDs | ![Unverified] | — | No confirmed visible pattern under desktop notification control. |
| HDMI | ![Detected] | Earlier trial | Earlier driver work reached probing. An adapter, external monitor and audio sink are needed to verify output. |

## Graphics and media

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Mali-T880 | ![Working] | review6 | Panfrost exposed OpenGL ES 3.1. Flat colors and gradients matched expected pixels before and after wake. |
| GPU scaling | ![Worked earlier] | next75 | Panfrost changed frequencies under load and powered down at idle. A sustained review6 run remains open. |
| Vulkan | ![Unavailable] | review6 | The Vulkan loader found no driver on review6. |
| H.264 decoding | ![Working] | review6 | All 60 frames of a 640 × 480 hardware decode matched software. An earlier CPU-use test measured 20.9% against a 15% target. |
| HEVC decoding | ![Unverified] | — | No bit-exact Main-profile hardware result on the installed kernel. |
| VP8 decoding | ![Offline only] | next78 | The separate next78 candidate included decoder work. No device result established here. |
| VP9 decoding | ![Offline only] | next79 | A next79 experiment included decoder work. No hardware reference comparison. |
| H.264 encoding | ![Unverified] | — | No verified hardware-produced stream with a decoded reference comparison. |
| JPEG acceleration | ![Unverified] | — | Neither hardware encode nor decode has a confirmed image result. |
| Scaling and rotation | ![Offline only] | Test build | An earlier experimental image predates a follow-up lifetime fix. No verified hardware resize or rotation on review6. |
| Motion interpolation | ![Offline only] | Reference tests | Reference calculations ran off device. No live interpolated display output. |

## Cameras

### Sensor and capture

The 21 December review6 inventory exposed an FM receiver and a decoder. It had no camera capture device. The separate next75 camera experiments were built and never booted. No raw image, JPEG or video result below is a phone capture.

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Internal SP5509 | ![Unavailable] | review6 | The front module appears in the vendor configuration. No live Linux stream was available. |
| Full-size mode | ![Offline only] | Sensor model | The reference is 2592 × 1944 at 30 fps. No measured Linux frame rate or pixel layout. |
| Optional external camera | ![Blocked] | No module | The recorded unit had no populated second camera. This does not classify the optional accessory as broken. |
| Sensor input · SENINF | ![Offline only] | next75cam1 | Separate capture work was built. Receiver lock and valid frames need a hardware run. |
| Raw DMA · CAMSV | ![Offline only] | next75cam1 | No confirmed buffer completion, raw alignment or consecutive frame sequence on the handset. |
| First ISP pass · CAM_A | ![Offline only] | next75isp1 | Candidate built. Frame-start timing, statistics and live image output remain unverified. |
| Second pass · DIP | ![Offline only] | next75dip1 | The separate image-processing build has no hardware run. Offline agreement is listed below. |
| libcamera enumeration | ![Unavailable] | review6 | The installed stack reported no DMA buffer provider and no usable camera. |
| libcamera controls | ![Offline only] | 0.7.2 API | Native and arm64 builds completed. Mock requests exercised accepted and rejected controls without touching a sensor. |

### Camera processing

These counts refer to comparisons against reference software on a build host. The tests cover selected inputs. They cannot establish that light reached the sensor or that Linux can produce a photograph.

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Automatic exposure | ![Offline only] | Host | 1,580 replay cases and 108 direct outputs matched. Metering, convergence and exposure changes from live scenes remain open. |
| Manual exposure and gain | ![Offline only] | Mock | Independent exposure and gain modes, frame duration and compensation were exercised in software. Sensor application timing is unknown. |
| White balance | ![Offline only] | Host | 1,080 reference outputs matched. Manual color gains and automatic result reporting have mock coverage. |
| Anti-flicker | ![Offline only] | Host | 1,950 cases matched. The control layer models 50 and 60 Hz. No mains-lit scene has been captured. |
| Focus model | ![Offline only] | Mock | The sensor model assumes a fixed lens. It reports idle focus and has no actuator-driven autofocus test. |
| Color and effects | ![Offline only] | Host | 2,496 color and 2,682 effect cases matched. No calibrated scene was graded. |
| Lens shading | ![Offline only] | Host | 951 baseline cases and 216 additional tables matched. Adaptive preprocessing and temporal corrections remain incomplete. |
| DIP software paths | ![Offline only] | Host | 6,000 selected outputs matched the reference. This did not submit work to the silicon. |
| Noise reduction and blending | ![Unverified] | — | No live temporal denoising, frame blending or low-light sequence has been compared with Android. |
| Still and video files | ![Unavailable] | review6 | No source frames for a camera app to save as a photo or encode with audio. |

## Audio and radio

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Speaker | ![Partial] | October / review6 | October playback and loopback worked. On review6 the silent playback stream completed. Audible output still needs a listening check. |
| Earpiece | ![Partial] | next68 | The receiver route powered up with other outputs isolated on next68. Audible speech remains unverified. |
| Main microphone capture | ![Working] | review6 | Restoring a missing audio route produced two 48,000-sample recordings. A package replacement may overwrite the fix. |
| Speech quality | ![Unverified] | review6 | The microphone returned varying samples. No listening test established intelligibility. |
| Capture across wake | ![Unverified] | — | No continuous recording spanning suspend. Speech intelligibility remains ungraded. |
| Secondary microphone | ![Unverified] | — | No independent second-channel capture or isolation test. |
| Wired headphones | ![Blocked] | No headphones | Left and right playback, speaker muting and volume control need headphones. |
| Headset detection | ![Blocked] | No headset | Plug events and automatic routing need a physical headset. |
| Bluetooth voice | ![Unverified] | — | No SCO or hands-free duplex audio result. |
| FM radio | ![Partial] | Trial / review6 | An earlier experimental route recorded digital samples. review6 enumerated the tuner. Listening through a wired headset remains open. |

## Connectivity

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Wi-Fi startup | ![Partial] | review6 | The first firmware open failed. A review6-only retry restored Wi-Fi automatically on the next trial and default restart. Two SSH sessions stalled around audio changes. New sessions worked. |
| Wi-Fi after wake | ![Working] | review6 | The gateway answered four of four requests following wake. |
| Wi-Fi beacon handling | ![Fault] | next75 | The next75 driver crashed while preparing a beacon. The review6 startup retry addresses a different symptom. No verified crash fix. |
| Bluetooth | ![Partial] | next62 / review6 | The controller powered up on review6. Earlier Low Energy scans and advertising worked. Transport corruption and pairing remain unresolved. |
| Low Energy scan and advertising | ![Worked earlier] | next62 | Both operations worked in the earlier tests. Pairing and audio require separate checks. |
| Stereo Bluetooth | ![Unverified] | — | No verified headset music or reconnection test. |
| Mobile data | ![Unavailable] | review6 | ModemManager found no modem. The separate experimental modem work does not establish registration or IP connectivity. |
| Calls | ![Unavailable] | review6 | No working cellular call or two-way voice route. Do not rely on emergency calling. |
| SMS | ![Unavailable] | review6 | No working send or receive path. |
| Satellite navigation | ![Offline only] | next78 | A separate next78 candidate included GNSS work. No position fix confirmed. |
| USB networking | ![Working] | review6 | USB networking returned after wake. On next75 a 60-second run reached 303 Mbit/s toward the Gemini and 324 Mbit/s back. |
| USB reconnection | ![Worked earlier] | next75 | Ten of ten host power cycles restored the link. All 1,000 ping requests received replies before and after stress. |
| USB during suspend | ![Fault] | next75 / review6 | On next75, all three attempts failed after cable removal with the gadget bound. review6 woke twice with the gadget temporarily detached. The original case remains open. |
| USB reattachment after wake | ![Working] | review6 | USB networking came back after both wake cycles with the gadget deliberately detached and restored. |
| USB host | ![Partial] | next41 / next75 | A hub and drive enumerated on next41. The later empty-port test did not verify keyboard events or sustained transfers. |
| USB-C roles | ![Partial] | next75 | Earlier checks identified a host/source port and a device network path. Both plug orientations and role changes remain unverified. |

## Sensors and power

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Acceleration | ![Working] | review6 | The BMI160 acceleration channels returned samples. Axis alignment still needs controlled movement. |
| Rotation rate | ![Working] | review6 | The gyroscope returned samples. Absolute angular error remains unmeasured. |
| Ambient light | ![Working] | review6 | The STK3310 light channel returned data. No controlled lux comparison. |
| Proximity samples | ![Working] | review6 | The channel returned data. Physical near/far switching remains open. |
| Compass | ![Unavailable] | Tested unit | No usable magnetometer identified on this unit. |
| USB charging | ![Partial] | review6 | The system reported charging at 96%. The readable 500 mA input limit is a ceiling. It does not measure net battery current. |
| Wall charger | ![Trial only] | next69b | A next69b module experiment raised the startup input limit from 0.5 to 3 A. A full charging cycle at that setting remains unverified. |
| Charger on wake | ![Fault] | review6 | On the second wake the driver queried the charger over suspended I²C and received error −108. The property was readable afterward. A proposed fix remains unbuilt. |
| Fuel gauge | ![Partial] | next72 / review6 | The earlier coulomb counter replaced voltage-only estimates that moved sharply under load. Full-cycle accuracy remains unverified. |
| Charge indicators | ![Detected] | next65 | Red charging and green full triggers were attached on next65. Visible color and state changes remain unconfirmed. |
| Suspend-to-idle | ![Partial] | review6 | Two RTC wakes completed with the gadget temporarily detached. The second logged the charger warning and inconsistent elapsed-time accounting. |
| RTC alarm wake | ![Working] | review6 | The alarm woke the device twice. The second cycle logged a charger warning and a timekeeping discrepancy. |
| Deep suspend | ![Unverified] | — | No verified low-power system sleep with complete state restoration. |
| Sleep time accounting | ![Fault] | review6 | The RTC advanced 15 seconds in the second test. The kernel’s estimate of suspended time barely changed. |
| Power-off alarm | ![Fault] | Earlier | The earlier power-off alarm test failed. A working RTC wake from suspend does not establish a scheduled cold start. No repeat result for review6. |
| Watchdog | ![Partial] | review6 | The watchdog was active. Crash recovery has separate next75 results. Ordinary shutdown without an unexpected restart needs confirmation. |

## Processor and buses

### Clusters and power management

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| CPU topology | ![Working] | review6 | Both four-core Cortex-A53 groups and both Cortex-A72 cores were online. The check did not switch cores off. |
| A53 hotplug | ![Worked earlier] | next39 | The smaller cores could go offline and return. Hotplug while changing cluster frequency needs separate coverage. |
| A72 hotplug | ![Fault] | Linux 7.1 | CPU power-off remained unresolved. The earlier experimental suspend trial excluded the two big cores. |
| A72 scaling | ![Worked earlier] | next75 | The normal frequency table ranged from 676 to 1885 MHz. A 338 MHz diagnostic experiment was separate from the default. |
| A72 reporting | ![Offline only] | Source review | One vendor-derived helper mixes a scaled percentage with MHz. The Linux diagnostic separates them. See the [source comparison](STOCK.md#soc-and-board). |
| Coherent interconnect | ![Worked earlier] | next75 | The CCI clock followed per-policy load. Earlier measurements included 533 MHz at minimum CPU speed and 754 MHz at maximum. |
| DRAM and core voltage | ![Unverified] | — | No matched full-system test establishes that DRAM and core voltage follow demand across all three clusters. |
| SPM suspend program | ![Trial only] | next73 trial | The sleep controller loaded and read back its program. A separate eight-core configuration completed seven memory-suspend cycles using WFI. |
| Deep idle on ten cores | ![Unverified] | review6 | The timed sleep checks used suspend-to-idle. They cannot establish deep cluster idle or complete power collapse. |
| Watchdog reset | ![Worked earlier] | next75 | After detection the phone reset in 9.8 seconds for a panic, 21.1 for a hard lockup and 12.5 for a soft lockup. Console records survived. |
| Watchdog shutdown | ![Unverified] | review6 | An active watchdog does not establish that ordinary shutdown always remains powered off. |

### Graphics and media engines

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| GPU clock levels | ![Worked earlier] | next75 | Panfrost reported 238, 365, 442.5, 520, 610, 700 and 900 MHz. The load test spent about 96% of the measured ramp interval at 900 MHz. |
| GPU workload | ![Worked earlier] | next75 | The same test completed 11 jobs/s at 238 MHz and 44 at 900 MHz. The 30-minute run stayed on the same boot. |
| GPU power gating | ![Worked earlier] | next75 | The GPU runtime-suspended and the asynchronous, main and four core domains all reported off at idle checks. |
| On-panel rendering | ![Worked earlier] | next75 | The cube test drew 599 frames at 54 fps. Wayland gears reached 53.6 fps. Those are workload results, not panel refresh rates. |
| Offscreen rendering | ![Working] | review6 | Panfrost ES 3.1 produced matching colors and gradients before and after wake. Vulkan had no driver. |
| Display overlay | ![Worked earlier] | next73 | After a pitch-change fix, five boots and 20 greeter restarts showed no repeat of the earlier overlay memory fault. |
| Decoder correctness | ![Working] | review6 | The V4L2 H.264 path returned 60 matching frames at 640 × 480. HEVC and full-HD throughput remain separate. |
| Decoder CPU cost | ![Fault] | Earlier | An older hardware-assisted run used 20.9% CPU against a 15% target. The review6 correctness run did not measure CPU cost. |
| Image processor | ![Offline only] | Test builds | SENINF, CAMSV, the first ISP pass and DIP still need the hardware checks described under [cameras](#cameras). |

### Storage and interfaces

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| eMMC after wake | ![Fault] | next75 | One resume left the controller in 25 MHz single-bit legacy mode. Reads failed until reboot. The review6 short readback does not establish a fix. |
| USB device controller | ![Partial] | review6 | Network access recovered with the gadget temporarily detached. Keeping it bound during suspend remains open. |
| USB host controller | ![Partial] | next41 / next75 | An earlier hub and drive enumerated at 480 Mbit/s. Later checks exercised the empty controller. Sustained storage I/O remains unverified. |
| Audio front end | ![Trial only] | next69b | An earlier non-acoustic check covered 32-bit sample alignment and wake. Current microphone capture still needs a continuous stream across suspend. |
| FM digital capture | ![Trial only] | Earlier trial | An experimental route collected 960,000 bytes. Reception through a headset and audible stereo remain unverified. |
| Charger bus access | ![Fault] | review6 | A power-supply event attempted to read the charger while its I²C bus was suspended. The input limit became readable afterward. |

### Other SoC functions

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| CPU frequency scaling | ![Partial] | Linux 7.1 / 7.4 | Ten CPUs were online on review6. Older builds exercised three frequency policies with voltage tracking. |
| Thermal control | ![Worked earlier] | next39 | An 11-minute next39 load peaked at 95.2 °C. The A72 cluster throttled first. No equivalent 7.4 load test. |
| Clock gating | ![Worked earlier] | next62 | The system booted with automatic disabling of unused clocks and power domains after a DSI clock fix. Individual domain timing on review6 remains unverified. |
| System coprocessor | ![Offline only] | next79 | The separate next79 work left the SCP foundation disabled. No running service verified. |
| SoC identification | ![Unverified] | — | The tested platform is MT6797. Independent fuse-backed revision and speed-bin reporting remain unverified. |
| Hardware random source | ![Unavailable] | review6 | No active provider on review6. A separate experimental build included a TRNG driver. |
| BPF security hooks | ![Unavailable] | review6 | The 7.4 check reported BPF LSM unavailable. Other security modules were outside the check. |

## Stage definitions

- **Working** — The named operation passed on the default setup. Broader reliability and related functions need their own evidence.
- **Partial** — Part of the feature works, or it requires special conditions.
- **Detected** — Linux sees a device or interface. Its intended use still needs confirmation.
- **Worked earlier** — An earlier configuration passed. The current default has no equivalent result.
- **Trial only** — A temporary kernel or experimental component passed on hardware.
- **Fault** — A test reproduced a problem on the listed build. The result column describes any later evidence.
- **Blocked** — A specific missing prerequisite prevented the test.
- **Unavailable** — The listed setup lacks a usable driver, device or service.
- **Offline only** — Only a build, simulation or off-device check is available.
- **Unverified** — The records do not establish whether the feature works. A dash means no relevant build was identified.

Results from one device through 21 December 2026. Compiled with AI assistance from test records. [Source and recovery notes](README.md#installation-and-recovery)

[Working]: assets/status/working.svg
[Partial]: assets/status/partial.svg
[Detected]: assets/status/detected.svg
[Worked earlier]: assets/status/worked-earlier.svg
[Trial only]: assets/status/trial-only.svg
[Fault]: assets/status/fault.svg
[Blocked]: assets/status/blocked.svg
[Unavailable]: assets/status/unavailable.svg
[Offline only]: assets/status/offline-only.svg
[Unverified]: assets/status/unverified.svg
