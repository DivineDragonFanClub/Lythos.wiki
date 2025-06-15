The `Animation Tools` package helps your reverse engineer and author [animation clips](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-your-own-Animation-Clips) for Engage.

It does not simulate a battle, so you will need to put the animations into the game to see how they behave. 

# Getting started
This guide assumes you have [installed Unity](https://github.com/DivineDragonFanClub/Lythos/wiki/Custom-models-(Unity)#setting-up-unity-for-engage) and are using a least version 1.10.0 of the [template](https://github.com/DivineDragonFanClub/Lythos/wiki/Custom-models-(Unity)#installing-the-template).

To best follow along, open `Scenes/AnimationSampleScene`.

# Animation Editor component
This component needs to be attached to the character you want to animate. This allows our tooling to run. In the sample scene, we have one attached to the `uBody_Drg0AF_c051` object.

There also needs to be an `Animation` component attached. The clip assigned here is what the our editor tooling will be editing. Note that it's assigned as both the Animation and the first element in the Animations array. For help in managing this, you can use the [clip manager](https://github.com/DivineDragonFanClub/Lythos/wiki/Animation-Tools#clip-manager).

<img width="450" alt="image" src="https://github.com/user-attachments/assets/6b31b46a-617e-4b6a-a078-aa153576c5c1" />

> [!NOTE]  
> Currently, you are limited to having one `Animation Editor` component per scene. If you have two or more, the behavior of the tooling is undefined.

# Animation Window
If this is not open for you, you can open it from Windows -> Animation -> Animation.

This will open a timeline of the animation clip

<img width="877" alt="image" src="https://github.com/user-attachments/assets/6a5341a2-fae4-4141-9732-cf0e9f659e59" />

> [!NOTE]  
> The yellow (Missing!) items are expected for now. It shouldn't be harmful... probably :).

You can click and drag to "scrub" the timeline and see the animation play in the Scene window.

https://github.com/user-attachments/assets/800b2140-b4ee-4f07-859b-eb9a42de6e08


If you have the object with the `Animation Editor` component attached, you will see information overlayed as the animation is playing. You can turn them on and off by toggling these options in the component.

<img width="470" alt="Screenshot 2025-05-18 at 12 49 30" src="https://github.com/user-attachments/assets/213a8a6b-ff9d-46cc-86d2-576e23da8f91" />

If you turn off rendering for these options, we will render them when the event is selected in the `Event Viewer`.


# Event Viewer
Animations clips have [events](https://github.com/DivineDragonFanClub/Lythos/wiki/AnimationClip-Events) in them that tell the game about the animation.

You can use the `Event Viewer` window, found at `Divine Dragon -> Animation Tools -> Event Viewer`, to look at the events and edit them.

Here is an example of the `Event Viewer` in action.

https://github.com/user-attachments/assets/d6b0d6ba-912f-46ad-ad69-9fddba3f7599

You can also right click on the events in the `Event Viewer` to access menu options.

<img width="386" alt="image" src="https://github.com/user-attachments/assets/e899a125-e2e1-434f-897a-de067d40259a" />

## Adding a new event

There are two methods to add a new event. 

### Right click on the timeline where you want to make a new event, and click "Add Animation Event" 
<img width="555" alt="image" src="https://github.com/user-attachments/assets/3ae96929-6ba9-4187-854b-5778c7e3cf3c" />

### Right click on an event in the Event Viewer to create an event at the same time as that event. (You can move it later.)
<img width="346" alt="image" src="https://github.com/user-attachments/assets/a9593633-88d2-4b4a-9087-02a22fb1d6d0" />


### Either method will open the `Add Event` window.

<img width="603" alt="image" src="https://github.com/user-attachments/assets/5e0beb71-6678-4558-87fd-905758979d26" />

## Special Editors and Backing Parameters

As discussed in the [animation events list](https://github.com/DivineDragonFanClub/Lythos/wiki/AnimationClip-Events), some events have `int` and `float` parameters that are read as special values by the game. The `Animation Tools` will decode this and present an editor for you.

For example, this is the `Hit` event's editor

<img width="647" alt="image" src="https://github.com/user-attachments/assets/b15a3b6d-e45a-4e39-863e-0b8ec34a15f0" />

The `Special Editor` shows how the game will see the event. You should use this to edit the event.

The `Backing Parameters` are the actual `string`, `int`, and `float` values in the event. You probably don't need to edit these directly unless you're copy and pasting the numbers in from somewhere else.

> [!IMPORTANT]  
> If you make any changes, you must `Save` the entire scene for the changes to be written to your animation clips. 

> [!IMPORTANT]  
> You must provide enough space for the `Event Viewer` to be rendered correctly. Give it more space if you see something scrunched up like this. 
> <img width="251" alt="image" src="https://github.com/user-attachments/assets/8c9f7d82-3009-4711-b80b-f1619e7d7a17" />

# Clip Manager
> [!NOTE]  
> This is provided for your convenience while editing animation clips - it is not related to what your will be included in your final build.

When working with many clips, you can use the `Clip Manager` window to help keep track of them all.
It is found at `Divine Dragon -> Animation Tools -> Clip Manager`.

Drag and drop animation clips into the manager to save them for future use. You can then Apply them to the `Animation Editor` in your scene.

https://github.com/user-attachments/assets/978fbfa2-201b-463c-9a57-acda9deceb78

# Prefetched Curve Helper
This is found at `Divine Dragon -> Animation Tools -> Prefetched Curve Helper`.

This window helps you make custom [weapon trails](https://github.com/DivineDragonFanClub/Lythos/wiki/AnimationClip-Events#%E6%B1%8E%E7%94%A8object-generic-object). You don't need to use this if you're working on an animation that already has them.

<img width="438" alt="image" src="https://github.com/user-attachments/assets/260c737f-f88a-4542-bc7f-b5fcf72127e0" />

For the best results, you should provide a weapon object that has a `TrailRoot` and `TrailTip`, such as the one provided as a sample in the template. 

<img width="253" alt="image" src="https://github.com/user-attachments/assets/fb1e8d70-c71c-4232-8863-c18bc17dbd76" />

## Prefetched Curve

> [!IMPORTANT]  
> If you are switching between animation clips and keep this window open, you may need to use the `Refresh` button for this window to see the changes.

Prefetched curves define a weapon's trail when the attack animation plays.

An example of this can be found in the template at `Assets/Share/Addressables/Unit/Anim/Combat/Swd0AF/Sw1/c000/curves/uAnim_Swd0AF-Sw1_c000_Attack1.asset`

<img width="556" alt="image" src="https://github.com/user-attachments/assets/74d42902-4b6a-4d93-900d-45b8be95f215" />

## Animated camera movement

Some animation clips, like critical hits or engage attacks, have custom keyframe-animated camera control. For engage attacks, it seems like this animated control is the default, but for other animation clips, this is control through the [Camera](https://github.com/DivineDragonFanClub/Lythos/wiki/AnimationClip-Events#camera-%E3%82%AB%E3%83%A1%E3%83%A9) event. 

Use the `Camera Preview` window found in `Divine Dragon -> Animation Tools -> Camera Preview`.
I recommend clicking around and getting a few for how it works. 

When ready, use the `Auto-Keyframe` feature to automatically save your changes to the camera movement into the animation clip.

Here is an example of using the tool with Marth's engage attack, `uAnim_Mar1AF-Sw1_c000_Special1` (not included in the template):

https://github.com/user-attachments/assets/9a66babb-cea0-43d8-97dc-f7aa8a07a92d



# Event Palette (Deprecated)

You should use the easier to access and more space efficient methods to add events described above.

To add events to your open animation clip, you can use `Event Palette` window, found at `Divine Dragon -> Animation Tools -> Event Palette`.

<img width="505" alt="image" src="https://github.com/user-attachments/assets/e023c5ad-266d-457c-8feb-2689bb0a77fb" />

Hover over events to see a tooltip. Click on it to add that event to the current playhead time in your Animation window.

If your `Event Viewer` is open, the new event will also be selected.

https://github.com/user-attachments/assets/59ae88b9-cb0b-45aa-b834-866f3ca8bc9f


## Building your animation

1. Animations can be built into bundles the [same way](https://github.com/DivineDragonFanClub/Lythos/wiki/Custom-models-(Unity)#generating-the-files) that models are.
1. Remember to remove the `.anim` extension from the addressable path.
1. If your animation has dependencies that exist in the game, make sure to remove them after the build.
1. If your animation is introducing a new Object reference such as the `Prefetched Curve`, do _not_ mark that curve as addressable.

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









