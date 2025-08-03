Since Fire Emblem Engage was made with the Unity game engine, we can use the Unity Editor to help make our modding easier.

This guide covers how to set up the Unity editor for modding Engage, with a focus on custom costumes. 

If you are unfamiliar with Unity, you can check out a general tutorial for it [here](https://catlikecoding.com/unity/tutorials/basics/).

# Setting up Unity for Engage

1. Create a Unity account (free) [here](https://id.unity.com/account/new).
2. Download and install the Unity Hub at [this link](https://unity.com/download).
3. Install the Unity Editor. For compatibility reasons, you must use Unity ``2020.03.18f1``, which is the version that Fire Emblem Engage uses.  
To download it, visit [this page](https://unity.com/releases/editor/whats-new/2020.3.18#installs), pick the manual installer for your operating system.  
![image](https://github.com/user-attachments/assets/95ab9d04-9996-4c79-9f40-5d69f7f6251e)
4. Install the ``Android Build Support`` component that's also available on the page. Make sure to pick the one for your operation system.  
![image](https://github.com/user-attachments/assets/c33e309e-d990-4766-9cdc-0775248ca4f9)

This guide is written with the assumption that you have downloaded and installed the editor and the Android component, alongside Unity Hub.

## Installing the template

Head to the following [repository](https://github.com/DivineDragonFanClub/com.divinedragon.template) and follow the installation instructions in the README at the bottom of the front page.

Once your new project is created and you've opened it, sit tight and wait for the downloads to finish. This can take up to 5 minutes the first time, so be patient!

The template includes community-made tools to help make modding Engage easier. It also comes with some pre-created assets that you can inspect to see how Engage models are set up.

## Assigning an Address to FallbackError

> [!WARNING]
> This step might no be needed depending on what you are trying to achieve.  
> If you do **not** know if you need to do this, you do.

Before proceeding, you'll want to make sure to assign an addressable to `FallbackError.shader`.

Navigate to the ``Packages`` directory in your project and find FallbackError.shader in ``Universal RP > Shaders > Utils``.

![The shader in question](https://github.com/DivineDragonFanClub/Lythos/assets/3914917/7a85e4e2-633e-4717-afa4-f2a376468a29)

While selected, the Inspector (docked on the right) will display a greyed out ``Addressable`` textbox. Toggle the checkbox on, and set the field to ``Shaders/Utils/FallbackError.shader``. After editing the field, click out of it to save your change.

## Preparing your model

In Engage, a costume is 3D model rigged to an Engage skeleton.

You need to use a 3D modeling program such as [Blender](https://www.blender.org/) to do this [rigging](https://www.youtube.com/results?search_query=blender+rigging). Doing this lets the game move the costume when characters are moving.

The game takes the costume model, and puts each character's head onto it and adjusts the body proportions. 

As such, your model should have not just the clothes, but also any body parts like hands or feet that aren't covered by clothing.

If you are bringing a costume in from another game, you will need to re-rig it onto Engage's skeleton. If the skeleton structure is similar enough, you might be able to rename the bones to match Engage's. If they are too different, consider using a [weight paint transfer](https://youtu.be/bR_Vke__voU).

You can find a reference rigged Blender project here: [Pyra costume project](https://github.com/DivineDragonFanClub/pyra-costume).

You can find reference body models here:
[male](https://github.com/DivineDragonFanClub/pyra-costume/tree/master/Resources/baseMale) 
[female](https://github.com/DivineDragonFanClub/pyra-costume/tree/master/Resources/baseFemale)

## Importing your edited model

Import your rigged FBX in your Unity project by dragging it in the Assets directory.

> [!NOTE]
> If you plan to make a custom oBody (map model), set ``Avatar Definition`` to ``Create From This Model`` under the ``Rig`` tab.  
> When you're done, click the ``Apply`` button (if you don't see it, you may need to scroll down in the Inspector).

## Testing your model

To test if your model is rigged correctly with the right object hierarchies, you can use an animation that is included in the template. (Currently, only a female test animation if provided.)

1. Make sure your model is in the scene.
2. In the Project window, open the `Assets/Share/Addressables/Unit/Anim/Combat/Swd0AF/Sw1/c000` folder.
3. Drag the animation clip onto your model in the scene.
4. Re-select your model in the scene.
5. Open the Animation window.
6. Play the animation by dragging around on the timeline.

If you can see an animation play, and it looks OK, you have rigged your costume correctly.

https://github.com/user-attachments/assets/8bfc3118-81ce-47bd-8280-b8f17a420762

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

Due to the game using the Addressables system (You may have noticed the ``Catalog.json/.bundle`` file in your dump), your bundle needs to be assigned an Addressable so the game is able to load it.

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

Finally, we need to "build" the project so that your files will be available to use in your mod. 

Now that your bundle is ready to be created, visit the ``Divine Dragon`` button in the menu bar at the top of Unity, select the ``Divine Dragon Window`` entry and follow the instructions to assign an output path for your mod. 

> [!TIP]
> If you've already generated the bundle but need to redo this part, don't delete anything, simply visit ``Divine Dragon`` again but pick ``Build Addressables`` this time.

![image](https://github.com/DivineDragonFanClub/Lythos/assets/18125485/5fb0a154-d9c1-4e42-b018-b8cc6334243f)

Once that is done, you'll find your ``.bundle`` files in the output path you picked.

This tool is still under development, and generally you will see that the build has succeeded. This does not mean all the files were patched successfully. Make a habit to check the [Unity Editor Console](https://docs.unity3d.com/Manual/Console.html) for all the details.

> [!IMPORTANT]
These bundles are being patched by ``bundle_tools`` behind the scenes to make them compatible with Switch games. You cannot simply build your project like you would for a PC game.

# Final words + sample projects

Assuming you followed every instruction properly, you should now have files that can be placed in a [Cobalt](https://github.com/Raytwo/Cobalt) mod for either replacement or file addition. If there are still issues, check the [Troubleshooting Bundle Creation](https://github.com/Raytwo/Cobalt/wiki/Troubleshooting-Bundle-Creation) page.

The followings are examples of Unity projects that you can look at for comparison if you struggle with the previous steps.

* For models, check out the [Pyra costume project](https://github.com/DivineDragonFanClub/pyra-costume), which was made following this guide!
* For weapons, check out the [Raijinto mod](https://github.com/DivineDragonFanClub/raijinto-mod)