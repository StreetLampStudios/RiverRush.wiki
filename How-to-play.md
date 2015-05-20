So you want to play the most awesome game? No worries. We've got you covered. Follow these steps and you will be up and running in no time:

**Step 1 :** Download all the executables from [here](https://github.com/StreetLampStudios/RiverRush/releases/tag/v0.8.0-SNAPSHOT20150520)   
**Step 2 :** Unfortunately backend will not be compiled to a working jar. This means you will have to download the entire project. You can download this [here](https://github.com/StreetLampStudios/RiverRush/archive/feature/events.zip)  
**Step 3 :** Start MainBackend in "nl.tudelft.ti2806.riverrush.backend"  
**Step 4 :** After about 5 seconds, start desktop.jar This will actually start the renderer  
**Step 5 :** Grab your smartphone and go to http://riverrush.3dsplaza.com. You will connect and the game will start. (Note: You can also go to the page on your desktop using chrome/firefox or another modern browser, but please keep in mind that it is designed for use with smartphones and their accelerometer)  
**Step 6 :** DON'T FALL OFF THE BOAT

#### Problems with jars

Unfortunately when compiling Backend to a jar, it will compile, however when opening it, it will say that the manifest that has been given contains no or a wrong link to the main class. Even if we hardcode that main class into the manifest file, java refuses to find it.