Diese Seite bietet eine deutschsprachige Anleitung um unter Windows OSM-Kacheln zu rendern.
Es besteht keine Garantie, dass alle Schritte notwendig sind und keine Garantie auf eine funktionstüchtige Anleitung. Bei mir hat es aber so funktioniert.

Im Laufe der Anleitung muss mit der Eingabeaufforderung gearbeitet werden und Umgebungsvariablen müssen geändert werden. Ich übernehme keine Verantwortung für möglicherweise auftretende Probleme, du folgst dieser Anleitung auf eigene Gefahr.

Lese am besten jedes Unterkapitel komplett, bevor du mit der Abarbeitung der Arbeitsschritte beginnst.

Beachte unbedingt die Lizenzhinweise der verwendeten Programme und die [Lizenzhinweise von OSM](https://www.openstreetmap.org/copyright/de), wenn du mit der Erstellung der Kacheln fertig bist.

***

Quellen:
* [OSM-Wiki, Creating your own tiles](https://wiki.openstreetmap.org/wiki/Creating_your_own_tiles)
* [OSM-Wiki, PostGIS Installation](https://wiki.openstreetmap.org/wiki/PostGIS/Installation)
* [OSM-Wiki, Osm2pgsql](https://wiki.openstreetmap.org/wiki/Osm2pgsql)
* [OSM bright on Github](https://github.com/mapbox/osm-bright)
* [mb-util on Github](https://github.com/mapbox/mbutil/)
* [Learn OSM, TileMill](http://learnosm.org/en/map-design/tilemill/)
* [Learn OSM, Postgresql](http://learnosm.org/en/osm-data/setting-up-postgresql/)
* [mapnik installation guide for windows on Github](https://github.com/mapnik/mapnik/wiki/WindowsInstallation#manual-instructions)

***

## Python
1. [Python 2.7](https://www.python.org/download/releases/2.7/) (MSI Installer) herunterladen und installieren.
2. Installation testen:
  1. Eingabeaufforderung öffnen (<tt>Windows-Taste + R</tt>, <tt>cmd</tt> eintippen und mit <tt>Enter</tt> bestätigen)
  2. Tippe <tt>python</tt> ein und bestätige mit der <tt>Enter</tt>-Taste. Es sollte jetzt Ausgabe der Art <tt>Python 2.7.10 (default, May 23 2015, 09:40:32) ... Type "help", "copyright" ...</tt> entstehen.  
Wenn du diese (oder eine ähnliche) Ausgabe siehst, kannst du mit dem Kapitel "PostgreSQL und PostGIS" fortfahren. Ansonsten musst Python zu den Systemvariablen hinzugefügt werden.  Wie du das Umgebungsvariablen-Fenster öffnest, unterscheidet sich je nach verwendeter Windows-Version. Googlen nach <tt>Windows-Version Umgebungsvariablen</tt> hilft, das Fenster zu öffnen.  
Füge nun die Pfade <tt>C:\Python27\\</tt> und <tt>C:\Python27\Scripts</tt> zur Systemvariablen <tt>Path</tt> hinzu (möglicherweise heißt die Variable <tt>PATH</tt>, was aber egal ist). Beachte, dass die Pfade durch ein Semikolon <tt>;</tt> voneinander getrennt werden müssen (auch von evtl. schon vorher vorhandenen Pfaden!).  
Probiere noch einmal die Unterpunkte von "Installation testen" oben.

## PostgreSQL und PostGIS
1. PostgreSQL für Windows [herunter laden](http://www.postgresql.org/download/windows/) und installieren.
  * Während der Installation wird nach einem Passwort für den Benutzer postgres gefragt, ich habe einfach "Passwort" verwendet. Dieses Passwort merken! Das Passwort wird *immer* benötigt, wenn in einem der weiteren Schritte nach einem Passwort gefragt wird (im folgenden wird nicht immer erwähnt, ob eine Passwort-Abfrage kommt oder nicht).
  * Den Port auf 5432 und alle anderen Voreinstellungen belassen.
2. Den PostgreSQL-Server starten. Dazu pgAdmin-Programm (wurde mit PostgreSQL installiert) öffnen, Rechtsklick auf PostgreSQL und verbinden.
3. PostGIS herunterladen und installieren.
  * [Hier](http://download.osgeo.org/postgis/windows/) den pg-Ordner mit der höchsten Nummer öffnen und dann die richtige exe-Datei herunterladen (32 bzw. 64 Bit).
  * Bei der Installation alle Voreinstellungen belassen.
4. Datenbank und User erstellen:
  * Eingabeaufforderung öffnen und zum <tt>bin</tt>-Ordner der PostgreSQL-Installation navigieren, üblicherweise <tt>C:\Program Files\PostgreSQL\9.5\bin</tt>. Die Navigation erfolgt mit Eingabe von <tt>cd "C:\Program Files\PostgreSQL\9.5\bin"</tt> in der Eingabeaufforderung und Bestätigung mit Enter.
  * In der Eingabeaufforderung die folgenden Befehlen eingeben und nach jeder Zeile mit der <tt>Enter</tt>-Taste bestätigen. Wenn nach dem Passwort gefragt wird, das Passwort aus Schritt 1 eingeben. Während der Eingabe des Passworts werden keine Zeichen angezeigt.  
<tt>createuser -U postgres gisuser</tt>  
<tt>createdb -U postgres -E UTF8 -O gisuser gis</tt>  
<tt>createlang -U postgres plpgsql gis</tt>  
Im pgAdmin-Programm sollte (evtl. neu starten und wieder verbinden) nun eine zweite Datenbank mit dem Namen <tt>gis</tt> vorhanden sein, sowie ein Benutzer mit Namen gisuser angelegt worden sein.

**Hinweis:** Die Datenbank <tt>gis</tt> wird in den nachfolgenden Schritten gebraucht, lasse also pgAdmin geöffnet und die Datenbank verbunden.

## Daten von OSM herunterladen
Daten von OSM im <tt>.osm.pbf</tt>-Format herunterladen, z. B. von [geofabrik](http://download.geofabrik.de/) oder [Mapzen](https://mapzen.com/data/metro-extracts).  
Zum Testen erst mal eine kleinere Region wählen, z. B. [Wien](https://s3.amazonaws.com/metro-extracts.mapzen.com/vienna_austria.osm.pbf).

## osm2pgsql
1. Das gezippte osm2pgsql-Paket [herunterladen](https://vanguard.houghtonassociates.com/browse/OSM-OSM2PSQL-95/artifact) und das ganze Entpacken.
2. Eingabeaufforderung starten und mittels <tt>cd "Pfad"</tt> in den Pfad navigieren, wo die Datei <tt>osm2pgsql</tt> liegt.
3. Die OSM-Daten mit folgendem Befehl in der Eingabeaufforderung in die Datenbank importieren:  
<tt>osm2pgsql -s -U postgres -d gis PfadZurOSMPBFDatei --port 5432 --host localhost -W -S PfadZumStyleFile</tt>  
Den Pfad zur osm.pbf.-Datei und zum Style-File am besten in Anführungszeichen schreiben, um Probleme mit Leerzeichen zu verhindern. Der Pfad zum Style-File ist der gleiche Pfad wo auch die <tt>osm2pgsql.exe</tt>-Datei liegt plus dem Dateinamen <tt>default.style</tt>. Eingefüllt schaut das ganze dann zum Beispiel so aus:  
<tt>osm2pgsql -s -U postgres -d gis "C:\Users\UserName\vienna_austria.osm.pbf" --port 5432 --host localhost -W -S "C:\Users\UserName\cygwin-package\default.style"</tt>  
und mit Enter bestätigen.
5. Der Import wird gestartet (der Import dauert möglicherweise etwas länger).

## Mapnik
1. Mapnik-Dateien [herunterladen](http://mapnik.s3.amazonaws.com/dist/v2.2.0/mapnik-win-v2.2.0.zip).
2. Die herunter geladenen Datei entpacken und nach <tt>C:\mapnik-v2.2.0\ verschieben.
3. Du musst jetzt Windows-Umgebungsvariablen hinzufügen. Wie du das Umgebungsvariablen-Fenster öffnest, unterscheidet sich je nach verwendeter Windows-Version. Googlen nach <tt>Windows Version Umgebungsvariablen</tt> hilft, das Fenster zu öffnen.
  1. <tt>C:\mapnik-v2.2.0\lib</tt> der <tt>Path</tt>-Variable hinzufügen (es könnte sein, dass die Variable <tt>PATH</tt> heißt, was aber egal ist). Wenn schon ein Pfad in der <tt>Path</tt>-Variable steht, musst du den neuen Pfad mit einem Semikolon <tt>;</tt> vom vorherigen abtrennen.
  2. <tt>C:\mapnik-v2.2.0\bin</tt> der <tt>PATH</tt>-Variable hinzufügen (es könnte sein, dass die Variable <tt>PATH</tt> heißt, was aber egal ist). Wenn schon ein Pfad in der <tt>Path</tt>-Variable steht, musst du den neuen Pfad mit einem Semikolon <tt>;</tt> vom vorherigen abtrennen.
  3. <tt>C:\mapnik-v2.2.0\python\2.7\site-packages</tt> der <tt>Path</tt>-Variable hinzufügen (es könnte sein, dass die Variable <tt>PATH</tt> heißt, was aber egal ist). Wenn schon ein Pfad in der <tt>Path</tt>-Variable steht, musst du den neuen Pfad mit einem Semikolon <tt>;</tt> vom vorherigen abtrennen.
  4. <tt>C:\mapnik-v2.2.0\python\2.7\site-packages</tt> zur Systemvariablen <tt>PYTHONPATH</tt> hinzufügen. Wenn schon ein Pfad in der <tt>PYTHONPATH</tt>-Variable steht, musst du den neuen Pfad mit einem Semikolon <tt>;</tt> vom vorherigen abtrennen.  
  **Hinweis:** Ich habe die <tt>mapnik</tt>-Pfade zu der Systemvariablen <tt>Path</tt> und zur Benutzervariablen <tt>Path</tt> hinzugefügt, bin mir aber nicht sicher, ob man sie wirklich zu beiden hinzufügen muss.  
  **Hinweis:** Wenn eine Variable nicht existiert, erstelle sie neu.
4. Testen der Pfad-Variablen: Öffne eine Eingabeaufforderung, gebe <tt>path</tt> ein und bestätige mit der <tt>Enter</tt>-Taste. Kontrolliere, ob <tt>C:\mapnik-v2.2.0\lib</tt> und <tt>C:\mapnik-v2.2.0\bin</tt> in der angezeigten Liste vorhanden sind.
5. Gebe in der Eingabeaufforderung <tt>python.exe</tt> ein und bestätige mit der <tt>Enter</tt>-Taste. Tipppe dann <tt>import mapnik</tt> ein und bestätige wiederum mit der <tt>Enter</tt>-Taste. Es dauert kurz, während der Import durchgeführt wird. Wenn dann in der nächsten Zeile wieder <tt>>>></tt> steht, passt alles.
6. Demo-Programm testen
  1. Gehe im Explorer zu <tt>C:\mapnik-v2.2.0\demo\python</tt>.
  2. Klicke doppelt auf <tt>rundemo.py</tt>.
  3. Es sollten mehrere <tt>demo.\*</tt>-Dateien entstehen.

Sollten in einem der Schritte Probleme auftauchen, gibt es auf der [Mapnik-Seite](https://github.com/mapnik/mapnik/wiki/WindowsInstallation#trouble-shooting) Trouble Shooting-Hinweise.

## OSM-Bright
1. [OSM-Bright master](https://github.com/mapbox/osm-bright/archive/master.zip) herunter laden und entpacken.
2. Im Zielordner von osm-bright-master (da wo die Dateien <tt>configure.py.sample</tt> etc drin sind einen Ordner <tt>shp</tt> erstellen.
3. Die Dateien <tt>http://data.openstreetmapdata.com/simplified-land-polygons-complete-3857.zip</tt>
und <tt>http://data.openstreetmapdata.com/land-polygons-split-3857.zip</tt> herunterladen und entpacken. Die entstehenden Dateien (<tt>land_polygons.\*</tt> und <tt>simplified_land_polygons.\*</tt>) in den im vorigen Schritt erstellten <tt>shp</tt>-Ordner verschieben.

## Shapeindex
1. [Shapeindex für Windows](http://mapnik.s3.amazonaws.com/dist/archive/shapeindex-2.2.0-win-x86_32.zip) herunter laden und entpacken.
2. Die Datei <tt>shapeindex.exe</tt> in den <tt>shp</tt>-Ordner aus dem vorigen Unterkapitel verschieben.
3. Eingabeaufforderung öffnen und in den <tt>shp</tt>-Ordner navigieren.
4. <tt>shapeindex land_polygons.shp</tt> eingeben und bestätigen mit Enter.
5. <tt>shapeindex simplified_land_polygons.shp</tt> eingeben und bestätigen mit Enter.

## OSM-Bright
1. Im <tt>osm-bright-master</tt>-Ordner die Datei <tt>configure.py.sample</tt> kopieren und umbenennen in <tt>configure.py</tt>. Die Datei im Editor öffnen und folgende Änderungen/Angaben vornehmen:
  * <tt>config["name"] = "OSM Bright"</tt>: Hier kannst du statt OSM Bright einen anderen Projektnamen vergeben.
  * <tt>config["postgis"]["host"]     = "localhost"</tt>
  * <tt>config["postgis"]["port"]     = "5432"</tt>
  * <tt>config["postgis"]["dbname"]   = "gis"</tt>
  * <tt>config["postgis"]["user"]     = "postgres"</tt>
  * <tt>config["postgis"]["password"] = "Passwort"</tt> Das ist das Passwort aus Schritt 1.
  * <tt>config["land-high"] = path.join(getcwd(),"shp/land_polygons.shp")</tt>
  * <tt>config["land-low"] = path.join(getcwd(),"shp/simplified_land_polygons.shp")</tt>  
Die Datei speichern.
2. Eingabeaufforderung öffnen und zum Pfad von <tt>osm-bright-master</tt> navigieren. <tt>python make.py</tt> eingeben und bestätigen mit Enter.

## TileMill
1. [TileMill](https://www.mapbox.com/tilemill/) installieren.
2. TileMill starten. Bei der Projektauswahl das Projekt mit dem Namen aus dem vorigen Unterabschnitt öffnen. Das Laden dauert jetzt wahrscheinlich etwas länger. Zoome dann in die Richtung von Wien. Wenn du ein Kartenbild von Wien siehst, Glückwunsch!
3. Klicke auf den Schraubenschlüssel rechts oben. Wähle <tt>Bounds</tt> (Grenzen) so, dass innerhalb des hellen Rechtsecks nur Wien zu sehen ist (z. B. <tt>16.1472,48.0540,16.7033,48.3820</tt>). Bei <tt>Center</tt> wähle einen Punkt, der innerhalb dieses Rechtecks liegt und hänge am Schluss eine <tt>,Z</tt> an, wobei Z eine Zahl ist. Z. B. <tt>16.3,48.3000,12</tt>. Klicke unten auf Save.
4. Klicke nun rechts oben auf <tt>Export</tt> und dann auf <tt>MBTiles</tt>. Wähle Start- und End-Zoomstufe. Am besten zum Testen so, dass ca. 100 Tiles (Kacheln) entstehen. <tt>Center</tt> und <tt>Bounds</tt> sollten vom vorherigen Schritt übernommen worden sein. Klicke auf <tt>Export</tt>.
5. Es erscheint ein Overlay, in dem du den Fortschritt des Exports siehst. Wenn nicht, klicke noch mal auf <tt>Export</tt> und auf <tt>View Exports</tt>.
6. Wenn der Export abgeschlossen ist, klicke auf <tt>Save</tt> und dann auf <tt>Save MBTiles</tt>. Merke dir den angezeigten Pfad.

## mb-util
1. Downloade [mb-util](https://github.com/mapbox/mbutil/archive/master.zip) und entpacke es.
2. Öffne eine Eingabeaufforderung und navigiere in den mbutil-master-Ordner. <tt>python setup.py install</tt> eingeben und mit Enter bestätigen.
3. Verschiebe die von TileMill exportierte <tt>\*.mbtiles</tt>-Datei in den <tt>mbutil-master</tt>-Ordner.
4. Extrahiere die Kacheln mit dem Befehl <tt>python mb-util NameDerMbtilesDatei.mbtiles Tiles</tt>. Es entsteht ein Ordner <tt>Tiles</tt>, darin sind Ordner für die vorher gewählten Zoomstufen, darin Ordner für die Spalte, darin Dateien für jede Zeile.

## Route Visualizer
Kacheln in *Route Visualizer* importieren, der letzte Teil für den Pfad ist <tt>{Z}\\{C}\\{R}.png</tt>.