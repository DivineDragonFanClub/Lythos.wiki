#### Prefabs and dealing with new mesh pieces

Going back to Unity, open your SampleScene if it isn't currently open. 

Notice that unlike last time where the deleted `Hoodie` was immediately reflected in our model in the scene, this Unity-chan costume does not have our new parts. 

<img alt="image" src="https://github.com/user-attachments/assets/ff5bce88-9ff9-4bb5-89bd-a2c069d476d3" />

However, if we click on the FBX file, the preview shows that indeed the new pieces are present.

<img alt="image" src="https://github.com/user-attachments/assets/fd7d3f8c-f486-4f19-9a3c-2cfd3a3494c5" />

Try dragging that FBX into the scene view.

<img alt="image" src="https://github.com/user-attachments/assets/0f89ec62-2db7-4cf6-85d2-641d983d8959" />

Then click on the red arrow and put it next to your existing Unity-chan costume.

<img alt="image" src="https://github.com/user-attachments/assets/b3ff721e-bf0c-484d-bc83-a747aa0a78d8" />

What's going on?

Twirl open both Unity-chan object meshGP objects.

<img width="294" height="390" alt="image" src="https://github.com/user-attachments/assets/3613430d-b4cc-42ec-b6af-f0d5a5ae5c31" />

From the hierarchy, we can see that the old prefab indeed doesn't have any of the new pieces. This happens because prefabs does not automatically update to include new pieces. 

While it is possible to edit a prefab manually to add in the new pieces, it's often just quicker to remake the prefab entirely. 

Navigate to `Assets/Share/Addressables/Unit/Model/uBody/Unity0AF/c000/Prefabs/uBody_Unity0AF_c000.prefab` in your Project window, and delete the prefab. If it was present in your Scene, you should also delete it there.

We have a new material to edit here as well, the bootes. Apply the textures the same way we covered before.

Then, repeat the prefab creation steps with the fresh FBX file. 

When you're ready, build the model and load up the game.

Here's what we have now!
<img src="https://github.com/user-attachments/assets/b2c32b89-79f8-479c-a44b-bcf954b800c4" />

Now, let's finish off the rest of the costume back in Blender.