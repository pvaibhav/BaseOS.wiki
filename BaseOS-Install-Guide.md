## What you need

- An SD card of at least 4 GB for BaseOS, with extra space for your frontend and games if using one card.
- A computer and SD-card reader.
- [Raspberry Pi Imager](https://www.raspberrypi.com/software/), or [Flash Tool for macOS 26.5 or later](https://github.com/pvaibhav/FlashTool/releases/latest).

## How to install BaseOS?

Flashing erases the whole card. Back up anything you want to keep first.

1. [Download the latest BaseOS release](https://github.com/pvaibhav/BaseOS/releases/latest). Choose your model's `.img.zip` and unzip it.
2. Open your flashing tool and select the extracted `.img`. In Raspberry Pi Imager, choose **Use Custom** from the operating-system list.
3. Select the SD card and write the image. Skip OS customisation if asked, and let write verification finish.
4. Safely eject the card, put it in **TF1**, and power on the handheld.

BaseOS expands to fill the card. When you see **ADD FRONTEND TO SD CARD**, follow the steps for [NextUI](#how-to-install-nextui), [spruceOS](#how-to-install-spruceos), or [Slot](#how-to-install-slot).

## Choose a 1-card or 2-card setup

BaseOS stays on TF1. Your frontend, games and saves can use TF1's visible `BASEOS` partition or a separate TF2 card.

### 2-card setup

Format a separate TF2 card as **FAT32** for compatibility with all three frontends. NextUI also supports exFAT. Formatting erases that card.

Copy your chosen frontend onto TF2 using the steps below. Safely eject it, insert both cards and power on.

Use one frontend per card. With the handheld powered off, you can swap frontend cards in TF2 while keeping BaseOS on TF1.

### 1-card setup

1. At **ADD FRONTEND TO SD CARD**, hold POWER to shut down the handheld.
2. Insert the BaseOS card into your computer and open its `BASEOS` volume.
3. Copy your chosen frontend to that volume using the steps below. **Do not format or reflash TF1.**
4. Safely eject the card, put it back in TF1 and power on. Leave TF2 empty.

A usable TF2 card takes priority over TF1's `BASEOS` volume. In every step below, "frontend card" means TF2 for a two-card setup or the `BASEOS` volume for a one-card setup.

## How to install NextUI?

**Official NextUI v6.15.0 and later support Anbernic H700 devices natively.** You no longer need a separate H700 fork or custom build.

1. [Download the latest official NextUI release](https://github.com/LoveRetro/NextUI/releases/latest). Choose the archive ending in `-base.zip`, or `-all.zip` if you want the extra emulator and tool folders. `-extras.zip` alone is not a full installation.
2. Extract the outer archive on your computer.
3. Copy its contents directly to the root of your frontend card. Keep the enclosed **`MinUI.zip` zipped**.
4. Safely eject the card, insert it into the handheld and power on.

BaseOS runs the installer and starts NextUI. Let installation finish without switching off. If the handheld shuts down afterwards, power it on again.

On BaseOS, skip the stock-OS `dmenu.bin` and theme changes in the [official NextUI installation guide](https://nextui.loveretro.games/getting-started/installation/). Do not reformat an existing BaseOS TF1 card.

To update NextUI, copy `MinUI.zip` from the new release to your frontend card's root and restart. See [NextUI's update instructions](https://nextui.loveretro.games/getting-started/updating/).

## How to install spruceOS?

### Using the installer

The [spruceOS Installer](https://github.com/spruceUI/spruceOS-Installer/releases/latest) can install spruceOS on a separate **TF2** card. Its **TF1 Image** tab can also flash BaseOS onto a new TF1 card.

If BaseOS is already installed, skip the TF1 image step and install spruceOS onto TF2 only. Formatting your existing TF1 card would erase BaseOS and its contents.

### Installing manually

1. [Download the latest spruceOS release](https://github.com/spruceUI/spruceOS/releases/latest). Choose the full `spruceV<version>.7z` archive, not an OTA patch.
2. Extract it on your computer using [7-Zip](https://www.7-zip.org/) or another compatible extractor.
3. Copy **all extracted contents** to your frontend card's root, including hidden folders such as `.system` and `.tmp_update`. You should have `spruce/scripts/runtime.sh` on the card.
4. Safely eject the card, insert it into the handheld and power on.

Use a separate frontend card rather than copying spruceOS over NextUI or Slot. For updates and installer details, follow the [spruceOS installation guide](https://github.com/spruceUI/spruceOS/wiki/01.-Installation-Instructions).

## How to install Slot?

Slot plays Game Boy, Game Boy Color and Game Boy Advance games. Check its [supported devices](https://github.com/BrandonKowalski/slot#supported-devices). BaseOS starts it directly, so you do not need to flash AGS-102 onto your BaseOS card.

For RetroAchievements, cheats and a few extra goodies, try [my Slot fork](https://github.com/pvaibhav/slot).

1. [Download the latest Slot release](https://github.com/BrandonKowalski/slot/releases/latest). Choose `slot-<version>-h700.zip`.
2. Extract it, then copy the **contents** of the extracted `slot-<version>` folder to your frontend card's root. The card should contain `System/slot`, alongside `Games/`, `BIOS/` and the release's other folders.
3. Put unzipped games in `Games/GB/`, `Games/GBC/` or `Games/GBA/`. Slot does not read zipped ROMs.
4. Optional BIOS files go in `BIOS/` as `gb_bios.bin`, `gbc_bios.bin` or `gba_bios.bin`.
5. Safely eject the card, insert it into the handheld and power on.

To update Slot, replace `System/` with that folder from the new release. Keep your games, saves and configuration folders. See the [current Slot guide](https://slot-cfw.fyi) for controls and features.

## Frequently asked questions (FAQ)

### Q: I followed all the steps but BaseOS still says "ADD FRONTEND TO SD CARD"

For a one-card setup, leave TF2 empty. For a two-card setup, put the frontend card in TF2.

Check that you copied the frontend's files directly to the card root, not inside an extra release folder. Include hidden files and folders. For NextUI, confirm `MinUI.zip` is still zipped at the card root.

### Q: My device still doesn't use the new boot method. What should I send?

Send us the `baseos-boot.log` file from the root of your frontend card. Its "Loader:" lines say which boot method your device used and why.

### Q: I have a fast card and a slow card. Which one should I use for BaseOS?

Put BaseOS on the slow card in TF1. Use the fast card in TF2 for your frontend, games and saves.

### Q: Does the SD card speed matter?

Yes, even with two cards. BaseOS loads from TF1, and your frontend and games load from the selected frontend card. Use reliable cards with enough space. A slow or failing card can delay startup and game loading.

### Q: How do I switch between 1-card and 2-card setups?

Copy your frontend's files to the card you want to use, including hidden files, games, saves and settings.

- To use TF1, copy them to its visible `BASEOS` volume and leave TF2 empty.
- To use TF2, copy them to a separate FAT32 card and insert it in TF2.

Do not format TF1. Power off before swapping cards, and keep a backup until you have checked that everything works.

### Q: Can I run BaseOS and my frontend from my stock OS card?

Flashing BaseOS replaces the stock OS on TF1. Use a separate card, or back up your stock card before flashing it. You can then add the frontend to the visible `BASEOS` volume.

### Q: Can I use my NextUI frontend card with stock Anbernic OS too?

Yes, with NextUI v6.15.0 or later and the stock-OS setup from [NextUI's H700 instructions](https://nextui.loveretro.games/getting-started/installation/#anbernic-rg-xx-h700-devices). Those stock-OS steps are unnecessary when TF1 runs BaseOS.

### Q: Can I use the same NextUI card on TrimUI and Anbernic devices?

Yes. Official NextUI v6.15.0 and later support both families. Follow [NextUI's instructions for moving a card between devices](https://nextui.loveretro.games/getting-started/updating/#moving-an-existing-card-to-another-supported-device) to install the required platform files.

## How to update BaseOS

You do not need to reflash your card for an update.

1. [Download the latest BaseOS release](https://github.com/pvaibhav/BaseOS/releases/latest). Choose your model's `.bosupd` file.
2. Copy it to the root of your frontend card: TF2 in a two-card setup, or the `BASEOS` volume on TF1 in a one-card setup.
3. Safely eject the card, put it back in the handheld and restart.

BaseOS shows **UPDATING SYSTEM** and restarts into the new version. If your card is updating from before v1.4.0, keep power connected (or at least 50% battery) while it runs its one-time startup optimisation (**OPTIMISING STARTUP: KEEP POWER ON**) and let it finish without switching off. Once that earlier startup optimisation is complete, the fast boot method (v1.5.2 onward, including v1.6.0-pre) installs at any battery level on the first start after updating (showing **SPEEDING UP BOOT**), and takes effect on the next restart. If the earlier optimisation is waiting for power, connect the charger and restart.

If an update changes the fast boot loader itself, the handheld may pause briefly and restart once automatically on its way to installing the new loader. Just let it finish. If you ever see **BOOT UPDATE FAILED: KEEP POWER ON**, leave the handheld powered on and connected to power rather than resetting it.

### Will I lose any data when updating?

Your ROMs, saves, BIOS and settings stay in place. BaseOS verifies the new system after writing it to the spare slot and before switching slots, and keeps the previous system slot for recovery. Because both system slots share the boot files, keep power connected while those files are being updated.

Current versions delete the applied `.bosupd` automatically before restarting; older versions may leave it on the card until the new system confirms the update. Skipped or rejected files remain on the card.

If nothing happens, check `baseos-boot.log` at the root of your frontend card, or run this over SSH or adb to see why a file was skipped or rejected:

```sh
baseos-update status
```
