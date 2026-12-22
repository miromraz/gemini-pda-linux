# Gemini PDA · Linux feature status

**Planet Computers · MediaTek MT6797 · Debian**

[Device guide](README.md) · [Stock comparison](STOCK.md) · [Camera tests](#cameras) · [SoC tests](#processor-and-buses)

On 22 December 2026 **`7.4.0-mt6797-g15`** became the default. Video decoding and encoding, the internal camera, Wi-Fi, Bluetooth and suspend work on it. Cellular service remains unavailable.

**g15** is the installed default. **review6** (7.4) and **next75** (`7.1.3-mt6797-next75`) are the retained extlinux fallbacks. Earlier next builds refer to the 7.1.3 development series. Later numbered prototypes were built separately and their results do not carry over automatically.

[How to read the results](#stage-definitions) · **Working** means the operation passed on the installed setup.

[Boot and recovery](#boot-and-recovery) · [Screen and keyboard](#screen-and-keyboard) · [Graphics and media](#graphics-and-media) · [Cameras](#cameras) · [Audio and radio](#audio-and-radio) · [Connectivity](#connectivity) · [Sensors and power](#sensors-and-power) · [Processor and buses](#processor-and-buses)

## Boot and recovery

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Default start | ![Working] | g15 | The installed loader starts Linux through extlinux. Userspace came up with no failed services. |
| CPU cores | ![Working] | g15 | All ten cores came online. |
| Desktop | ![Working] | g15 | A signed-in Plasma session runs on Wayland with OpenGL compositing by Panfrost. Daily use has not been tried. |
| Module integrity | ![Working] | review6 | All 1,590 module hashes matched the installed set. The check covered file integrity only. |
| Fallback | ![Partial] | 21 Dec trial | next75 remains selectable. A diagnostic watchdog trial returned to the older kernel before promotion. Automatic rescue of a failed permanent default remains open. |
| Boot menu | ![Worked earlier] | Earlier | Fastboot is the second entry on the tested setup. The third exposes the entire eMMC to the host. Keep both stages matched because RTC encodings differ. |
| Replacement U-Boot | ![Offline only] | Cross-build | Both public candidate stages cross-compiled. The installed loader was unchanged during the Linux upgrade. |
| Internal storage | ![Working] | g15 | Random and sequential write-and-verify runs passed. The eMMC and the card slot now have fixed device numbers. Earlier builds could swap them. |
| Root filesystem | ![Working] | review6 | After offline repair the review6 system reported zero recorded ext4 errors. The filesystem was 94% full. |
| HS200 mode | ![Working] | g15 | The eMMC stays in HS200 across suspend. A fault that could stop all reads after wake is fixed since g15: the controller is now reset whenever the card powers up. See [storage and interfaces](#storage-and-interfaces). |
| microSD | ![Blocked] | No card | Card detection, mounting, transfers and removal need a physical card. |
| Compressed swap | ![Worked earlier] | next75 | The earlier system used zram. Memory pressure behavior on review6 remains open. |

## Screen and keyboard

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Internal display | ![Partial] | g15 | The 1080 × 2160 panel shows the greeter at about 54 Hz. The mode asks for 57 Hz. |
| Brightness | ![Working] | g15 | The brightness range and blanking passed the register-level checks. Battery drain rises with the level. Nobody judged the panel by eye. |
| Touch input | ![Working] | g15 | A person tapped around the screen and it responded. Multitouch and touch after wake remain open. |
| Physical keyboard | ![Working] | g15 | A person typed on it without trouble. Not every key was pressed. |
| Keyboard layout | ![Worked earlier] | next75 | All 52 keymap entries matched the reference. The check compared the layout without physically pressing every key. |
| Keyboard wake | ![Unverified] | — | Earlier working input used polling. Interrupt-driven typing and wake from the keyboard need physical confirmation. |
| Power key | ![Partial] | g15 | The key is reported correctly. Long-press shutdown and waking from sleep still need a finger on the button. |
| Lid | ![Partial] | g15 | Closing the lid turns the screen off. In Plasma it came back only after a key press. An updated lid service fixed that in six simulated openings. The physical lid needs a repeat. |
| Haptics | ![Partial] | g15 | The motion sensor measured the motor shaking the device. Nobody has confirmed how it feels. |
| Back LEDs | ![Working] | g15 | All six RGB LEDs on the back lit up in red, green, blue and white. A person confirmed the colors by eye. |
| Notification light | ![Unverified] | — | No desktop notification has driven the back LEDs yet. |
| HDMI | ![Detected] | Earlier trial | Earlier driver work reached probing. An adapter, external monitor and audio sink are needed to verify output. |

## Graphics and media

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Mali-T880 | ![Working] | review6 | Panfrost exposed OpenGL ES 3.1. Flat colors and gradients matched expected pixels before and after wake. |
| GPU scaling | ![Working] | g15 | Panfrost follows the load through all frequency steps. Every GPU power domain switches off at idle. On an earlier 7.4 build a 30-minute full load passed and peaked at 93.8 °C. |
| Vulkan | ![Unavailable] | review6 | The Vulkan loader found no driver on review6. |
| H.264 decoding | ![Working] | g15 | All 37 checks passed bit-exact. A short 3840 × 2160 clip decoded at 49.9 fps. |
| HEVC decoding | ![Working] | g15 | Main profile output matched software. A short 3840 × 2160 clip decoded at 46.4 fps. |
| VP8 decoding | ![Working] | g15 | All 61 standard test vectors matched. |
| VP9 decoding | ![Working] | g15 | All profile 0 test vectors matched. GStreamer itself fails on 27 of them. Those passed with a direct test program. A short 3840 × 2160 clip decoded at 30 fps. |
| H.264 encoding | ![Working] | g15 | Streams decode cleanly at all tested sizes up to 1920 × 1080, also from GStreamer’s standard element. |
| JPEG acceleration | ![Working] | g15 | Encoding and decoding work, also with GStreamer’s standard elements. A truncated file logs a memory fault message without other harm. |
| Scaling and rotation | ![Working] | g15 | Resizing, cropping, format conversion, rotation and mirroring matched a software reference in 442 test jobs. Decoded video goes in directly. |
| Motion interpolation | ![Offline only] | Reference tests | Reference calculations ran off device. No live interpolated display output. |

## Cameras

### Sensor and capture

The internal camera delivers processed video on g15. All captures so far were made in a dark room or with the sensor’s test pattern. Nobody has graded a normal photograph yet.

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Internal camera sensor | ![Working] | g15 | The chip identifies itself as a Hynix Hi-556. The vendor configuration calls it SP5509. It streams through Linux. |
| Full-size mode | ![Working] | g15 | 2592 × 1944 frames arrive. The preview mode runs at 30 fps and drops to 15 fps in the dark. |
| Optional external camera | ![Blocked] | No module | The recorded unit had no populated second camera. This does not classify the optional accessory as broken. |
| Sensor input · SENINF | ![Working] | g15 | The receiver locks and delivers consecutive frames. |
| Raw DMA · CAMSV | ![Working] | g15 | Raw frames arrive in sequence. The sensor test bars came out as expected. |
| First ISP pass · CAM_A | ![Working] | g15 | Live frames and metering statistics work. In rare cases the first frame after a start is damaged. Linux marks it as bad. |
| Second pass · DIP | ![Working] | g15 | Hardware image processing passed its ten reference checks and handles every live frame. |
| libcamera enumeration | ![Working] | g15 | A patched libcamera 0.7.2 lists the camera. Eight sizes stream. Desktop applications see it through PipeWire. The patches are not part of Debian. |
| libcamera controls | ![Partial] | g15 | Exposure, gain, test patterns and white balance reach the hardware. A lit scene has not been graded. |

### Camera processing

These counts refer to comparisons against reference software on a build host. The tests cover selected inputs. They do not judge the look of a photograph.

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Automatic exposure | ![Partial] | g15 | The loop settles within a second in a dark room and against a simulated lamp. Real scenes remain open. |
| Manual exposure and gain | ![Offline only] | Mock | Independent exposure and gain modes, frame duration and compensation were exercised in software. Sensor application timing is unknown. |
| White balance | ![Offline only] | Host | 1,080 reference outputs matched. Manual color gains and automatic result reporting have mock coverage. |
| Anti-flicker | ![Offline only] | Host | 1,950 cases matched. The control layer models 50 and 60 Hz. No mains-lit scene has been captured. |
| Focus model | ![Offline only] | Mock | The sensor model assumes a fixed lens. It reports idle focus and has no actuator-driven autofocus test. |
| Color and effects | ![Offline only] | Host | 2,496 color and 2,682 effect cases matched. No calibrated scene was graded. |
| Lens shading | ![Offline only] | Host | 951 baseline cases and 216 additional tables matched. Adaptive preprocessing and temporal corrections remain incomplete. |
| DIP software paths | ![Offline only] | Host | 6,000 selected outputs matched the reference. This did not submit work to the silicon. |
| Noise reduction and blending | ![Unverified] | — | No live temporal denoising, frame blending or low-light sequence has been compared with Android. |
| Still and video files | ![Partial] | g15 | 5 MP photos and a 10-second 720p H.264 recording went through the hardware encoders. The room was dark. No lit photograph yet. |

## Audio and radio

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Speaker | ![Working] | g15 | A person heard sound. Playback also continued across suspend. Left and right were not compared. |
| Earpiece | ![Partial] | g15 | The receiver route and desktop profile passed 46 silent checks. Audible speech remains unverified. |
| Main microphone capture | ![Working] | g15 | Recording works through PipeWire and ALSA. |
| Speech quality | ![Unverified] | review6 | The microphone returned varying samples. No listening test established intelligibility. |
| Capture across wake | ![Working] | g15 | A running recording continued after each of three suspend cycles. |
| Secondary microphone | ![Unverified] | — | No independent second-channel capture or isolation test. |
| Wired headphones | ![Blocked] | No headphones | Left and right playback, speaker muting and volume control need headphones. |
| Headset detection | ![Blocked] | No headset | Plug events and automatic routing need a physical headset. |
| Bluetooth voice | ![Unverified] | — | No SCO or hands-free duplex audio result. |
| FM radio | ![Partial] | Trial / review6 | An earlier experimental route recorded digital samples. review6 enumerated the tuner. Listening through a wired headset remains open. |

## Connectivity

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Wi-Fi startup | ![Working] | g15 | Wi-Fi connects at boot with power saving on. |
| Wi-Fi after wake | ![Working] | g15 | The connection returned after every one of 20 suspend cycles. |
| Wi-Fi beacon handling | ![Fault] | next75 | The next75 driver crashed while preparing a beacon. The review6 startup retry addresses a different symptom. No verified crash fix. |
| Bluetooth | ![Working] | g15 | Pairing and one-megabyte transfers to and from a laptop passed 30 checks, before and after sleep. A longer run of 57 transfers on an earlier 7.4 build had no errors. |
| Low Energy scan and advertising | ![Worked earlier] | next62 | Both operations worked in the earlier tests. Pairing and audio require separate checks. |
| Stereo Bluetooth | ![Unverified] | — | No verified headset music or reconnection test. |
| Mobile data | ![Unavailable] | review6 | ModemManager found no modem. The separate experimental modem work does not establish registration or IP connectivity. |
| Calls | ![Unavailable] | review6 | No working cellular call or two-way voice route. Do not rely on emergency calling. |
| SMS | ![Unavailable] | review6 | No working send or receive path. |
| Satellite navigation | ![Partial] | g15 | The receiver starts and tracks two to four satellites indoors. A position fix needs open sky. |
| USB networking | ![Working] | g15 | The link stays usable after sleep. On next75 a 60-second run reached 303 Mbit/s toward the Gemini and 324 Mbit/s back. |
| USB reconnection | ![Worked earlier] | next75 | Ten of ten host power cycles restored the link. All 1,000 ping requests received replies before and after stress. |
| USB during suspend | ![Working] | g15 | Ten of ten cycles suspended with the cable connected and USB networking active. |
| USB reattachment after wake | ![Working] | g15 | USB networking came back after every wake, with the gadget detached or left active. |
| USB host | ![Partial] | next41 / next75 | A hub and drive enumerated on next41. The later empty-port test did not verify keyboard events or sustained transfers. |
| USB-C roles | ![Partial] | next75 | Earlier checks identified a host/source port and a device network path. Both plug orientations and role changes remain unverified. |

## Sensors and power

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Acceleration | ![Working] | g15 | The BMI160 returned plausible values in all axes. Measured gravity stayed within 5 %. |
| Rotation rate | ![Working] | g15 | The gyroscope returned samples with low noise at rest. Absolute error is unmeasured. |
| Ambient light | ![Working] | review6 | The STK3310 light channel returned data. No controlled lux comparison. |
| Proximity samples | ![Working] | review6 | The channel returned data. Physical near/far switching remains open. |
| Compass | ![Unavailable] | Tested unit | No usable magnetometer identified on this unit. |
| USB charging | ![Partial] | review6 | The system reported charging at 96%. The readable 500 mA input limit is a ceiling. It does not measure net battery current. |
| Wall charger | ![Trial only] | next69b | A next69b module experiment raised the startup input limit from 0.5 to 3 A. A full charging cycle at that setting remains unverified. |
| Charger on wake | ![Working] | g15 | The charger stays readable after wake. No I²C errors in 20 cycles. |
| Fuel gauge | ![Partial] | next72 / review6 | The earlier coulomb counter replaced voltage-only estimates that moved sharply under load. Full-cycle accuracy remains unverified. |
| Charge indicators | ![Detected] | next65 | Red charging and green full triggers were attached on next65. Visible color and state changes remain unconfirmed. |
| Suspend-to-idle | ![Working] | g15 | Twenty consecutive cycles passed 189 checks covering storage, display, Wi-Fi and USB. A longer run of 150 short cycles kept the storage readable. |
| RTC alarm wake | ![Working] | g15 | The alarm woke the device in every one of more than 50 cycles. |
| Deep suspend | ![Unverified] | — | No verified low-power system sleep with complete state restoration. |
| Sleep time accounting | ![Working] | g15 | The clock advances correctly across sleep. The vendor RTC format is handled. |
| Power-off alarm | ![Fault] | Earlier | The earlier power-off alarm test failed. A working RTC wake from suspend does not establish a scheduled cold start. No repeat result for review6. |
| Watchdog | ![Partial] | g15 | After a kernel crash on the test build g12 the shutdown hung. The watchdog restarted the device about six minutes later. Ordinary shutdown without an unexpected restart needs confirmation. |

## Processor and buses

### Clusters and power management

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| CPU topology | ![Working] | g15 | Both four-core Cortex-A53 groups and both Cortex-A72 cores are online. |
| A53 hotplug | ![Worked earlier] | next39 | The smaller cores could go offline and return. Hotplug while changing cluster frequency needs separate coverage. |
| A72 hotplug | ![Fault] | Linux 7.1 | CPU power-off remained unresolved. The earlier experimental suspend trial excluded the two big cores. |
| A72 scaling | ![Worked earlier] | next75 | The normal frequency table ranged from 676 to 1885 MHz. A 338 MHz diagnostic experiment was separate from the default. |
| A72 reporting | ![Offline only] | Source review | One vendor-derived helper mixes a scaled percentage with MHz. The Linux diagnostic separates them. See the [source comparison](STOCK.md#soc-and-board). |
| Coherent interconnect | ![Working] | g15 | The interconnect clock and voltage follow the CPU load. |
| DRAM and core voltage | ![Unverified] | — | No matched full-system test establishes that DRAM and core voltage follow demand across all three clusters. |
| SPM suspend program | ![Trial only] | next73 trial | The sleep controller loaded and read back its program. A separate eight-core configuration completed seven memory-suspend cycles using WFI. |
| Deep idle on ten cores | ![Unverified] | review6 | The timed sleep checks used suspend-to-idle. They cannot establish deep cluster idle or complete power collapse. |
| Watchdog reset | ![Worked earlier] | next75 | After detection the phone reset in 9.8 seconds for a panic, 21.1 for a hard lockup and 12.5 for a soft lockup. Console records survived. |
| Watchdog shutdown | ![Unverified] | review6 | An active watchdog does not establish that ordinary shutdown always remains powered off. |

### Graphics and media engines

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| GPU clock levels | ![Working] | g15 | Panfrost uses all seven steps from 238 to 900 MHz. |
| GPU workload | ![Worked earlier] | next75 | The same test completed 11 jobs/s at 238 MHz and 44 at 900 MHz. The 30-minute run stayed on the same boot. |
| GPU power gating | ![Working] | g15 | The asynchronous, main and four core domains all report off at idle. |
| On-panel rendering | ![Working] | g15 | The cube test drew 54 fps on the panel, its full refresh rate. |
| Offscreen rendering | ![Working] | g15 | Panfrost ES 3.1 produced matching colors and gradients before and after wake. There is no Vulkan driver. |
| Display overlay | ![Worked earlier] | next73 | After a pitch-change fix, five boots and 20 greeter restarts showed no repeat of the earlier overlay memory fault. |
| Decoder correctness | ![Working] | g15 | H.264, HEVC, VP8 and VP9 matched software. The V4L2 compliance tool reported no failures on the decoder. |
| Decoder CPU cost | ![Fault] | Earlier | An older hardware-assisted run used 20.9% CPU against a 15% target. The review6 correctness run did not measure CPU cost. |
| Image processor | ![Working] | g15 | SENINF, CAMSV, the first ISP pass and DIP all run on the device. See [cameras](#cameras). |

### Storage and interfaces

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| eMMC after wake | ![Working] | g15 | Builds up to g14 could lose the storage about once in 130 wake-ups, until a restart. g15 resets the controller at power-up. It passed 6,000 power cycles of the card in a row. The same loop stopped g14 after 115 and after about 300. |
| USB device controller | ![Working] | g15 | USB networking stays configured across suspend and comes back after wake. |
| USB host controller | ![Partial] | next41 / next75 | An earlier hub and drive enumerated at 480 Mbit/s. Later checks exercised the empty controller. Sustained storage I/O remains unverified. |
| Audio front end | ![Working] | g15 | Playback and capture streams at 16 and 32 bits continue after suspend. |
| FM digital capture | ![Trial only] | Earlier trial | An experimental route collected 960,000 bytes. Reception through a headset and audible stereo remain unverified. |
| Charger bus access | ![Working] | g15 | Charger access now waits for its bus after wake. |

### Other SoC functions

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| CPU frequency scaling | ![Working] | g15 | All three frequency policies passed 62 checks with voltage tracking. |
| Thermal control | ![Worked earlier] | next39 | An 11-minute next39 load peaked at 95.2 °C. The A72 cluster throttled first. No equivalent 7.4 load test. |
| Clock gating | ![Working] | g15 | Unused clocks and power domains are switched off automatically at boot. |
| System coprocessor | ![Offline only] | next79 | The separate next79 work left the SCP foundation disabled. No running service verified. |
| SoC identification | ![Unverified] | — | The tested platform is MT6797. Independent fuse-backed revision and speed-bin reporting remain unverified. |
| Hardware random source | ![Working] | g15 | The SoC generator is active and feeds the kernel. |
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

Results from one device through 22 December 2026. Compiled with AI assistance from test records. [Source and recovery notes](README.md#installation-and-recovery)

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
