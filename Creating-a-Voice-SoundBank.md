> [!IMPORTANT]
> This page is still being worked on

> [!NOTE]
> Make sure to read the instructions on this page **before** following the guides as the instructions here will provide extra details and context to the generic guides.

## 1. Prepare your WWise project
Before starting, make sure you have [installed WWise](https://github.com/DivineDragonFanClub/Lythos/wiki/Installing-WWise) and [made a new project](https://github.com/DivineDragonFanClub/Lythos/wiki/Creating-a-WWise-project-for-Engage).

Before doing anything else, [modify the Languages of your project to add support for Japanese voice lines](https://github.com/DivineDragonFanClub/Lythos/wiki/Adding-support-for-Japanese-in-Wwise) to not run into issues when importing your voice lines.

## 2. Add a SoundBank to your project
You'll need to [make a new SoundBank](https://github.com/DivineDragonFanClub/Lythos/wiki/Creating-a-Wwise-SoundBank) so you can add your Events to it.

Make sure to pick a name that is unique enough so that other mods do not risk a collision with yours.


## 3. Making the voice line bus
In the Master-Mixer Hierarchy, right click on `Master Audio Bus` and add a new `Child Audio Bus`.

<img width="618" alt="image" src="https://github.com/user-attachments/assets/39e13e47-a91b-4d6c-ba9f-e23a5989b7c2">

Name it `Bus_Voice_System`.

<img width="205" alt="image" src="https://github.com/user-attachments/assets/0906fb7c-3c84-4284-936b-685ce56384cc">

## 4. Import your voice lines

Follow the instructions from [this page](https://github.com/DivineDragonFanClub/Lythos/wiki/Adding-a-(localized)-Sound-Voice-to-Wwise) to start adding voice lines and localizing them.

It is recommended to use **Mono** clips as stereo would make the files twice as heavy for virtually no difference.

> [!WARNING]
> Voice lines that require lip syncing require extra steps to tell the game which file to load

You can use [Markers](https://github.com/DivineDragonFanClub/Lythos/wiki/Markers) to add lipsync and expression information to your sound clips. These extra steps are currently not fully documented on this Wiki but will be added down the road. 

Under `Output Bus`, Set them to play on the `Bus_Voice_System` bus. 
<img width="448" alt="image" src="https://github.com/user-attachments/assets/872af26f-70cf-4656-aae8-d253cba82666">

If you're using a container such as a `Random Container`, you can set all the voice clips to use a bus override of `Bus_Voice_System` instead of doing it for each clip.


## 4.b. Randomize your voice lines

> [!NOTE]
> This step is not necessary if you only wish to use one voice clip for a specific Event

Create a ``Random Container`` and populate it with your ``Sound Voice`` items by following the instructions [found here](https://github.com/DivineDragonFanClub/Lythos/wiki/Creating-a-Container-in-Wwise).

Feel free to play with the container settings as you like to get the best results.

## 5. Create the Events you want to implement

Follow the [instructions](https://github.com/DivineDragonFanClub/Lythos/wiki/Creating-a-Wwise-event) to create a new Play Event and assign it your Sound Voice or Container.

The name of your event is important for Cobalt to know how to replace a character's voice lines or implement new ones. This [list of Event names](https://github.com/DivineDragonFanClub/Lythos/wiki/List-of-Events-for-WWise#voice-lines) is available to help you with the process, but they need to be modified for Cobalt.

You must add the name of the target character to the end of event name, eg. ``V_Win_Yunaka`` for the ``V_Win`` event that'll only affect Yunaka. <br/> 
This is tied to the "Voice" Parameter in the Assettable. So if you are making a new unit/emblem with a new voice, this is where you need to plugin in that same name.

## 6. Assign the Event to your SoundBank

Follow the instructions [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Assigning-a-Wwise-Event-to-a-SoundBank) to add the Events you made to your SoundBank and then [export](https://github.com/DivineDragonFanClub/Lythos/wiki/Exporting-a-Wwise-project-for-Engage) your project.