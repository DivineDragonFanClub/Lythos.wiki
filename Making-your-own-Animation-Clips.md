# Introduction

Engage makes use of the [Animation Clips](https://docs.unity3d.com/2020.3/Documentation/Manual/AnimationClips.html) provided by Unity. 

## Concepts

### Animation Clips

Animation Clips in Unity have two parts: 
1. The animation data that moves the 3D model around.
2. The animation events that tells the game what is happening when.

#### Animation Data

You can make animations in a 3D modeling program such as [Blender](http://blender.org/). You can also rip animations from Engage or another game.

##### Remarks on animations (to be further organized):
* If you want animations to be useable by Engage characters, you need to target the animation to use the game's rigs. Keep in mind that in Engage, male and female animations have proportions.
* Root motion is allowed on animations, but in the base game's animations, this use is limited. 
* Only root motion on the floor plane is accepted - cases where characters seeming jump into the air are done with animating the hip bone.
* Aerial jumps and sliding on the ground are driven by the Jump animation event.

##### Attacks
There are various types of attack animations and the rules governing them are different:

###### Basic attack: `Attack1`, `Attack2`, `Attack3`, etc.
These are the animations used for normal attacking and for chain attacks.

For melee attacks, these should have their Hit event somewhere around 0.5 seconds. If the Hit event is too late in the animation clip, it can cause glitches where a chain attacker warps to behind the enemy target, leading to some unexpected combat camera behaviors. See `Combat.BaseCombatLocation$$LocateForChainAttack` for details on why this happens.

###### Critical attack: `AttackC`
These are complex animations that have camera control events, and use `World Time` events for slow motion, allowing extra emphasis on certain actions.

They also have an animated camera and look at position, which is what drives the fancier camerawork they have.

###### Finisher attack: `AttackT`
These are (seemingly) randomly used occasionally for delivering the finishing blow on the enemy. They also have `World Time` events, but don't have camera control events.

##### Evasion: `EvasionL`, `EvasionR`, `EvasionB`
Used when the character events an attack Left, Right, and Back.
These will have root motion.

##### Parries
Not yet investigated.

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


