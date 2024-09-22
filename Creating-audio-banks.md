# Setting up WWise

Please install [Audiokinetic Launcher](https://www.audiokinetic.com/fr/download/) through the official website to get started with this guide. You might be required to create an account, which you'll need for the following steps so please remember your credentials.

Once the software is installed on your computer, navigate to the ``Wwise`` tab and install version ``2020.2.15`` of Wwise. 
You do not need to check anything but the ``Authoring`` package and your own platform when prompted.

> [!NOTE]  
> For compatibility reasons, you MUST use WWise``2019.2.15``, which is the version that Fire Emblem Engage uses.
> Using a more recent version might create banks that are incompatible with the Wwise implementation of the game.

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

Press ``Import`` and your playlist should now have two extra children: a ``Music Segment`` with a ``Music Track`` child using the same name as your file. Feel free to rename them. 

![image](https://github.com/user-attachments/assets/de958257-d323-47b2-bbae-bdd84554dc59)

Then, click on the ``Music Track`` for your BGM and consult the ``Music Track Property Editor`` in the top-center area and make sure to enable the ``Stream`` checkbox.

![image](https://github.com/user-attachments/assets/2c25d39a-445f-4e46-ae6b-166f9465dc59)


### Splitting the track into Intro and Loop segments

> [!IMPORTANT]
> The following paragraphs will teach you how to loop your BGM in the way WWise expects it. If your BGM is already looped, feel free to skip to the next section.

Assuming your BGM is in need of a loop, we'll need to make two separate ``Music Segment`` for both the Intro **and** the Loop of your Track. Rename your ``Music Segment`` to make sure you're not mixing them up. We'll begin with the Intro part.

![image](https://github.com/user-attachments/assets/6098668a-9e00-4a1c-9072-0eb3dcc9c700)

In the bottom dock of the editor is found the ``Music Segment Editor`` which already displays your appropriately named track.

![image](https://github.com/user-attachments/assets/8e8f8d7f-d644-4827-968b-78880fefa668)

Notice the green and red cursors on top of the visualizer. These are respectively called the ``Entry Cue`` and the ``Exit Cue`` and are used to indicate the start and end of a "segment" (think of it as a clip) in a track.

> [!WARNING]
> This guide will not cover how to find loop points in a music file, as there are many approaches of varying accuracy.  
> No matter your method, be advised that WWise uses milliseconds instead of sample numbers.

For the purpose of this guide, the following values will be used:
* Loop Start: ``03:18.402``
* Loop End: ``07:01.500``

As we are currently working on the intro (the part that does not loop), we will be moving the **Exit Cue** to ``03:18.402``.

> [!TIP]
> You can zoom on the signal wave with the ``+`` and ``-`` icon on the right of the bottom slider.  
> The central icon is useful to have the signal take the entire available room. Try them to have an idea of how they work!

![image](https://github.com/user-attachments/assets/3cb34ec8-fda1-4192-b14c-0d3e66890a0c)

> [!TIP]
> Enable the ``Bars/Beats`` option to snap the cue markers on seconds to make your life easier.

Once you're done, grab the end of the signal wave (a small grey rectangle on the rightmost corner of it), enable snapping to Cues, and bring the wave to the same location as your exit cue.

Before:  
![image](https://github.com/user-attachments/assets/4b65f440-0c00-43c7-b02d-d0731d5ce8ed)

After:  
![image](https://github.com/user-attachments/assets/af101d90-b5c4-42a9-a0be-ce4bba6c58cb)

Finally, grab the grey triangle in the timeline and drag it next to the Exit Cue too.

![image](https://github.com/user-attachments/assets/f893f371-8096-4186-aed0-fcb58f4c3896)

You're now done with the Intro part, so we'll proceed to the Loop. Copy your ``Music Segment`` (not the ``Music Track``!) and paste it to make a copy which you'll rename appropriately too.

![image](https://github.com/user-attachments/assets/f0b170b4-56ab-4362-98b5-d3b1ed24f61a)

> [!NOTE]
> The reason we're doing it this way is to spare ourselves some time and make the cut as accurate as possible.
> There are certainly other approaches to do the same thing, so feel free to contribute to this page.

If you pay attention to the ``Music Segment Editor`` (at the bottom), you'll notice that we've essentially copied the Loop part of the track. This is on purpose! 
 
Extend the track back to a more reasonable length that included the end of your loop (in this example, I will stretch it up to at least ``07:01.500``) but make sure to not move the Cues while doing so.

![image](https://github.com/user-attachments/assets/09fac5e3-7a5d-4412-8e53-2ba782db16c1)

Now, right click the timeline and select ``Add Custom Cue``, then move it on the same position as the Exit Cue (enable Cues snapping for accuracy).

![image](https://github.com/user-attachments/assets/8a7c0e7d-70a5-4e5f-ba93-eb277def7c27)

Next, move your Exit Cue to the right time (``07:01.500``) to end your loop.

![image](https://github.com/user-attachments/assets/c6b7035b-177c-4252-b47e-ace38f9494bb)

Same as the intro, resize the track up to your Exit Cue so the track is the perfect length. Then, move the Entry Cue (the green one) up to the Custom Cue (you'll have to hold the ``Control`` key for that!)

![image](https://github.com/user-attachments/assets/29342adf-5af0-4970-b29b-fff3ecc5a7b4)

Delete your Custom Cue and resize the track from the beginning up to the Entry Cue this time.

![image](https://github.com/user-attachments/assets/f51be73d-286b-47db-a55f-9931270e7920)

Finally, drag the track to the beginning by clicking and sliding it, and move your cues appropriately.

![image](https://github.com/user-attachments/assets/7e72b4e4-e3f1-48d3-8376-a990c289b717)

If you followed everything correctly, you now have a Loop segment! Congratulations, you're done with the worst part.

## Populating the playlist

Select your ``Music Playlist Container`` in the ``Project Explorer`` (top-left corner) and then shift your attention to the ``Music Playlist Editor`` at the bottom.

![image](https://github.com/user-attachments/assets/29dbe746-863b-4582-8c20-fae3128867fb)

Drag and drop both your Intro and Loop on this dock, in the same order.

![image](https://github.com/user-attachments/assets/33db1899-953b-452c-8670-33623e7df8f2)

Finally, set the Loop Count of the Loop segment to ``Infinity`` by decreasing the count to 0.

![image](https://github.com/user-attachments/assets/51559038-a222-4a08-a68e-9e53d916aea1)

Youu can now press the Play button in the ``Transport Control`` dock (bottom-left corner) while your playlist is selected to listen to the playlist and see if your loop sounds the way it should.

## Creating an event

> [!IMPORTANT]
> Events are the one single thing used by the game to execute the content of your banks. The name you pick here will be called by the game, so choose something unique but appropriately named to not cause conflicts.

In the ``Project Explorer`` (top-left corner), select the ``Events`` tab.

![image](https://github.com/user-attachments/assets/0140abb9-6e34-45f2-a529-ec0fcf64c910)

Right click on ``Events > Default Work Unit`` then select ``New Child > Play``. Choose a name that the game will have to call to play your playlist.

> [!NOTE]
> In other situations you'll might want to pick Event instead of Play when creating the Child. But for the purpose of this guide, Play is fine.

Select your new Event in the hierarchy, and the dock in the center will change to the ``Event Editor``.

![image](https://github.com/user-attachments/assets/2fd46273-0be7-4ac7-b938-7bd322babd1b)

Right click on the Play event and select ``Browse...`` to be presented with your Audio values. Pick your Playlist from this list and confirm.

![image](https://github.com/user-attachments/assets/992a0291-6d61-476d-95d4-8a8a1c9aa582)

## Assigning the Event to the SoundBank

> [!WARNING]
> Make sure your layout is set to ``SoundBank`` by checking the ``Layouts`` menu at the top of the window.

Select the SoundBank you previously created in the ``SoundBank Manager`` in the center panel, then check the ``SoundBank Editor`` panel at the bottom.

![image](https://github.com/user-attachments/assets/d6c64a92-4d5f-4844-8b70-5caa41420fa7)

Simply drag and drop your Event in this panel to include it in the SoundBank.

![image](https://github.com/user-attachments/assets/05fd30e7-a284-4379-87d0-c9449a5bf592)

## Exporting the project for Engage

Finally, click the ``Generate All`` button in the ``SoundBank Manager`` panel in the top-center part. A converter will show up to convert your WAV file(s) to Vorbis WEM. This will happen every time you import a track into your project and is completely normal.

Once done, close the window and you're done with the WWise part of the process.

![image](https://github.com/user-attachments/assets/33ef15a4-9ea8-4b59-9407-48a6a78aff48)

On Windows, the files can be found in ``My Documents/WwiseProjects/ProjectName/GeneratedSoundBanks/PlatformName/`` where ProjectName and PlatformName will vary depending on your environment.

![image](https://github.com/user-attachments/assets/06112459-b783-4459-bca5-7344fe8fc222)

> [!IMPORTANT]
> You only need the ``.bnk`` and ``.wem`` files from this directory. Localized tracks are outside of the scope of this guide.

## Final Words

This guide will not cover the Cobalt side of things, as instructions and restrictions can change over time, so pay [the Wiki](https://github.com/Raytwo/Cobalt/wiki) a visit to find out how to use your SoundBank for the current version of it.

Congratulations on making it this far!