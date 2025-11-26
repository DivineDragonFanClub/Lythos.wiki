> [!NOTE]
> This page will cover the initial setup for modding Fire Emblem Engage using the modding tool ``Astra``
* "Modding" in this context will refer to _mod creation_, and not _mod installation_. 
* It assumes you have CFW installed on your Switch, And Cobalt installed on whichever platform you choose to use.
## What you need
> [!NOTE]
> This page will cover _Ryujinx only._

* A download of [Astra](https://github.com/DivineDragonFanClub/Lythos/wiki/Resources-and-tools#astra)
  * Ensure you download the compiled exe release and not the source code!

<details>
  <summary>CFW</summary>

* A dumped ``romfs`` (**ROM** **F**ile **S**ystem) of your Fire Emblem Engage ROM v2.0.0, either through a cart or through a digital install.
  * info on dumping your game's ``romfs`` can be found [here](https://dardel.codeberg.page/nxdumpguide/romfs_guide/)
  * Fire Emblem Engage's ``titleid`` is ``0100a6301214e000``
</details>
<details>
  <summary>Emulator</summary>

* A dumped ROM of Fire Emblem Engage and title updates up to 2.0.0 via CFW
  * info on dumping your game's ROM can be found [here](https://dardel.codeberg.page/nxdumpguide/emulator_guide/) [https://dardel.codeberg.page/nxdumpguide/emulator_guide/]
* A dumped ``romfs`` (**ROM** **F**ile **S**ystem) from your extracted ROM.

### Dumping your ``romfs`` through Ryujinx
First, ensure that you've set your dumped Fire Emblem Engage copy to appear in Ryujinx's game list.

![settings](https://github.com/user-attachments/assets/f02cc782-eb50-4097-9e26-7b1d75e2e868)
![add2](https://github.com/user-attachments/assets/5098b2b8-0828-479f-8b51-ed53005953c2)

Point it to your dumped game.

After you've done that, right click on Engage in Ryujinx, and extract the ``romfs``
* Make sure to install your dumped title updates up to 2.0.0. In Ryujinx, dumping the game's ``romfs`` with title updates installed will include them in the dump. 2.0.0 files are required to make Cobalt mods.

![extract2](https://github.com/user-attachments/assets/4ee26eae-b395-4847-baed-ee62d1eb6da0)

This may take a while depending on your machine. Be patient!
</details>

## Setting up Astra
<details>
<summary>If you're editing scripts but don't know what to put for <code>Script Editor Command Args</code>, put <code>$FILE</code>.</summary>

![SECA](https://github.com/user-attachments/assets/09378868-c22f-4d88-bcce-c595fa466571)
</details>

Astra is a powerful GUI tool for organizing Engage's ``romfs`` file data, allowing smooth editing of them, and automatically saves your edits in a Cobalt-compatible fashion.

To start, unzip the downloaded folder and launch the executable inside it.

Click ``new`` on the top bar of the application

![astra1](https://github.com/user-attachments/assets/7d134845-d558-4b74-b035-aa1002ab8d21)

It will open up a screen that looks like this

![astra2](https://github.com/user-attachments/assets/6a6d1fe0-95f4-46f8-97d2-5ff7857da913)

Enter a name for your project, then in the ``Extracted ROMFS Data Folder`` line, link your dumped `romfs` folder.
* Navigate to the ``Data\StreamingAssets\aa\Switch\`` directory

Then, in the ``Cobalt Path`` line, link your Cobalt modloading location (typically `\folders\Ryujinx\sdcard\engage\mods\`)

In the end, it should look akin to this

![astra3](https://github.com/user-attachments/assets/f7b97e6e-4229-4753-b327-aa2e9d0e6e0e)

Once you specify the region and language you wish to modify files for (this mainly affects message/text files) you can press ``save`` and begin playing with the game's data!

![astra4](https://github.com/user-attachments/assets/49308a84-854f-43db-b48d-ae122e7763bb)

> [!NOTE]
> While making initial mods with a few changes is well and good for getting to know the ins and outs, it's never bad to try new things!
> Engage is a powerful, flexible engine, so don't be afraid to be ambitious!