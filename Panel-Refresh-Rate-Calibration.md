BaseOS v1.6.0 adds experimental live panel refresh-rate control. Safe defaults lock the display to 48 to 60.5 Hz, which works without relocking the display clock on H700 handhelds.

Many H700 panels can run well beyond that default window, such as 70 to 120 Hz for smoother scrolling or black-frame insertion, or down to 24 to 40 Hz for low-frame-rate content. Because screen glass varies across models and production batches, and the display hardware does not detect visual glitches on its own, real safe limits must be checked by eye.

Running this 2-minute calibration finds your exact screen's limits and saves a report you can share to help BaseOS set accurate per-model limits in future releases.

## What you need

- A handheld running BaseOS v1.6.0 or later.
- A computer connected to the handheld over USB adb or Wi-Fi SSH.

Make sure HDMI is unplugged. Calibration only tests the built-in LCD panel.

## Step 1: Start the calibration tool

Connect to your handheld from a computer terminal and run `baseos-refresh calibrate`.

Over USB adb:

```sh
adb shell baseos-refresh calibrate
```

Over Wi-Fi SSH, using your handheld's hostname or IP address and default password `root`:

```sh
ssh root@rgsp.local baseos-refresh calibrate
```

The tool pauses your running frontend and captures all button presses so nothing launches in the background. When it exits, it restores your previous screen contents, refresh rate, and frontend.

Press **A** on the handheld or **y** in the terminal on the intro screen to begin.

<img src="images/panel-refresh-intro.png" alt="Panel Calibrator intro screen showing stock refresh rate, 10 to 150 Hz test range, and button controls" width="480">

## Step 2: Judge each test rate

The tool uses a binary search to find your highest clean rate between stock and 150 Hz, then your lowest clean rate between 10 Hz and stock.

Every step shows two test zones on the screen:

<img src="images/panel-refresh-test.png" alt="Panel Calibrator active test screen with gliding white bar, solid gray patch, countdown bar, and controls" width="480">

1. **White gliding bar on a dark track.** Watch for steady motion with no tearing, jumping, or horizontal lines.
2. **Solid gray patch labeled `NO FLICKER - NO SHIMMER`.** Watch for a flat, steady gray with no visible flicker, shimmer, stripes, brightness shift, or tint change.

Use the handheld buttons or your computer keyboard:

| Handheld button | Keyboard | Action |
| --- | --- | --- |
| **A** | `y` or Enter | Screen looks clean and steady |
| **B** | `n` | Screen flickers, glitches, or looks wrong |
| **START** | `s` | Finish the current phase early and keep results so far |
| **MENU** | `q` | Cancel and exit without saving |

### Safety auto-revert

Before changing the refresh rate, BaseOS arms a 7-second timer inside the kernel. If a test rate makes your screen turn blank, white, or garbled, do nothing and wait 7 seconds. The kernel automatically restores your stock refresh rate and records that rate as failed.

## Step 3: Share your results

When both phases finish, BaseOS saves two files to the root of your active SD card:

<img src="images/panel-refresh-saved.png" alt="Calibration Saved summary screen showing clean lower and upper limits and output file location" width="480">

- `baseos-panel-limits-<model>-<timestamp>.json`
- `baseos-panel-limits-<model>-<timestamp>.txt`

Copy both files from your card using a card reader, USB storage mode, SFTP, or `adb pull`, then post them in [Issue #51](https://github.com/pvaibhav/BaseOS/issues/51). Include your handheld model and any brief notes on what you saw near the limits.

## Faster search options

By default, the search narrows down to 0.01 Hz precision, which takes about 12 steps per side. If you prefer a quicker run to the nearest 0.5 Hz, pass `--step`:

```sh
baseos-refresh calibrate --step 0.5
```

Other supported options:

- `--upper-only` or `--lower-only` to test only one direction.
- `--timeout 10` to give yourself more seconds per step before auto-revert.
- `--upper-max 120` or `--lower-min 30` to narrow the search bounds.
