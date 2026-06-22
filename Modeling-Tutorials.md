## General Blender Stuff (nav, sidebar, import export)
Not sure how much we can cover here.

## the multi (but really, all about materials)
I think a lot of this can be seem better through demonstration. Show how the different channels work and they they're needed.

Perhaps a Unity game can be built with a sample model, which uses the sample shader, and then buttons to click to show what happens when multi/normal/albedo/gradients is added or removed. 

More ambitiously, this could be a mod. character studio mode, which just right to a costume loading?

## how to make a multi
gimp i guess?

## fitting a costume
### Sample file to follow along:
1. Base body.
2. A costume that vaguely has the same shape.

### Steps
1. Explain how costumes work in the game. Broadly, we can use the same body and the game will scale it up to match the proportions of the character.
2. Show how the current costume doesn't really fit yet.
3. Needed techniques might include: separating pieces out, moving them, rescaling them. 
4. Helpful tools - proportional scale, L to select linked. P to separate. 
5. Get the fit looking good overall.

Next video: Bones.

## bones and weights and how to steal them
Sample file to follow along:
1. Pre-fitted costume from previous tutorial.
2. Probably want a few animations to demonstrate what it means to be properly weighted.

### Steps
1. Hide the costume, and explain bones and how they move the body, using just the base body
1. Show weights.
1. Unhide the costume and show how it doesn't move along. 
1. Explain the armature in Blender and what it signifies. 
1. Guide through installation of https://jinxxy.com/SentFromSpaceVR/robust-weight-transfer which is much easier to set up for a weight transfer than the usual way.
1. Show the steps needed for transfer.
1. Preview the motion
1. Note the need to assign an armature
1. Now the preview works

## Weight transfer concept
Weight transfer, in the Engage specific case. Reuses nothing from the costume trying to be fitted.

Needed materials:

A. An original Source. body from Engage with its bones and weight. In the case of female models, we take the zephia base model. 
B. The Target model. This is probably from some other game. It doesn't have the right weights. 

1. Adjust the two models so that the Source and the Target overlap. Leave the Source alone. This means making the Target match the Source.
2. Delete all of the Target's bones. 
3. Give the Target a copy of the Engage boneset, assign it to use as armature.

The transfer
4. With your preferred weight transfer method, transfer the weights from the Source to the Target.

Your Target will now have similar weights to what the Source had. You can now adjust to your liking.

## check a model from another game to see how well it'd port
i think a lot of what we talk about in this makes more sense if they already followed the above guides for doing a happy-path costume.

we'd talk about poly count and texture quality and what types of textures are available. 

## General Unity Stuff (template setup, inspector)

## building a bundle for engage

## adding your costume to the game (xmls, folder structure)
I don't know how much a video is needed here, this is probably better expressed through documentation. 

## animations and how to use them (blender, and unity)

The current way is to actually go through assetstudio.

for the FBX exporter to work, first the bone names need to be fixed from the dumper/ripper, and then the FBX exporter also needs to export the animations in a compatible way (not tested since we don't even have the bone names)