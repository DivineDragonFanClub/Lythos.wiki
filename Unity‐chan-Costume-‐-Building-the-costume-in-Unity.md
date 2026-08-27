By the end of this section, we'll have a Unity project set up that can build the costume for use in Engage. 

<img alt="image" src="https://github.com/user-attachments/assets/5a4dc3f8-3080-41a7-8077-8d8ded9f7079" />

### A note on Textures
Although Unity-chan comes with textures, they need to be prepared into a format for use with Engage.

You can download the prepared textures [here](https://github.com/DivineDragonFanClub/Lythos/raw/refs/heads/master/unity-chan-tutorial-resources/Textures/Textures.zip).

There is another tutorial on how to create these yourself [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Textures-Tutorial). We recommend trying out after finishing this tutorial!

### Setting up the costume in Unity

If you haven't already, set up Unity by following this [guide](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Unity-for-Engage-modding). 

The Engage modding [template](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Unity-for-Engage-modding#installing-the-template) is also required.

#### Making a fresh project

Open the `Unity Hub` program.

Click the blue `+ New Project Button` in the upper right corner.

<img width="449" height="98" alt="image" src="https://github.com/user-attachments/assets/215794e9-5565-4ead-9cd9-9ba0f807e451" />

Then, choose the `Engage Mod (Cobalt)`.

<img width="440" height="459" alt="image" src="https://github.com/user-attachments/assets/c7212f30-acfb-4801-aa9c-a14623465756" />

If you don't see this option, make sure you've installed the project template, and completely quit the `Unity Hub` once after doing do.

In the right side panel, choose any `Unity organization` that you're part of, and give the project a suitable name. 

<img width="352" height="560" alt="image" src="https://github.com/user-attachments/assets/45dbf426-95e2-4388-bba4-f2637caa7728" />

Then click `+ Create Project`.

This make take a few moments. You should see some loading dialogs show up as Unity opens up and prepares your project.

Once Unity is done, you should see something like this:

<img alt="image" src="https://github.com/user-attachments/assets/06e45ada-b083-4ae6-8b04-5f6489e0066a" />

This is the sample scene. Notice that there is an Alear model in this `SampleScene`.

#### Camera controls
You can make the camera look around by holding the right mouse button and dragging. 

While still holding the right mouse button, you can move the camera in space by using the WASD keys. 

You can pan the camera by holding down the middle mouse button and moving the mouse.

And finally, you can zoom in and out by scrolling your mouse wheel.

Try moving the camera to better frame Alear.

<img width="889" height="384" alt="image" src="https://github.com/user-attachments/assets/d8f31e19-fed8-4e05-95a2-a6d3bd1c7c7b" />

You can also automatically frame Alear. Click on her in the scene view, then press the `F` key.

Notice that clicking her also opens up something in the left Hierarchy view.

<img width="893" height="387" alt="image" src="https://github.com/user-attachments/assets/6803c692-7bf0-4e0e-8c88-026105f93b25" />

#### The Hierarchy Panel
Similar to Blender, we can open up these objects to see what's under them.

Click on the triangle next to `uBody_Drg0AF_c051` to twirl it open.

<img alt="image" src="https://github.com/user-attachments/assets/b05fcbe8-4499-4284-b106-3a5685df7025" />

Then, twirl open `meshGP`.

<img src="https://github.com/user-attachments/assets/e63bf386-33c3-4a00-863e-a9942b82c90e" />

Click on `Drg0AF_c051_Dress` and notice that Alear's clothes are now highlighted orange in the scene, and the right Inspector panel also changes. Try clicking on a few other things in the Hierarchy window to see how they change. 

<img alt="image" src="https://github.com/user-attachments/assets/2bb43ac3-25e6-422d-8ad8-cb6f081d4bb9" />

You can make the inspector panel wider by putting your mouse at the edge of the panel and dragging outwards.

The items that show up are components that the objects have. We will be using the Inspector to set various properties for our Unity-chan costume.

#### Bringing in the Unity-chan FBX file
In your operating system, open up the folder where you exported the Unity-chan costume FBX file. 

Drag and drop it into the Assets area. This will put it in the `Assets` folder. 

Note that Unity makes a copy of this FBX file for the project - your exported FBX file will still be where it was at previously.

After the copy, you will see something like this. In my case, my FBX was named `unity_chan_costume`, so that's the name it has taken here.

<img alt="image" src="https://github.com/user-attachments/assets/2c1e8195-b560-4b2b-904d-355780c6cc3a" />

Now, click and drag this FBX into the Hierarchy in a blank area.

You should end up with something like this 

<img alt="image" src="https://github.com/user-attachments/assets/3b9a4788-97c4-4d56-af29-5f436d5145f3" />

It's expected that your costume will be a little shorter than Alear, but if it's huge or a miniature, make sure you exported it from Blender with a `0.01` scale.

If your model looks like this or is otherwise rotated, make sure you didn't apply the Transform on the the `uBody_Base0AF_c000` object. It must have an X Rotation of `90` in Unity to work properly in the Unity project when it's being exported.

<img width="126" height="128" alt="image" src="https://github.com/user-attachments/assets/d0119aa8-46a1-4120-bec9-fcc5eb590f99" />

Now, click on the red arrow and drag to the right a bit to move the Unity-chan model.

<img alt="image" src="https://github.com/user-attachments/assets/d0957b2d-ed4a-4404-b454-99cbf3d07168" />

T costume looks grey right now. This is because we haven't set up the materials for it yet.

#### Material Setup

Select the Unity-chan object in the Hierarchy and twirl things open until you see `meshGP` and the costume pieces we put together.

Click on `Hoodie` first. Scroll down until you see `Hoodie Zip (Material)` and `Hoodie (Material)`.

<img alt="image" src="https://github.com/user-attachments/assets/66631dab-e330-4fd5-b7e9-2632fee45d08" />

Notice that it's using the `Universal Render Pipeline/Lit `shader.

When importing an FBX, Unity sets it to use Unity default shaders. We'll need to use the Engage shaders. Let's check what Alear is using.

Click on Alear's `Drg0AF_c051_Dress` in the Hierarchy and scroll down to see its Material.
<img alt="image" src="https://github.com/user-attachments/assets/775b08b7-a3ad-4196-8014-6381260f634d" />

Notice that the Material is using the `CustomRP/Chara/CharaStandard` shader.

Select Unity-chan's Hoodie again, and for Hoodie Zip, click the Shader dropdown.

<img width="409" height="326" alt="image" src="https://github.com/user-attachments/assets/a1dfd3dc-cb14-41ef-b8dd-210ab76c28c8" />

Type `CharaStandard` in the search box.

Don't worry if it shows that there's a compile error - that can happen for older versions of the template. Click to select it.

<img width="413" height="321" alt="image" src="https://github.com/user-attachments/assets/6d4134fb-2127-4ad5-a6f9-bae2744cd64f" />

Now do the same for the other `Hoodie` material.

Check the scene view and notice that it already looks a bit different than before.

<img alt="image" src="https://github.com/user-attachments/assets/4843b957-e2fe-4a15-b1cf-62e6b68fe119" />

Do the same Shader changes for the `Shirt` and `Shorts`.

Now, do the same for `uBody_Base0AF_c000_Skin`. After you're done, click on a blank space in the Scene View, and then click on the Skin again to refresh its inspector. Twirl open the material settings if it isn't open, and choose the `Skin` preset.

<img width="413" height="234" alt="image" src="https://github.com/user-attachments/assets/ec01e0a7-a60e-4ab4-8c50-4b1ba914aeb6" />

#### Wait, where did these Material names come from?

Back in Blender, select the `Hoodie`, then click on the Materials icon, which looks liked a red checked ball.

<img width="804" height="585" alt="image" src="https://github.com/user-attachments/assets/7682206b-4054-4a0d-b550-ed832baca80c" />

Notice that `Hoodie` and `HoodieZip` are the materials here. You can check what the other objects are using for their materials as well.

#### Applying the textures

In the Project view, in the Assets folder, right click and choose `Create -> Folder`. Name it `Textures`.

<img width="759" height="279" alt="image" src="https://github.com/user-attachments/assets/cca94e0d-16f8-4f61-b0d7-49a1685c5f57" />

In your operating system, locate the Unity-chan texture files, and drag and drop them into the `Textures` folder. 

<img width="760" height="274" alt="image" src="https://github.com/user-attachments/assets/acdc63f4-bbf2-4290-bb12-8c4231331f19" />

Now, select the `Hoodie` object, and scroll down to the `Hoodie` material.

First, let's clear the default grey color that Unity gave this material.

Under `Primary Maps`, click on the grey rectangle that has an eyedropper, next to Albedo.

<img width="402" height="149" alt="image" src="https://github.com/user-attachments/assets/ca1bf3c1-7322-44ee-9d37-59e918b081f3" />

Choose the maximally white color.

<img width="232" height="504" alt="image" src="https://github.com/user-attachments/assets/adbb91dd-eec6-463c-a946-b9ae9ea0cc4f" />

Now, drag and drop `Hoodie_Albedo` into the square next to Albedo.

You should now see something like this in your Scene View now.
<img alt="image" src="https://github.com/user-attachments/assets/e618b592-9812-4ebb-aea1-5e0cc324cc5d" />

Do the same for the `Multi Map` and the `Normal Map`, putting their corresponding `Hoodie` textures in the right slots.
<img width="411" height="268" alt="image" src="https://github.com/user-attachments/assets/fd3b2809-a878-4e5e-8e85-9b371c4b167b" />

Notice that even after doing so, the `Hoodie` doesn't seem to have the same shadowing as Alear does in the Scene View.

<img width="461" height="343" alt="image" src="https://github.com/user-attachments/assets/46709429-1906-48dc-a2b7-f036863e51e8" />

For the proper shading effect, we need to apply the `Ramp` textures.

Click on Alear's `Drg0AF_c051_Dress` again, and scroll to the `Mt Dress` material and note the two `Ramp` slots. If you don't see anything in the slots, make sure you didn't scroll too far into the `Mt Reverse` material section.

<img width="409" height="334" alt="image" src="https://github.com/user-attachments/assets/b4e875fc-adc3-4393-9142-310267500117" />

Click on the little circle next to the `Toon Ramp` texture preview to see what it is called. It is called `Gradients Dress`.

<img width="581" height="425" alt="image" src="https://github.com/user-attachments/assets/8b714009-4f00-40ed-b65b-25dbd1e68140" />

Do the same for the metal ramp. It is called `Gradients Metal`.

<img width="581" height="418" alt="image" src="https://github.com/user-attachments/assets/f688e67e-6438-46f6-b2d2-c4b4441039ca" />

Now that we know their names, click on the `Hoodie`, and scroll to the `Hoodie` material.

Click the little circle for the Toon Ramp, and type in `Gradients Dress` and select it.

You should see a change immediately for the `Hoodie` in the Scene view.

<img alt="image" src="https://github.com/user-attachments/assets/bce8bcd1-f739-4844-87c9-dd414186015f" />

Do the same for the Toon Ramp Metal. You won't notice any changes since the Hoodie doesn't have and metal, but it's still good practice to set the texture here.

Now, repeat all the same steps as above for the `Hoodie Zip` material on the `Hoodie`.
<img width="403" height="357" alt="image" src="https://github.com/user-attachments/assets/3183df5d-0e4a-4adc-9392-edf170909975" />

Click on the `Directional Light` in the Hierarchy, and find the Transform section in the Inspector. 
<img alt="image" src="https://github.com/user-attachments/assets/cacdea76-40fa-4dea-aeea-019ea8568221" />

Hover your mouse over the white X for Rotation. Drag it around a bit to move the light. Your zipper should glean as the light changes, as if it's metal.

<img alt="image" src="https://github.com/user-attachments/assets/189321a0-8b99-44cb-9127-081ccadea1bf" />

Reset the X rotation back to 50 after you're done.

#### The other clothing Materials

Now, change the materials similarly for the `Shirt` and the `Shorts`, setting the Albedo to pure white, filling the texture slots, and selecting the toon ramps. 

For the `Shorts`, note that the material it uses is called `Skin`, so give it the `Skin` textures. Be careful not to use `MtSkin` here.

<img width="408" height="347" alt="image" src="https://github.com/user-attachments/assets/933a36a1-e206-44be-b3ff-eda41f056a3c" />

<img width="409" height="345" alt="image" src="https://github.com/user-attachments/assets/6e631671-cf6a-4946-bc82-651ca4d37cf1" />

#### MtSkin

`MtSkin` has a few different settings compared to clothing pieces. The `Rim Light` settings are different, the Albedo isn't white, and it also uses a different Toon Ramp, among other things. 

There's too many things to set individually, so we'll take a shortcut, and copy Alear's `Drg0AF_c051_Skin` `Mt Skin` material settings onto `uBody_Base0AF_c000_Skin`'s skin material.
 
First, select `Drg0AF_c051_Skin` and scroll to `Mt Skin`.

Click the three little dots in the corner of the `Material`, and choose `Copy Material Properties`.

<img width="411" height="334" alt="image" src="https://github.com/user-attachments/assets/845f925c-bf43-4439-bd0a-8351830e7f9f" />

Now, select Unity-chan's skin, and choose `Paste Material Properties`.

<img width="408" height="337" alt="image" src="https://github.com/user-attachments/assets/25fde227-37f5-457e-8e41-4c729617d3ad" />

This is already looking better, but there's some shading where Alear's clothing usually covers her legs.
<img alt="image" src="https://github.com/user-attachments/assets/781a2883-5a74-45fe-a4db-2ce9153cef4c" />

To fix this, let's change the textures to the ones in the `Textures` folder, which is a set of community-created skin textures without any sort of extra shading.

Click on the little circle next to `Albedo`, and choose `MtSkin_Albedo`
<img width="581" height="152" alt="image" src="https://github.com/user-attachments/assets/aff8a14d-d5cb-44b8-b3df-74597ccceb4b" />

Do the same for the Multi Map and Normal Map.

You should end up with something that looks like this.

<img alt="image" src="https://github.com/user-attachments/assets/a3142a38-e871-4129-971b-3f557e10e230" />

Now, we are done with the material settings. 

#### Update When Offscreen

Select `Hoodie`, and under `Skinned Mesh Renderer`, Find the `Update When Offscreen` option.

Check it so it's on.

<img width="411" height="374" alt="image" src="https://github.com/user-attachments/assets/dd68f046-f0ac-4361-9d9f-94a43ce0e6a0" />

Without this step, sometimes the costume may become invisible in-game.

Do the same for the rest of the objects under Unity-chan's `meshGP`.

If you shift-select multiple objects, you can set this property for all of them at the same time. <img alt="image" src="https://github.com/user-attachments/assets/8ba4ef0f-710b-426c-8d33-03c8b74163cf" />

#### Making a folder for the costume

We will now prepare the Unity-chan costume for use in Engage.

First we will inspect how Alear is set up.

In the Project window, twirl open folders until you can see `Assets/Share/Addressables/Unit/Model/uBody/Drg0AF/c051/Prefabs`. This folder structure is the path where the game expects its models to be.

<img width="811" height="335" alt="image" src="https://github.com/user-attachments/assets/795b9625-218e-4c87-824b-ee803bed8b99" />

If you click on the Alear body in this folder, you will the Inspector update to show information about this Prefab Asset.

<img alt="image" src="https://github.com/user-attachments/assets/b78ba3e6-0332-4958-90f2-705708fe2ae5" />

If you double click it, you will enter a special view where the background becomes dark blue, and only this prefab is visible. 

Prefabs exist separately from scenes, and we will make a Prefab Asset for Unity-chan that will be the actual costume.

<img alt="image" src="https://github.com/user-attachments/assets/9d795648-fd87-4990-b1ec-e7ee63d65b53" />

To exit this view, click the back arrow `<` in the Hierarchy window.

<img width="293" height="85" alt="image" src="https://github.com/user-attachments/assets/7c9c259b-de71-4a70-a9d9-847efd378271" />

First, we will make a similar folder structure for our Unity-chan costume by mimicking what `Drg0AF` has.

Start by making a new folder under `uBody`. You can right-click in the empty area next to `Drg0AF` and choose Create -> Folder.

<img alt="image" src="https://github.com/user-attachments/assets/fa1cea3e-c221-4b56-a50d-06e2c445c790" />

Name this folder `Unity0AF`.

Then, make a folder named `c000`, and under that, `Prefabs`. Note that you don't need to make a `Model` folder.

The full resulting path for this folder will be `Assets/Share/Addressables/Unit/Model/uBody/Unity0AF/c000/Prefabs`

You hierarchy should look like this now:

<img width="156" height="198" alt="image" src="https://github.com/user-attachments/assets/f0d90fbf-400c-49d6-8bd3-4546c1aa3812" />

If you mistyped a name, you can right-click on a folder and choose Rename to rename it.

#### Creating a prefab by dragging an object

Now, drag in your Unity-chan costume from the Hierarchy window into the Prefabs folder. When asked what you want to make, choose `Original Prefab`. 
<img alt="image" src="https://github.com/user-attachments/assets/334adeb8-ff72-4926-8a8f-bf77d4e33c23" />

Notice that this prefab took the name of the object from the scene.

<img alt="image" src="https://github.com/user-attachments/assets/5a4dc3f8-3080-41a7-8077-8d8ded9f7079" />

Now, right-click on this prefab, and rename this prefab to be `uBody_Unity0AF_c000`. The name may look cut off, but once you press `Enter`, the new name will be reflected in the inspector.

<img width="100" height="101" alt="image" src="https://github.com/user-attachments/assets/2c351c75-ef0a-4791-a975-056b4718a863" />

#### Setting the addressable path
Now, we need to make this prefab something the game can load.

In the upper right corner, of the inspector, there is a box named Addressable. 

<img width="411" height="100" alt="image" src="https://github.com/user-attachments/assets/e1b703f2-f88f-42a7-a467-0ac52c1ec765" />

Check the box. This will give the Prefab Asset a path based on the folder structure we have constructed. 

Next, we will update it to match the expected format for Engage.

Go to the toolbar and find the `Divine Dragon` menu, then choose `Fix Addressable Names Tool`.

<img width="289" height="207" alt="image" src="https://github.com/user-attachments/assets/38efd262-f241-4eb9-aacf-41441007accf" />

Once the window opens, click the button that says `Fix Addressable Names`. 
<img alt="image" src="https://github.com/user-attachments/assets/a3d8f549-9253-48d7-9e92-58f99f484ea1" />

You will see a result that looks like this
<img alt="image" src="https://github.com/user-attachments/assets/790cc658-a5a7-45ee-8663-21b62397214f" />

The Prefab now has the right path.

You can close the `Fix Addressable Names Tool` now.

#### Building the mod

We now need to output the costume as a bundle that Engage can use.

Next, go to the `Divine Dragon` menu again, and choose `Divine Dragon Window`.

<img width="268" height="210" alt="image" src="https://github.com/user-attachments/assets/e93e2e65-4431-4373-b8c2-d904376ca6f5" />

You should see a window that looks like this.

<img width="671" height="543" alt="image" src="https://github.com/user-attachments/assets/748c6bef-419b-41ac-831e-c4e410bb846e" />

Follow the instructions and set an sdcard path. I'll be using Ryujinx.

For the mod path, what is expected here is a folder that holds an Engage mod. You can make a new folder in your `engage/mods` folder called `Unity Chan Costume`. Then click "Browse for mod path" and choose this new folder.

In my case, I have something like this after the above steps:
<img width="671" height="543" alt="image" src="https://github.com/user-attachments/assets/24bc9844-6c14-45a8-83b0-75e39aba8aa5" />

Check the `Open output folder after build` checkbox. And then finally, click the `Build` button.
<img width="558" height="90" alt="image" src="https://github.com/user-attachments/assets/5bd0369c-c874-407f-8de2-0bcab9596feb" />

You will likely see a popup that says you have unsaved scenes. Click `Save and Continue` here. 
<img alt="image" src="https://github.com/user-attachments/assets/3fb1b1ea-04b7-44e7-b757-e3e51fd5b429" />

You should see a funny dialogue after that, showing

<img width="469" height="126" alt="image" src="https://github.com/user-attachments/assets/94508ba0-257a-44ef-a000-665becff6fc4" />

This step may take a while so wait a bit.

Finally, you should see a message showing that the build was successful. 

<img width="671" height="543" alt="image" src="https://github.com/user-attachments/assets/2677a9fa-8ea2-4498-8c36-af12dbff8496" />

Also, a folder showing "Switch" will pop up. 

<img width="328" height="211" alt="image" src="https://github.com/user-attachments/assets/761aaafa-2e0c-4ff5-b357-c45adfc644ba" />

If you keep clicking deeper into the nested folders, eventually, you should see your Unity-chan bundle.

<img width="208" height="184" alt="image" src="https://github.com/user-attachments/assets/f3a86a77-d1fb-4659-a405-b0e31853f336" />

We are done with Unity for now, and now we need to make the XML files to make the costume available in the accessory shop, and the MSBT files to provide descriptions for it.

If you want to use a text editor for the next step, see [this](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Costume-%E2%80%90-Creating-the-needed-MSBT-and-XML-files-(Text-Editor)) tutorial.
If you want to use Astra for the next step, see [this](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90Chan-Costume-%E2%80%90-Creating-the-needed-MSBT-and-XML-files-(Astra)) tutorial.