Cobalt is capable of merging changes performed on some game data for you so that mods can play well together.  

So far, it can merge most GameData XMLs (besides Dispos and other single use files) and MSBT files in the form of text files following the [astra-msbt](https://github.com/thane98/astra-msbt) format.

Both formats go in the `patches` directory at the root of your mod within a `xml` or `msbt` sub-directory that mirrors the layout of the game's filesystem.

> [!TIP]
> For convenience, Cobalt offers utilities to reload these files without shutting down the game.  
> Visit the `Options > Cobalt` menu on the Title Screen and pick an entry to Reload the relevant patches.

## GameData (XML)

> [!WARNING]
> Files must be located in `/patches/xml/`. 
> Files must be in XML format.  
> They must respect casing (eg. `AssetTable.xml`).

GameData merging is rather straightforward and convenient in an effort to let you focus on what needs to be done.  

You are expected to perform your changes on XML files dumped from the game, without having to isolate them in any way. Simply modify the XML as if it was the only source of truth.  

Cobalt will gather every file of the same name in the user's mods and automatically find differences and combine them, leading to a final GameData file containing all of the changes being provided to the game.

If your mod is dependent on the GameData changes from another mod, do **NOT** use that mod's XML files to perform your changes. 
Instead, set the mod as a dependency of yours and edit the data under the assumption that the changes from the mod you depend on are present.

## MessageByte (TXT)

> [!WARNING]
> Files must be located in `/patches/msbt/message/`.  
> Files must be in TXT format.  
> Filenames are lowercase.  
> Labels must not contain non alphanumeric characters besides underscores.

MessageByte (also known as **MSBT** and referred as such going forward) are a proprietary message archive format using in most first-party Nintendo games. They pair labels with a message and contain some fancy features such as using commands within the text to drive the game.

Fire Emblem Engage makes heavy use of these commands for purposes such as controlling cutscenes or inserting the name and sprite of skills/items/...  
As such, you must extract them with a dedicated tool that shows these commands in a way that are editable for a human.

### Language handling

As you may know, the game supports multiple languages and as such Cobalt is capable of providing a translation that reflects the user's selected language if provided.

> [!CAUTION]
> Should you not follow the instructions that follow, players in languages you do not support will see blank text.

It is heavily encouraged that you place MSBT patches in **American English** in `patches/msbt/message/`. Patches found at the root of `/message` will be used as a fallback should you not provide a translation for a specific language.

You may then add translations you do implement in their respective language sub-directory, such as `patches/msbt/us/usen/` to prevail over the fallback messages.

### Creating a patch

> [!IMPORTANT]
> How you extract your MSBTs is up to the guides you will follow, but they are expected to be extracted by [astra-msbt](https://github.com/thane98/astra-msbt).  
> Please note that `Astra`, the modding tool, is created by the author of `astra-msbt` and creates compatible changes out of the box.

Your MSBT patch must be **named the same** as the file you intend to edit or inject labels into. You cannot add new MSBTs with Cobalt. It must also only contain the edited and new entries. You must not bundle the original, unchanged messages.

Here's an example that adds two new messages to `accessories.txt` for the Outfit menu:
```ini
[MAID_QueenNia]
Lifesage Attire

[MAID_H_QueenNia]
The casual outfit of Queen Nia, a healer hailing from Aionios.
Her command of water can fell foes and heal allies in the same beat.
```