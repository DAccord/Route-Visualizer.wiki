This is the place where the main action of the program takes place.

## Route
To add a file to the route table click onto the yellow plus sign. A file browser dialog pops up where you can select one or multiple files to import. Select one or more rows and click the pencil to edit the values for the selected files. Hover with the mouse pointer over the column headers to get the abbreviations written out.  
You can also drag and drop kml or gpx files from the explorer into the table.

If the imported file can be expressed with a relative path to the *Route Visualizer* file, the relative path will be put into to the route table.

## Layers
This is where you can select the layers to use in the map creation process. A layer is a category for the map. *Route Visualizer* distinguishes local and online layers. If you select a layer from the online part, restrictions for the zoom value are used to reduce the number of tiles needed to be downloaded.  
The local layer box is empty when you first start *Route Visualizer*. In [this chapter](https://github.com/DAccord/Route-Visualizer/wiki/The-Layers-Tab) it is described how you can fill it. Using local layers there are no restrictions for the zoom value.

The drop down menu "Zoom" is used to select the desired zoom value. The possible values you are able to select here depends on the selected layers and the available zoom values in the layers tab.

## Additional Tiles
*Route Visualizer* analyses the imported kml and gpx files to determine which tiles have to be drawn. If you want to draw additional tiles lying outside this region use the corresponding input fields. This is for example useful if you want to produce a map of the whole country, even if the routes are only in a small part of it.

## Absolute Indices
After clicking the "Switch" button, you can enter minimum and maximum row and column indices instead of letting *Route Visualizer* decide which tiles to draw. 

***

Continue with the [next chapter](https://github.com/DAccord/Route-Visualizer/wiki/The-Layers-Tab).