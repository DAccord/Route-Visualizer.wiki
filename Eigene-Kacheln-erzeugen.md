**Diese Seite befindet sich im Aufbau.**

Zusammenfassung um unter Windows OSM-Kacheln zu rendern. Keine Garantie, dass alle Schritte notwendig sind und keine Garantie auf eine funktionstüchtige Anleitung. Bei mir hat es aber so funktioniert.

Quellen:
* [OSM-Wiki, Creating your own tiles](https://wiki.openstreetmap.org/wiki/Creating_your_own_tiles)
* [OSM-Wiki, PostGIS Installation](https://wiki.openstreetmap.org/wiki/PostGIS/Installation)
* [OSM-Wiki, Osm2pgsql](https://wiki.openstreetmap.org/wiki/Osm2pgsql)
* [OSM bright on Github](https://github.com/mapbox/osm-bright)
* [mb-util on Github](https://github.com/mapbox/mbutil/)
* [Learn OSM, TileMill](http://learnosm.org/en/map-design/tilemill/)
* [Learn OSM, Postgresql](http://learnosm.org/en/osm-data/setting-up-postgresql/)

1. PostgreSQL für Windows [herunter laden](http://www.postgresql.org/download/windows/) und installieren:
  * Während der Installation wird nach einem Passwort für den Benutzer gefragt, ich habe einfach "Passwort" verwendet. Dieses Passwort merken! Das Passwort wird immer benötigt, wenn in einem der weiteren Schritte nach einem Passwort gefragt wird.
  * Den Port auf 5432 und alle anderen Voreinstellungen belassen.
2. Den PostgreSQL-Server starten. Dazu pgAdmin-Programm öffnen, Rechtsklick auf PostgreSQL und verbinden.
3. PostGIS herunterladen und installieren.
  1. [Hier](http://download.osgeo.org/postgis/windows/) den pg-Ordner mit der höchsten Nummer öffnen und dann die richtige exe-Datei herunterladen (32 bzw. 64 Bit).
  2. Bei der Installation alle Voreinstellungen belassen.
4. Datenbank und User erstellen. Dazu eine Eingabeaufforderung öffnen und zum <tt>bin</tt>-Ordner der PostgreSQL-
Installation navigieren, üblicherweise <tt>C:\Program Files\PostgreSQL\9.5\bin</tt>. Die Navigation erfolgt mit Eingabe von <tt>cd "C:\Program Files\PostgreSQL\9.5\bin"</tt> in der Eingabeaufforderung und Bestätigung mit Enter.  
Dort <tt>createuser -U postgres gisuser</tt> eingeben und Bestätigung mit Enter. Wenn nach dem Passwort gefragt wird, das Passwort aus Schritt 1 eingeben. Während der Eingabe des Passworts werden keine Zeichen angezeigt.  
<tt>createdb -U postgres -E UTF8 -O gisuser gis</tt> und Bestätigung mit Enter.  
<tt>createlang -U postgres plpgsql gis</tt> und Bestätigung mit Enter.  
Im pgAdmin-Programm sollte (evtl. neu starten) nun eine zweite Datenbank mit dem Namen gis vorhanden sein, sowie ein Benutzer mit Namen gisuser angelegt worden sein.  
Wieder mit Rechtsklick und Verbinden den Server starten.
5. Das gezippte osm2pgsql-Paket [herunterladen](https://vanguard.houghtonassociates.com/browse/OSM-OSM2PSQL-95/artifact) und das ganze Entpacken.
6. Daten von OSM im <tt>.osm.pbf</tt>-Format herunterladen, z. B. von [geofabrik](http://download.geofabrik.de/) oder [Mapzen](https://mapzen.com/data/metro-extracts).  
Zum Testen erst mal eine kleinere Region wählen, z. B. [Wien](https://s3.amazonaws.com/metro-extracts.mapzen.com/vienna_austria.osm.pbf).
7. Eine Eingabeaufforderung starten und mittels <tt>cd "Pfad"</tt> in den Pfad navigieren, wo die Datei <tt>osm2pgsql</tt> liegt (heruntergeladen bei Schritt 5).
8. Die OSM-Daten in die Datenbank importieren:  
<tt>osm2pgsql -s -U postgres -d gis PfadZurOSMPBFDatei --port 5432 --host localhost -W -S PfadZumStyleFile</tt>  
Den Pfad zur osm.pbf.-Datei am besten in Anführungszeichen schreiben, um Probleme mit Leerzeichen zu verhindern. Der Pfad zum Style-File ist der gleiche Pfad wo auch die <tt>osm2pgsql.exe</tt>-Datei liegt plus dem Dateinamen <tt>default.style</tt>. Eingefüllt schaut das ganze dann zum Beispiel so aus:  
<tt>osm2pgsql -s -U postgres -d gis "C:\Users\UserName\austria-latest.osm.pbf" --port 5432 --host localhost -W -S "C:\Users\UserName\cygwin-package\default.style"</tt>  
und mit Enter bestätigen. Es wird nach dem Passwort aus dem ersten Schritt gefragt. Eingeben und Enter.  
Der Import wird gestartet und dauert etwas länger.
9. Mapnik installieren wie [hier](https://github.com/mapnik/mapnik/wiki/WindowsInstallation#manual-instructions) beschrieben.
10. [TileMill](https://www.mapbox.com/tilemill/) installieren.
11. [OSM-Bright master](https://github.com/mapbox/osm-bright/archive/master.zip) herunter laden und entpacken.
12. Im Zielordner von osm-bright-master (da wo die Dateien <tt>configure.py.sample</tt> etc drin sind einen Ordner <tt>shp</tt> erstellen.
13. Die Dateien http://data.openstreetmapdata.com/simplified-land-polygons-complete-3857.zip
und http://data.openstreetmapdata.com/land-polygons-split-3857.zip herunterladen und entpacken. Die entstehenden Dateien (land_polygons.* und simplified_land_polygons.*) in den unter Schritt 12 erstellten Ordner verschieben.
14. [Shapeindex für Windows](http://mapnik.s3.amazonaws.com/dist/archive/shapeindex-2.2.0-win-x86_32.zip) herunter laden und entpacken.
15. Die Datei <tt>shapeindex.exe</tt> in den <tt>shp</tt>-Ordner aus Schritt 12 verschieben.
16. Eingabeaufforderung öffnen und in den <tt>shp</tt>-Ordner navigieren.
17. <tt>shapeindex land_polygons.shp</tt> eingeben und bestätigen mit Enter.
18. <tt>shapeindex simplified_land_polygons.shp</tt> eingeben und bestätigen mit Enter.
19. Im osm-bright-master-Ordner die Datei <tt>configure.py.sample</tt> kopieren und umbenennen in <tt>configure.py</tt>. Die Datei im Editor öffnen und folgende Änderungen vornehmen:
  * <tt>config["name"] = "OSM Bright"</tt>: Hier kannst du statt OSM Bright einen anderen Projektnamen vergeben.
  * <tt>config["postgis"]["host"]     = "localhost"</tt>
  * <tt>config["postgis"]["port"]     = "5432"</tt>
  * <tt>config["postgis"]["dbname"]   = "gis"</tt>
  * <tt>config["postgis"]["user"]     = "postgres"</tt>
  * <tt>config["postgis"]["password"] = "Passwort"</tt> Das ist das Passwort aus Schritt 1.
  * <tt>config["land-high"] = path.join(getcwd(),"shp/land_polygons.shp")</tt>
  * <tt>config["land-low"] = path.join(getcwd(),"shp/simplified_land_polygons.shp")</tt>  
Die Datei speichern.
20. Eingabeaufforderung öffnen und zum Pfad von osm-bright-master navigieren. <tt>python make.py</tt> eingeben und bestätigen mit Enter.
21. TileMill starten. Bei der Projektauswahl das Projekt mit dem Namen aus Schritt 19 öffnen. Es dauert jetzt wahrscheinlich etwas länger. Zoome dann in die Richtung von Wien. Wenn du ein Kartenbild von Wien siehst, Glückwunsch!
22. Klicke auf den Schraubenschlüssel rechts oben. Wähle Bounds (Grenzen) so, dass innerhalb des hellen Rechtsecks nur Wien zu sehen ist (z. B. <tt>16.1472,48.0540,16.7033,48.3820</tt>). Bei Center wähle einen Punkt, der innerhalb dieses Rechtecks liegt und hänge am Schluss eine <tt>,Z</tt> an, wobei Z eine Zahl ist. Z. B. <tt>16.3,48.3000,12</tt>. Klicke unten auf Save.
23. Klicke nun rechts oben auf Export und dann auf MBTiles. Wähle Start- und End-Zoomstufe. Am besten zum Testen so, dass ca. 100 Tiles (Kacheln) entstehen. Center und Bounds sollte von vorhin übernommen worden sein. Klicke auf Export.
24. Es erscheint ein Overlay, in dem du den Fortschritt des Exports siehst. Wenn nicht, klicke noch mal auf Export und auf View Exports.
25. Wenn der Export abgeschlossen ist, klicke auf Save und dann auf Save MBTiles. Merke dir den angezeigten Pfad.
26. Downloade [mb-util](https://github.com/mapbox/mbutil/archive/master.zip) und entpacke es.
27. Eingabeaufforderung öffnen und in den mbutil-master-Ordner navigieren. <tt>python setup.py install</tt> eingeben und mit Enter bestätigen.
28. Verschiebe die Datei aus Schritt 25 in den mbutil-master-Ordner.
29. Extrahiere die Kacheln mit dem Befehl <tt>python mb-util NameDerMbtilesDatei Tiles</tt>. Es entsteht ein Ordner Tiles, darin sind Ordner für die vorher gewählten Zoomstufen, darin Ordner für die Spalte, darin Dateien für jede Zeile.
30. Kacheln in *Route Visualizer* importieren, der letzte Teil für den Pfad ist <tt>{Z}\{C}\{R}.png</tt>.



https://www.e-education.psu.edu/geog585/node/711

https://github.com/mapbox/osm-bright