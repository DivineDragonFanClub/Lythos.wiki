This page will cover the PostProcessing side of Engage maps and the unique functions they serve. 

> [!IMPORTANT]
> You can do this!

Start with a `PostProcessSet` empty. You don't need much inside it, just a `PostProcess_Bmap` and a `PostProcess_Combat.` Put all of them on the `PostProcessing` Layer. 

<img width="342" height="52" alt="postprocess" src="https://github.com/user-attachments/assets/5a119cd7-c56e-487a-b7eb-b1131a1fb3ec" />

PostProcess's main purpose is an additional color correction over the entirety of the camera's view, but it also serves a few other functions outside of the visual side of things.

First, we'll cover the PostProcessSet's script component. There's only one, the `Post Process Manager.` This script has an interesting function: it controls the zoom in change parameters. You could technically set it up to be different per-map, if you wanted. 

<img width="532" height="120" alt="manager" src="https://github.com/user-attachments/assets/027929c5-d76c-46b3-bc04-7f63bed3152c" />

If you want to copy the values from your dumped map easily, though, you can click the little gear at the bottom of the graph for a parameter and add it as a preset. It should then appear to add to your custom scene. 

<img width="316" height="740" alt="Screenshot 2026-02-07 063213" src="https://github.com/user-attachments/assets/56e90497-0fb1-473d-bb16-c44694f27d64" />

Once that is done, you can move on to the specific `_bmap` and `_combat` parts.

Both the bmap and combat postprocess are basically set up the same. Add your `volume` script component, and then add the `PPP_xyz` which should have been included in your map dump. if not, or if you didn't dump one earlier, you can dump one now and use a random `PPP_xyz` file, it doesn't really matter. You may have to change values more, though. Volume controls the entirety of postprocess, so you'll be tweaking the dropdowns. They work together in tandem to create a combined result.

Add the overrides that match your dumped map by clicking `Add Override` at the bottom of the script component. 

> [!NOTE]
> Bloom can be kind of weird, and add really bright flashes when switching from bmap to combat sometimes. If this occurs, and you can't solve it, it's fairly safe to turn it off. It's not a huge influence on visuals in the bigger picture.

Below are some of the more commonly used overrides.

> [!IMPORTANT]
> With a lot of these values, a little can go a long way. Fortunately, the scene view will update in real time for your colors, allowing you to preview how it would look without having to export the map over and over.

White Balance
---
Does what it says on the tin, balances the color values some. Temperature affects the warmth of the scene. 

<img width="370" height="78" alt="white balance" src="https://github.com/user-attachments/assets/50edd928-96c0-4fb0-b522-df0f2cc7cc40" />

A lower temperature adds more blue, a higher temperature adds more red (orange?)

Color Adjustments
---
Another self-explanatory override. Post Exposure increases the intensity of the colors. Contrast operates similarly, increasing the contrast similar to an image editing software.

<img width="493" height="134" alt="color adjustments" src="https://github.com/user-attachments/assets/14a4cad6-777a-4e14-9ad0-e60fd1870128" />

Lift Gamma Gain
---
The real meat of the post-process coloring. Lift, gamma and gain all have influence on the final picture working together. You can play around with them (to an extensive degree!) to try and achieve the result you want. 

<img width="383" height="220" alt="color" src="https://github.com/user-attachments/assets/9723235b-1c2a-4d49-9a44-a4b9e3103694" />

Here are some examples of the effects with the above color choices, first with none of the options enabled:

<img width="1000" height="450" alt="none" src="https://github.com/user-attachments/assets/6c5fbb09-7f70-4eda-a7b8-92890e4dfd12" />

Now with Lift enabled

<img width="1000" height="450" alt="lift" src="https://github.com/user-attachments/assets/ea4d8125-6408-48e0-82c9-5685c3155aae" />

Both Lift and Gamma

<img width="1000" height="450" alt="gamma" src="https://github.com/user-attachments/assets/1d30d320-a5b2-412c-94e1-b605b3efca0e" />

And lastly all three of them

<img width="1000" height="450" alt="gain" src="https://github.com/user-attachments/assets/755d81c0-6f0b-468e-8f96-a1e1963447cb" />

As you can see, they can be very influential on the overall color balancing of your map view. 

> [!NOTE]
> Bmap and Combat postprocess values can have differences. Make sure to double check!

Once you've achieved the values you like, you're good to go, and you've covered most of the battlemap basics at long last! Export if you want to test, and then after that move to Post-Battle Exploration if you want to handle exploration, or Props if you want to breathe some life into your map. 
