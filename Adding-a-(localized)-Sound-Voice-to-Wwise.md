## Import the English voice lines

> [!WARNING]
> Make sure your layout is set to ``Interactive Music`` by checking the ``Layouts`` menu at the top of the window.

In the ``Project Explorer`` in the top left corner, select the ``Audio`` tab.

![image](https://github.com/user-attachments/assets/a1f08895-451d-43c2-930c-4128ce29b18f)

> [!IMPORTANT]
> Make sure your audio files are named the same in both English and Japanese.

Under the ``Actor-Mixer Hierarchy`` folder, right click the ``Default Work Unit`` and select ``Import Audio Files...`` then click on ``Add Files...`` in the new window and select all of your English voice clips. Finally, click ``Import``.

![image](https://github.com/user-attachments/assets/7dcd4e2b-2245-4a11-b045-717541079bbf)

New ``Voice Sound`` items should've appeared with the same name as your audio clips.

![image](https://github.com/user-attachments/assets/47fde816-0b57-4ff9-b087-240b70859b13)

## Localize with Japanese voice lines

Now, repeat the import procedure but with your Japanese voice clips. Change the Import type to ``Localize languages`` instead of ``Create new objects``.

![image](https://github.com/user-attachments/assets/fba0312d-06d4-4a00-9e0a-a88d4454b71f)

Confirm everything went as you desired by clicking your ``Voice Sound`` item and verify that a voice clip is displayed in both languages in the ``Contents Editor`` panel right under.

![image](https://github.com/user-attachments/assets/a5ed2627-7272-4da9-a9a0-3b0d294e8bfb)

## Turn the Sound Voice into a Stream

> [!IMPORTANT]
> While this step is optional, this is how most Sound Voices in the game are flagged. Stream means that your voice lines might have a micro delay before playing but are loaded on demand.
> If you **do** skip this step, think carefully about whether or not the clip will be played very frequently and if it needs to be played **as fast as possible**.
>
> Voice clips from a Unit or Emblem the player might not use at all time but are loaded permanently are a waste of memory that could be used for better things.  
> Sound effects that are used very frequently is an acceptable case where not streaming them is better.

Select your Sound Voice in the ``Audio`` tab and look at the ``Sound Property Editor`` in the top-center area of Wwise.

![image](https://github.com/user-attachments/assets/ac62b102-dce2-4b43-8be7-ca4a732865fa)

Toggle the checkbox next to ``Stream`` to enable it. Default values are fine.

![image](https://github.com/user-attachments/assets/4fe32311-2f6a-40c8-ba9b-b8f18f059d6a)


### Disabling localization for a specific Voice Sound

> [!TIP]
> If for some reason your voice clip does not have one or the other language, it is possible to click on the checkbox left of the language name to disable it for that specific clip. Failure to do so will result in errors at Export time.

![image](https://github.com/user-attachments/assets/1bd4c1bd-4ff2-4c2c-ba81-d5c4353f0579)

## Add lipsync and expressions to your sound clip
See [Markers](https://github.com/DivineDragonFanClub/Lythos/wiki/Markers)
