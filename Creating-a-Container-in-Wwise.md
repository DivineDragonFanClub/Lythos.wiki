## What is a Container?

A ``Container`` is any Wwise item that can receive Music, Voice or Sound items and play them in a sequence.

This includes:
  * Randomizer
  * Switch
  * Sequence
  * Blend
  * Music Switch
  * Music Container

They can be the target of an Event just like a standalone Music/Voice/Sound and are used to play a random voice clip from a pool, or transition a Map BGM to a Combat BGM transparently.

## Making a Container

> [!WARNING]
> Make sure your layout is set to ``Interactive Music`` by checking the ``Layouts`` menu at the top of the window.

Depending on whether you're dealing with Music or Voice/SFX items, the availability of containers will vary (you can probably tell which ones are available only for Music items?) but the logic remains the same.

Right-click on the ``Default Work Unit`` of the category of interest (be it ``Actor-Mixer`` or ``Interactive Music`` Hierarchy) in the ``Audio`` tab of the ``Project Explorer`` panel, then check in the ``New Child`` menu item.

![image](https://github.com/user-attachments/assets/6162cc15-63d2-43a9-b337-4b00765bd2ea)

Pick the option you prefer and give it a descriptive name, then select your container in the list and drag/drop the items you'd like to add to it in the ``Contents Editor`` panel right under.

![image](https://github.com/user-attachments/assets/5ce764bd-085b-4e7b-b369-365d6b5adc87)

The options available for each voice clip will very depending on the container kind you chose.

Finally, observe the ``Container Property Editor`` in the top-center area of Wwise to get an overview of the settings of your container on the right.

![image](https://github.com/user-attachments/assets/86c84631-f735-4eca-9730-91a602dfc94d)
