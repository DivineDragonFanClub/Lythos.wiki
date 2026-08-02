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








