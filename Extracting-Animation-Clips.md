This guide assumes some knowledge of how animations work in Engage, and assumes you have your Engage Unity template project set up.

### Setting up AssetRipper
1. Download the latest release of [AssetRipper](https://github.com/AssetRipper/AssetRipper) and run it.
2. Go to File -> Settings
3. Set the `Default Version` to `2020.3.18f1`. This is the Unity version that Engage uses.
4. Scroll down, check `Save Settings to Disk`.
5. Click "Save".

### Ripping your animations
1. Locate the animations you want to extract.
2. Use the [catalog bundle tool](https://github.com/Raytwo/catalog_bundle_tool) and figure out what its dependencies are. For some animations, like an idle animation, there may be none. For a critical animation, there can be quite a few.
3. Prepare a new folder and copy your animations and dependency bundles in there.
4. Include the associated rigs for your model. For example, for female sword master, you'll need `urig_humnf1`. Without this step, your exported animations will have strange bone names. 
5. Have AssetRipper open that folder.
6. Then, Export -> Export All Files.
7. Make a folder and then provide that path to AssetRipper.
8. Choose the `Export Unity Project` option
9. Once the export finishes, your animations and their dependencies will be in the Asset/Share folder of the exported project.
9. You can then move those animations along with their dependencies, into your Engage unity project. Do this with your file explorer, and make sure you include the assets along with their meta files. The meta files are required to make sure the dependencies resolve correctly.

Now you should be able to see those animations in Unity.

### Exporting your animations
1. Set the addressables for all the dependencies and your animation
2. Build with the Divine Dragon Builder.
3. Remember to delete any dependencies that you don't actually want to patch. 




