This tutorial assumes that you've done at least the [costume creation](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Costume-Tutorial) tutorial. 

The other tutorials in the [series](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Costume-Series) are recommended, but not required. Note that screenshots shown here will include the tail added in [this tutorial](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Spring-Bones-Tutorial).

# What is is an oBody?
This tutorial will cover how to make an `oBody`, which is used on the battle map. 


Previously in the costume tutorial, we defined a `uBody`, which is the model used for a costume in close-ups. 

`oBody` models are lower-detailed versions of the costumes - they have less geometry and lower resolution textures. 

# Starting in Blender
By the end of this section, we'll have something that looks like this in Blender.

### Make a copy of your current project

We will be making some destructive changes to the costume, so you should make a copy of the project. 

Go to `File -> Save as` and name the new Blender file something like `unity chan obody`. 

<img width="217" height="173" alt="image" src="https://github.com/user-attachments/assets/d0512629-6a3b-4f61-bedc-b9702e8c48e2" />

### Decimate modifier

Make sure you're in `Object mode`, and select the `Hoodie`. 

<img alt="image" src="https://github.com/user-attachments/assets/252c3a4e-e3e6-4878-ad71-caa57133c103" />

Go to the modifier tab, and add the modifier called `Decimate`

<img alt="image" src="https://github.com/user-attachments/assets/d8bcbafb-9e68-4404-907d-86b09bb9d37b" />

Use `/` to focus on the Hoodie, press and hold Z, and select and release on wireframe mode.

<img alt="image" src="https://github.com/user-attachments/assets/5dc6a715-f7f0-485e-9621-2bc651f97db9" />

Now, try lowering the `Ratio` for the `Decimate` modifier. Scroll down a bit so you can see the `Face Count` at the bottom of the modifier.

<img alt="image" src="https://github.com/user-attachments/assets/1ef5c59e-00d6-4e80-a27b-56e01eccbaa3" />

<img alt="image" src="https://github.com/user-attachments/assets/36ad16b5-dccb-4b0e-a263-035da6654f8b" />

Notice how lower the number, the fewer edges there are in the wireframe.

Press and hold Z, and switch back to `Material Preview`.

We will try to find the lowest face count that doesn't break the shape of the Hoodie.

For example, 0 is clearly too low.

<img alt="image" src="https://github.com/user-attachments/assets/aea3c3fe-9e67-4b12-bbe7-839d46937cb7" />

For me, I decided on around `0.0345`. Face count is `580` - a considerable reduction from `9000`.

<img alt="image" src="https://github.com/user-attachments/assets/dfa4aec3-0348-48b1-bb89-a95a73720a9a" />

Note that the zipper is slightly detached from the Hoodie now. This will likely not be visible at normal map distances, so it's fine to leave it.

### Renaming the material
`oBodies` use a different shader than `uBodies`. So, let's rename the materials so they won't collide in Unity.

Going to the material tab, 

<img width="429" height="348" alt="image" src="https://github.com/user-attachments/assets/83692ae4-1c7c-434e-9c31-b2316346ce56" />

Rename the Hoodie and HoodieZip materials to have an _oBody ending.

<img width="430" height="221" alt="image" src="https://github.com/user-attachments/assets/32371410-2e44-4d60-8fa6-9e6bdcb35694" />

<img width="428" height="188" alt="image" src="https://github.com/user-attachments/assets/d2cf3947-7b82-4f78-b651-0d7c15053e9d" />

### Decimating the other parts of the costume

Now, we will continue decimating the other parts of the costume, and renaming their materials.

Also, we can delete `ShadowMesh` as `oBodies` don't need that.
<img width="368" height="167" alt="image" src="https://github.com/user-attachments/assets/1cad9cf4-4403-4c5c-86c3-eb41bd063596" />

You can also delete the `Shorts` since `oBodies` are never viewed from a low angle.

After adding the `Decimate` modifier and tweaking their values, I got something like this.

<img alt="image" src="https://github.com/user-attachments/assets/3d3ee4ad-5903-4371-935d-ac7f3a25daa5" />

If you named your objects the same and kept the same meshes as I did throughout the tutorial series, you can refer to this settings for `Decimate` on each mesh object. Feel free to choose your own values.

`Arm Wrap`: `0.15`
`Bootes`: `0.01`
`Choker`: `0.1`
`Leg Brace`: `0.02`
`Shirt`: `0.05`
`Stockings`: `0.05`
`Straps`: `0.05`
`Tale`: `0.05`
`uBody_Base0AF_c000_Skin`: `0.15`





