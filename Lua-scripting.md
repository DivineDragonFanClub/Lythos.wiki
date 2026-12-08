## Unbundling

> [!WARNING]
> Files must be located in `/patches/scripts/`. 
> Files must be in TXT format.
> Files are not merged, loaded on a first come, first served basis.
> Filenames are lowercase


Cobalt offers to load unbundled Lua files from the `/patches/scripts/` folder for convenience and easy reloading. You can edit the file while the game is running and the change will be reflected the next time to game asks for it!

## Loose Lua loading when entering Somniel

> [!CAUTION]
> This feature might be deprecated or made to be less powerful in the semi-near future.
> If you make use of it for purposes such as Unit recruiting, please be aware it might stop working.

> [!WARNING]
> Files must be located in the mod's root directory.
> Files mut be in Lua format,
> Files need a unique filename.
> Filename must match with the function name and respect casing.

Due to legacy reasons and laziness/convenience, it is possible to run a Lua function per file found in the root of your mod.

This file is ran when entering Somniel and when navigating to different rooms within it (such as the Arena). As a result, you must guardrails around your code to only run it when and where needed.

