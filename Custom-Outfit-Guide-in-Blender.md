This guide covers how to set up a custom model in Blender to later be imported into Unity, then Fire Emblem Engage. This example is using Blender version 3.5, but any version afterwards should be able to follow these same steps. In this example, I will be importing Saber's outfit from Honkai: Star Rail (which is based on her outfit in Fate/Stay Night).

Here's a [video on Blender rigging using Saber's Honkai Star Rail outfit](https://www.youtube.com/watch?v=ieQQiGvTsl0). Model setups are of course going to be different depending on the game they came from, but this is one method to go about the process and what the guide below will cover.

> [!IMPORTANT]
> Having basic knowledge on how Blender works is recommended. I'll list instructions along with key press combinations, but this guide is written assuming you know how these work.

## Obtaining a Base Game Model
First, download [AssetStudio](https://github.com/perfare/assetstudio). Then set the Unity version to 2020.3.18f1.
<br/><br/>
<img width="931" height="525" alt="Screenshot 2026-04-17 153603" src="https://github.com/user-attachments/assets/06f5a5e9-aae0-4308-a320-2549b9d3d7f8" />
Drop in the reference model you want to use. Zephia's body is easiest to work with when it comes to female outfits (uBody_Msn0DF_c553).
<br/><br/>
Select the check mark for uBody_Msn0DF_c553, then select "Model" -> Export selected objects (merge)
<img width="943" height="532" alt="Screenshot 2026-04-21 150546" src="https://github.com/user-attachments/assets/dd9fb038-9b0c-4938-a6ef-df1c1db41093" />
<br/><br/>

## Setting up the Custom Model
1) Import the custom model and a base game model
<img width="1060" height="560" alt="Screenshot 2026-04-21 110912" src="https://github.com/user-attachments/assets/f080bf56-76a3-41ed-88ce-b18323ec982a" />
<br/><br/>

2) Scale the custom model's size to it's about the same size as the base model. You can click the model's container in Object Mode, then press the `S` key in a blank area and move the mouse to scale it. You can alternatively press `S` followed by `X`, `Y`, or `Z` to scale it on a certain axis. 
> [!IMPORTANT]
> Make sure the bones are scaling as well.
<img width="1060" height="560" alt="Screenshot 2026-04-21 111912" src="https://github.com/user-attachments/assets/fcbf5204-be2f-41f4-b967-9dac5f005b14" />
<br/><br/>

3) Next, `Shift+Click` this eyeball icon on the Empty named "uBody_Msn0DF_c553 (merge)" circled in red. It'll hide Zephia's model and Armature for a short bit so it makes the hands and neck deleting part of the custom model easier to see. Also hide the custom model's Armature circled in yellow, but don't shift click it as we still want to see the custom model.
<img width="1060" height="560" alt="Screenshot 2026-04-21 112048" src="https://github.com/user-attachments/assets/9330d64d-d378-46eb-8db3-f8973cdeed77" />
<br/><br/>

4) Next, select the custom model, then press Edit Mode. Whenever you want to make edits directly to a model, Edit Mode is the way to go. The model, however, must always be selected in Object Mode before you go into Edit Mode.
<img width="1060" height="560" alt="Screenshot 2026-04-21 112455" src="https://github.com/user-attachments/assets/84b178c8-7071-4d33-9b7b-4033a519ed1a" />
<br/><br/>

5) Upon going into edit mode, the whole model should become orange like this (since every vertex is highlighted). If it's not, then press `A` in a blank space to highlight the whole mode. Then press `P` in a blank space and choose either "By Material" or "By Loose Parts" depending on the model you're working with. This will split the model down further into a lot of different pieces. Go into Object mode after that, and you can delete the body parts (head, hands, hair).

> [!IMPORTANT]
> If you want to import custom hair or accessories into Engage later, it's recommended to keep a backup of your Blender project before you delete these parts. That way, you can access them quickly when you get to that point.
<img width="1060" height="560" alt="Screenshot 2026-04-21 142741" src="https://github.com/user-attachments/assets/7b913eb7-fcb3-49af-9363-33ec5458d35b" />
<br/><br/>
This is after I've deleted the hand and neck vertices. We only want the outfit to be here.
<img width="1060" height="560" alt="Screenshot 2026-04-21 142823" src="https://github.com/user-attachments/assets/e2e11236-e9ca-4bf3-ae48-215fd5df5092" />


> [!NOTE]
> If you select an object and you only want to delete certain parts of it, you can go into edit mode and select the wireframe circle icon on the top right. Go into edit mode and drag the mouse over the vertices you want to delete, then press the `Delete` key on your computer. 
>
> You can also use the L key to select parts of the mesh that are linked.
> See details about the [Select Linked](https://docs.blender.org/manual/en/latest/modeling/meshes/selecting/linked.html) feature in the Blender docs.
> <img width="1280" height="600" alt="Screenshot 2026-04-21 113423" src="https://github.com/user-attachments/assets/bb7c82e7-5432-4b0c-94ee-ac307865a1d0" />
<br/><br/>

6) Next go back to Object Mode. Select the top most object in the Armature. Then, `Shift+Click` the bottom most object in the Armature. This will select all of the objects in between. Then in a blank space, `Cntrl+J` to join all the objects back together.
<img width="1060" height="560" alt="Screenshot 2026-04-21 113729" src="https://github.com/user-attachments/assets/79cf47a6-0401-4fb1-a117-c8badab0ddea" />
<br/><br/>

## Working with Bones
7) Next, we are going to delete unnecessary bones that the custom model no longer needs. Make the custom model's Armature visible again (In my example, "Saber_arm") and make the object "Msn0DF_c553_Skin" of the original model visible. Just these two. After that, select the bones of the custom model, then go into Pose mode.
<img width="1060" height="560" alt="Screenshot 2026-04-21 113948" src="https://github.com/user-attachments/assets/53bba2db-da85-4203-b6ed-2a81e1ce5f84" />
<br/><br/>
You can see that when I rotate the head bone (named 頭) with the `R` key in Pose Mode, the outfit is not affected in any way. This means we can delete all these associated bones.
<img width="1060" height="560" alt="Screenshot 2026-04-21 114332" src="https://github.com/user-attachments/assets/2288c2bf-80e5-41e4-af38-e82a7ec95673" />
<br/><br/>
In Edit mode, select all the bones contained within the unnecessary bone (頭 in my case) and delete them.
<img width="1060" height="560" alt="Screenshot 2026-04-21 114347" src="https://github.com/user-attachments/assets/00c6ecc8-567b-4aa5-a578-9b127ef1a01f" />
<br/><br/>
If you go into Pose mode and move the main bone of the model around (全ての親, in my case), the whole model should move and no part should be left behind.
<img width="1060" height="560" alt="Screenshot 2026-04-21 114358" src="https://github.com/user-attachments/assets/103c717b-b6ac-4ccb-8c97-3d14cfaacd3d" />
<br/><br/>
Delete as many unnecessary bones as you can. This can help prevent distortions when you work with character hair later.
<br/><br/>

8) Next, is the part where we line up the limbs. In Pose Mode, we need to rotate and move around the custom model's bones so it aligns with the base model. A tip: You can click the red X, green Y, and blue Z circles in the top right corner to change viewing easily. It also helps rotations stick only to one axis. I'm rotating "腕.L" in this scene using the `R` key. 
<img width="1060" height="560" alt="Screenshot 2026-04-21 115029" src="https://github.com/user-attachments/assets/f289f529-75c0-4878-b8c7-dcc1abbe7857" />

> [!NOTE]
> If you wish to constrain your rotations without changing your viewport alignment, first use the `R` key to start rotating, then use the `X`, `Y`, or `Z` key to start constraining on that axis. 
> 
> See the [Axis Locking](https://docs.blender.org/manual/en/latest/scene_layout/object/editing/transform/control/axis_locking.html) section in the Blender manual for details.

<br/><br/>
You can use the `S` key to scale individual bones. All the bones that are parented to them will change size as well. This is useful if the arms of the custom mode are too long or short. Scaling the shoulder or first arm bone will proportionally change the size of the whole arm. Make sure everything is lined up from the top as well. (The character's left arm is aligned, while the character's right arm is not yet)
<img width="1060" height="560" alt="Screenshot 2026-04-21 115545" src="https://github.com/user-attachments/assets/86bd1b35-d621-4147-aa9a-6adf5673cd4c" />
<br/><br/>

> [!NOTE]
> Don't worry about covering all the skin. As long as the custom model is close enough to the base body, then it's good for now.<br/>
> <img width="1060" height="560" alt="Screenshot 2026-04-21 115905" src="https://github.com/user-attachments/assets/85761324-5408-41a0-8c3d-a0ce03981144" />
<br/><br/>

9) Now for the neck. In Pose mode, find the bone of the custom model's neck and adjust the size so the shirt wraps around the neck like this. Select the bone and scale it using the `S` key followed by the `X` or `Y` key.
<img width="1060" height="560" alt="Screenshot 2026-04-21 142016" src="https://github.com/user-attachments/assets/a65a41af-5acc-4068-9672-fbde07a6110e" />
<br/><br/>

## Working with the Armatures, then Merging Them
10) Now we can move onto the next part where we save the pose changes we made to the model. Go into Object mode and select the outfit. Then in blue wrench tab, click "⌄" icon and select Apply.
<img width="1060" height="560" alt="Screenshot 2026-04-21 120531" src="https://github.com/user-attachments/assets/baad1edd-1861-4c2a-a4f5-c260bd10dc72" />
<br/><br/>
Then, select Add modifier and add an Armature.
<img width="1060" height="560" alt="Screenshot 2026-04-21 120543" src="https://github.com/user-attachments/assets/9b97f7d9-0b67-4bd0-88b2-3209049bef25" />
<br/><br/>
Then set the custom model's Armature name ("Saber_arm", in my case)
<img width="1060" height="560" alt="Screenshot 2026-04-21 120552" src="https://github.com/user-attachments/assets/2133849b-1b8c-4877-92f1-a5674ec0595f" />
<br/><br/>
The custom outfit should become distorted after this. In this outfit's case, it's in a a Y-pose. This is intended.
<img width="1060" height="560" alt="Screenshot 2026-04-21 120559" src="https://github.com/user-attachments/assets/edb119c0-d298-4afc-b18d-0123d1498795" />
<br/><br/>
Select the Armature and go into Pose Mode. Then, select "Pose" (as highlighted in blue) -> "Apply" -> "Apply Pose as Rest Pose". This should revert the model back to the pose you set it to be.
<img width="1060" height="560" alt="Screenshot 2026-04-21 120911" src="https://github.com/user-attachments/assets/7ab73501-6179-4b3a-aff0-743678649ecd" />
<br/><br/>

> [!NOTE]
> The whole reason we did step 10, as I said earlier, is to "save the pose changes". It basically saves the rigging state we made to the Armature and allows us to transfer this pose to other Armatures.
<br/><br/>

11) Now, for the next step. In Object Mode, within "uBody_Msn0DF_c553 (merge)", delete all Empties that end with "_piv". We don't need those. Be certain you don't delete anything else since the other Empties are important. 
<img width="309" height="455" alt="Screenshot 2026-04-21 121418" src="https://github.com/user-attachments/assets/ec5fcc92-3818-4659-bc54-22223ce10510" />
<br/><br/>

12) After that, we parent the custom model to the "meshGP" Empty. Make sure "meshGP" is visible. Click the custom model, then `Cntrl+click` "meshGP", then in a blank space, press the `P` key then choose "Object (Keep Transform)"
<img width="1060" height="560" alt="Screenshot 2026-04-21 121721" src="https://github.com/user-attachments/assets/bdac3012-6f02-4fe5-835c-3bc7a9beae90" />
<br/><br/>

13) Do the parenting thing again but this time for "Msn0DF_C553_Skin". You can delete the "Msn0DF_C553_Dress" and "ShadowMesh_Dress" objects now.
<img width="1060" height="560" alt="Screenshot 2026-04-21 121824" src="https://github.com/user-attachments/assets/ce0788e0-4819-47ce-8c95-1f7c8ee2e50a" />
<br/><br/>

14) Next we merge the armatures. Select custom Armature, then `Cntrl+click` the Engage model's Armature (uBody_Msn0DF_c553), then in a blank space, `Cntrl+J` to join them.
<img width="1060" height="560" alt="Screenshot 2026-04-21 122125" src="https://github.com/user-attachments/assets/112cae7d-677c-4535-b314-efc6392e7e5f" />
<br/><br/>
It should look similar to this now. You can delete any Empties outside of "uBody_Msn0DF_c553 (merge)". In my case, I'll delete the Empty named "Saber" right above it.
<img width="1060" height="560" alt="Screenshot 2026-04-21 122221" src="https://github.com/user-attachments/assets/eec7e499-9822-4e16-9acd-68e7632bb3dd" />
<br/><br/>

15) Since we merged armatures, this field for the custom model has become blank. We need to reassign it to the new armature: "uBody_Msn0DF_c553". 
<img width="1060" height="560" alt="Screenshot 2026-04-21 122421" src="https://github.com/user-attachments/assets/280ab3d3-d87a-4a01-ae22-aa019c59009f" />
<br/><br/>
When you drop down the green stick figure also named "uBody_Msn0DF_c553", you should see the main bones of both of the armatures here. Of course, "全ての親" will have a different name depending on the custom model you're working with.
<img width="1060" height="560" alt="Screenshot 2026-04-21 122538" src="https://github.com/user-attachments/assets/8bf869ea-43c8-45db-a965-2997d229492f" />
<br/><br/>

16) In Pose Mode, move around different bones of the custom model to find the primary bone of the armature (the one that moves the entire model around). In my example, I found that "グルーブ" to be that bone. Go into edit mode and parent that primary bone to "c_trans" as seen here in the green bone menu. We're going to do this for more bones later, but only do this one right now. 
<img width="1060" height="560" alt="Screenshot 2026-04-21 122923" src="https://github.com/user-attachments/assets/0cfa75bf-56e0-47ed-89ee-dcbc2412df77" />
<br/><br/>
Delete any unnecessary bones once again in Edit Mode (if there are any).
<img width="1060" height="560" alt="Screenshot 2026-04-21 123101" src="https://github.com/user-attachments/assets/666e218d-061d-4d96-aabd-077914b853c7" />
<br/><br/>
Go into Pose Mode once more and move the "c_trans" bone around. Both models should be moving together now.
<img width="1060" height="560" alt="Screenshot 2026-04-21 123214" src="https://github.com/user-attachments/assets/898ad336-fffb-467c-a300-6800bbca0eb3" />
<br/><br/>

## Rigging properties
> [!IMPORTANT]
> - There are two methods (that I know of) to transfer an Engage model's rigging properties to a custom model. This guide will cover both methods: Weight Paint Transferring and Bone Parenting. <br/><br/> 
> - Bone Parenting provides greater precision and accuracy as it preserves the custom model's bones, but it takes a longer time to complete and requires a bit of patience. I personally prefer this method when working with dresses and kimonos, but what you do is your choice. This will be covered in step 17A.<br/><br/> 
> - Weight Paint Transfer provides slightly less precision and accuracy for complex parts, but can be very helpful when working with very similar parts such as legs. This will be covered in step 17B.<br/><br/> 
> - You can follow a mix of both step 17A and step 17B. In my Saber outfit here, I separate the mesh into different pieces with "Separate By Material" like we did earlier, and merge the different pieces together into two objects based on the steps I wanted to apply to them. As you can see here, I decided to do the Weight Paint Transferring method for the pants and shoes while also following the Bone Parenting for the dress and arms.
<img width="1060" height="560" alt="Screenshot 2026-04-21 124943" src="https://github.com/user-attachments/assets/e8e13fc4-ca9c-4c92-99e8-948af5ffd027" />
<br/><br/>

17A) Using the Bone Parenting method, this is the part where we compare bone similarities. I'm going to showcase a different custom model in this step since that model's bones are in English.

I'm going to start with this left leg as an example. Here in Pose Mode, I'm rotating "l_leg1_jnt" (which belongs to the base game's model). We're going to need to find the equivalent of it in the custom game's model.
<img width="1060" height="560" alt="image" src="https://github.com/user-attachments/assets/e5f7560f-ee4c-4359-94d1-b6fb18003c42" />
<br/><br/>
That happens to be "Bip001 L Thigh"
<img width="1060" height="560" alt="image" src="https://github.com/user-attachments/assets/de025116-e59f-41a5-9401-d67772a6a250" />
<br/><br/>
Once we find a matching pair, we go to Edit Mode and parent the custom bone to the original bone. In this case, "Bip001 L Thigh" is parented to "l_leg1_jnt"
<img width="1060" height="560" alt="image" src="https://github.com/user-attachments/assets/972bae1d-7f1f-43ab-82c6-3480c98cf66a" />
<br/><br/>
> [!NOTE]
> - Let me explain each of the three pictures a bit more. <br/><br/>
> - First in Pose Mode, I moved around a base game leg bone, "l_leg1_jnt". The custom model didn't move with it because they weren't related. To solve this, we trial and error around with the custom mode's bones to find a bone which moves similar to it. <br/><br/>
> - Second, I found that rotating "Bip001 L Thigh" produced similar movements. Because they were both similar, they can be paired via parenting. <br/><br/>
> - Third, in Edit Mode, I set the parent of "Bip001 L Thigh" to be "l_leg1_jnt". Then if you go back to pose mode afterwards and rotate "l_leg1_jnt", they should both move together. <br/>
<img width="1060" height="560" alt="image" src="https://github.com/user-attachments/assets/286e0ee3-4b70-4e5d-8529-12c873572488" />
<br/><br/>
Now we need to do that for "l_leg2_jnt", "l_leg3_jnt", and "l_leg4_jnt" respectively. You can see where we're going with this. "Bip001 L Calf" moves similarly to "l_leg2_jnt" in Pose Mode, for example, so we parent "Bip001 L Calf" to "l_leg2_jnt" in Edit Mode. Some of the bones you can see with just the names themselves if they are in English (ex: "Bip001Spine1" is parented to "c_spine1_jnt"). 
<br/><br/>
Here's what I parented for the left leg in this side example. <br/> 
Bip001 L Thigh -> l_leg1_jnt <br/> 
Bip001 L Calf -> l_leg2_jnt <br/> 
Bip001 L Foot -> l_leg3_jnt <br/> 
Bip001 L Toe0 ->  l_leg4_jnt <br/> 
<br/>

> [!NOTE]
> - If you rely only on method 17A, you'll have to do this for almost every important bone that the base model has (legs, arms, neck, spines, and so on).<br/>
> - Go to 15:48 of my [Outfit Guide for FE Engage (Advanced)](https://www.youtube.com/watch?v=ieQQiGvTsl0) guide if you want to see what I do for Saber's dress.
<br/><br/>

17B) Using Weight Paint Transferring is where we simply transfer the weights from the base model to the custom model. In Object mode, select the mesh you want to transfer weights to. Go to the upside down green triangle icon in the bottom right menu and under the Vertex Groups tab, select "Delete All Groups".
<img width="1060" height="560" alt="Screenshot 2026-04-21 125125" src="https://github.com/user-attachments/assets/9947f651-0227-4a65-becd-1942b628fa16" />
<br/><br/>
Deselect the custom mesh. First, select the base game's model (make sure it's visible first). Then, `Cntrl+click` the custom mesh that no longer has any vertex groups. While they are both selected, go into Weight Paint Mode.
<img width="1060" height="560" alt="Screenshot 2026-04-21 125812" src="https://github.com/user-attachments/assets/dd3f95a5-037d-4cd1-91b2-f979f3c21465" />
<br/><br/>
Select "Weights" -> "Transfer Weights"
<img width="1060" height="560" alt="Screenshot 2026-04-21 130304" src="https://github.com/user-attachments/assets/5025829f-c06a-4c60-a1c1-a94ae7b4ffb4" />
<br/><br/>
In the tab in the bottom left, set the parameter of "Source Layers S..." to "By Name".
<img width="1060" height="560" alt="Screenshot 2026-04-21 130422" src="https://github.com/user-attachments/assets/4cd8a865-1149-4dd5-bc95-2d323e55cf0e" />
<br/><br/>
If you move "l_leg1_jnt" in Pose Mode now, both the custom and base legs should move together.
<br/><br/>

## Deleting Excess Body Vertices
18) Now that all bones are parented and weights are transferred, we need to delete certain vertices of the base body so it no longer clips through the outfit. First, select the base body and go into Edit Mode.
<img width="1060" height="560" alt="Screenshot 2026-04-21 130858" src="https://github.com/user-attachments/assets/1025c108-e6bd-41f6-950a-a9fc42e04e1b" />
<br/><br/>

19) Select the vertices you think might clip or will be unnecessary to see by dragging the mouse over them and delete them. Going into wireframe view makes selecting a bit easier, but you don't need to.
<img width="1060" height="560" alt="Screenshot 2026-04-21 131513" src="https://github.com/user-attachments/assets/dda37778-ab44-4fac-bc19-1157a6ef6180" />
<br/><br/>
You can also move individual vertices as well. Select them, then press the `G` key to move them.
<img width="1060" height="560" alt="Screenshot 2026-04-21 131759" src="https://github.com/user-attachments/assets/8fe09620-ead4-4abc-ba29-34989c466525" />
<img width="1060" height="560" alt="Screenshot 2026-04-21 131809" src="https://github.com/user-attachments/assets/25850663-0712-498b-bfbe-c827e7a6a318" />
<br/><br/>
Keep going until you're satisfied with the appearance. This is almost always what the outfit will look like in game.
<img width="1060" height="560" alt="Screenshot 2026-04-21 131949" src="https://github.com/user-attachments/assets/d1712a80-cc99-473f-a9c9-32348f6f46b3" />
<br/><br/>

## Resizing and Vertex Painting
> [!NOTE]
> Be sure to do steps 20 and 21 for every custom mesh you have. This does not need to be done for base game meshes.

20) This part is necessary for outlines to appear on the custom model in game. In Object Mode, select your custom model. In a blank space, press `Cntrl+A` and select "All Transformations".
<img width="1060" height="560" alt="Screenshot 2026-04-21 132442" src="https://github.com/user-attachments/assets/1f001a22-a224-48a5-b7f5-67e46393015d" />
<br/><br/>
You can see here that the location and rotation values were set to 0 and the scale values were set to 1.
<img width="307" height="473" alt="Screenshot 2026-04-21 132641" src="https://github.com/user-attachments/assets/f95d2170-5941-4cde-9389-2349f7ea8d45" />
<br/><br/>
Set each of the scale values to 100. This will greatly enlarge the model, but it's part of the process.
<img width="1060" height="560" alt="Screenshot 2026-04-21 132832" src="https://github.com/user-attachments/assets/54fe1058-5515-45e3-9de8-a6c126f5cfbc" />
<br/><br/>
Once again, in a blank space, press `Cntrl+A` and select "All Transformations" again.
<img width="1060" height="560" alt="Screenshot 2026-04-21 132925" src="https://github.com/user-attachments/assets/98e30809-b582-432d-9b47-2eb65306a2d7" />
<br/><br/>
Then, set each of the scale values to `0.01`. This is the scale value needed by models for outlines to appear (I have no idea why this value, but it is what it is). 
<br/>If you prefer to keep your model at scale 1.00 in Blender, an alternate approach is to remember to set the export scale to `0.01` at the FBX exporting step - the downside to this approach is needing to remember to set it every time.
<img width="1060" height="560" alt="Screenshot 2026-04-21 133046" src="https://github.com/user-attachments/assets/29779efe-2e42-4cb7-982e-ab3b22318eef" />
<br/><br/>
Now it's back in place.
<img width="1060" height="560" alt="Screenshot 2026-04-21 133222" src="https://github.com/user-attachments/assets/8fd55880-c62a-490d-ad6e-817438d00418" />
<br/><br/>

21) Next, select the white circle icon on the top right, then go into Vertex Paint Mode. The textures will disappear, but this is part of the process.
<img width="1280" height="600" alt="Screenshot 2026-04-21 133644" src="https://github.com/user-attachments/assets/0ec16eb3-8681-4eab-a720-f927203b0c5e" />
<br/><br/>
Select the white rectangle next to the black rectangle, and set the RGB values to this.
<img width="669" height="615" alt="Screenshot 2026-04-21 133826" src="https://github.com/user-attachments/assets/544ca839-83cd-4540-bc3e-7e1a013f0392" />
<br/><br/>
Now you can begin painting the mesh to be red. I like to set the paint brush radius to be massive like this so it's easy to paint the whole mesh.
<img width="1060" height="560" alt="Screenshot 2026-04-21 134012" src="https://github.com/user-attachments/assets/aa136603-0a30-43f9-812a-c19d107de5a7" />
<br/><br/>
Now the whole mesh is painted! I'll have to go back to Object Mode and repeat steps 20 and 21 for my other mesh as well so the legs can have an outline.
<img width="1060" height="560" alt="Screenshot 2026-04-21 134159" src="https://github.com/user-attachments/assets/e60c4747-f892-418d-a9a0-64a18b702be9" />
<br/><br/>

22) Alright, we're done with the Blender side of things! Congratulations! We can export the project as an FBX. These are the export settings I'm using.
<img width="1060" height="560" alt="Screenshot 2026-04-21 134328" src="https://github.com/user-attachments/assets/e265fe53-863d-4cab-a4a0-93361c1001f5" />
<img width="850" height="467" alt="Screenshot 2026-04-21 134416" src="https://github.com/user-attachments/assets/e959bfc4-3f4c-4123-b61b-d86afc8335f1" />
<img width="213" height="490" alt="Screenshot 2026-04-21 134531" src="https://github.com/user-attachments/assets/503f6c79-28f8-4bc0-bf99-657e2716e5d7" />
<br/><br/>

## Unity Side of the Project
> [!Note]
> - Follow this guide here for how to get the model into the game: [Custom models (Unity)](https://github.com/DivineDragonFanClub/Lythos/wiki/Custom-models-(Unity)). <br/><br/>
> - Follow this guide for setting up Spring Bones so you model can have physics in game [Spring bones](https://github.com/Raytwo/Cobalt/wiki/Spring-bones) (optional). <br/><br/>
> - Follow this guide for setting up collision with Spring Bones: [Spring Bone Colliders](https://github.com/DivineDragonFanClub/Lythos/wiki/Spring-Bone-Colliders) (optional). <br/><br/>
> - You can also go to 15:48 of my [Outfit Guide for FE Engage (Advanced) guide](https://www.youtube.com/watch?v=ieQQiGvTsl0) for a complementary resource (do not rely solely on it as, for some reason, my screen recording program doesn't display certain Unity menus). <br/><br/>

Finished outfit in game:
<img width="1060" height="560" alt="Screenshot 2026-04-21 151754" src="https://github.com/user-attachments/assets/4fe0dab4-546c-4426-b21c-2abf7dd72daa" />
<br/><br/>

Here's one tip that the "Custom models (Unity)" guide doesn't cover:

Enable "Update When Offscreen" so your model doesn't disappear during certain situations (such as Engage Attacks, Somniel dining, and photo mode).
<img width="773" height="546" alt="Screenshot 2026-04-21 135648" src="https://github.com/user-attachments/assets/0a963fd0-e16a-4a19-bcde-9f5901822f51" />