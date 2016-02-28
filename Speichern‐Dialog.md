Diese Seite erklärt die einzelnen Einstellmöglichkeiten für den Speicher-Dialog. Abhängig davon, wie man die Karte speichern möchte, werden verschiedene Punkte angezeigt.

### Aktuelle Position
Während der Animation wird die aktuelle Position mit einem gefüllten Kreis in der gewählten Farbe und dem gewählten Durchmesser angezeigt. Der Effekt ist [in diesem Bild](https://raw.githubusercontent.com/DAccord/Route-Visualizer/master/Route%20Visualizer/Help/Images/Animation_infinite.gif) zu erkennen (aktuelle Position in rot).

### Bildgröße
Hiermit kannst du die Bildgröße wählen. Wähle entweder "Höhe" oder "Breite" und gib einen Wert ein. Die zweite Bildseite wird dann so gewählt, dass das Bildverhältnis korrekt ist. Setze den Wert Null, um die Originalgröße zu verwednen.

### Ausgabe
#### Hintergrund jedes Mal/Hintergrund einmal
Bei der Animation werden Einzelbilder erstellt. Mit diesen beiden Punkten kann ausgewählt werden, ob der Hintergrund jedes Mal gezeichnet werden soll, oder nur einmal. Im zweiten Fall wird der Hintergrund separat gespeichert und die Einzelbilder mit der Route haben einen transparenten Hintergrund, damit man sie dem Hintergrund überlagern kann.

#### Ausgabeformat
Wähle hier das Dateiformat für das Bild.

#### Pfad
Der Speicherort für das Bild/die Dateien.

### Schrittweite
Je kleiner dieser Wert, aus desto mehr Bildern wird die Animation erzeugt. Bei einer Schrittweite von 1 wird jedes Bild verwendet, bei einer Schrittweite von 2 nur jedes zweite, etc. Eine niedrige Schrittweite führt zu "feinen" Animationen, wählt man die Schrittweite zu groß, scheint die Animation "abgehackt".

### Anzeigedauer pro Bild
Bei der Animation wird jedes Bild für diese Zeitspanne angezeigt. Der Wert ist in Millisekunden anzugeben.

### Wiederholungen
Bei GIF-Animationen kann angegeben werden, wie oft die Animation wiederholt werden soll. Setze den Wert 0, um die Animation unendlich oft zu wiederholen.

### Animationsart
Dieser Punkt beeinflusst nur das Verhalten bei der Animation, wenn mehr als eine Route gezeichnet wird.  
Beispielbilder für alle drei Animationsarten sind [hier](https://github.com/DAccord/Route-Visualizer/wiki/Beispiele#gifs-mit-mehreren-routen) zu finden.

#### Routen nacheinander. Fertige Routen erhalten.
Erst wird Route A gezeichnet, danach Route B, dann C, ... Route A bleibt auf der Karte angezeigt, wenn B gezeichnet wird. Wenn Route C gezeichnet wird, sind Route A und B noch zu sehen. Usw.

#### Routen nacheinander. Fertige Routen nicht erhalten.
Erst wird Route A gezeichnet, danach Route B, dann C, ... Wird Route B gezeichnet, ist Route A nicht mehr auf der Karte zu sehen. Wird Route C gezeichnet, sind Routen A und B nicht mehr zu sehen. Usw.

#### Alle Routen gleichzeitig zeichnen.
Alle Routen werden gleichzeitig gezeichnet.