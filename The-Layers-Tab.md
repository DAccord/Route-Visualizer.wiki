Here two tables are shown. Layers in the upper one, the zoom levels included in the layer in the lower.

Tiles are sorted into layers. To produce tiles a layer is put over the world's map and cut at the lines. This results in small pieces of the map, which can be identified by their row and column index. The more details you want, the finer the grid has to be.

Layers could be e.g. "Relief" or "Water". The tiles will then be put together by *Route Visualizer* to create the image of the map. The layer with the lowest sort index will be drawn first, it acts as the background. All other layers (including the routes, which are treated internally as layers as well) are drawn on top of it.

## Download Tiles From maps-for-free.com
A source of tiles which can be used within *Route Visualizer* is [maps-for-free.com](http://www.maps-for-free.com). In this section, we will download relief tiles at zoom level 5 to use them in *Route Visualizer*. The other tiles from [maps-for-free.com](http://www.maps-for-free.com) can be included following the same procedure.

On the website [maps-for-free.com](http://www.maps-for-free.com) click on "Imprint/Tutorial". In the header of the new window it you will find the "Download" section, click on it. There it says: "All relief maps and layers can be downloaded using the following URL pattern: http://maps-for-free.com/zips/relief02.tgz". We want to download the relief tiles with zoom level 5, so we visit the website http://maps-for-free.com/zips/relief05.tgz. The download should start immediately.

After the download you have the file <tt>relief05.tgz</tt> in the destination directory. Now it needs to be extracted. I recommend 7-zip for this task. This application can be downloaded from the [7-zip homepage](http://www.7-zip.de/).  
Right click on <tt>relief05.tgz</tt>, choose "7-Zip" and "Extract here". This results in a file called <tt>relief05.tar</tt> in the same directory as the <tt>relief05.tgz</tt> file. Right click on <tt>relief05.tar</tt>, chose "7-Zip" and "Extract to "relief05"". After the extraction a folder <tt>relief05</tt> is available, again in the same directory as the <tt>relief05.tar.gz</tt> file.  
In <tt>relief05</tt> the folder <tt>z5</tt> can be found, in there folders <tt>row0</tt> to <tt>row31</tt>. In there the single tiles are saved as jpg files. For example, <tt>row0</tt> contains the tiles <tt>5_0-0.jpg</tt> to <tt>5_31-0.jpg</tt>. The first number in the file name is the zoom value (5 in this case), the second the column (in our case 0 to 31) and the first the row index (0 in this case). It's not very surprising to find in the <tt>row0</tt> folder only tiles with a zero as the last number in the file name.  
Another important property is the tile size in pixels. We can find it by right clicking on one of the jpg files and clicking on properties. In the details tab we find the image size. 256 px wide and 256 px high in our case.

Now we have to tell *Route Visualizer* where to look for the tiles. Start *Route Visualizer* and select the Layers tab. Let's add a new layer to keep everything tidy. To do so, click in the last row of the layer table and enter a name, e.g. "Relief". Enter a relatively low number at the sort index, because the relief tiles act as the background for the map. Water or street tiles have to be drawn on top of the relief map, they should have a higher sort index then. I choose 0 for the relief sort index.

***
Starting with version 0.3.0-beta the zoom wizard helps to perform the following entries. Of course, you can enter the values manually as well. The explanation how to work with the zoom wizard can be found [here](https://github.com/DAccord/Route-Visualizer/wiki/Zoom-Wizard).
***

Now we have to fill in the tiles table. Again, click in the last row. This enters "Relief" automatically in the layer column. If this is not the case, select the row "Relief" in the upper table first and try it again.

We downloaded tiles for the zoom level of five, so we enter 5 in the second column. Tile width and height are both 256.  
Now the most complicated part, the path. First, let's enter the path to the <tt>z5</tt> folder, which can be found in the <tt>relief05</tt> directory. In my case it is <tt>C:\Users\UserName\Downloads\relief05\z5</tt>. This directory contains sub directories <tt>row0</tt> to <tt>row31</tt>. We append <tt>rowR</tt> to the path, resulting in <tt>C:\Users\UserName\Downloads\relief05\row{R}</tt>. The <tt>{R}</tt> stands for row index. If *Route Visualizer* needs tile from row 8, it replaces <tt>{R}</tt> by 8 and looks into the directory <tt>C:\Users\UserName\Downloads\relief05\row8</tt>. However, this directory contains a lot of different files. Before we realised the naming scheme of the tiles was <tt>zoom_columnindex-rowindex.jpg</tt> (underscore between zoom and column index, minus between column and row index). So we change the path to <tt>C:\Users\UserName\Downloads\relief05\row{R}\\{Z}_{C}-{R}.jpg</tt>. For example, if *Route Visualizer* needs the tile from row 8 and column 5 (at zoom level 5) it replaces <tt>{R}</tt> by the row index, <tt>{C}</tt> by the column index and <tt>{Z}</tt> by the zoom value and therefore uses the file <tt>C:\Users\UserName\Downloads\relief05\row8\5_5-8.jpg</tt>.

That's it. Go back to the Route Visualizer tab and you should see in the bottom left corner the newly created layer and you should be able to select a zoom value.

Now you can download and add further tiles. The tables in the layers tab will get more populated. For example, my layer table looks something like that:
<table>
	<tr>
		<th>Name</th>
		<th>Sort Index</th>
	</tr>
	<tr>
		<td>Admin</td>
		<td>3</td>
	</tr>
	<tr>
		<td>Country</td>
		<td>0</td>
	</tr>
	<tr>
		<td>Crop</td>
		<td>5</td>
	</tr>
	<tr>
		<td>Forest</td>
		<td>6</td>
	</tr>
	<tr>
		<td>Grass</td>
		<td>7</td>
	</tr>
	<tr>
		<td>Ice</td>
		<td>8</td>
	</tr>
	<tr>
		<td>Relief</td>
		<td>1</td>
	</tr>
	<tr>
		<td>Sand</td>
		<td>9</td>
	</tr>
	<tr>
		<td>Streets</td>
		<td>4</td>
	</tr>
	<tr>
		<td>Swamp</td>
		<td>10</td>
	</tr>
	<tr>
		<td>Tundra</td>
		<td>11</td>
	</tr>
	<tr>
		<td>Water</td>
		<td>2</td>
	</tr>
</table>
When selecting the relief layer in the upper table, the tile table looks like that:
<table>
	<tr>
		<th>Layer</th>
		<th>Zoom</th>
		<th>Tile Width</th>
		<th>Tile Height</th>
		<th>Path</th>
	</tr>
	<tr>
		<td>Relief</td>
		<td>0</td>
		<td>256</td>
		<td>256</td>
		<td><tt>C:\Users\UserName\Tiles\relief00\z0\row{R}\{Z}_{C}-{R}.jpg</tt></td>
	</tr>
	<tr>
		<td>Relief</td>
		<td>1</td>
		<td>256</td>
		<td>256</td>
		<td><tt>C:\Users\UserName\Tiles\relief01\z1\row{R}\{Z}_{C}-{R}.jpg</tt></td>
	</tr>
	<tr>
		<td>Relief</td>
		<td>2</td>
		<td>256</td>
		<td>256</td>
		<td><tt>C:\Users\UserName\Tiles\relief02\z2\row{R}\{Z}_{C}-{R}.jpg</tt></td>
	</tr>
	<tr>
		<td>Relief</td>
		<td>3</td>
		<td>256</td>
		<td>256</td>
		<td><tt>C:\Users\UserName\Tiles\relief03\z3\row{R}\{Z}_{C}-{R}.jpg</tt></td>
	</tr>
	<tr>
		<td>Relief</td>
		<td>4</td>
		<td>256</td>
		<td>256</td>
		<td><tt>C:\Users\UserName\Tiles\relief04\z4\row{R}\{Z}_{C}-{R}.jpg</tt></td>
	</tr>
	<tr>
		<td>Relief</td>
		<td>5</td>
		<td>256</td>
		<td>256</td>
		<td><tt>C:\Users\UserName\Tiles\relief05\z5\row{R}\{Z}_{C}-{R}.jpg</tt></td>
	</tr>
	<tr>
		<td>Relief</td>
		<td>6</td>
		<td>256</td>
		<td>256</td>
		<td><tt>C:\Users\UserName\Tiles\relief06\z6\row{R}\{Z}_{C}-{R}.jpg</tt></td>
	</tr>
	<tr>
		<td>Relief</td>
		<td>7</td>
		<td>256</td>
		<td>256</td>
		<td><tt>C:\Users\UserName\Tiles\relief07\z7\row{R}\{Z}_{C}-{R}.jpg</tt></td>
	</tr>
	<tr>
		<td>Relief</td>
		<td>8</td>
		<td>256</td>
		<td>256</td>
		<td><tt>C:\Users\UserName\Tiles\relief08\z8\row{R}\{Z}_{C}-{R}.jpg</tt></td>
	</tr>
	<tr>
		<td>Relief</td>
		<td>9</td>
		<td>256</td>
		<td>256</td>
		<td><tt>C:\Users\UserName\Tiles\relief09\z9\row{R}\{Z}_{C}-{R}.jpg</tt></td>
	</tr>
</table>
Actually the path could be changed a bit here, e.g. to <tt>C:\Users\UserName\Tiles\relief09\z{Z}\row{R}\\{Z}_{C}-{R}.jpg</tt>. However, this does not make a difference.

## Tiles From Other Sources
You can of course use tiles from other sources in *Route Visualizer* as long as you can find the naming scheme. This has to be put into the path column of the tile table then.

## Relative Paths
You can also use relative paths to define the paths to the tiles.  
Example: The file <tt>Route Visualizer.exe</tt> is in the directory <tt>C:\Users\UserName\Desktop\Route Visualizer</tt>, the tiles in the directory <tt>C:\Users\UserName\Desktop\Route Visualizer\Tiles</tt>. Then the path to the tiles can be <tt>Tiles\\...</tt> (the dots have to be replaced by further subfolders and/or the file name, which, of course, is still needed).