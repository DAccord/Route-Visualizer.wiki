In diesem Fenster werden zwei Tabellen angezeigt. Die Ebenen in der oberen, die dazugehörigen Zoomstufen unten.

Eine Ebene ist eine Überkategorie um die Kacheln einzusortieren. Um Kacheln zu erstellen, wird ein Gitter über die Weltkarte gelegt und dann an den Linien zerteilt. Es entstehen so kleine Ausschnitte der Karte, die über die Zeilen- und Spaltennummer identifiziert werden können. Je detailreicher die Karte, desto feiner muss das Gitter sein.

Ebenen könnten z. B. "Relief" oder "Wasser" sein. Die entsprechenden Kacheln werden dann von *Route Visualizer* zusammengesetzt, um das Bild der Karte darzustellen. Dabei wird mit der Ebene angefangen, die den niedrigsten Sortierindex hat. Diese bildet also den Hintergrund. Alle anderen Ebenen (auch die Routen werden als Ebene behandelt) werden darüber gezeichnet.

## Kacheln von maps-for-free.com herunterladen
Eine Quelle von Kacheln, die problemlos in *Route Visualizer* verwendet werden können, ist [maps-for-free.com](http://www.maps-for-free.com). Folge dieser Anleitung, um diese Kacheln zu verwenden. Hier wird exemplarisch gezeigt wie die Relief-Kacheln in Zoomstufe fünf heruntergeladen und in *Route Visualizer* verwendet werden können. Die anderen Kacheln können nach dem gleichen Schema eingefügt werden.

Gehe auf die Interseite [maps-for-free.com](http://www.maps-for-free.com). Klicke dort auf "Imprint/Tutorial". In der Kopfzeile des neu erschienenen Fensters klicke auf Download. Dort steht: "All relief maps and layers can be downloaded using the following URL pattern: http://maps-for-free.com/zips/relief02.tgz". Wir möchten die Relief-Kacheln in Zoomstufe fünf herunterladen. Das bedeutet wir gehen auf die Internetseite http://maps-for-free.com/zips/relief05.tgz. Nun sollte der Download starten.

Wenn der Download abgeschlossen ist, habt ihr im gewählten Zielordner eine Datei <tt>relief05.tgz</tt>. Diese muss jetzt entpackt werden. Dazu empfehle ich 7-zip. Dieses Programm könnt ihr von der [7-zip-Homepage](http://www.7-zip.de/) herunterladen.  
Macht dann einen Rechtsklick auf <tt>relief05.tgz</tt>, wählt "7-Zip" und "Hier entpacken". Ihr habt dann eine Datei <tt>relief05.tar</tt> im selben Verzeichnis wie die <tt>relief05.tgz</tt>-Datei. Macht jetzt Rechtsklick auf die <tt>relief05.tar</tt>-Datei, wählt "7-Zip" und dann "Entpacken nach "relief05\"". Wenn das Entpacken abgeschlossen ist, habt ihr einen neuen Ordner <tt>relief05</tt>, wieder im selben Verzeichnis.  
Darin befindet sich der Ordner <tt>z5</tt>, in diesem die Ordner <tt>row0</tt> bis <tt>row31</tt>. Darin sind die einzelnen Kacheln gespeichert. In <tt>row0</tt> z. B. die Kacheln <tt>5_0-0.jpg</tt> bis <tt>5_31-0.jpg</tt>. Die erste Zahl gibt hierbei die Zoomstufe an (hier 5), die zweite die Spalte (hier 0 bis 31) und die dritte die Zeile (hier 0). Nicht verwunderlich, dass im <tt>row0</tt>-Ordner alle Kacheln an der letzten Stelle des Dateinamens eine null stehen haben.  
Eine weitere wichtige Eigenschaft ist die Kachel-Größe in Pixeln. Diese finden wir, indem wir auf eine der jpg-Dateien rechtsklicken und auf "Eigenschaften" klicken. Im neuen Fenster klicken wir auf den Reiter "Details". Unter "Bild &ndash; Abmessungen" finden wir die Größe des Bildes, 256 Pixel breit und 256 Pixel hoch.

Jetzt müssen wir *Route Visualizer* mitteilen, wo er die Kacheln finden kann. Startet dazu *Route Visualizer* und geht in den Ebenen-Tab. Am besten fügen wir eine neue Ebene hinzu. Dazu klickt in die letzte Zeile der Ebenen-Tabelle und gebt einen neuen Namen ein, z. B. "Relief". Beim Sortierindex solltet ihr eine möglichst niedrige Zahl verwenden, da eine Reliefkarte den Hintergrund der Karte darstellt. Wasser oder Straßen sollen auf die Reliefkarte gezeichnet werden, deshalb sollten diese dann eine höhere Nummer haben als die Relief-Ebene. Verwendet also z. B. 0 als Sortierindex.

***
Ab Version 0.3.0-beta gibt es den Zoom-Assistenten, der hilft, die nun folgenden Eintragungen durchzuführen. Natürlich könnt ihr auch weiter manuell arbeiten. Die Anleitung zum Zoom-Assistenen findet ihr [hier](https://github.com/DAccord/Route-Visualizer/wiki/Zoom-Assistent).
***

Jetzt müssen wir in der Kachel-Tabelle die Felder ausfüllen. Klickt dazu wieder in die letzte Zeile der Kachel-Tabelle. Das füllt automatisch die Ebenen-Spalte aus. Dort sollte jetzt der vorher eingegebene Name der Ebene stehen. Wenn nicht, wählt in der Ebenen-Tabelle die neu erstellte Ebene aus.

Der Zoomwert der heruntergeladenen Kacheln ist fünf, wir geben also in die zweite Spalte 5 ein. Die Kachel-Breite und -Höhe, wir erinnern uns, sind jeweils 256.  
Jetzt das schwierigste, der Pfad. Als erstes geben wir mal den Pfad zum <tt>z5</tt>-Ordner (der im <tt>relief05</tt>-Ordner) liegt, an. Bei mir ist das <tt>C:\Users\UserName\Downloads\relief05\z5</tt>. In diesem Ordner sind ja die Kacheln in den Ordnern <tt>row0</tt> bis <tt>row31</tt> abgelegt. Wir ergänzen also den Pfad zu <tt>C:\Users\UserName\Downloads\relief05\row{R}</tt>. Das <tt>{R}</tt> bedeutet hierbei "row index" (Zeilenindex). Wenn *Route Visualizer* Kacheln der Zeile 8 braucht, ersetzt das Programm <tt>{R}</tt> einfach durch 8 und sucht dann also im Pfad <tt>C:\Users\UserName\Downloads\relief05\row8</tt>. Dort sind aber viele Dateien enthalten. Oben haben wir aber schon gesehen, nach welchem Schema diese benannt sind: <tt>Zoomwert_Spaltenindex-Zeilenindex.jpg</tt> (Unterstrich zwischen Zoomwert und Spaltenindex, Bindestrich zwischen Spaltenindex und Zeilenindex). Wir erweitern also den Pfad zu <tt>C:\Users\UserName\Downloads\relief05\row{R}\\{Z}_{C}-{R}.jpg</tt>. Braucht Route Visualizer jetzt also z. B. die Kachel aus Zeile 8 und Spalte 5 (mit Zoomwert 5) ersetzt das Programm <tt>{R}</tt> durch den Zeilenindex, <tt>{C}</tt> durch den Spaltenindex und <tt>{Z}</tt> durch den Zoomwert und verwendet somit die Datei <tt>C:\Users\UserName\Downloads\relief05\row8\5_5-8.jpg</tt>.

Das war's auch schon. Wenn du zum Route Visualizer-Tab zurückkehrst, solltest du links unten deine neu hinzugefügte Ebene sehen und eine Zoomstufe auswählen können.

Du kannst jetzt weitere Tiles herunterladen und hinzufügen. Die Tabellen werden dadurch natürlich immer voller. Bei mir steht in der Ebenen-Tabelle z. B. folgendes:
<table>
	<tr>
		<th>Name</th>
		<th>Sortierindex</th>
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
Exemplarisch schaut die Kacheln-Tabelle, wenn ich in der Ebenen-Tabelle Relief wähle, so aus:
<table>
	<tr>
		<th>Ebene</th>
		<th>Zoom</th>
		<th>Tile-Breite</th>
		<th>Tile-Höhe</th>
		<th>Pfad</th>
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
Eigentlich könnte hier noch der Pfad angepasst werden, z. B. zu <tt>C:\Users\UserName\Tiles\relief09\z{Z}\row{R}\\{Z}_{C}-{R}.jpg</tt>. Das macht allerdings keinen Unterschied.

## Kacheln anderer Quellen
Wenn ihr Kacheln anderer Quellen habt, könnt ihr diese auch in *Route Visualizer* verwenden, wenn ihr das Benennungsschema erkennt. Dieses müsst ihr dann in der Pfad-Spalte der Kachel-Tabelle angeben.

## Relative Pfadangaben
Es können auch relative Pfade zur Angabe der Kacheln verwendet werden.  
Beispiel: Wenn die Datei <tt>Route Visualizer.exe</tt> im Ordner <tt>C:\Users\UserName\Desktop\Route Visualizer</tt> liegt, die Kacheln in <tt>C:\Users\UserName\Desktop\Route Visualizer\Tiles</tt> kann für die Pfadangabe <tt>Tiles\\...</tt> verwendet werden (die ... stehen für die Auslassungen für weitere Unterordner und den Dateinamen, die natürlich trotzdem noch benötigt werden).