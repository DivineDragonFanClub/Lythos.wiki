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

https://github.com/user-attachments/assets/a4f4ed63-88b7-4313-a775-90ddcf918a15

If you have the object with the `Animation Editor` component attached, you will see information overlayed as the animation is playing. You can turn them on and off by toggling these options in the component.

<img width="470" alt="Screenshot 2025-05-18 at 12 49 30" src="https://github.com/user-attachments/assets/213a8a6b-ff9d-46cc-86d2-576e23da8f91" />

# Event Viewer

Animations clips have [events](https://github.com/DivineDragonFanClub/Lythos/wiki/AnimationClip-Events) in them that tell the game about the animation.

You can use the `Event Viewer` window, found at `Divine Dragon -> Animation Tools -> Event Viewer`, to help make sense of what is going on.






