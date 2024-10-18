> [!IMPORTANT]
> This page is still being worked on

> [!NOTE]
> Make sure to read the instructions on this page **before** following the guides as the instructions here will provide extra details and context to the generic guides.

## Prepare your WWise project
Before starting, make sure you have [installed WWise](https://github.com/DivineDragonFanClub/Lythos/wiki/Installing-WWise) and [made a new project](https://github.com/DivineDragonFanClub/Lythos/wiki/Creating-a-WWise-project-for-Engage).

Before doing anything else, [modify the Languages of your project to add support for Japanese voice lines](https://github.com/DivineDragonFanClub/Lythos/wiki/Adding-support-for-Japanese-in-Wwise) to not run into issues when importing your voice lines.

## Add a SoundBank to your project
You'll need to [make a new SoundBank](https://github.com/DivineDragonFanClub/Lythos/wiki/Creating-a-Wwise-SoundBank) so you can add your Events to it.

Make sure to pick a name that is unique enough so that other mods do not risk a collision with yours.

## Import your voice lines

Follow the instructions from [this page](https://github.com/DivineDragonFanClub/Lythos/wiki/Adding-a-(localized)-Sound-Voice-to-Wwise) to start adding voice lines and localizing them.

## Create the Events you want to implement

Follow the [instructions](https://github.com/DivineDragonFanClub/Lythos/wiki/Creating-a-Wwise-event) to create a new event.

The name of your event is important for Cobalt to know how to replace a character's voice lines or implement new ones. This [list of Event names](https://github.com/DivineDragonFanClub/Lythos/wiki/List-of-names-for-WWise-Events#voice-lines) is available to help you with the process, but they need to be modified for Cobalt.

You must add the name of the target character to the end of event name, eg. ``V_Win_Yunaka`` for the ``V_Win`` event that'll only affect Yunaka.

## Assign the Event to your SoundBank

Follow the instructions [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Assigning-a-Wwise-Event-to-a-SoundBank) to add the Events you made to your SoundBank and then [export](https://github.com/DivineDragonFanClub/Lythos/wiki/Exporting-a-Wwise-project-for-Engage) your project.