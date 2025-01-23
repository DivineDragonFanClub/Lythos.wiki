This page will show how to grab an animation from source, and bring it to unity, where you can substitute an animation, for example, replacing a lance animation with a bow animation.

## 1. [AssetStudio] Export Model with Animations you want to repurpose.
Asset Studio does not let you create an FBX without a model. What I do is I create a directory with the bundles that I intend to use (model, and animations), and then have asset studio open that directory.
![unnamed](https://github.com/user-attachments/assets/739bebe5-7f70-4b15-89f1-3447c6dd9f92)
![unnamed](https://github.com/user-attachments/assets/eadd377c-aad7-4592-a819-168a2d897752)

Select Animations:

![unnamed](https://github.com/user-attachments/assets/adbd295b-c242-4e7a-abc8-dc485347371b)


## 2. [Unity] Import the FBX from Asset Studio, along with the .anim file from Asset Ripper.
Your FBX (asset studio) Rig settings can/should be set to:
Animation Type: Generic
Avatar Definition: Create from this Model
Root Node: None
Skin weights: Standard(4 Bones)
Optimize Game Objects: unchecked.

![unnamed](https://github.com/user-attachments/assets/1fdf03db-0e9f-45df-bc86-2053cfcd8fd7)

For Animation settings:
Import Constraints: Doesn’t Matter (I think this can be safely set to false)
Import Animations: True
Resample Curves: True
Anim Compression: Optimal (this can probably be anything)
Rot. Error: 0.5
Pos Error: 0.5
Scale Error: 0.5
Under the animation Root Motion Node: I have it set to "\<Root Transform\>" but this may also not be needed.

![unnamed-1](https://github.com/user-attachments/assets/2d721522-e8bc-4f77-84e6-94ad59b20483)


## 3. [Unity] Duplicate (Ctrl+D) your animation to separate it from the fbx/model.

![unnamed](https://github.com/user-attachments/assets/87dfd85d-61b4-41f0-8557-1547575ee3c2)


## 4. [Text Editor] Open your animation in a text editor.

Replace all instances of “ModelName/c_trans” with “c_trans”.

![unnamed-1](https://github.com/user-attachments/assets/ca843343-bc7b-4002-ac34-84b5096f698c)

## 5. [Unity] Attach animation to another Engage Body Model with Skeleton/Rigging

Add Animation Component array/animation field. Animator Component is probably optional.

![unnamed](https://github.com/user-attachments/assets/26c9851b-0dcc-4d3e-b0b7-665109a4ad8e)


## 6. [Unity] Unity’s FBX Exporter Package (install if not already installed)
![unnamed-1](https://github.com/user-attachments/assets/9063be9c-b7e2-45f9-94a2-fb110d948773)

Select your game object and navigate to GameObject > Export To FBX...
Set Include to be Animation Only.

![unnamed-1](https://github.com/user-attachments/assets/29040585-84eb-4476-baec-ca2fab56fa49)

## 7. [Unity] Update FBX

With your new fbx, set scale from 1.0 -> 0.01, move fbx to appropriate location in Addressables, and mark as Addressable (delete “Assets/Share/Addressables” from the start. And the file type, “.fbx”,  at the end). Build with Divine Dragon Builder.

![unnamed](https://github.com/user-attachments/assets/01223a06-d0a1-4da9-be42-c244db48a4f5)


## 9. [UABEA] Populate Animation Clip Events

Using UABEA, open up your bundle, edit your animation clip data, scroll all the way to the bottom, and then copy over animation clip events from a source bundle animation.

![unnamed-1](https://github.com/user-attachments/assets/786d23c9-35bb-4998-945b-f4e865f11e4b)


Move files to expected place in Data folder. (Currently only replacement of anims works).
