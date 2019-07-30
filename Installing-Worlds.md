![OTGwiki](https://vignette4.wikia.nocookie.net/terraincontrol/images/8/89/Wiki-wordmark.png/revision/latest?cb=20170507110926)
# Installing worlds
_Note: Both servers and clients running OTG will require more memory than vanilla Minecraft. If you are experiencing long/endless world loading times or other performance issues it is recommended you increase Minecraft's allocated memory to 2gb+._
# Installing Team OTG World Presets
## Download Links to Team OTG Presets:
* Biome Bundle
* Skylands
* Flatlands
* Void
* Dimensions
* Cartographer **(WIP)**
* Find other presets at the Tools & Resources page.
## Forge Single Player
1. Install OTG
1. Download the .jar for your desired world preset from the links above and put it in the /mods folder.
1. Select the world from the world creation menu in game.
## Forge Server
1. Install OTG
1. Down the .jar for your desired world preset from the links above and put it in the /mods folder.
1. Go to the server.properties file and change the following two settings (replacing <worldname> with the name of the world preset - e.g. Biome Bundle):  
`level-type=OTG`  
`level-name=<worldname>`  
_Note: If you have already generated any chunks with vanilla or other world settings, delete the world folder of your main world to begin generating one with the correct level type._
## Spigot Server
1. Watch the Video Tutorial or Follow the instructions below.
1. Install OTG
1. Run the server once to create the /plugins/OpenTerrainGenerator folder (delete the world afterwards).
1. Download the .jar for your desired world preset from the links above and **open it with WinRaR or 7zip (Do not put the world preset .jar in the plugins folder)**
1. The folder structure should be: \assets\worldpacker\<worldname> (where in place of <worldname> you will have the name of the world preset you downloaded (e.g Biome Bundle). Copy that folder to \plugins\OpenTerrainGenerator\worlds (in your server)
### If done correctly it'll look something like this:
`\plugins\OpenTerrainGenerator\worlds\<code>'''<worldname>'''</code>\  `  
`|-- WorldBiomes\..`  
`|-- WorldObjects\.. `  
`|-- WorldConfig.ini`  

Now go to the server.properties file and ensure that **level-name** is set to the world you're using (for instance, "Biome Bundle" without the quotes). Add the following to your bukkit.yml to enable Open Terrain Generator and (for example) Biome Bundle for the default world (copy and paste this to get the correct leading spaces):

`worlds:`  
`Biome Bundle:`  
`generator: OpenTerrainGenerator`  

_In the above example Biome Bundle can be replaced with any other preset/world name matching any folder in the OpenTerrainGenerator/worlds folder._