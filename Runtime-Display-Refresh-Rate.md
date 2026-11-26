# Runtime display refresh rate

This page records hardware measurements from live runtime refresh-rate testing on Allwinner H700 handhelds running BaseOS (`rg28xx` and `rgsp`) and on a Trimui Brick Pro (Allwinner A133) for comparison.

## Summary

- All 11 BaseOS H700 targets drive 24-bit parallel RGB panels from `TCON_LCD0` with no internal panel GRAM.
- Changing `PLL_VIDEO0` sigma-delta modulation (SDM), `TCON0` vertical total (`VT`), and `TCON0` pixel clock divider (`DCLK_DIV`) switches refresh rate live on H700 with zero display errors or skipped frames.
- On `rg28xx` (ST7701S, 480x640 rotated 90 degrees), visual testing found a hard panel limit between `111.6 Hz` (clean) and `112.0 Hz` (broken) at stock blanking.
- TCON error counters stay at zero even when the panel glass loses lock. Every panel needs visual verification above its stock pixel clock.
- `minarch.elf` (NextUI) hardcodes per-device `panel_fps` values instead of reading the active rate from the kernel, which causes HUD and sync mismatches outside `0.8x` to `1.2x` of stock rate.
- On Trimui Brick Pro (Allwinner A133, MIPI DSI), `PLL_VIDEO0` changes do not affect refresh rate. Extending `DSI_BASIC_SIZE1` `VT` works downward to `54.71 Hz` when aligned to a display IRQ edge, while `50 Hz` (`VT=963`) stalled DSI IRQs.

## Allwinner H700 display clock path

Every supported H700 model uses `TCON_LCD0` (`0x06511000`) fed by `pll_video0x4` (`288 MHz` at stock `N=24`, `M0=2`, `M1=2`).

- `pll_video0x4` has a single active consumer (`tcon_lcd`).
- HDMI and `tcon_tv` run on `pll_video2` (`297 MHz`).
- The display engine (`de`) runs on `pll_de` (`696 MHz`).
- `hdmi_hdcp` runs on `pll_periph1` (`600 MHz`).
- The vendor kernel exports `disp_lcd_get_fps` in `/proc/kallsyms` and has no `disp_lcd_set_fps` symbol.
- `FBIO_WAITFORVSYNC` returns in about `0.001 ms` as a no-op when `sunxi disp2` runs with `vsync:0`. Polling the live scanline counter in `TCON0_DEBUG` (`0x065110fc`, bits `27:16`) gives sub-millisecond frame timing and clean frame-boundary synchronization.

### Stock timings across all 11 H700 models

Values are decoded from `experiments/h700-boot-speed/native/display-engine.json` in the BaseOS repository, where `pll_video0x4 = 288 MHz` (`N=24`, `M0=2`, `M1=2`) on every model.

| Model | Active (WxH) | `DCLK` div | Stock PCLK (MHz) | `HT` | `VT` | `VBP` | `VFP` | Stock refresh (Hz) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `rg28xx` | 480x640 | 12 | 24.000 | 606 | 686 | 26 | 20 | 57.7317 |
| `rg34xx` | 720x480 | 11 | 26.182 | 820 | 536 | 20 | 36 | 59.5691 |
| `rg34xxsp` | 720x480 | 11 | 26.182 | 820 | 536 | 20 | 36 | 59.5691 |
| `rg35xxh` | 640x480 | 12 | 24.000 | 770 | 528 | 14 | 34 | 59.0319 |
| `rg35xxplus` | 640x480 | 12 | 24.000 | 770 | 526 | 16 | 30 | 59.2564 |
| `rg35xxpro` | 640x480 | 12 | 24.000 | 770 | 528 | 14 | 34 | 59.0319 |
| `rg35xxsp` | 640x480 | 12 | 24.000 | 720 | 560 | 48 | 32 | 59.5238 |
| `rg40xxh` | 640x480 | 12 | 24.000 | 770 | 522 | 15 | 27 | 59.7104 |
| `rg40xxv` | 640x480 | 12 | 24.000 | 770 | 522 | 15 | 27 | 59.7104 |
| `rgcubexx` | 720x720 | 7 | 41.143 | 860 | 800 | 20 | 60 | 59.8007 |
| `rgsp` | 720x480 | 11 | 26.182 | 820 | 536 | 20 | 36 | 59.5691 |

## H700 register controls

All live register changes were aligned to scanline 1 by waiting for `TCON0_DEBUG[27:16]` to wrap from active lines back to the top of frame.

| Register | Address | Fields used | Purpose |
| --- | --- | --- | --- |
| `PLL_VIDEO0_CTRL` | `0x03001040` | `N` in bits `15:8` (`N - 1`), `PLL_SDM_EN` in bit `24`, `LOCK_ENABLE` in bit `29`, `LOCK` in bit `28` | Base PLL multiplier and SDM enable |
| `PLL_VIDEO0_PAT0` | `0x03001140` | `SIG_DELT_PAT_EN` in bit `31`, `SPR_FREQ_MODE` in bits `30:29`, `WAVE_BOT` in bits `16:0` | Fractional PLL offset |
| `TCON0_DCLK` | `0x06511044` | `DCLK_DIV` in bits `6:0` (keep upper bits `0xf0000000`) | Coarse pixel clock divider |
| `TCON0_BASIC2` | `0x06511050` | `2 * VT` in bits `28:16` (keep `VBP - 1` in bits `11:0`) | Coarse frame length via vertical front porch |
| `TCON0_DEBUG` | `0x065110fc` | Live scanline in bits `27:16` | Frame wrap alignment and timing measurement |

### Fractional SDM formula

With `SPR_FREQ_MODE = 3`, `WAVE_STEP = 0`, and `SIG_DELT_PAT_EN = 1` (`PAT0 = 0xe0000000 | wave_bot`, `PLL_SDM_EN = 1`), the effective PLL multiplier is:

	N_eff = N + wave_bot / 131072
	f_refresh = (12_000_000 * N_eff) / (div * HT * VT)

With `N = 24` fixed, SDM spans `[N, N + 1)` smoothly without relocking the PLL. Combining SDM with `VT` (for rates below stock) or with `DCLK_DIV` and `N` (for rates above stock) hits arbitrary target rates to within about `0.002 Hz`. When `N` changes, set bit `29`, poll bit `28` for lock, then clear bit `29`.

## Live H700 measurements

Measurements used `CLOCK_MONOTONIC_RAW` over 60 to 120 scanline wraps while NextUI ran in RAM. Every tested mode recorded `d_err=0`, `d_skip=0`, and a 1:1 match between `d_irq` in `/sys/class/disp/disp/attr/sys` and counted scanline frames.

### Measured timing modes on `rg28xx`

Stock baseline on `rg28xx` measured `57.7317 Hz` (`PLL_V0=0x88001703`, `DCLK=0xf000000c`, `VT=686`).

| Target use | Settings | Measured Hz | Median frame (ms) | Std dev (ms) | Visual check |
| --- | --- | --- | --- | --- | --- |
| PAL 50 Hz (via `VT`) | `div=12`, `VT=792`, `wb=0x7d` | 50.0070 | 19.997 | 0.0002 | Not inspected |
| PAL 50 Hz (via `div`) | `div=14`, `VT=686`, `wb=0x81cd` | 50.0071 | 19.997 | 0.0030 | Not inspected |
| WonderSwan and MK | `div=12`, `VT=724`, `wb=0x12d` | 54.7073 | 18.279 | 0.0002 | Not inspected |
| GB and GBA | `div=12`, `VT=686`, `wb=0x1a8bd` | 59.7272 | 16.743 | 0.0029 | Not inspected |
| NES and SNES | `div=12`, `VT=686`, `wb=0x1f7d1` | 60.0993 | 16.639 | 0.0015 | Not inspected |
| DOS VGA | `div=10`, `VT=686`, SDM | 70.0868 | 14.268 | 0.0021 | Not inspected |
| 75 Hz | `div=9`, `VT=705`, `wb=0x1039` | 74.9984 | 13.333 | 0.0158 | Clean |
| 75.47 Hz WonderSwan | `div=9`, `VT=700`, SDM | 75.5673 | 13.233 | 0.0001 | Not inspected |
| 120 Hz | `div=6`, `VT=686`, `wb=0x1e2de` | 120.0020 | 8.333 | 0.0012 | Broken (side by side double image) |

Live slewing between GB (`59.7272 Hz`) and SNES (`60.0979 Hz`) completed on the next frame with `0` outliers and `d_err=0`.

### Visual ceiling binary search on `rg28xx`

Testing held `VT=686` and `HT=606` at stock blanking while running an NES game in `minarch.elf`.

| Frequency (Hz) | Settings | Pixel clock (MHz) | Line rate (kHz) | Visual result |
| --- | --- | --- | --- | --- |
| 75.00 | `N=24`, `div=9`, `VT=705`, `wb=0x1039` | 32.04 | 52.87 | Clean |
| 98.97 | `N=24`, `div=7`, `VT=686`, `wb=0` | 41.14 | 67.89 | Clean |
| 109.50 | `N=26`, `div=7`, `VT=686`, `wb=0x11b93` | 45.52 | 75.12 | Clean |
| 111.00 | `N=26`, `div=7`, `VT=686`, `wb=0x1d5d1` | 46.14 | 76.15 | Clean |
| 111.60 | `N=27`, `div=7`, `VT=686`, `wb=0x2050` | 46.39 | 76.56 | Clean |
| 112.00 | `N=27`, `div=7`, `VT=686`, `wb=0x51fa` | 46.56 | 76.83 | Broken (stretchy, aliased) |
| 112.25 | `N=27`, `div=7`, `VT=686`, `wb=0x7104` | 46.66 | 77.00 | Broken (stretchy SBS) |
| 115.00 | `N=27`, `div=7`, `VT=686`, `wb=0x1c675` | 47.81 | 78.89 | Broken (full SBS double image) |
| 120.00 | `N=24`, `div=6`, `VT=686`, `wb=0x1e2de` | 49.89 | 82.33 | Broken (full SBS double image) |

Because `115.0 Hz` failed with `div=7` (the same divider that passed at `99.0` to `111.6 Hz`), the break is a panel driver ceiling around `46.5 MHz` pixel clock or `76.7 kHz` line rate, not a `div=6` TCON quirk. At stock blanking, `rg28xx` supports `50 Hz`, `54.7 Hz`, `59.73 Hz`, `60.10 Hz`, `70.09 Hz`, `75 Hz`, and `100 Hz` (2x PAL) with margin, and falls short of `120 Hz` (2x NTSC) by about `8.4 Hz`.

### Measured timing modes on `rgsp`

Stock baseline on `rgsp` measured `59.569 Hz` (`div=11`, `HT=820`, `VT=536`). None of the `rgsp` modes below were visually inspected yet; only TCON timing and error counters were verified.

| Target use | Settings | Measured Hz | Median frame (ms) | Std dev (ms) |
| --- | --- | --- | --- | --- |
| PAL 50 Hz | `div=11`, `VT=639`, `wb=0x909` | 50.0051 | 19.998 | 0.0041 |
| WonderSwan and MK | `div=11`, `VT=584`, `wb=0x6d4` | 54.7051 | 18.280 | 0.0053 |
| GB and GBA | `div=11`, `VT=536`, `wb=0x20ac` | 59.7289 | 16.742 | 0.0030 |
| NES and SNES | `div=11`, `VT=536`, `wb=0x6d47` | 60.1008 | 16.639 | 0.0047 |
| DOS VGA | `div=9`, `VT=557`, SDM | 70.0860 | 14.268 | 0.0030 |
| 75 Hz | `div=9`, `VT=536`, SDM | 75.0020 | 13.333 | 0.0035 |
| 75.47 Hz WonderSwan | `div=9`, `VT=536`, SDM | 75.4740 | 13.250 | 0.0053 |
| 120 Hz (stock `VT`) | `N=26`, `div=6`, `VT=536`, SDM | 119.9982 | 8.333 | 0.0142 |
| 120 Hz (`N=24` fixed) | `N=24`, `div=5`, `VT=586`, SDM | 120.0031 | 8.333 | 0.0002 |

Live slewing between GB (`59.7289 Hz`) and SNES (`60.1003 Hz`) completed cleanly with `0` outliers and `d_err=0`.

## Frontend integration note for NextUI (`minarch.elf`)

Disassembly of `minarch.elf` (`video_refresh_callback`, `0x4574b4` to `0x457514`) explains why the debug HUD kept showing `57.7/60.1` at `75 Hz` even though average frame time (`A:`) showed `13.3 ms`.

- The kernel's `/sys/class/disp/disp/attr/sys` tracks live refresh rate (it reported `fps:75.7` at `75 Hz`), while `/sys/class/graphics/fb0/modes` stays at its boot-time value (`U:480x640p-57`).
- `minarch.elf` does not read live refresh rate from the kernel. It populates `panel_fps` from a static `panel_rates` table indexed by `DEVICE` (`rg28xx` is fixed at `57.7317`).
- In `Screen` sync mode (`use_core_fps = 0`), `minarch.elf` rejects any frame whose instantaneous FPS falls outside `0.8 * panel_fps` to `1.2 * panel_fps` (`46.19` to `69.28 Hz` on `rg28xx`) and substitutes `panel_fps` (`57.7317`) into the FPS ring buffer.
- Average frame time `A:` averages raw frame deltas without that clamp, so it stays accurate (`13.3 ms`) while the FPS readout clamps to `57.7`.
- Because `panel_fps` also drives dropped-frame detection and sync math in `minarch`, any runtime refresh-switching interface in BaseOS should let frontends query or update the active rate.

## Comparison on Trimui Brick Pro (Allwinner A133)

Tested on a Trimui Brick Pro (`sun50iw10p1`, TinaLinux 4.9.191, `1024x768` MIPI DSI panel, stock `60.18 Hz`).

- Changing `PLL_VIDEO0` SDM or integer `N` (`14` to `28`) had no effect on DSI refresh rate (`60.17` to `60.19 Hz` across all values). The DSI link timing is driven by `mipi_host` (`150 MHz`), not `PLL_VIDEO0`.
- Writing `DSI_BASIC_SIZE1` (`0x0650401c`, `VT` in bits `27:16`, stock `800`) works downward when synchronized to a display IRQ edge:
  - `VT=806` measured `59.720 Hz` (`d_err=0`, `d_skip=0`).
  - `VT=880` measured `54.710 Hz` (`d_err=0`, `d_skip=0`) and restored cleanly to `60.180 Hz`.
- Unsynchronized `VT` shrinks (for example `880` back to `800` mid-frame) stalled DSI IRQs until toggling `/sys/class/graphics/fb0/blank` (`1` then `0`).
- Extending `VT` to `963` (`50 Hz`) stalled DSI IRQs (`d_irq=0`).
- Rates above stock `60.18 Hz` were not achieved on Brick Pro via `PLL_VIDEO0`.

## Open questions for follow-up

- Test tighter blanking (`HT` and `VT` front porch trimming) on `rg28xx` to check whether `120 Hz` locks cleanly when pixel clock stays under `46.4 MHz`.
- Visually sweep the maximum clean refresh rate on `rgsp` and the remaining H700 panels (`rg34xx`, `rg35xx` family, `rg40xx`, `rgcubexx`).
- Design a clean BaseOS runtime interface (sysfs or helper CLI plus frontend contract) that synchronizes register updates to scanline 1 and reports the active rate to NextUI, spruceOS, and Slot.
