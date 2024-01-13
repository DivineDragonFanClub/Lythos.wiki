Custom cutscenes in Fire Emblem Engage have multiple components, mainly multiple MSBT files that need creating and editing if you wish to make a completely new cutscene. This guide will focus on briefly explaining puppet files `message/pu/puppet` as these control nearly everything that happens in a cutscene. I suggest extracting an existing chapter's cutscenes for referencing, but for examples here I'll be referencing my own custom chapter I've been making.

# Documentation

This first thing to note is that all event functions are in **Japanese**. However, I've documented the majority of the events used in puppet files [here](https://cdn.discordapp.com/attachments/1154895795733155881/1185778782431367219/Puppet.lua?ex=65ac890c&is=659a140c&hm=763097617dff027cdfcb5bb5585f77cd98ada9ba6db3d955c004451086de533e&). While not perfect yet, these functions have their Japanese names (what you'll actually see in puppet files) next to them, like this:

```lua
---Shows Chapter Title before fade in
---@param cid any
---|"CID_XXXX" - ChapterID
function ShowTitle(cid) end --章タイトル
```
Here, `章タイトル` is the name of the function you'll see in a puppet file. For my own convience, I use a python script I had chatGPT generate for me in order to automatically translate my msbts to Japanese so I don't have to program in it. You can find it [here](https://drive.google.com/file/d/1e5OuOLYK48Btf_MMxFLK6LsfuESSzzB9/view?usp=sharing), use it at your own risk (its safe just inefficient/bad)

# General Structure
In its most basic form, a cutscene sets up a few things at the start. Let's look at how my custom chapter looks (keep in mind Engage's puppet files won't be in English like mine is)

```lua
---[MID_OP_ALAINA_#001]
CharaPlacement(PID_Alaina, YOU_OUT_A, [服装], Normal, IdleNormal, -30)
CharaPlacement(PID_X001_Old_Woman, ME_IN_C, [服装], Smile, IdleNormal, 0)
CharaPlacement(PID_Lifolf, YOU_IN_C, [服装], Normal, IdleNormal, 0)

Map(Map_Event_S001_01)
Light(CharaLight_M004, 0, 0, 0)

--ShowTitle(CID_X001)

PlayBGM(BGM_Evt_Amb_Filene)

Wait(2)
FadeOut()

CharaLook(PID_X001_Old_Woman, PID_Lifolf, PID_Lifolf)
CharaLook(PID_Lifolf, PID_X001_Old_Woman, PID_X001_Old_Woman)

CharaOffset(PID_Alaina, -0.03, -0.02, -0.19)

--SceneCamera(SceneCam_SideMe_Right_Mid, cam_anim_zoom_in_normal)
CharaCamera(CharaCam_Shoulder_Left_Top, PID_Lifolf, cam_anim_zoom_in_slow)

Wait(0.5)

CharaAnim(PID_X001_Old_Woman, Smile, EmoGive)

CharaVisible(PID_Alaina, False)

FadeIn()

---[MID_OP_ALAINA_#002]
CharaAnim(PID_Lifolf, Surprise)
```
Something to note real quick if you see any `---` comments in my code, its just to avoid vscode giving me errors since puppet files aren't quite lua but I like to use it for them. My script that translates also removes those, so they basically don't exist.

Here, everything for the cutscene is setup on `MID_OP_ALAINA_#001`, the first message of the cutscene. These are done in the msbt for the chapter `message/us/usen`. First, we see `CharaPlacement`, which takes a PID, a location, a clothes type, an expression, an idle, and something I don't know. Clothes types in cutscenes is almost always `服装`, and is only different in supports it seems. I currently don't have any way of seeing where locations such as `YOU_OUT_A` are, but the naming structure is simple and can be assumed. Something like `ME_IN_B`, etc would work. Just need to trial and error most locations as of writing this.

Next is the Map and its Lighting. Both inputs are included in the linked `Puppet.lua`, with their respective functions. Then, the starting camera and camera animation is decided with something like `CharaCamera`, which sets a specified camera location based on a PID. All the different cameras and their animations are also in `Puppet.lua`.

The other functions are fairly self explanatory based on their English names, and `Puppet.lua` should be sufficently commented in order to help you get the gist of cutscenes from there. Just know that each MID entry is the next line of dialogue, and that's how the puppet file knows when to play certain actions. There's also sometimes a use of a `*`, which seems to denote functions that will happen after pressing the A button to close the dialogue box, but before the next message.

# Adding new cutscenes/supports.
Please refer to [Cobalt's guide for setting up a Unity Project and creating new bundles](https://github.com/Raytwo/Cobalt/wiki/Setting-up-your-Unity-project).

New supports require the following file name structure: `r_pid1_pid2`, so `r_alaina_lifolf.txt` is what my custom units work.