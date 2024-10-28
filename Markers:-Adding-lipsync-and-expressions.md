Once you're imported your sound clips, you can use the Marker system to add lipsync and expressions to them.

## Markers
Markers are a label and timestamp pair that you can apply to soundclips through the Wwise [Source Editor](https://www.audiokinetic.com/en/library/edge/?source=Help&id=editing_audio_sources).

Engage uses these markers to drive lipsync and expressions.

For example, here's a example of markers being used in the Seaside Dragon mod in the Source Editor:
<img width="1168" alt="image" src="https://github.com/user-attachments/assets/07b5c727-c50a-4358-b66a-8131c2253a22">

You can add markers by right-clicking on the waveform and choosing "Add Marker"
<img width="553" alt="image" src="https://github.com/user-attachments/assets/55509fbc-4392-4d52-b524-de993133ab20">

To more easily edit the text and timestamp for the marker, use the list view
<img width="296" alt="image" src="https://github.com/user-attachments/assets/3589d7fc-5372-4265-a519-ac8c6dd3fca7">

## Lipsync markers
Lipsync markers look like `V_LUEUR_F_Seaside_Dragon_Summer_Win_1`, `V_LUEUR_F_Seaside_Dragon_Critical_1`.

They should follow the format of `V_` + `CHARACTER_NAME` + whatever you'd like to help identify the lipsync file. You should put the lipsync at `Time: 0` so that it'll be in sync with your sound clip.

Then, Lipsync files should be put in your mod as follows:

<img width="352" alt="image" src="https://github.com/user-attachments/assets/c70869f2-c379-488e-96e0-d15a098b988c">

For instructions on how to actually make lipsync files, see (TBD).

## Expression markers
These have the character make a certain expression at the provided timestamp.

Expression labels look like `Expression:Smile`, `Expression:Strike`, `Expression:Surprise`. (TODO: Provide a full list of known Expressions).

Expression markers should be placed at the times you want the expression to show. Note that in various situations, expressions may already be provided by other means (such as through animations), and if that happens, this key will be overridden.


<details>
<summary>

Here is an example of `Expression:Smile` being used on a voice clip:

</summary>

![Expression:Smile being used on a voice clip](https://github.com/user-attachments/assets/873a0f68-8c38-4d3b-a1c2-51e23ff9f81b)

</details>

## Motion markers
In the game code, but not yet investigated.


## CobaltEvent markers
These are Cobalt features and don't exist in the original game.

### _Original
`_Original` markers are used as an "escape hatch" to play the game's original sound clip that would've played in this event.

For example, let's say you have made a custom event for the female player character winning, called `V_Win_PlayerF`, and you've added a few custom sound clips into the container. However, in addition to your custom sound clips, you also want the original ones to play occasionally. To do so, you can add an empty sound clip and add a marker at `Time: 0` with the label `CobaltEvent:V_Win_Original`. 
<img width="687" alt="image" src="https://github.com/user-attachments/assets/dd071f20-d0d2-4f98-9eb2-87e6c93e494f">

If you add this clip to your container, and this clip is selected, Cobalt will then ask the game to process the `V_Win` event again, but this time, ignoring the custom soundbank system.

Note that `_Original` event is currently only supported for `V_Pick` and voice lines in combat. Using it elsewhere may result in nothing playing at best, and the game crashing at worst.
