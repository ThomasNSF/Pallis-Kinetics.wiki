# Maps and Scenes
## Adding Maps to the Table
To add a new map to the table, simply drag a texture into the table’s contents.  The texture must be full permission(copy, mod, transfer) in order to be used as a map.
## Map Options

| Option Name | Description |
| --- | --- |
| Map Name | By default, the table will display the inventory name of the texture as the map. This allows you to set a name for the map.  This name will appear in the list of available maps instead of the inventory name. |
| Grid Snap | When this is set, moving minis on the map will cause them to snap to the center of the target grid. |
| Grid Size | This allows you to set the dimensions of the grid displayed over the map. |
| Grid Type | This is the type of grid used in the map.  The three options are squares, vertically stacked hexagons, and horizontally stacked hexagons. |
| Auto Scale | When this is set, minis linked to the table will automatically scale to the grid size. |
| Show Grid | When set, the table will display a grid over the map texture. |
| Map Units | These options allow you to control the units displayed for the map used in distance measurements.  For instance, you may say that every grid hex on the map represents 100 miles. By default a grid cell is 5 feet. |
| Grid Color | Sets the color used to draw the grid. |
| Map Layers | Map layers are used in building Scenes with multiple levels using Risers.  Risers may be configured to display the map for a different layer, rather than the default map.  Map layers should be aligned so that they will stack neatly. See the section on Risers below for more information. |

## Saving Maps 
To save a map, simply go to the Maps Utilities menu and select save.  The next time you load the map any options that you had set will be restored.  Saving the map will *not* also save the scene.
## Loading Maps 
Pressing the Load Map button will bring up a list of maps stored in the table. Pressing the name of the map will load it. If any map setting or scenes previously saved, they will be restored. 

# Scenes
Scenes are collections of objects stored with a map.  When a map is loaded, the table will also load a previously saved scene.
## Scene Objects
Scene objects are special minis representing elements of the map.  
### Fog of War
The Fog of War, or simply fog, obscures an area of the map.
### Risers
Risers, or platforms, are extensions of the map table and are used to provide a 3-dimensional feel to a map.  Long clicking(hold the left mouse button down) on a riser will pull up a menu that allows the gamemaster to display alternate map layers.  Multiple levels of a dungeon or building can be displayed simultaneously this way.  A riser may be shaped however you like and will always display the area of the map underneath them. Minis may move freely from the table to a riser.
### Map Pins
Map pins or Points of Interest that the game master would like to call special attention to, such as the exit, or the location of a temple. 
## Saving Scenes
Scenes may be saved from the Maps Utilities menu.  When a map is loaded, any associated scene is also restored.
