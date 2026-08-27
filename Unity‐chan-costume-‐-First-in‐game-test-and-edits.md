#### Expected mod file layout

After building your mod and setting up the MSBT and XML files, this is what should be in your mod's folder.

<img width="398" height="441" alt="image" src="https://github.com/user-attachments/assets/4689a2ef-7ad4-4429-8778-f0894245b9d0" />

You may have some extra files in your data folder, such as `catalog.json` and `catalog.meta`. It's safe to delete those.

Now, you can start Engage and go to the costume shop, and equip the costume!

### Testing your model in Engage

<img alt="" src="https://github.com/user-attachments/assets/9b1aa5df-aef9-4906-bf15-0167fa985fda" />

If your costume is missing from the shop, make sure you set up the Item and and Shop XMLs and they are in the right folders.
If equipping the costume gives you a floating character head, make sure your bundle is in the [expected folder](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-costume-%E2%80%90-First-in%E2%80%90game-test-and-edits#expected-mod-file-layout).

This is a good start! 

But the hood part looks weird, especially on characters with long hair like Alear where the hair passes right through.

For this tutorial, we'll delete the hood part of the `Hoodie`.

Quit Engage for now, and let's return to Blender.

### Continued refinement of the model

#### Deleting the `Hoodie`

Back in Blender, select the Hoodie and enter Edit Mode.

<img alt="image" src="https://github.com/user-attachments/assets/c69536d5-1176-4924-8909-b34f1b512f7e" />

Things are a bit cluttered, so let's temporarily hide everything else.

In the menu, choose to View -> Local View -> Toggle Local View.

<img alt="image" src="https://github.com/user-attachments/assets/4e5f13c7-e041-4ff6-99e5-110921e76519" />

Your viewport should look something like this now:

<img alt="image" src="https://github.com/user-attachments/assets/1e32d56a-ff55-41c8-8be1-cf42c0f82374" />

Now, alt-click on one of the edges in this ring around the neck part of the Hoodie.

<img alt="image" src="https://github.com/user-attachments/assets/43342f1d-0716-4483-b210-d64a1766438e" />

Choose `Vertex -> Rip Vertice`s, then Enter twice.

<img alt="image" src="https://github.com/user-attachments/assets/1326d3ae-59d6-4e8c-abbe-4afde1c86c93" />

Now, select any vertex in the hood, and choose `Select -> Select Linked -> Linked`

<img alt="image" src="https://github.com/user-attachments/assets/29915a4c-70d0-4fdb-a00c-099b4498c992" />

Your selection should look like this:

<img alt="image" src="https://github.com/user-attachments/assets/98f2ceb2-d99a-472f-839a-19bfa9caa481" />

Press the `X` key, and choose `Vertices` to delete these vertices.

<img alt="image" src="https://github.com/user-attachments/assets/f25bc5a8-37b6-4e3a-acfd-eaf09d6a5e67" />

<img alt="image" src="https://github.com/user-attachments/assets/ee8c142d-c34f-44ae-ba0f-27e376f43736" />

Use `View -> Local View -> Toggle Local View` and show everything again.

<img alt="image" src="https://github.com/user-attachments/assets/afd7c23b-d896-4bd2-85b4-63da19fe27ef" />

### Exporting into the Unity project directly

If we export the FBX file directly onto the copy that Unity has in the Asset folder for the project, the Prefab will be automatically updated.

Back in Unity, locate your Unity chan FBX file in the Project view. It should be in the Assets folder where we first put it. Make sure you aren't looking at the prefab.

Right-click on it, and choose `Show in Explorer` for Windows, or `Reveal in Finder` for Mac. This will show where Unity's copy of this FBX is.

### Exporting in Blender

Back in Blender, export your FBX and overwrite the on in the Unity project's Asset folder.

When you open Unity, the model should be updated automatically like so:

<img alt="image" src="https://github.com/user-attachments/assets/f528adff-8751-4157-bbc9-69527680c182" />

You can now build the project again from the `Divine Dragon -> Divine Dragon Window -> Build`

Now, we can check the costume again in Engage.

#### Checking the costume
The costume looks better now!

<img alt="" src="https://github.com/user-attachments/assets/d6df5702-6105-4d2b-9f76-42cc9c002666" />

<img alt="" src="https://github.com/user-attachments/assets/4ed43b79-57cf-4e47-8ad5-703705040607" />

Next, we'll bring in the `stocking` and `boots`. Click [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Costume-%E2%80%90-Continued-refinement) to continue.