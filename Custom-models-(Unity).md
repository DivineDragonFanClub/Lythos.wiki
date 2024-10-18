# Setting up your Unity project

> [!NOTE]  
> For compatibility reasons, you must use Unity ``2020.03.18f1``, which is the version that Fire Emblem Engage uses.  
> To download it, visit [this page](https://unity.com/releases/editor/archive#download-archive-2020) and scroll down to the `Unity 2020.3.18` section.  
> This guide is written with the assumption that you have downloaded and installed the editor, alongside Unity Hub.

## Installing the template

Head to the following [repository](https://github.com/DivineDragonFanClub/com.divinedragon.template) and follow the installation instructions in the README at the bottom of the front page.

Once your new project is created and you've opened it, sit tight and wait for the downloads to finish. This can take up to 5 minutes, so be patient!

## Assigning an Address to FallbackError

> [!WARNING]
> This step might no be needed depending on what you are trying to achieve.  
> If you do **not** know if you need to do this, you do.

Before proceeding, you'll want to make sure to assign an addressable to `FallbackError.shader`.

Navigate to the ``Packages`` directory in your project and find FallbackError.shader in ``Universal RP > Shaders > Utils``.

![The shader in question](https://github.com/DivineDragonFanClub/Lythos/assets/3914917/7a85e4e2-633e-4717-afa4-f2a376468a29)

While selected, the Inspector (docked on the right) will display a greyed out ``Addressable`` textbox. Toggle the checkbox on, and set the field to ``Shaders/Utils/FallbackError.shader`. After editing the field, click out of it to save your change.


# Importing your edited model

Import your rigged FBX in your Unity project by dragging it in the Assets directory.

Select your new asset, and it should open in the Inspector tab. Set the ``Optimize Mesh`` dropbox to ``Nothing`` and uncheck the ``Convert Units`` box in the inspector on the right.

> [!NOTE]
> If you plan to make a custom oBody (map model), set ``Avatar Definition`` to ``Create From This Model`` under the ``Rig`` tab.  
> When you're done, click the ``Apply`` button (if you don't see it, you may need to scroll down in the Inspector).

![Screenshot of the Inspector with the changes applied](https://github.com/user-attachments/assets/0220c466-d061-44bb-94be-fdd615eeebb6)

When you're done, click the Apply button.

Next, navigate to the Materials tab and change the Location option to Use External Materials (Legacy). A Naming dropdown should show up, which you'll set to From Model's Material.

![image](https://private-user-images.githubusercontent.com/3914917/249609249-fc9830fa-c118-4276-8bcc-b8e7f64763b1.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjkyODkxMDIsIm5iZiI6MTcyOTI4ODgwMiwicGF0aCI6Ii8zOTE0OTE3LzI0OTYwOTI0OS1mYzk4MzBmYS1jMTE4LTQyNzYtOGJjYy1iOGU3ZjY0NzYzYjEucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MTAxOCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDEwMThUMjIwMDAyWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MTJlMDBjY2NmMzYwYzdmYmExOGRlZTcwYzk5N2RjMTU0MGYzNjkwOGNhMWQ3Mzg3ODYwZWZkZjg3YjNiOWQ5ZSZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.8oLJNmrm1RrXSHkeONztZtbEvEnwHXJedcHaGcrPozw)

When you're done, click on the Apply button at the bottom to confirm the changes.

> [!TIP]
> If you would like to make these import settings the default for your project, you can click the slider button in the upper right of the panel and then click "Save current to".


![image](https://private-user-images.githubusercontent.com/3914917/294409597-1e8b05e9-0741-4046-902a-06ed7bb65ae8.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjkyODkxMDIsIm5iZiI6MTcyOTI4ODgwMiwicGF0aCI6Ii8zOTE0OTE3LzI5NDQwOTU5Ny0xZThiMDVlOS0wNzQxLTQwNDYtOTAyYS0wNmVkN2JiNjVhZTgucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MTAxOCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDEwMThUMjIwMDAyWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9NmUyYjljZmRjYzI0ZjE3M2I4MWNiMDQyZTc1YTA0MTMzYzM0ZmUzMTNhNjA1ZTI5NjNjYTVkZjljOTNiOGIwYSZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.iPoW2-gqmndlFublWaSjnwNx9iFbZtx6NEsvxJAee4Y)

Then select the resulting asset file, and click "Add to FBX Importer Default".

![image](https://private-user-images.githubusercontent.com/3914917/294410043-fed86365-291a-4cae-99d4-faf0fef64913.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjkyODkxMDIsIm5iZiI6MTcyOTI4ODgwMiwicGF0aCI6Ii8zOTE0OTE3LzI5NDQxMDA0My1mZWQ4NjM2NS0yOTFhLTRjYWUtOTlkNC1mYWYwZmVmNjQ5MTMucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MTAxOCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDEwMThUMjIwMDAyWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MjU4ZjM0YTdiN2UxODZhMmZiMGYxZTYzMzM5MjE3ZTNmNzA1YmQ3Mjg2YmJmMDA3NWQwZDdmN2EyOWQ3NzM2MCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.PBE5RY5ewKgB20Z1zj0z230r0dqo67sWkM1mvItlmm0)

Now any future FBX files you add to this project will be imported with the same settings. To learn more about this Unity feature, see the [Unity Documentation](https://docs.unity3d.com/Manual/Presets.html)

## Making it a bundle

You need to replicate the directory hierarchy of the game for the prefab of your choice. It is recommended to look at a similar bundle in a software such as ``AssetStudio`` or ``UABE(A)`` and observe the container path from it.

Example: for Corrin's amiibo outfit, ``Unit/Model/uBody/Cor0AF/c000/Prefabs/`` is one such directory you can make.

> [!IMPORTANT]
> Note the capitalization here. It is not always important, but better safe than sorry!

![Screenshot of the directory hierarchy from the example](https://github.com/DivineDragonFanClub/Lythos/assets/3914917/3ada3ae0-0048-40ba-a044-24520f0aaac1)


Now, drag your FBX asset from the ``Assets`` directory to the Sample Scene at the center of the window, and make sure to give it the same name as the ``internal_path`` (or a made up one if you intend to add the file to the game). For our example, you'd pick ``uBody_Cor0AF_c000``.

> [!WARNING]
> It is important that you respect the c_trans and meshGP hierarchy showcased here. All geometry must go under meshGP, while the bones are parented to c_trans.  
> Models can work if they are elsewhere, but it can cause issues, so pay attention to this.

![Screenshot of the scene with the model imported](https://github.com/DivineDragonFanClub/Lythos/assets/3914917/7428a0f4-c2a2-4e85-9406-c9a91ef045d3)

Once done, drag the root GameObject of your bundle (``uBody_Cor0AF_c000`` here), and drop it in the directory you made previously.

![Screenshot of the asset in the correct directory and the proper name](https://github.com/DivineDragonFanClub/Lythos/assets/3914917/b3280686-1d61-4737-a781-15c7502b93e9)

## Assign an Addressable to your bundle

Due to the game using the Addressables system (You may have noticed the ``Catalog.json/.bundle`` file in your dump), your bundle needs to be assigned an Addressable so the game is able to call it.

Select your freshly made bundle, and at the top of the Inspector you'll see a "Addressable" checkbox. Toggle it on, and then assign it an addressable fitting for its purpose.

> [!TIP]
> If you don't see your file in-game, this is most likely one of the culprits.  
> Come back here and triple check first before investigating other possibilities.

An addressable is used to determine where to output a .bundle file in a project, so keep this logic in mind:
* Capitalization matters.
* Slashes (`/`) in your addressable will be treated as a sub-directory.
* The extension will ALWAYS be ``.bundle`` even if you leave your own. ``FallbackError.shader`` will output as ``fallbackerror.shader.bundle``.
* The addressable will output your filename in lowercase. That is normal and intended.
* The addressable is attached to ``fe_assets_``. This means the addressable ``Shaders/Utils/FallbackError.shader`` would output your file in ``fe_assets_shaders/utils/fallbackerror.shader.bundle``

![Screenshot of the Address being assigned](https://github.com/DivineDragonFanClub/Lythos/assets/3914917/8cf39c06-9684-4ea6-a621-3ba2a3c66878)

## Assigning game shaders to the materials

Select one of the meshes in your bundle so you can see its components in the Inspector. By default, the Standard shader is assigned, so we'll need to change that.

Look for the Shader you'd like to apply in your project (we'll use CharaStandard here) by clicking on the Shader dropdown of the material in the Inspector.  
Navigate until your find CharaStandard and select it.

Assuming you did it right, you should see the following:

![Screenshot of the shader being assigned](https://github.com/DivineDragonFanClub/Lythos/assets/3914917/2190cf0c-f6d7-45be-8dde-dcc679a1bf94)

You can now display the properties of the Shader by clicking on the > symbol on the right of the dropdown, and assign textures and colors accordingly.  

![Example of a material with some textures set](https://github.com/DivineDragonFanClub/Lythos/assets/3914917/25b3222c-2c54-4d92-a2a3-130e616b13ee)

# Generating the files

Now that your bundle is ready to be created, visit the ``Divine Dragon`` button in the menu bar at the top of Unity, select the ``Divine Dragon Window`` entry and follow the instructions to assign an output path for your mod. 

> [!TIP]
> If you've already generated the bundle but need to redo this part, don't delete anything, simply visit ``Divine Dragon`` again but pick ``Build Addressables`` this time.

![image](https://github.com/DivineDragonFanClub/Lythos/assets/18125485/5fb0a154-d9c1-4e42-b018-b8cc6334243f)

Once that is done, you'll find your ``.bundle`` files in the output path you picked.

> [!IMPORTANT]
These bundles are being patched by ``bundle_tools`` behind the scenes to make them compatible with Switch games. You cannot simply build your project like you would for a PC game.

# Final words + sample projects

Assuming you followed every instruction properly, you should now have files that can be placed in a [Cobalt](https://github.com/Raytwo/Cobalt) mod for either replacement or file addition.

The followings are examples of Unity projects that you can look at for comparison if you struggle with the previous steps.

* For models, check out the [Pyra costume project](https://github.com/DivineDragonFanClub/pyra-costume), which was made following this guide!
* For weapons, check out the [Raijinto mod](https://github.com/DivineDragonFanClub/raijinto-mod)