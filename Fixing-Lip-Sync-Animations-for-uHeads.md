uHeads imported into Unity may not have working lip animations for lip sync. To fix these, you must do a few things.

First, find your animations, these will be named fAnim_cXXX_LipY for uHeads originally from the game. Select all of them and enable the Debug inspector.

<img width="624" height="469" alt="Screenshot 2025-10-08 195609" src="https://github.com/user-attachments/assets/412884af-1636-4faa-8e9c-d01dcffef7b3" />

Set `Additive Reference Pose Clip` to your face's neutral expression, which should be fAnim_cXXX_Normal. Next enable `Has Additive Pose Reference`. Do this for each lip animation. You may disable the Debug inspector after this.

<img width="614" height="781" alt="Screenshot 2025-10-08 200000" src="https://github.com/user-attachments/assets/cbc44bb8-f74f-45c8-bfac-4645bc15461d" />

If you hit the play button and drag your uHead into the scene, you can then open the AnimationController to see if the additive Lip layers work when the weight is increased.

<img width="1143" height="767" alt="Screenshot 2025-10-08 200031" src="https://github.com/user-attachments/assets/d855afa4-5dc4-4841-8813-c3a2c18bb585" />

Click the play button again to stop Unity running. Next, in the Animator window, click on the gear next to the Lip layer and add the Mouth Mask to each. If done correctly, an M should be displayed next to the A on the layer. Do this for each layer. To get the Mouth Mask, you may download this(link when it can be) package and import it to your project.

<img width="1174" height="577" alt="Screenshot 2025-10-08 200213" src="https://github.com/user-attachments/assets/8bc36a0b-8249-4dba-a602-7ecd5181f02e" />

You may test the animations again in Unity to ensure only the mouth moves for each Lip layer if you'd like. Next, build your project and test ingame.

![Recording2025-10-08201116-ezgif com-optimize(1)](https://github.com/user-attachments/assets/02c5b25e-b9af-49e4-b495-937f0034238c)


