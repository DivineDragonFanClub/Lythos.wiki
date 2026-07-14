> [!NOTE]
> Info in any Lythos or [Cobalt Wiki](https://github.com/Raytwo/Cobalt/wiki) page may be outdated, inaccurate or missing, so we highly encourage you to edit pages to improve them!

Since Fire Emblem Engage was made with the Unity game engine, we can use the Unity Editor to help make our modding easier.

If you are unfamiliar with Unity, you can check out a general tutorial for it [here](https://catlikecoding.com/unity/tutorials/basics/).

## Installing Unity

1. Create a Unity account (free) [here](https://id.unity.com/account/new).
2. Download and install the Unity Hub at [this link](https://unity.com/download).
3. Install the Unity Editor. For compatibility reasons, you must use Unity `2020.03.18f1`, which is the version that Fire Emblem Engage uses.  
To download it, visit [this page](https://unity.com/releases/editor/whats-new/2020.3.18#installs), pick the manual installer for your operating system.  
![image](https://github.com/user-attachments/assets/95ab9d04-9996-4c79-9f40-5d69f7f6251e)
4. Install the ``Android Build Support`` component that's also available on the page. Make sure to pick the one for your operation system.  
![image](https://github.com/user-attachments/assets/c33e309e-d990-4766-9cdc-0775248ca4f9)

This guide is written with the assumption that you have downloaded and installed the editor and the Android component, alongside Unity Hub.

## Installing the template

Head to the following [repository](https://github.com/DivineDragonFanClub/com.divinedragon.template) and follow the installation instructions in the README at the bottom of the front page.

The template includes community-made tools to help make modding Engage easier. It also comes with some pre-created assets that you can inspect to see how Engage models are set up.

## Installing Asset Ripper

Download the latest version of [Asset Ripper.](https://github.com/assetripper/assetripper) Once it's downloaded, extract the zip & place the extracted files somewhere close to your projects for convenience.

Asset Ripper is used to extract romfs files within your project. If you don't know how to dump your romfs, read what is [linked here.](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Astra#what-you-need)

## Initializing the Unity Project

Once your Unity Project has been made, some stuff may not have been imported properly. Follow the steps to fix it.

1. Go to `Assets/Share/CustomRP/Shaders`, right click the `Shader` folder, then select `Reimport`.
<img src="https://github.com/user-attachments/assets/22d0ccee-450e-4cf4-8b99-dc4932b0727c" />

2. Next, select the `Chara` folder, then click `CharaRing`. In the top right of the Inspector window, there's a checkbox right beside `Addressable`, click it so a check-mark appears. Make sure the field bar right beside it has `CustomRP/Shaders/Chara/CharaRing.shader` typed in.
<img src="https://github.com/user-attachments/assets/918a32c6-478b-4398-a773-6c94de0f308a" />

3. Read the section [here,](https://github.com/DivineDragonFanClub/Lythos/wiki/Custom-models-(Unity)#assigning-an-address-to-fallbackerror) & [here.](https://github.com/DivineDragonFanClub/Lythos/wiki/Custom-models-(Unity)#generating-the-files)

4. In the top left, click `Divine Dragon`. Hover over `Dumper`, then click `Settings`.
<img src="https://github.com/user-attachments/assets/6c843b62-ee66-46d1-8824-69ec3ad0c3fc" />

5. In the left section, click `Divine Ripper`. Click the checkbox beside `Sync Dev Mode` so its blank, you don't need it. Set the path to where you put your extracted `AssetRipper.GUI.Free.exe`, by selecting `Browse` in the top right.
<img src="https://github.com/user-attachments/assets/79f7b63d-86c9-4356-a6f3-5f3ee59d70b8" />

6. In the left section, click `Divine Dragon`. Set the path to where the setting.json from your dumped romfs is, by selecting `Browse` in the top right. After that, in the top right of the `Project Settings` window, click `X`.
<img src="https://github.com/user-attachments/assets/6afa1c53-07bf-41b4-b258-bf92b237dd26" />

7. Near the bottom left of the screen, select `Console`. Next, select `Clear`.
<img src="https://github.com/user-attachments/assets/94155957-d877-4444-afc9-cde6d056750f" />

8. In the top of the screen, select `Assets`, then select `Refresh`.
<img src="https://github.com/user-attachments/assets/7605ff32-e94a-45f7-9621-0d52b214d446" />

9. In the top left, click `File` then click `Save Project`.
<img src="https://github.com/user-attachments/assets/b296d352-d592-4135-b81d-c91f6cdb347c" />

10. Click `File` again, then click `Exit`.
<img src="https://github.com/user-attachments/assets/bb6563d4-295e-413e-90d1-1519b8b6f3a1" />

11. Reopen the project to officially get started!

###### Credits
<details>

| Contributors | Contributions |
|-|-|
| `Raytwo` | Info, Additions |
| `Badrack Obabman` | Info |
</details>