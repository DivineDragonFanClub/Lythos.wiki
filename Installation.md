> [!WARNING]
> Only version **2.0.0** of Fire Emblem Engage is supported. Make sure your game is up to date before installing Cobalt.

## Installing with Cobalt Manager

> [!TIP]
> This is the preferred way to install Cobalt. Only use the manual method if this doesn't work!

[Cobalt Manager](https://github.com/DivineDragonFanClub/cobalt-manager) installs Cobalt for you on a Nintendo Switch or your emulator of choice. It can also browse, install and update Gamebanana mods for you, so you usually won't have to do anything by hand.

1. Download Cobalt Manager from the [GitHub page](https://github.com/DivineDragonFanClub/cobalt-manager).
2. Open it and pick your platform from the list.
3. Install and that's it!

## Installing manually

> [!WARNING]
> Only use this method if Cobalt Manager does not support your emulator, or if you are used to installing Cobalt by hand.

Download `release.zip` from the [latest release](https://github.com/Raytwo/Cobalt/releases/latest) on GitHub, then follow the instructions for your platform.

> [!NOTE]
> On emulators, the first time you start the game with Cobalt you might be asked for firewall access. This lets Cobalt check for updates, so feel free to accept!

> [!CAUTION]
> Do **not** use the mods folder you get by right clicking the game in your emulator.  
> Instead, click `File > Open Ryujinx folder` (or equivalent) in the top bar.  
> If you see a `sdcard` or `sdmc` folder, you're in the right place.

<details>
  <summary>Nintendo Switch</summary>

1. Make sure your Atmosphere CFW is up to date.
2. Extract `release.zip` at the root of your SD card.
3. Verify the `/engage/mods/` folder exists at the root of your SD card. If not, you extracted in the wrong place.
4. Start the game.

</details>

<details>
  <summary>Emulator</summary>

1. Open your emulator's SD card folder. On Ryujinx, click `File > Open Ryujinx folder` and go into `sdcard`.
2. Extract `release.zip` in that folder.
3. Verify the `/engage/mods/` folder exists at the root of your `sdcard`/`sdmc` folder. If not, you extracted in the wrong place.
4. Start the game.
</details>

## Checking that it works

Once you reach the Title Screen, look at the bottom-right corner. If you see Cobalt and its version number, you're all set!

If it is missing, go through the installation steps again carefully.

![Cobalt version displayed on the Title Screen](https://github.com/user-attachments/assets/940d4bde-c64d-4a65-a32b-b0ccd31ad7b3)

## Updating

Cobalt has an auto-updater feature that is ran when you reach the Title Screen while connected to the Internet.

> [!TIP]
> On emulators, make sure "guest internet access" is enabled in the settings to be able to receive updates.

![The update popup](https://github.com/user-attachments/assets/bcf7175d-f941-42f0-bb99-c6c5f14c828e)

If you prefer to update by hand, simply follow the installation steps again.

> [!CAUTION]
> Do not delete the `/engage/mods/` folder! If you do, your mods will be gone.
