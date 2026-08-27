This section was written by BadAtGames26.

### Creating the needed MSBT and XML files (Astra)

For this version of the tutorial, we will be editing these files directly in Astra.

You will need a dump of romfs and Astra set up. This tutorial will not cover setting up a Cobalt project through Astra - see [this](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Astra) tutorial for Astra setup instructions.

If you want to skip this section entirely, you can copy the XMLs from [the finished mod](https://github.com/DivineDragonFanClub/Lythos/raw/refs/heads/master/unity-chan-tutorial-resources/Mod/Unity%20Chan%20Sunny%20Side%20Up.zip), and use your own Unity-chan bundle to check your work.

#### Creating the Accessory
Create your project and open the `Accessory` tab. Click on the `...` icon left of the search bar and select `Add New Item`.

<img width="845" height="459" alt="Screenshot 2026-08-02 170503" src="https://github.com/user-attachments/assets/04e6b842-c73a-40ce-a3c0-a936eec87ad7" />

This will pull up a text box asking for the ID of the Accessory, enter `AID_UnityChanSunnySideUp`.

<img width="845" height="459" alt="Screenshot 2026-08-02 170828" src="https://github.com/user-attachments/assets/6d3bf65c-28f2-46e0-ae75-f4b2a2967e00" />

### Creating the Accessory: Name

Once the AID is added select it in the list and set the `Name` field to `MAID_UnityChanSunnySideUp` and the `Help` field to `MAID_H_UnityChanSunnySideUp`.

Under each field, there should be a larger box where you can enter the text. In the name text box, type in "Unity Chan Sunny Side Up". Under the help text box type in "A tutorial costume.".

<img width="845" height="459" alt="Screenshot 2026-08-02 171120" src="https://github.com/user-attachments/assets/67147f68-9bdf-4ae7-80ac-d3e92d38a700" />

Finally, Set `Mask` to 1 and you may add a price or set `Gender` condition if desired.

Be sure to save your project.

#### Creating the Accessory: Shop
Next, we will add our accessory to the Accessory Shop. Under  the `Shop` tab, there should be another tab label `Accessory`. Click it and there will be various chapter conditions. Open the `M005` condition.

Click the `...` menu of "Training Wear" and select `Insert Below`. This will add a new blank entry below Training Wear.

<img width="845" height="459" alt="Screenshot 2026-08-02 171749" src="https://github.com/user-attachments/assets/40154a54-173a-4abe-842f-88cb954c5bf0" />

Open the new entry labeled "{unknown accessory}" and set the `Item` field to `AID_UnityChanSunnySideUp`. Leave `Condition` blank.

<img width="845" height="459" alt="Screenshot 2026-08-02 171943" src="https://github.com/user-attachments/assets/aa03373b-3b23-4235-9e87-133cfb9cd5d0" />

Be sure to save your project.

#### Creating the Accessory: AssetTable
Next, we will add our AID to the AssetTable. Open the `Asset Table` tab and search for "PID_ウマ". Click the entry then open the `...` menu left of the search bar and select `Insert Below`.

<img width="845" height="459" alt="Screenshot 2026-08-02 172256" src="https://github.com/user-attachments/assets/1b361541-ec20-4a4c-be25-6ac46c78b422" />

Now search for "{unnamed}" to find the blank entry. Under 'Condition" select the + button and set the condition to be `AID_UnityChanSunnySideUp`. Add three more conditions for `!チキ`, `!竜化`, `女装` (missing in the screenshot), then set `Mode` to be 2.

<img width="845" height="459" alt="Screenshot 2026-08-02 172603" src="https://github.com/user-attachments/assets/8b3bb81b-6ec1-4f5a-8fad-f946454952da" />

Finally, set the `DressModel` to be `uBody_Unity0AF_c000`.

Be sure to save your project, and continue [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-costume-%E2%80%90-First-in%E2%80%90game-test-and-edits).