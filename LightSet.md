This page will go over the basics of Unity's lighting system as it pertains to Engage maps, as well as utilizing Tags.

> [!IMPORTANT]
> You can do this!

The LightSet is pretty much what it says on the tin. It controls and casts the lights that the map environment (and the characters in it) use to deal with shadows, reflections, etc. 

MainLight
---
To start, make an empty at the top of the project called `LightSet`. Inside of that, add an empty called `MainLight`. This is, essentially, the "sun" in a sense. It's the main light source for the map. 

<img width="178" height="38" alt="mainlight" src="https://github.com/user-attachments/assets/5d41cd98-afa8-414a-a28d-1156e9c6cc82" />

> [!NOTE]
> At the time of writing, the project template does not support the ability to preview the way the light will work inside the unity viewer, though that may change in the future. 

Go ahead and add your script components, the basic `Light` component and the `Universal Additional Light Data`. Feel free to play with the coloring and positioning, angle, etc above the map (and other settings, if you wish) especially when you get to testing via export. You may need to test multiple times to get a lighting that you like.

> [!NOTE]
> Don't forget to adjust the culling mask to match with your dumped map example!

Once you've done that, make sure to set the `Tag` in the inspector to `MainLight` as well.

<img width="604" height="550" alt="mainlight2" src="https://github.com/user-attachments/assets/762003c3-1ff6-402c-9f91-59d500c7843c" />

CharaLight
---
`CharaLight` goes under the `MainLight` in the hierarchy. There are two parts to it, the `CharaLight` itself and the `CharaShadow`. However, they both work basically the same as the MainLight. The important difference is that `CharaLight`'s tag should be set to `CharaLight`, of course, and `CharaShadow`'s tag should be set to `CustomShadowLight`.

<img width="226" height="66" alt="hierarchy2" src="https://github.com/user-attachments/assets/cdb1d0b3-c337-4ddd-8553-0142f61e8743" />

The important difference is that `CharaLight`'s tag should be set to `CharaLight`, of course, and `CharaShadow`'s tag should be set to `CustomShadowLight`.

<img width="603" height="494" alt="charashadow" src="https://github.com/user-attachments/assets/ccd78262-117f-4670-a05b-f9fcec290b8d" />

> [!NOTE]
> You should basically be fine copying the rest of this from a dumped map on your own 1-1 by this point, but the rest of the LightSet will be covered for the sake of thoroughness.

Create a reflection probe next. Set the culling mask, as well.

<img width="608" height="666" alt="reflection probe" src="https://github.com/user-attachments/assets/34ca4e7d-29e7-4b78-9ef5-2f7b85e098b0" />

And then after that, a light probe group. Tick this off the same way you ticked off IconCamera previously, if you followed the [camera guide](https://github.com/DivineDragonFanClub/Lythos/wiki/CameraSet). Make sure to click `Edit Light Probes` to untick the `Remove Ringing` box. There's also a sneaky dropdown in the `Light Probe Generator` script component after you add a Light Probe Volume. Don't miss it!

<img width="603" height="648" alt="lightprobe" src="https://github.com/user-attachments/assets/7f19aa4d-d162-4e0a-8ef8-cdfaa6b8d02d" />

Lastly, add your SubLights and StatusCharaLight empties. You can handle this on your own, there's nothing new in those components. Make sure to set `StatusCharaLight` to its matching tag, and its layer to `Talk_Model_Left.` StatusCharaLight influences the mini-textbox and infoanim models when you hover over a unit.

At the end of it, your hierarchy should vaguely resemble this:

<img width="354" height="104" alt="lightset" src="https://github.com/user-attachments/assets/20115fff-e260-4892-97e0-0deb732a73e6" />

If everything is sorted, you're done with LightSet. Go to the final basic part, [PostProcess](https://github.com/DivineDragonFanClub/Lythos/wiki/PostProcess).