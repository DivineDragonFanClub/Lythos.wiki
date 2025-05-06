# Introduction

Engage makes use of the [Animation Clips](https://docs.unity3d.com/2020.3/Documentation/Manual/AnimationClips.html) provided by Unity. 

## Concepts

### Animation Clips

Animation Clips in Unity have two parts: 
1. The animation data that moves the 3D model around.
2. The animation events that tells the game what is happening when.

#### Animation Data

You can make animations in a 3D modeling program such as [Blender](http://blender.org/). You can also rip animations from Engage or another game.

##### Remarks on animations:
* If you want animations to be useable by Engage characters, you need to target the animation to use the game's rigs. Keep in mind that in Engage, male and female animations have proportions.
* Root motion is allowed on animations, but in the base game's animations, this use is limited. 
* * Only root motion on the floor plane is accepted - cases where characters seeming jump into the air are done with animating the hip bone.
* * Jumps and sliding on the floor are driven by the Jump animation event.
* There are different attack animations and 

#### Animation Events

Animation events are a feature that only exists in Unity, and is not a part of animations made in programs such as Blender.

[Animation events](https://docs.unity3d.com/2020.3/Documentation/Manual/AnimationEventsOnImportedClips.html) are used to tell the game to do certain things, like play a sound effect, or to inform the game that something has happened, like the attack has connected with an enemy.

Events have these parameters:
* `timestamp`: When this event occurs.
* `function`: The function this event will call.
* `float`: A floating point number.
* `int`: An integer.
* `string`: A string.
* `object`: A reference to a dependency object.

Here is a [list](https://github.com/DivineDragonFanClub/Lythos/wiki/AnimationClip-Events) of events that Engage has defined.


