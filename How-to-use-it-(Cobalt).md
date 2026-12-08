> [!WARNING]
> This page assumes you will be working on an actual Nintendo Switch.  
> You might need to look up instructions for your emulator when it is pointed out.


## Managing mods

> [!NOTE]
> If you are using a emulator, use the emulator's own `sdcard`/`sdmc` directory for this purpose.  
> You can usually find it by clicking on `File > Open Ryujinx folder` or similar phrasing.

Cobalt mods are stored on the SD card in the `/engage/mods/` directory. If the directories somehow do not exist after installing Cobalt, feel free the create them yourself.

Each mod is stored in its own folder inside of `/engage/mods` so that you may delete or move them away without being at risk of breaking another mod. An example of such a mod would be `/engage/mods/My Amazing Mod/`.

Some mods might depend on other mods to work properly. If that is the case, Cobalt will tell you which mod cannot run due to the removal. You may choose to add the dependency back or remove that mod too.

If you wish to temporarily disable a mod, add a period at the start of the folder's name such as `.My Amazing Mod` to prevent Cobalt from loading them.

## Troubleshooting mods

### One of my mods does not load
Don't panic! The fix might be very simple.

Simply navigate to the relevant mod and check the content of it. Most mods contain at least one of the following elements at their root:  
* `Data` folder
* `patches` folder
* `config.yaml` file
* `lua` files

If you do not see any of the followings, you might have improperly installed or extracted the mod.

> [!TIP]
> Some mod makers tend to zip their mods with a "parent directory", which would add an extra folder if you do not pay attention.

If you happen to see a folder that does not correspond to the list mentioned above, consider looking into it. You might happen to find the mod's files in it.  
In that situation, simply cut and paste the files in the previous directory to solve the issue. 

### None of my mods are loading
First, ensure Cobalt is correctly installed by checking the title screen in the bottom-right corner for the Cobalt version string.  
If the version is present, you might have placed the mods in the wrong place. Re-read the mod management instructions carefully from the start and try again.