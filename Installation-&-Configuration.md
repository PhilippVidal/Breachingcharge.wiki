# Installation 
1. Subscribe to the [Breachingcharge mod](https://steamcommunity.com/sharedfiles/filedetails/?id=1827241477) on the steam workshop. 
2. Copy the folder @Breachingcharge from the downloaded files into the root folder of your DayZ server. 
3. Copy the bikey from the key folder into the key folder of your server.
4. Load the mod on your server. How this is done depends on how you are hosting your server, if you are using a .bat file or similar you can add _@Breachingcharge_ to the mod list (_-mod:..._)
5. Start the server once with the mod loaded, this will create a `BreachingCharge` folder in your server's profile directory that contains a file called `breachingcharge.json`
6. Edit this file to adjust it to your server and the mods you are running. (Note that the settings file always has to be called `breachingcharge.json`, otherwise the mod will not find it and create a new one on server start-up) 

# Configuration
How much damage the charges do, which objects they can be placed on, how long it takes for them to detonate and several other aspects of the mod can be adjusted in the json file. 
An explanation for the values inside the json and multiple example jsons can be found under `@Breachingcharge/Templates/`or [here](https://github.com/PhilippVidal/Breachingcharge/tree/main/Templates).

To make other objects destroyable with the breachingcharges you have to add entries for them to the json file. 
For a few mods there are special entries that have to be used (e.g., BBP), which can be found in the Templates folder mentioned above. 
If there are no special entries listed the classname can be used for basic functionality. To enable features like partial destruction on unsupported objects requires a bit of scripting.

The breachingcharge mod mainly consists of old code that needs to be rewritten at some point, a lot of the functionality is very specific and not easily generalizable (e.g., the extra code required to fully support custom objects).
As long as the objects you want to raid are inherited from the `BaseBuildingBase` class, it might be a better idea to use the [MoreExplosives mod](https://github.com/PhilippVidal/MoreExplosives) instead. 

## Json Explanation
| Setting | Explanation |
| --- | --- |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |

* `CreateLogs = [0 or 1]` Should logs be created?

* `EnableExperimentalPlacing = [0 or 1]` and `ExperimentalPlacingRaycastDistance = [float]` Should be set to 1 for most people, it's a different (better) way for the mod to figure out where to place the charges on the object the player is aiming at. 

``



