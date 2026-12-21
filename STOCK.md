# Gemini PDA · stock Android compared with Linux

**MediaTek MT6797 · 21 December 2026** · [Linux results by feature](FEATURES.md) · [Device guide](README.md)

[Planet’s 4G model](https://store.planetcom.co.uk/collections/devices/products/gemini-pda-1) and [Wi-Fi model](https://store.planetcom.co.uk/collections/gemini-pda/products/gemini-pda-wifi-only) describe retail configurations. This unit has the internal camera only. The retail clock figures apply to MT6797X. No matched Android benchmark establishes that this unit runs faster or slower.

## Cameras

[Internal camera tests and the three stock functions](README.md#cameras)

| Function | Stock reference | Linux | Comparison |
| --- | --- | --- | --- |
| Internal camera | 5 MP front camera. The unit’s vendor configuration identifies SP5509. | review6 exposes no capture path. | **Stock leads.** No Linux frame to grade. |
| External camera | Optional 5 MP module. The recorded unit’s main slot was unpopulated. | No module result. | **Hardware absent** from the comparison. |
| Exposure | Reference outputs from the vendor implementation. | 1,580 replay cases and 108 direct cases matched off device. | **Offline agreement** on these inputs. Metering from live frames remains open. |
| White balance and flicker | Reference outputs on selected inputs. | 1,080 white-balance and 1,950 flicker cases matched offline. | No comparison of scene changes, artificial light or convergence on the handset. |
| Color and shading | Reference image processing on recorded inputs. | Color, effects and baseline shading checks matched in the [offline tests](FEATURES.md#camera-processing). | Intermediate calculations only. No comparable photos or videos yet. |

## SoC and board

| Function | Stock reference | Linux evidence | Comparison |
| --- | --- | --- | --- |
| CPU topology | Two four-core A53 clusters and two A72 cores. | All ten cores online on review6. Three frequency policies tested earlier. | **Core count matches.** Independent A72 shutdown remains unresolved. |
| A72 clock reporting | A [vendor-derived 3.18 helper](https://github.com/gemian/gemini-linux-kernel-3.18/blob/8cfe6596a503612e3332d9c26e292a19525a7f07/drivers/misc/mediatek/base/power/mt6797/mt_idvfs.c#L1039-L1110) returns a scaled percentage on one active-iDVFS path where callers expect MHz. | A Linux diagnostic reports percentage and derived frequency separately. Its hardware run observed iDVFS disabled. | **Reporting issue in source.** The active branch was not reproduced on stock. This does not show slower hardware. |
| GPU | Planet lists Mali-T880 MP4 at 875 MHz on the X27 model. | Panfrost reached 900 MHz on next75. review6 rendered correct offscreen pixels. | Different reference points. Neither a speedup nor an overclock follows from those numbers alone. |
| Sleep | The vendor suspend path expects the big cores offline. | An eight-core trial entered timed sleep. review6 used suspend-to-idle with USB detached. | Full ten-core suspend and matched idle drain remain open. |
| Keyboard | Vendor driver uses interrupt-driven scanning. | Polling worked. All 52 keymap entries matched the reference on next75. | **Layout matches.** Keyboard wake and interrupt operation remain open. |
| Magnetometer | The listing includes a magnetic sensor. | No usable compass identified on this unit. | Hardware variation or driver gap remains unresolved. |
| USB | Planet lists two Type-C ports and OTG. | USB networking worked. A drive enumerated on an earlier build. | No verified storage transfer or role switching on review6. |
| Cellular | SIM and eSIM on the 4G variant only. | No modem appeared in ModemManager. | Linux lacks service. Wi-Fi-only models should be excluded from this test. |
| Connectivity | The 4G model lists Wi-Fi, Bluetooth and assisted GPS. | Wi-Fi needs a retry, Bluetooth has earlier transport issues and GNSS has no verified fix. | No paired speed, range or time-to-fix measurements. |
| Audio | Planet lists stereo speakers. | Earlier speaker playback and current microphone capture worked. | No independent left/right listening check on review6. |

These notes use device observations, offline comparisons and source review with AI assistance. Reference inputs, tuning and proprietary data are excluded.
