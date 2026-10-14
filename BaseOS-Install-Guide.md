## Faster startup with each round of improvements

BaseOS startup has fallen from about **3 seconds to 1.35 seconds** after the
kernel starts.

Reported BaseOS startup time after the kernel starts:

| Release | Time to start the frontend |
| --- | ---: |
| v1.0.0 | ~3.0 s |
| v1.1.0 | ~3.0 s |
| v1.2.0 | ~2.25 s |
| v1.2.1 | ~2.25 s |
| v1.3.0 | ~2.2 s |
| v1.4.0 | ~1.35 s |

These figures exclude kernel loading and the frontend's own startup. Devices
and SD cards affect the times.

Version 1.4.0 also reduces loading before and after that point. Slot's menu
appeared about **2 seconds sooner** than v1.3.0 in recorded RG40XX V and
RG34XX SP restart tests. Update below to get the improvements without reflashing.

## What you need

1. An SD card of 4GB or larger size
2. A disk image flashing tool, e.g. [Raspberry Pi Imager](https://www.raspberrypi.com/software/) or if you're on the latest macOS, you can use my very simple drag-n-drop [Flash Tool](https://github.com/pvaibhav/FlashTool/)

## How to install BaseOS?

If this is the first time you are installing BaseOS, do this:

1. [Download the latest BaseOS release](https://github.com/pvaibhav/BaseOS/releases/latest), choose the `.img.zip` for your device and unzip it. You will get an `.img` file about 1.5GB in size.
2. Use RPI Imager to burn the image to an empty SD card.
   1. Go to "OS", then scroll down and click **Use Custom**.
   2. Select the `.img` file you downloaded and click **Next**.
   3. Select your SD card and write the image.
3. When done, insert the SD card into the 1st SD card slot (usually on the left side) of your RG XX handheld, then power on.

BaseOS will boot up and expand to fill your SD card.

Once it shows **ADD FRONTEND TO SD CARD**, you are done with step 1.

Now choose your frontend: [NextUI](#how-to-install-nextui), [spruceOS](#how-to-install-spruceos), or [Slot](#how-to-install-slot).

## Choose a 1-card or 2-card setup

BaseOS stays in the 1st SD slot (TF1). Your frontend, games and saves can live on that same card or on a separate card in the 2nd SD slot (TF2).

### 2-card setup

Keep BaseOS on TF1 and use a separate FAT32-formatted TF2 card for each frontend. With the handheld powered off, you can swap between NextUI, spruceOS and Slot cards in TF2 while keeping the same BaseOS card in TF1.

Follow your chosen frontend's instructions below, copying its files to the root of the TF2 card. Safely eject it, insert both cards into the handheld and power on.

### 1-card setup

1. After the first boot reaches **ADD FRONTEND TO SD CARD**, power off your device by holding the POWER button.
2. Plug the BaseOS card into your computer. You will see a `BASEOS` volume.
3. Follow your chosen frontend's instructions below, copying its files to the root of that volume. Do not format or reflash the card.
4. Safely eject the card, put it back in TF1 and power on. Leave TF2 empty.

**A usable TF2 card takes priority**, even if your frontend is installed on TF1. Choose one frontend per card.

## How to install NextUI?

1. Download the H700 version linked in the [NextUI install guide for Anbernic](https://github.com/pvaibhav/NextUI/wiki/NextUI-for-Anbernic-H700-handhelds#steps).
2. Extract the downloaded package to your frontend card: TF2 for a 2-card setup, or the `BASEOS` volume for a 1-card setup. Include hidden files and folders, and leave the enclosed `MinUI.zip` zipped.
3. Safely eject the card, put it back in the handheld and power on.

BaseOS runs the NextUI installer and then launches NextUI. The first installation takes about a minute.

## How to install spruceOS?

1. [Download the latest spruceOS release](https://github.com/spruceUI/spruceOS/releases/latest). Choose the full `spruceV<version>.7z` package, not the smaller OTA update package.
2. Extract it on your computer using 7-Zip or a compatible archive tool.
3. Copy **all extracted contents**, including hidden folders such as `.system` and `.tmp_update`, to the root of your frontend card: TF2 for a 2-card setup, or the `BASEOS` volume for a 1-card setup.
4. Safely eject the card, put it back in the handheld and power on. BaseOS launches spruceOS.

Do not copy spruceOS over an existing NextUI installation: they use the same launcher path. Use a separate frontend card when switching between them.

See the [spruceOS installation guide](https://github.com/spruceUI/spruceOS/wiki/01.-Installation-Instructions) for more details. If using its installer app, use a separate TF2 card; do not let it format your existing BaseOS TF1 card.

## How to install Slot?

Slot is a GBA frontend designed for the Anbernic RG SP. BaseOS now starts Slot natively, so AGS-102 is optional. You are welcome to keep using AGS-102 or choose BaseOS, whichever you prefer. With BaseOS in TF1, you also have the flexibility to swap your Slot card in TF2 for a NextUI or spruceOS card while keeping TF1 unchanged. Power off the handheld before swapping cards.

1. [Download the latest Slot release](https://github.com/BrandonKowalski/slot/releases/latest). Choose `slot-<version>-h700.zip`.
2. Extract it on your computer, then copy the **contents** of the extracted `slot-<version>` folder to the root of your frontend card. You should have `System/slot` directly on the card, alongside the other folders from the release.
3. Put your GBA games in `Games/`. If you have a GBA BIOS, put it in `BIOS/` as `gba_bios.bin`.
4. Safely eject the card, put it back in the handheld and power on. BaseOS launches Slot directly; there is no installation step on the handheld.

Use a card without a NextUI or spruceOS installation. Their launcher takes priority over Slot, and pending NextUI installers run before frontend selection.

To update Slot, replace `System/` with that folder from a newer release. See the [Slot user guide](https://slot.kowalski.io) for controls and features.

## Frequently Asked Questions (FAQ)

### Q: I followed all the steps but BaseOS still says "ADD FRONTEND TO SD CARD"

A: If you followed the steps for 1-card setup, make sure you don't have anything plugged into the 2nd SD slot. Otherwise BaseOS will try to find your frontend on the 2nd card. Remove it and restart your handheld.

For a 2-card setup, make sure your frontend card is in TF2. Check that you copied the extracted contents to the card root, rather than putting everything inside an extra folder. Include hidden files and folders.

### Q: Does the SD card speed matter?

A: For 2-card setups, it doesn't matter much. Use any old card you have. Startup may take 1-2 sec longer but your frontend and games run from the 2nd card. For 1-card setups, it's best to use a fast "A2" class SD Card from a reputable manufacturer.

### Q: How do I switch between 1-card and 2-card setups?

A: BaseOS supports both 2 card and 1 card setups without requiring any reinstall:

* If you plug a card in slot 2, it will start your frontend from there.
* If you don't plug anything, it will start your frontend from the 1st card (`BASEOS` partition).

### Q: I did 2-card setup but now I want to move it to a single SD card, how to do that?

A: Copy your frontend setup to the BaseOS card.

1. Plug your BaseOS card into your computer, you will see a `BASEOS` partition appear.
2. Copy your entire frontend card to this `BASEOS` partition. Make sure you also copy all hidden files and folders.
3. Eject the BaseOS card, plug into your handheld and power it on.

Make sure you don't have anything in the 2nd SD slot otherwise BaseOS will prefer that.

### Q: I did a 1-card setup but now I want to move to 2-card setup.

A: Just as above, copy your `BASEOS` partition contents, including hidden files and folders, to a FAT32-formatted TF2 card.

### Q: Can I run BaseOS and my frontend from my stock OS card?

A: BaseOS replaces the stock OS on TF1. Use a separate card, or back up and erase the stock OS card before flashing BaseOS onto it. You can then add your frontend to the visible `BASEOS` volume.

### Q: Can I use the NextUI card I use with BaseOS, also with stock OS?

A: Yes.

### Q: Can I use the NextUI card I use with stock OS also with BaseOS?

A: Yes.

### Q: Can I use the same NextUI card I use with my Anbernics also on my TrimUI devices?

A: This is not related to BaseOS, but yes you can.

### Q: Can I use the same NextUI card I use with my TrimUI device also on Anbernic?

A: This is not related to BaseOS, but yes you can as long as it's the h700 version of NextUI. Currently official download of NextUI doesn't support Anbernic, but the Anbernic download of NextUI supports TrimUI.

## How to update BaseOS

BaseOS is stable and updates are infrequent. But when I do release a new update, you don't need to reflash your card to install the update. Follow this:

1. [Download the latest BaseOS release](https://github.com/pvaibhav/BaseOS/releases/latest) and choose the `.bosupd` file for your
   device from the new release.
2. Copy it onto the card your handheld reads — the `BASEOS` volume on a one-card
   setup, or your frontend card on a two-card setup. Put it directly on the card root folder.
3. Power the handheld on.

It shows **UPDATING SYSTEM** for about a minute, then restarts into the new version.

Keep power connected during the v1.4.0 update. It includes a one-time startup
optimisation. Let it finish without switching off; the faster boot takes effect
on the next restart.

### Will I lose any data when updating?

No. Your ROMs, saves, BIOS and settings stay in place. BaseOS checks the
download before installing it and keeps the previous system slot for recovery.
The v1.4.0 optimisation also updates shared boot files, so keep power connected
until it finishes.

BaseOS automatically deletes the applied `.bosupd` file after the update is verified and committed. Skipped or rejected update files remain on the card.

If you copied an update and nothing happened, ask the handheld why over SSH:

```sh
baseos-update status
```

It lists every update file it can see and what it decided about each one.

