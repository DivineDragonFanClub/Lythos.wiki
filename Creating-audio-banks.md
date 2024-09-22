# Setting up WWise

Please install [Audiokinetic Launcher](https://www.audiokinetic.com/fr/download/) through the official website to get started with this guide. You might be required to create an account, which you'll need for the following steps so please remember your credentials.

Once the software is installed on your computer, navigate to the ``Wwise`` tab and install version ``2020.2.15`` of Wwise. 
You do not need to check anything but the ``Authoring`` package and your own platform when prompted.

> [!NOTE]  
> For compatibility reasons, you MUST use WWise``2019.2.15``, which is the version that Fire Emblem Engage uses.
> Using a more recent version might create banks that are incompatible with Wwise implementation of the game.

## Creating a project

In the ``Wwise`` tab of ``Audiokinetic Launcher``, press ``Launch Wwise`` next to the appropriate version to open the authoring tool where you'll be greeted with the Project Launcher window.

![image](https://github.com/user-attachments/assets/a8bdb11a-4f00-421d-8b17-a22d9afeda7e)

Press ``New`` at the bottom and in the following window, enter a descriptive name for your project so you'll remember what it does.  
Then, press "Select None" under the ``Import factory assets to project`` scrollbox.

![image](https://github.com/user-attachments/assets/1483129c-d031-4c7b-8107-91dad86e7d9f)

> [!NOTE]
> If you get a popup about a missing license, simply close it.

## Changing the Default Conversion Settings

Before anything else, check the ``Project Explorer`` dock in the top-left corner and select the ``ShareSets`` tab.

![image](https://github.com/user-attachments/assets/fc1a49b5-ad61-436f-bc0b-04755cfad8d5)

Navigate the hierarchy ``Conversion Settings > Default Work Unit > Default Conversion Settings`` and double click on it.

Near the center of the window is a list of platforms and audio settings. The "Format" column should have its value set as ``PCM`` by default but we'll pick Vorbis for better filesizes and compression.

![image](https://github.com/user-attachments/assets/698880f9-5c25-438a-ac7c-eaf6d2957355)

Once you're done, close the window as there is no Save button.

## Creating a new SoundBank

> [!WARNING]
> Make sure your layout is set to ``SoundBank`` by checking the ``Layouts`` menu at the top of the window.

In the ``SoundBank Manager``, start by checking your platform and language on the right.

![image](https://github.com/user-attachments/assets/4dd9d04a-b4a1-4877-82f7-1a016718cf81)

Then, press the ``New`` button and provide a unique name so that it does not conflict with other mods and confirm.

![image](https://github.com/user-attachments/assets/65940339-7a53-438c-8d85-919f5237f691)

Finally, enable the checkboxes in the ``SoundBanks`` list.

![image](https://github.com/user-attachments/assets/ed63ae17-90af-475b-a653-c13f1c5bcc3b)

## Creating a Playlist

> [!WARNING]
> Make sure your layout is set to ``Interactive Music`` by checking the ``Layouts`` menu at the top of the window.

In the ``Project Explorer`` in the top left corner, select the ``Audio`` tab.

![image](https://github.com/user-attachments/assets/a1f08895-451d-43c2-930c-4128ce29b18f)

Under the ``Interactive Music Hierarchy`` folder, right click the ``Default Work Unit`` and select ``New Child > Music Playlist Container``. Feel free to give it an appropriate name.

Once you're done, right click on your new playlist and select ``Import Audio Files...``, click on ``Add Files...``` in the new window and select a ``.wav`` file of your choice.

![image](https://github.com/user-attachments/assets/2a199532-6455-4a9b-b81c-c94272acb84b)
