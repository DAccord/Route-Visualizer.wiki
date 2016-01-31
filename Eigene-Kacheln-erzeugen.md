**Diese Seite befindet sich im Aufbau.**

Zusammenfassung um unter Windows OSM-Kacheln zu rendern.

Quellen:
* [OSM-Wiki, Creating your own tiles](https://wiki.openstreetmap.org/wiki/Creating_your_own_tiles)
* [OSM-Wiki, PostGIS Installation](https://wiki.openstreetmap.org/wiki/PostGIS/Installation)
* [OSM-Wiki, Osm2pgsql](https://wiki.openstreetmap.org/wiki/Osm2pgsql)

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
6. Daten von OSM im <tt>.osm.pbf</tt>-Format herunterladen, z. B. von [geofabrik](http://download.geofabrik.de/).  
Zum Testen erst mal eine kleinere Region wählen, z. B. [Österreich](http://download.geofabrik.de/europe/austria.html).
7. Eine Eingabeaufforderung starten und mittels <tt>cd "Pfad"</tt> in den Pfad navigieren, wo die Datei <tt>osm2pgsql</tt> liegt (heruntergeladen bei Schritt 5).
8. Die OSM-Daten in die Datenbank importieren:  
<tt>osm2pgsql -s -U postgres -d gis PfadZurOSMPBFDatei --port 5432 --host localhost -W -S PfadZumStyleFile</tt>  
Den Pfad zur osm.pbf.-Datei am besten in Anführungszeichen schreiben, um Probleme mit Leerzeichen zu verhindern. Der Pfad zum Style-File ist der gleiche Pfad wo auch die <tt>osm2pgsql.exe</tt>-Datei liegt plus dem Dateinamen <tt>default.style</tt>. Eingefüllt schaut das ganze dann zum Beispiel so aus:  
<tt>osm2pgsql -s -U postgres -d gis "C:\Users\UserName\austria-latest.osm.pbf" --port 5432 --host localhost -W -S "C:\Users\UserName\cygwin-package\default.style"</tt>  
und mit Enter bestätigen. Es wird nach dem Passwort aus dem ersten Schritt gefragt. Eingeben und Enter.  
Der Import wird gestartet und dauert etwas länger.
9. Mapnik installieren wie [hier](https://github.com/mapnik/mapnik/wiki/WindowsInstallation#manual-instructions) beschrieben.



https://www.e-education.psu.edu/geog585/node/711

https://github.com/mapbox/osm-bright