In diesem Artikel wird die Elektrodenkalibrierung über die Weboberfläche beschrieben.

Nachdem die entsprechende Seite zur Kalibrierung aufgerufen wurde ist wie folgt vor zu gehen.

## pH Elektrode

1. Aufruf der Kalibrierung: `http://<IP EzoGateway>/web/cal/ph.html`
2. Löschen der alten Kalibrierung mit dem Button *Clear Calibration*
3. Gereinigte Elektrode in die entsprechende Referenzlösung eintauchen. Achtung, eine neue Kalibrierung muss zwingend mit dem mittleren Stützpunkt (Mid point) beginnen, dieser sollte auch immer bei pH 7 liegen, danach folgt der Stützpunkt im sauren pH Bereich und zuletzt der im alkalischem Bereich)
4. Wert der Referenzlösung im Feld *Reference Value* eintragen.
5. Im *Continuos Reading* Fenster den aktuellen Messwert beobachten.
6. Sobald der aktuelle Messwert eingeschwungen ist (keine signifikante Veränderung zwischen den Messwerten), kann der Stützpunkt mit dem Button *Apply Calibration* übernommen werden.
7. Wiederholung der Punkte 3. bis 6. für weitere Stützpunkte.

## Redox Elektrode

1. Aufruf der Kalibrierung: `http://<IP EzoGateway>/web/cal/orp.html`
2. Löschen der alten Kalibrierung mit dem Button *Clear Calibration*
3. Gereinigte Elektrode in die entsprechende Referenzlösung eintauchen.
4. Wert der Referenzlösung im Feld *Reference Value in mV* eintragen.
5. Im *Continuos Reading* Fenster den aktuellen Messwert beobachten.
6. Sobald der aktuelle Messwert eingeschwungen ist (keine signifikante Veränderung zwischen den Messwerten), kann der Stützpunkt mit dem Button *Apply Calibration* gesetzt werden.

#### Hinweis
Es wird nur ein Stützpunkt (Offsetkalibrierung) unterstützt, man kann also nicht mehrere Punkte für verschiedene Referenzlösungen hinterlegen.

## Temperaturfühler

1. Aufruf der Kalibrierung: `http://<IP EzoGateway>/web/cal/rtd.html`
2. Löschen der alten Kalibrierung mit dem Button *Clear Calibration*
3. Temperaturfühler auf Referenztemperatur bringen oder den aktuellen Temperaturwert mit einer geeigneten Referenz ermitteln.
4. Referenztemperatur im Feld *Reference Value in `<Konfigurierte Einheit>`* eintragen.
5. Nachdem sicher gestellt ist, dass der Temperaturmesswert eingeschwungen ist, kann der Stützpunkt mit dem Button *Apply Calibration* gesetzt werden.

#### Hinweis
Es wird nur ein Stützpunkt (Offsetkalibrierung) unterstützt, man kann also nicht mehrere Punkte für verschiedene Temperaturen hinterlegen.