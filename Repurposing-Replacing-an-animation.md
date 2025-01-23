1. [AssetStudio] Export Model with Animations you want to repurpose.Asset Studio does not let you create an FBX without a model. What I do is I create a directory with the bundles that I intend to use (model, and animations), and then have asset studio open that directory.
![unnamed](https://github.com/user-attachments/assets/739bebe5-7f70-4b15-89f1-3447c6dd9f92)

Select Animations:


2. [Unity] Import the FBX from Asset Studio, along with the .anim file from Asset Ripper.
Your FBX (asset studio) Rig settings can/should be set to:
Animation Type: Generic
Avatar Definition: Create from this Model
Root Node: None
Skin weights: Standard(4 Bones)
Optimize Game Objects: unchecked.

For Animation settings:
Import Constraints: Doesn’t Matter (I think this can be safely set to false)
Import Animations: True
Resample Curves: True
Anim Compression: Optimal (this can probably be anything)
Rot. Error: 0.5
Pos Error: 0.5
Scale Error: 0.5
Under the animation Root Motion Node: I have it set to <Root Transform> but this may also not be needed.


3. [Unity] Duplicate (Ctrl+D) your animation to separate it from the fbx/model.


4. [Text Editor] Open your animation in a text editor. Replace all instances of “ModelName/c_trans” with “c_trans”.


5. [Unity] Attach animation to another Engage Body Model that has c_trans set up properly. Add Animation Component array/animation field. Animator Component is probably optional.


6. [Unity] Using Unity’s FBX Exporter Package (install if not already installed), select your game object and navigate to GameObject > Export To FBX...


7. [Unity] Set Include to be Animation Only.

8. [Unity] With your new fbx, set scale from 1.0 -> 0.01, move fbx to appropriate location in Addressables, and mark as Addressable (delete “Assets/Share/Addressables” from the start. And the file type, “.fbx”,  at the end). Build with Divine Dragon Builder.




9. [UABEA] Using UABEA, open up your bundle, edit your animation clip data, scroll all the way to the bottom, and then copy over animation clip events from a source bundle animation.



10. Move files to expected place in Data folder. (Currently only replacement of anims works).
