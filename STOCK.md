# Gemini PDA · stock Android compared with Linux

**MediaTek MT6797 · 22 December 2026** · [Linux results by feature](FEATURES.md) · [Device guide](README.md)

[Planet’s 4G model](https://store.planetcom.co.uk/collections/devices/products/gemini-pda-1) and [Wi-Fi model](https://store.planetcom.co.uk/collections/gemini-pda/products/gemini-pda-wifi-only) describe retail configurations. This unit has the internal camera only. The retail clock figures apply to MT6797X. No matched Android benchmark establishes that this unit runs faster or slower.

## Cameras

[Internal camera tests and the three stock functions](README.md#cameras)

| Function | Stock reference | Linux | Comparison |
| --- | --- | --- | --- |
| Internal camera | 5 MP front camera. The unit’s vendor configuration names SP5509. The chip itself identifies as Hi-556. | g15 streams eight sizes up to 2592 × 1944. Preview runs at 30 fps. | **Comparable resolution.** No lit photograph to grade against Android yet. |
| External camera | Optional 5 MP module. The recorded unit’s main slot was unpopulated. | No module result. | **Hardware absent** from the comparison. |
| Exposure | Reference outputs from the vendor implementation. | 1,580 replay cases and 108 direct cases matched off device. The live loop settled in a dark room. | **Offline agreement** on these inputs. Metering in daylight remains open. |
| White balance and flicker | Reference outputs on selected inputs. | 1,080 white-balance and 1,950 flicker cases matched offline. | No comparison of scene changes, artificial light or convergence on the handset. |
| Color and shading | Reference image processing on recorded inputs. | Color, effects and baseline shading checks matched in the [offline tests](FEATURES.md#camera-processing). The hardware pass runs on live frames. | No comparable photos or videos yet. |

## SoC and board

| Function | Stock reference | Linux evidence | Comparison |
| --- | --- | --- | --- |
| CPU topology | Two four-core A53 clusters and two A72 cores. | All ten cores online on g15. Three frequency policies tested. | **Core count matches.** Independent A72 shutdown remains unresolved. |
| A72 clock reporting | A [vendor-derived 3.18 helper](https://github.com/gemian/gemini-linux-kernel-3.18/blob/8cfe6596a503612e3332d9c26e292a19525a7f07/drivers/misc/mediatek/base/power/mt6797/mt_idvfs.c#L1039-L1110) returns a scaled percentage on one active-iDVFS path where callers expect MHz. | A Linux diagnostic reports percentage and derived frequency separately. Its hardware run observed iDVFS disabled. | **Reporting issue in source.** The active branch was not reproduced on stock. This does not show slower hardware. |
| GPU | Planet lists Mali-T880 MP4 at 875 MHz on the X27 model. | Panfrost reaches 900 MHz and switches off at idle on g15. | Different reference points. Neither a speedup nor an overclock follows from those numbers alone. |
| Sleep | The vendor suspend path expects the big cores offline. | g15 passed 20 suspend-to-idle cycles, and ten more with USB connected. | Full ten-core power-down and matched idle drain remain open. |
| Keyboard | Vendor driver uses interrupt-driven scanning. | Polling worked. All 52 keymap entries matched the reference on next75. | **Layout matches.** Keyboard wake and interrupt operation remain open. |
| Magnetometer | The listing includes a magnetic sensor. | No usable compass identified on this unit. | Hardware variation or driver gap remains unresolved. |
| USB | Planet lists two Type-C ports and OTG. | USB networking survives sleep. A drive enumerated on an earlier build. | No verified storage transfer or role switching on g15. |
| Cellular | SIM and eSIM on the 4G variant only. | No modem appeared in ModemManager. | Linux lacks service. Wi-Fi-only models should be excluded from this test. |
| Connectivity | The 4G model lists Wi-Fi, Bluetooth and assisted GPS. | Wi-Fi and Bluetooth transfers work. GNSS tracks satellites indoors without a fix. | No paired speed, range or time-to-fix measurements. |
| Audio | Planet lists stereo speakers. | Earlier speaker playback and current microphone capture worked. | No independent left/right listening check on g15. |

These notes use device observations, offline comparisons and source review with AI assistance. Reference inputs, tuning and proprietary data are excluded.
