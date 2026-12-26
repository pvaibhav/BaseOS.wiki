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

BaseOS expands to fill the card. When you see **ADD FRONTEND TO SD CARD**, hold POWER to shut down.

## Choose a 1-card or 2-card setup

BaseOS stays on **TF1**. Your **frontend card** holds your frontend, games and saves.

- **One card:** Open TF1’s `BASEOS` volume on your computer. Leave TF2 empty.
- **Two cards:** Use a separate card in TF2. If you need to format it, choose FAT32 with a Master Boot Record (MBR) partition table. Formatting erases the card.

BaseOS checks TF2 first. Use one frontend per card and power off before swapping cards.

## Install a frontend

Follow one guide below. **Skip any steps to flash BaseOS or format TF1.** Some guides call TF1 and TF2 “SD1” and “SD2”.

- **[NextUI](#how-to-install-nextui)** — Use the instructions below to skip the stock OS setup.
- **[Slot](https://slot-cfw.fyi/installing/)** — Choose your card setup and start at “Download the latest release”.
- **[spruceOS](https://github.com/spruceUI/spruceOS/wiki/01.-Installation-Instructions)** — Use the installer only on TF2. For one card, manually extract the full release to the `BASEOS` volume, including hidden folders.
- **[pocket-ui](https://pocketui.xyz/install.html#baseos-h700)** — Under “Already running BaseOS?”, extract the **Drop-in card ZIP** to the root of your frontend card. Skip the full images and offline update ZIP.
- **[plorpOS](https://github.com/thwonp/plorpOS/blob/main/docs/install-h700.md)** — Start at “One card” or step 2 for two cards.
- **[omega-zero](https://oauramos.github.io/omega-zero/#install)** — Copy the contents of the extracted folder to the card root.
- **[Start-UI](https://github.com/plutoncas-spec/Start-UI#first-installation)** — RG34XX only. Start at step 2 with the `-base.zip` package.

After copying the files, safely eject the card, put it back in the handheld and power on.

### How to install NextUI?

Use official NextUI v6.15.0 or later. Skip the `dmenu.bin` and theme changes in [NextUI’s Anbernic instructions](https://nextui.loveretro.games/getting-started/installation/#anbernic-rg-xx-h700-devices). Those steps are for the stock OS.

1. [Download NextUI](https://github.com/LoveRetro/NextUI/releases/latest). Choose `-base.zip` for a normal install or `-all.zip` for extra emulators and tools.
2. Extract the outer archive on your computer. Copy its contents to the root of your frontend card. **Leave `MinUI.zip` zipped.**
3. Safely eject the card, insert it into the handheld and power on. Let the installer finish. If the handheld shuts down afterwards, power it on again.

To [update NextUI](https://nextui.loveretro.games/getting-started/updating/), copy the new `MinUI.zip` to the root of your frontend card and restart.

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
