# What it is
The `Animation Tools` package helps your reverse engineer and author [animation clips](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-your-own-Animation-Clips) for Engage.

It does not simulate a battle, so you will need to put the animations into the game to see how they behave. 

# Getting started
This guide assumes you have [installed Unity](https://github.com/DivineDragonFanClub/Lythos/wiki/Custom-models-(Unity)#setting-up-unity-for-engage) and are using version 1.9.1 of the [template](https://github.com/DivineDragonFanClub/Lythos/wiki/Custom-models-(Unity)#installing-the-template).

To best follow along, open `Scenes/AnimationSampleScene`.

# Animation Editor component
This component needs to be attached to the character you want to animate. This allows our tooling to run. In the sample scene, we have one attached to the `uBody_Drg0AF_c051` object.

There also needs to be an `Animation` and `Animator` component attached. These allow us to play the animation clip defined in the `Animation` component. 

<img width="480" alt="image" src="https://github.com/user-attachments/assets/98bf6114-2c3d-4dbb-9c23-81253cbc716c" />

> [!NOTE]  
> Currently, you are limited to having one `Animation Editor` component per scene. If you have two or more, the behavior of the tooling is undefined.

# Animation Window
If this is not open for you, you can open it from Windows -> Animation -> Animation.

This will open a timeline of the animation clip

<img width="691" alt="image" src="https://github.com/user-attachments/assets/6b0d4355-2551-43fd-a449-c8e8cce097e8" />

You can scrub it to see the animation play.

https://github.com/user-attachments/assets/756e556c-29c5-4358-a045-5c59abcccdab

If you have the object with the `Animation Editor` component attached, you will see information overlayed as the animation is playing. You can turn them on and off by toggling these options in the component.

<img width="470" alt="Screenshot 2025-05-18 at 12 49 30" src="https://github.com/user-attachments/assets/213a8a6b-ff9d-46cc-86d2-576e23da8f91" />

# Event Viewer
Animations clips have [events](https://github.com/DivineDragonFanClub/Lythos/wiki/AnimationClip-Events) in them that tell the game about the animation.

You can use the `Event Viewer` window, found at `Divine Dragon -> Animation Tools -> Event Viewer`, to look at the events and edit them.

Here is an example of the `Event Viewer` in action.

https://github.com/user-attachments/assets/bb0b1ce1-22c8-4457-b7c2-c0b6b0102c2d

> [!IMPORTANT]  
> If you make any changes, you must `Save` the entire scene for the changes to be written to your animation clips. 

> [!IMPORTANT]  
> You must provide enough space for the `Event Viewer` to be rendered correctly. Give it more space if you see something scrunched up like this. <img width="229" alt="image" src="https://github.com/user-attachments/assets/fa0bec3a-ebc1-4617-a890-2710eec1288f" />



# Event Palette
To add events to your open animation clip, you can use `Event Palette` window, found at `Divine Dragon -> Animation Tools -> Event Palette`.

<img width="505" alt="image" src="https://github.com/user-attachments/assets/e023c5ad-266d-457c-8feb-2689bb0a77fb" />

Hover over events to see a tooltip. Click on it to add that event to the current playhead time in your Animation window.

If your `Event Viewer` is open, the new event will also be selected.

https://github.com/user-attachments/assets/d5d7e2ae-3c81-48d6-b861-37f994807620

# Clip Manager
> [!NOTE]  
> This is provided for your convenience while editing animation clips - it is not related to what your will be included in your final build.

When working with many clips, you can use the `Clip Manager` window to help keep track of them all.
It is found at `Divine Dragon -> Animation Tools -> Clip Manager`.

Drag and drop animation clips into the manager to save them for future use. You can then Apply them to the `Animation Editor` in your scene.

https://github.com/user-attachments/assets/978fbfa2-201b-463c-9a57-acda9deceb78

> [!IMPORTANT]  
> If you are switching between animation clips and keep this window open, you may need to use the `Refresh` button for this window to see the changes.


# Prefetched Curve Helper
This is found at `Divine Dragon -> Animation Tools -> Prefetched Curve Helper`.

This window helps you make custom [weapon trails](https://github.com/DivineDragonFanClub/Lythos/wiki/AnimationClip-Events#%E6%B1%8E%E7%94%A8object-generic-object). You don't need to use this if you're working on an animation that already has them.

<img width="396" alt="image" src="https://github.com/user-attachments/assets/91b327af-7902-4d05-92d7-f3d46043981f" />

For the best results, you should provide a weapon object that has a `TrailRoot` and `TrailTip`, such as the one provided as a sample in the template. 

<img width="253" alt="image" src="https://github.com/user-attachments/assets/fb1e8d70-c71c-4232-8863-c18bc17dbd76" />

## Prefetched Curve

Prefetched curves define a weapon's trail when the attack animation plays.

An example of this can be found in the template at `Assets/Share/Addressables/Unit/Anim/Combat/Swd0AF/Sw1/c000/curves/uAnim_Swd0AF-Sw1_c000_Attack1.asset`

<img width="556" alt="image" src="https://github.com/user-attachments/assets/74d42902-4b6a-4d93-900d-45b8be95f215" />

# Developing the tool

This tool is still under development, and we have many missing Animation Events. If you encounter missing features or bugs, we welcome PRs.

To develop the `Animation Tools` locally:
1. Clone the [repo](https://github.com/DivineDragonFanClub/animation-tools)
2. In your Unity project you want to develop with, open `Window -> Package Manager`
3. Find the animation tools and `Remove` them. 

<img width="802" alt="Screenshot 2025-05-18 at 13 19 51" src="https://github.com/user-attachments/assets/874c03eb-d7c5-4c03-bc23-fbde814b4862" />

4. Click the little plus, and choose `Add package from disk`

<img width="168" alt="image" src="https://github.com/user-attachments/assets/4d818e5f-6b16-4c58-bf1f-32c0bf0a5d51" />

5. Navigate to where you cloned the repo, and select the `package.json` within it.

Now, any changes you make to the `Animation Tools` will reflect in your Unity project automatically.









