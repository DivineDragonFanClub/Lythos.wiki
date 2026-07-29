We recommend following this tutorial after the Costume tutorial.

At the end of this tutorial, you will have a tail for the Unity-chan costume that moves around like this.

Required:

Blender
Unity

### What are Spring Bones and what are they for?

Recall how we had some animations to test the Unity-chan model with in the costume tutorial. Animations like running and attacking are animations driving by keyframes on a timeline. 

In the game, there is another type of animation that is physics-based. Things like hair and parts of clothes move and sway in the wind, and also react to character movement. Unlike the running animations for example, there aren't any keyframes associated with these physics. These types of simulations are driven by spring bones. 

Spring bones exist as an interaction of two parts - bones like we saw in Blender previously, and a Unity component. 

The bones and weight painting define _which parts_ should be influenced by the physics, and the components provide instructions to the game on _how_ they should move.

### Dumping the model
We'll be starting in Unity first. Using the `Dumper` (guide to come), dump Merrin's uBody into your project. The full path is:

`Data/StreamingAssets/aa/Switch/fe_assets_unit/model/ubody/cav2cf/c452/prefabs/ubody_cav2cf_c452.bundle`

Once her model is dumped, you should be able to find it here:

<img alt="image" src="https://github.com/user-attachments/assets/db68260e-ec9e-4240-a99f-3449da50c42c" />

### Examining the physics with Play Mode
With your Sample Scene open, drag-and-drop Merrin's uBody prefab into the scene like this, then use the eye button to hide any other models in the scene.

<img alt="image" src="https://github.com/user-attachments/assets/6d22f10f-2699-4e54-960f-1e2dbf53628b" />

Then, press the Play button in the middle of the top bar. 

<img width="490" height="80" alt="image" src="https://github.com/user-attachments/assets/4c72a9ac-7eac-46d5-8d44-29495451ca54" />

After a bit of loading, the Editor will jump to the Game tab.

<img width="1280" height="841" alt="image" src="https://github.com/user-attachments/assets/3aae5d17-15f8-4710-9d19-8f6e922826b9" />

Click on the Scene tab again to jump back to looking at Merrin's uBody.

<img width="177" height="43" alt="image" src="https://github.com/user-attachments/assets/e287f2c1-7ee8-409b-84ff-a1440a4d3354" />

You should see something like this. Notice how the tail is swaying and so is the cravat (or whatever the white ruffled cloth on her chest is called).

https://github.com/user-attachments/assets/40f6f8a2-ddc0-407c-9bf0-710e6f150538

Stop the playing by clicking play button again.

### Finding the bones

Now, open Merrin's uBody prefab by clicking on it in the Hierarchy, the clicking Prefab `Open` in the Inspector.

<img width="345" height="159" alt="image" src="https://github.com/user-attachments/assets/45156bb9-db5b-41b2-8530-31e425305f71" />

<img width="276" height="237" alt="image" src="https://github.com/user-attachments/assets/d71ab99c-9874-4a52-abd8-bdabb600bec1" />

You should see a focused view like this now:

<img width="1280" height="841" alt="image" src="https://github.com/user-attachments/assets/d444971e-5e0b-4ed3-9fea-afcf047e80a1" />

The list of items under `c_trans` are the bones that you saw in the [animation section](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Costume-Tutorial#checking-how-well-the-costume-fits-with-an-animation) of the costume tutorial.

Find the object called `c_mngtal_jnt` and click on it. (This object would show up as a bone in Blender.)

Notice how a `Spring Job Manager` component shows up in the Inspector panel. If you scroll around in it, you can see some settings.

<img width="1236" height="797" alt="image" src="https://github.com/user-attachments/assets/05721d02-cdbd-49dd-a879-4a5b904663e8" />

Now try selecting a few of the objects below `c_mngtal_jnt` one by one.

For example here is `c_sprtal1_jnt` selected.

<img alt="image" src="https://github.com/user-attachments/assets/66415cca-ca3c-4b17-9861-972290cf44a0" />

and `c_sprtal2_jnt` selected.

<img alt="image" src="https://github.com/user-attachments/assets/3e8df0ac-a320-4144-a82b-0f265d785d7d" />

And in the side panel, we see a component called Spring Bone.

<img width="422" height="653" alt="image" src="https://github.com/user-attachments/assets/4cb922e9-72e2-42b5-8e1b-d86cc7627dcb" />

It also has a lot settings that you can scroll to check out a bit.

The `Spring Job Manager` and `Spring Bone`s work together to describe how the objects should be animated. 

We'll be copying over the bones and the physics for the tail onto the Unity-chan costume.

#### Exporting the model for use in Blender

We will export this model for use in Blender so we can borrow the bones. 

While still in this focused Prefab mode, right click on the root object (`uBody_Cav2CF_c452`), and choose `Export to FBX...`

<img alt="image" src="https://github.com/user-attachments/assets/12fa8641-9706-438e-a524-13ad4d21a346" />

You should see a window like this pop up.

<img width="721" height="713" alt="image" src="https://github.com/user-attachments/assets/9f1f47bb-fa41-4dba-ac15-8f6adffd2b2d" />

If you _don't_ see the `Apply Sommie's Recommended Defaults` button, make sure to install the new version of the FBX exporter by doing (this).

If you see `Apply Sommie's Recommended Defaults` and it isn't greyed out, click it.

You can leave everything set at the defaults, and click Export.

#### Exporting the Spring Bone information

With the `uBody_Cav2CF_c452` still selected, go to `UTJ -> Spring Bone Window`.

<img width="178" height="109" alt="image" src="https://github.com/user-attachments/assets/35b7b159-b9d8-4036-81ee-387b42fa6bbf" />

You should see something like this:

<img width="759" height="713" alt="image" src="https://github.com/user-attachments/assets/0c546874-2a15-42b6-a22f-73b93d242ad2" />

Under `Dynamics CSV`, click the `Save` button.

You should see a window pop up that looks like this:

<img width="433" height="713" alt="image" src="https://github.com/user-attachments/assets/317afb4c-785c-4e25-9c83-4f98722f3119" />

Click `Mass Save Prefab CSVs`. This should open a window in your Unity project.

You can make a `New Folder` called `Merrin Physics`, and save inside of there.

<img width="687" height="506" alt="image" src="https://github.com/user-attachments/assets/ceea4d59-c65f-464c-97ca-873739843696" />

On the bottom bar, you should see a message saving that the file was saved.

<img width="591" height="298" alt="image" src="https://github.com/user-attachments/assets/f1d4eac6-dd54-4fbf-a0d4-acc613ff0001" />

If you look at the folder, you'll see a few CSV files were created there.

<img width="248" height="82" alt="image" src="https://github.com/user-attachments/assets/88116861-745d-43e2-919a-c6340e644a18" />

If you open it in a spreadsheet editor, `c_mngtal_jnt_Dynamics.csv` might look something like this

<img alt="image" src="https://github.com/user-attachments/assets/10e8edb1-3646-48c3-8939-efdd39a0802b" />

We will use this later to copy settings onto our Unity-chan tail.



####




We will borrow Merin's tail physics for Unity.

Use dumper to dump Merin

Use export FBX to get an FBX of merin.

Import into Blender

Cut off the bones to transfer onto base engage body.

weight transfer the tail

export CSV from merin

import back onto unity chan

test in game

shadowmesh

setting up our own bones for the ribbon pieces

remarks on oBody:
spring bones also work on obody.