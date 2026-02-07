This page will cover exporting your map model. It is assumed you already know how to export basic models like bodymodels or weapons using Divine Builder. If you don't know how to do that, check [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Custom-models-(Unity))

> [!IMPORTANT]
> You can do this!

Exporting is only a few steps. 

First, make sure you have the right shader addressable dependencies. This should be any that get used. Usually these are Map and/or Particle shaders. 

<img width="1072" height="210" alt="shaders" src="https://github.com/user-attachments/assets/f403d061-1a12-4567-b57a-e987f22bd841" />

> an example of most of the common map shaders -- you only need to set the ones you've used. 

After that, you simply have to set your map scene as an addressable. It should be in `Assets/Share/Scenes/Map/` provided you followed the [guide so far](https://github.com/DivineDragonFanClub/Lythos/wiki/MapSetting)

Remove any extraneous filesystem stuff so it's just the name of the scene.

<img width="216" height="84" alt="addressable" src="https://github.com/user-attachments/assets/faad9523-eab2-436a-a7d0-8ae3c5d337bd" />

After that, you are free to export it via Divine Builder, set it as the field in Astra, and load your chapter. 

<img width="204" height="34" alt="field" src="https://github.com/user-attachments/assets/39f77c99-0abe-4e87-ab74-27cc611319af" />

<img width="2360" height="500" alt="real pro" src="https://github.com/user-attachments/assets/eb373ee5-5f28-4268-9ea5-cccd62ff83e4" />

This map possesses all the barebones parts necessary to not crash the game on load, and you can now iterate on it much more safely.

For more on map stuff and going further with the skeleton you've created, go to [LightSet](https://github.com/DivineDragonFanClub/Lythos/wiki/LightSet). Or, play around on your own! You've learned a lot!

