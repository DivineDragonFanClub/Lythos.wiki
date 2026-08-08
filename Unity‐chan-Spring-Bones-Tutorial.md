This tutorial should be followed after the Costume tutorial as it relies on the Unity-chan Blender and Unity projects. 

At the end of this tutorial, you will have a tail for the Unity-chan costume that moves around like this.

https://github.com/user-attachments/assets/708072e3-a1d2-429c-8fec-81847f4b3871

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

<img alt="image" src="https://github.com/user-attachments/assets/3aae5d17-15f8-4710-9d19-8f6e922826b9" />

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

<img alt="image" src="https://github.com/user-attachments/assets/d444971e-5e0b-4ed3-9fea-afcf047e80a1" />

The list of items under `c_trans` are the bones that you saw in the [animation section](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Costume:-Animations,-weight-transfer-and-further-editing#checking-how-well-the-costume-fits-with-an-animation) of the costume tutorial.

Find the object called `c_mngtal_jnt` and click on it. (This object would show up as a bone in Blender.)

Notice how a `Spring Job Manager` component shows up in the Inspector panel. If you scroll around in it, you can see some settings.

<img alt="image" src="https://github.com/user-attachments/assets/05721d02-cdbd-49dd-a879-4a5b904663e8" />

Now try selecting a few of the objects below `c_mngtal_jnt` one by one.

For example here is `c_sprtal1_jnt` selected.

<img alt="image" src="https://github.com/user-attachments/assets/66415cca-ca3c-4b17-9861-972290cf44a0" />

and `c_sprtal2_jnt` selected.

<img alt="image" src="https://github.com/user-attachments/assets/3e8df0ac-a320-4144-a82b-0f265d785d7d" />

And in the side panel, we see a component called `Spring Bone`.

<img width="422" height="653" alt="image" src="https://github.com/user-attachments/assets/4cb922e9-72e2-42b5-8e1b-d86cc7627dcb" />

It also has a lot settings that you can scroll to check out a bit.

Finally, click on the object named `c_sprtal1_piv`. 

<img alt="image" src="https://github.com/user-attachments/assets/4a0c8350-9a77-4863-89de-583d84aedff6" />

Notice how it has a `Spring Bone Pivot` component.

The `Spring Job Manager` and `Spring Bone` and `Pivot`s work together to describe how the physics should be animated. 

We'll be copying over the bones and the physics for the tail onto the Unity-chan costume.

#### Making sure we have the right FBX Exporter
We need a certain version of the FBX package in Unity for this next step.

To check if you have the right version, go to `Window -> Package Manager`

<img width="205" height="301" alt="image" src="https://github.com/user-attachments/assets/dce0d56f-e810-496b-b5f2-a6b2bf5af7a9" />

In the window that pops up, make sure the `Packages: In Project` option is selected.

<img width="181" height="200" alt="image" src="https://github.com/user-attachments/assets/3bd971ca-42d6-4a5f-baca-bd553c23a33c" />

Look for `FBX Exporter (Divine Dragon Edition)`. If you see only `FBX Exporter`, you need to switch to our version.

Press the `+` corner in the upper left corner, and choose `Add package from Git Url`

<img width="174" height="119" alt="image" src="https://github.com/user-attachments/assets/81492c2b-df60-4fbe-8497-11f25da384c3" />

Then, paste this address.

```https://github.com/DivineDragonFanClub/com.unity.formats.fbx.git?path=/com.unity.formats.fbx```

Afterwards, you will have `FBX Exporter (Divine Dragon Edition)`.

<img width="912" height="713" alt="image" src="https://github.com/user-attachments/assets/ca7e26ff-3bc9-4298-8fe5-0dcbf600c2a2" />

#### Exporting the model for use in Blender
We will export this model for use in Blender so we can borrow the bones. 

While still in this focused Prefab mode, right click on the root object (`uBody_Cav2CF_c452`), and choose `Export to FBX...`

<img alt="image" src="https://github.com/user-attachments/assets/12fa8641-9706-438e-a524-13ad4d21a346" />

You should see a window like this pop up.

<img width="721" height="713" alt="image" src="https://github.com/user-attachments/assets/9f1f47bb-fa41-4dba-ac15-8f6adffd2b2d" />

If you _don't_ see the `Apply Sommie's Recommended Defaults` button, make sure to install the new version of the FBX exporter by doing (this).

If you see `Apply Sommie's Recommended Defaults` and it isn't greyed out, click it.

You can leave everything set at the defaults, and click Export. By default, this will export the Merrin uBody straight into the `Assets` folder.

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

### Back in Blender

We will now be doing a bone transplant to reuse Merrin's tail bones for the Unity-chan costume.

#### Importing Merrin's uBody

First, open your Unity-chan Blender project.

In your operating system, locate the Merrin uBody FBX that you exported (`uBody_Cav2CF_c452.fbx`) in your Unity project, and drag it into Blender.

The default settings are fine.

<img alt="image" src="https://github.com/user-attachments/assets/8b83eb58-9d6d-46ed-aca4-1605bc0533d1" />

You'll see something like this with Merrin's uBody right on top of the Unity-chan work we've been doing.

<img alt="image" src="https://github.com/user-attachments/assets/10d72a0c-1351-4e74-96dc-72940eb4f32a" />

Shift-click on the eye for `uBody_Base0AF_c000` to hide it for now. 

<img alt="image" src="https://github.com/user-attachments/assets/441589cc-803b-4685-becf-fa1595bce8f4" />

Then click on one of the Merrin bones,

<img alt="image" src="https://github.com/user-attachments/assets/0f644d02-4e61-4cca-b63e-455847c9e1b1" />

and enter `Edit mode`.

<img alt="image" src="https://github.com/user-attachments/assets/2e3511ec-b399-4cab-ac6d-2020af2af444" />

#### Finding the bones we need
Let's find the tail bones for Merrin.

In the sidepanel, type in `c_mngtal_jnt` to locate that bone. Note that this was the bone the Spring Job Manager component was attached to in Unity. Once you see it, click on it in the sidepanel.

<img alt="image" src="https://github.com/user-attachments/assets/4f3ad303-f79a-43a4-a934-3111b260b317" />

Clear the search. You will momentarily lose sight of the selection.

<img width="492" height="355" alt="image" src="https://github.com/user-attachments/assets/72977b0c-ee10-4f63-8ff0-94209f966c04" />

However, it is actually still selected. With your mouse hovering over the sidepanel, press the `.` (period) key. 

<img width="490" height="352" alt="image" src="https://github.com/user-attachments/assets/a5cf74da-562b-44a7-875c-f86a5f4e0e2a" />

The sidepanel will flip open to your selection. Note how the parent for this bone is `c_spine1vol_jnt`. 

Now, shift-click on the twirly next to `c_mngtal_jnt`. These bones are the same ones we inspected in Unity earlier.

<img width="490" height="350" alt="image" src="https://github.com/user-attachments/assets/478b132c-3043-4e86-9117-daff7478ec8c" />

#### Separating the bones from Merrin's armature
We need to separate the bones now from Merrin so we can attach them to the Unity-chan costume base body.

With `c_mngtal_jnt` still selected, go to `Select -> Select Similar -> Select Children`, and choose this option. 

<img alt="image" src="https://github.com/user-attachments/assets/23147673-9f5f-46e4-a584-07b382256d95" />

You should see something like this now:

<img alt="image" src="https://github.com/user-attachments/assets/47704ebf-0084-4fc4-8e71-5e8200386699" />

Then, with your mouse hovering over the viewport, press `P` to Separate them from this armature.

If this succeeded, you will see a message at the bottom of the screen saying `Separated bones`

<img alt="image" src="https://github.com/user-attachments/assets/318afdce-a4b0-4885-8714-83ad7e323ef0" />

#### Reattaching the bones

Scroll down in the sidepanel to locate the separated bones.

<img width="492" height="356" alt="image" src="https://github.com/user-attachments/assets/c7f3ab5b-5eb7-473b-8639-337fcefd6127" />

Enter Object Mode and click on `uBody_Cav2CF_c452.001`.

<img alt="image" src="https://github.com/user-attachments/assets/f59406ba-cce2-40c5-9d05-df503709f200" />

Then, scroll up in your sidepanel and find `uBody_Base0AF_c000`. Click on its eye to show it. Then, Ctrl-click on it.

You should see the tail bones in outlined in dark orange, and the `uBody_Base0AF_c000` bones outlined in light orange.

<img alt="image" src="https://github.com/user-attachments/assets/d4b3d45e-022b-45e5-87fc-af7361f13c82" />

Now, with the mouse hovering over the viewport, press Ctrl-J to join the two armatures.

<img alt="image" src="https://github.com/user-attachments/assets/1d075ee1-8b6c-4321-a6d9-d175bcda9e43" />

Notice how the little bone count has increased.

<img width="212" height="27" alt="image" src="https://github.com/user-attachments/assets/a7c1fe94-04c3-45bf-b778-223cd7ae94bb" />
<img width="208" height="26" alt="image" src="https://github.com/user-attachments/assets/f2629b7c-6032-4296-834e-97a9e7008003" />

`uBody_Cav2CF_c452.001` is also gone. 

Twirl open the green `uBody_Base0AF_c000`.

<img width="234" height="285" alt="image" src="https://github.com/user-attachments/assets/6bb48f3d-6e94-40ea-a344-6c900780f814" />

Notice that the `c_mngtal_jnt` is not in the right place yet.

Click on `c_mngtal_jnt`, and enter Edit mode. Your sidepanel may lose view of the bone, so hover your mouse over the sidepanel and press the `.` (period) key to show it again.

Select it, and scroll down to the `Relations` section in the `Bone` properties tab.

<img alt="image" src="https://github.com/user-attachments/assets/94086dab-9ed3-4fe3-88a9-aad02e107777" />

In the `Parent` field, enter `c_spine1vol_jnt` and accept it.

<img width="489" height="445" alt="image" src="https://github.com/user-attachments/assets/d66d7e91-587c-4531-9502-6a014c876e73" />

Press `.` again with your mouse over the side panel to locate where it went. The bone is now where it should be in the hierarchy - under `c_spine1vol_jnt`.

<img alt="image" src="https://github.com/user-attachments/assets/8a366a82-4868-4981-a5e9-d2fc1e32ceab" />

#### Grabbing Merrin's tail

Now, shift-click the eye for Merrin `uBody_Cav2CF_c452` to hide all of her for now.

<img width="477" height="159" alt="image" src="https://github.com/user-attachments/assets/8ec9b353-cff2-40ae-ae3e-cc7aa3f275df" />

And shift-click the eye for the Unity-chan costume twice to show everything.

<img width="485" height="228" alt="image" src="https://github.com/user-attachments/assets/b5d23c60-e1df-4e5b-9760-7bb97d9485c7" />

You should see something like this now:

<img alt="image" src="https://github.com/user-attachments/assets/51e3debd-8087-4252-8c0e-3c3ffb9071cb" />

Return to Object mode.

Next, find the `Tale` object in the original Unity-chan object. Click the eye to show it.

<img alt="image" src="https://github.com/user-attachments/assets/0749ef43-f480-4267-be13-a97af74d8e85" />

Reparent it into costume we've been working on. You can drag-and-drag it over `meshGP` while holding shift.

<img width="485" height="245" alt="image" src="https://github.com/user-attachments/assets/05e27877-1047-4c65-93a8-663b2fc13c9b" />

Now, go back to Merrin and show `Cav2CF_c452_Dress` by clicking on its eye.

<img alt="image" src="https://github.com/user-attachments/assets/2965240b-1a6f-42f7-80ad-d7663b51651f" />

Now, select `Cav2CF_c452_Dress` and enter Edit mode.

Hover over part of the tail and press `L` to select linked. You can use `Normal` mode.

<img alt="image" src="https://github.com/user-attachments/assets/8c5c7850-e6ed-4394-958c-82bcc96792d4" />

Separate out the tail with `P` -> Selection. 

<img alt="image" src="https://github.com/user-attachments/assets/0d950197-a32b-4d99-ba4c-31e1fbdffde7" />

Return to Object mode, select `Cav2CF_c452_Dress.001` and then hide `Cav2CF_c452_Dress`.

Although the tails are broadly in the same position, Merrin's tail is quite a bit larger than Unity-chan's tail. We can still use a weight transfer even in this situation. 

If you wish, you can scale up Unity chan's tale to match up with Merrin's tale. 

For this tutorial, will be proceeding with the tails being different sizes, but I will move the tale up a little bit so that its "root" matches where the tail comes out for Merrin.

<img width="691" height="574" alt="image" src="https://github.com/user-attachments/assets/208ce52b-4bcf-4377-81a6-a0a3480f4fb4" />

<img width="684" height="570" alt="image" src="https://github.com/user-attachments/assets/9c4029ef-3d17-4963-8e92-c9bd0962b8a8" />

#### Tail/tale weight transfer

Open `Robust Weight Transfer` by clicking the `SENT` tab.

Set the source to `Cav2CF_c452_Dress.001` (Merrin's tail), uncheck `Limit Vertex Groups`, and then choose Subset: `All Groups`. Also, since we're transfering weights from the larger tail to the smaller tale, let's lower the Max Distance to 0.001m.

<details><summary>Why do we need these settings?</summary>We need to change away `Deform Pose Bones` because we removed all of the bones from Merrin and moved them onto our base body. With `All Groups` in this situation, we would transfer no weights at all. If we duplicated the bones instead, we could leave Subset: on `Deform Pose Bones`.</details>

The settings should look like this now:

<img width="251" height="490" alt="image" src="https://github.com/user-attachments/assets/09c4851d-9988-4364-9183-6b1cc5b5c14b" />

Now, select `Tale`, and delete its vertex groups. 

<img width="478" height="490" alt="image" src="https://github.com/user-attachments/assets/05f6b70d-6ea2-4d9e-a8bf-c904d8da9163" />

and click `Transfer Weights` in `Robust Weight Transfer`. You should see the new vertex groups.

<img width="480" height="499" alt="image" src="https://github.com/user-attachments/assets/3d6e4c9d-7072-4224-b9c7-d20db6da5d03" />

Go to the modifier tab, and change the armature to the base body.

<img width="481" height="499" alt="image" src="https://github.com/user-attachments/assets/1cbe035d-d02c-46ee-9e49-1bfd61c84d5e" />

Close Robust Weight Transfer, and hide Merrin's tail. 

Click on `uBody_Base0AF_c000`, and enter `Pose position`. 

<img alt="image" src="https://github.com/user-attachments/assets/e62791d4-dfd4-403d-a712-0b28ef992175" />

Notice that even if you scrub the animation, the tail doesn't move, but rather sticks up in place. This is expected since, we don't have Spring Bone physics simulation in Blender.

However, we can test if the weighting was transferred well.

Enter `Pose mode`.

<img width="364" height="157" alt="image" src="https://github.com/user-attachments/assets/61c9d133-30e9-405d-9dff-ba33f596ee30" />

And click on any of the tale bones, and try moving them around with `G`. 

<img alt="image" src="https://github.com/user-attachments/assets/c3fd0918-2979-48a7-8e45-4777788dbe6f" />
You should see the tale moving with the bone!

#### Preparing to export into Unity
Remember to apply the scale for the tale.
<img alt="image" src="https://github.com/user-attachments/assets/5f7af150-2094-42d2-83ad-fecd4d60a9a3" />

With the tale selected, Ctrl-A, and `All Transforms`.

<img alt="image" src="https://github.com/user-attachments/assets/7fc3f0c9-e2a9-4e59-ac42-a1c6bc983bb9" />

<img alt="image" src="https://github.com/user-attachments/assets/58f38c1b-b2d0-4f9b-a0cf-242971b79ac8" />

If you wish, you can color the tale with with the instructions in the [costume ](tutorial).
One interesting thing to note is that the color for Merrin's tail is not quite as red as the parts of her body.

<img alt="image" src="https://github.com/user-attachments/assets/5b462258-e476-4471-9669-a095ba561160" />

<img alt="image" src="https://github.com/user-attachments/assets/a1a04974-19e6-4631-9c6b-190fcd23ba2b" />

To get a sample of this color, make sure you selected Merrin's tail and enter Vertex paint mode.

Click this little arrow here in the upper right of the viewport.

<img width="261" height="244" alt="image" src="https://github.com/user-attachments/assets/6a653572-fb4c-4c00-be33-270002486164" />

Then under Lighting, choose "flat".

<img alt="image" src="https://github.com/user-attachments/assets/f9381e59-6848-4a61-a3c3-94cf3b0029d6" />

Now, with the Brush tool selected, press Shift-X, which should turn your mouse into a eyedropped, and click on the tail.

The resulting color will be something like this (hex #260000).

<img width="206" height="361" alt="image" src="https://github.com/user-attachments/assets/481d58a2-5089-4770-b7b4-f8c8ba86f44c" />

You can copy that value and apply it as a color for Unity-chan's tale like we did in the [outlines](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90Chan-Costume:-Finishing-up#outlines) section.

Remember to turn the lighting setting back to Studio.

Double check that you are only showing the Unity-chan costume in Blender and that all the Merrin parts are hidden.

Then, export with Visible Objects, the scale set to 0.01, and Animations unchecked, as described in [this section](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90Chan-Costume:-Preparing-for-Export) in the costume tutorial.

You can export it right into your Unity project's `Asset` folder and overwrite your existing FBX.

### Updating your textures
#### If you haven't done the textures tutorial yet
Now is a good time to try doing the texture tutorial [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Textures-Tutorial#updating-the-mesh).

#### If you already did the textures tutorial
If you wish, you can [reimport](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Textures-Tutorial#updating-the-mesh) your new Unity-chan FBX file, and bake an occlusion map for the tale.

### Back in Unity

#### Setting up the model
Since we added a new mesh piece, delete your existing prefab, and drag in the updated FBX into your scene.

You should see something like this now. Note that since the tale uses the `Skin` material, it will already be textured in Unity.

<img alt="image" src="https://github.com/user-attachments/assets/e7092710-fa23-4e4b-b7d7-622ec35c6968" />

Before making it into a prefab, let's apply the Spring Bone settings we previously saved.

#### Applying Spring Bones settings
Now we will apply some of the settings we exported from Merrin's uBody earlier onto the Unity-chan costume.

Under the Unity-chan costume object, find and select the bone called `c_mngtal_jnt`.

<img width="292" height="383" alt="image" src="https://github.com/user-attachments/assets/066e2078-605e-45b1-87c2-ecb8879be562" />

Then, open the `Spring Bone Window`.

<img width="167" height="58" alt="image" src="https://github.com/user-attachments/assets/6f2fd7ac-2772-4968-973e-f5593ab9f29e" />

Under Dynamics CSV, click `Open`.

<img width="627" height="124" alt="image" src="https://github.com/user-attachments/assets/5fd92bbf-f6c8-46d0-8065-4bc3ad3411e5" />

You should see something like this now.

<img width="564" height="713" alt="image" src="https://github.com/user-attachments/assets/68abc967-4f78-4719-9070-5c859dbe56d7" />

Verify that the `Spring bone root` is set to `c_mngtal_jnt`. If not, select `c_mngtal_jnt`, then click `Get root from selection`.

Now click `Load CSV and Setup`, and locate and select the file called `c_mngtal_jnt_Dynamics`. Then confirm your choice.

<img width="688" height="517" alt="image" src="https://github.com/user-attachments/assets/8977dce4-18ab-4501-93cf-b80b1857799a" />

You can close the Spring Bones window now.

<img alt="image" src="https://github.com/user-attachments/assets/12b7b1f9-8730-4cef-b6af-3a7427aeef61" />

Notice how there is now a Spring Job Manager on the `c_mngtal_jnt` object. You can also check that the Spring Bones and Pivot objects are also in the hierarchy now.

You can use `Play` now to check the result!

https://github.com/user-attachments/assets/b62197b8-5942-42d3-a048-480b5d23fdbf

Now, make this object into a Prefab, as we did in [this section](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Costume:-Building-the-costume-in-Unity#creating-a-prefab-by-dragging-an-object) in the costume tutorial.

Build using `Divine Builder` and let's check the result in-game!

#### Seeing the "tale" in game

Looking at it on Etie, if you see the tale (tail) moving a bit in the wind, then everything is working!

https://github.com/user-attachments/assets/7a2a2e24-9b9a-473b-84cf-5a0f4d199c6a

If you're using female Alear, equip the costume and try running around a bit.

You may notice that there's something missing from the shadow! 

The core body is casting a shadow, and so is Alear's hair. But even as the tail is flailing around, it doesn't cast a shadow.

https://github.com/user-attachments/assets/8dbd031d-ab37-4296-a17f-1320db2d69b0

This is because we are missing a _ShadowMesh_ for the Unity-chan costume.

### Shadowmesh

Back in Blender, let's take a look at Merrin's uBody again.

Notice how there is a `ShadowMesh_Dress` object. Show it with the eye, then focus on it with `/`.

<img alt="image" src="https://github.com/user-attachments/assets/9ec2112c-3691-4533-b81a-b67aea98a009" />

It isn't her whole costume - just the most salient parts of the shadow that would be noticeable sticking out from the body. Also notice that it has an `MtShadow` material.

Cancel the focus with `/`.

Let's make a Shadow Mesh for Unity chan's tale. 

#### Duplicating objects
First, we need to make a duplicate of Unity-chan's tale.

Make sure you're in `Object mode`, and run `Object -> Duplicate Objects`. Then `Enter` to confirm the duplication.

<img alt="image" src="https://github.com/user-attachments/assets/734a3eea-ca68-4a5c-926e-e414d3ce6ffb" />

You will now be selecting the duplicate Tale.
<img width="477" height="62" alt="image" src="https://github.com/user-attachments/assets/83b1fcd2-b132-4242-8cf2-226e9321f1d9" />

Double click on the name, and rename it to `ShadowMesh`.

Now, go to the Material tab. It should say `Boots` right now.

<img width="476" height="584" alt="image" src="https://github.com/user-attachments/assets/56308adc-bac3-4ed5-9e68-e3d362910fa5" />

Click on the material ball next to `Boots`.

<img width="437" height="278" alt="image" src="https://github.com/user-attachments/assets/f5f1422c-7072-4ae3-9044-dfccd56a0365" />

Search for `MtShadow`, and select it.

<img width="477" height="323" alt="image" src="https://github.com/user-attachments/assets/8ae5b895-84ac-45dc-a4af-d96d6108ce62" />

You won't see anything different in the viewport immediately, but if you hide the original `Tale`, you'll see an uncolored tale remaining.

<img alt="image" src="https://github.com/user-attachments/assets/597f4da7-cefa-4d6d-aec5-878bdec0250f" />

This is expected since we don't have any textures for the shadow mesh as it's just a shader.

Make sure everything is unhidden, and export the costume again.

#### Setting up the MtShadow material

Jumping back into Unity,  re-drag out the Unity-chan FBX into the scene, since we have now added a mesh piece. 

Open up `meshGP` and select the `ShadowMesh`.

<img width="1280" height="841" alt="image" src="https://github.com/user-attachments/assets/3a7defd4-b3c7-40a6-b2a5-b130445619b6" />

Scroll down to the `Mt Shadow (Material)`, and click on the Shader dropdown and search for `Shadow`.

After you apply, it should look like this.

<img width="412" height="83" alt="image" src="https://github.com/user-attachments/assets/b6521e5f-a424-455c-b8d8-2aa5962b4cc9" />

You can flip over it to look at some settings, but there's nothing we need to change.

Delete the old Unity-chan prefab, and remake the prefab with the new Unity-chan object.

Also remember you need to reapply the spring bones settings before you build!

#### Back in game

The tale now has a shadow.

https://github.com/user-attachments/assets/e3639ee2-80df-403c-8ef5-a02726612384

This is the end of this tutorial.

### Where to go from here

You can try to tweak the tale to have physics more to your liking! For a comprehensive guide on editing springbones and making your own, go [here](https://github.com/Raytwo/Cobalt/wiki/Spring-bones).

You can add spring bones to the other parts of the Unity-chan costume that might move, like the little tag on her stockings and wrists.

### Special thanks
Thanks to Redundo for testing this tutorial!