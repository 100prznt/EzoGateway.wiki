_Step by step instructions currently only available in German language._

Alle zur Systemeinrichtung erforderlichen Schritte werden in dieser Anleitung ausführlich beschrieben. Weitere speziellen Kenntnisse werden nicht vorausgesetzt.

## 1. Materialbeschaffung
Gemäß [Stückliste](Stückliste) sind die benötigten Komponenten zu beschaffen. In der Stückliste genannte Bezugsquellen sind nicht bindent und eher als Vorschalg zu sehen. Es kann durchaus sein das es Komponenten bei anderen Anbietern günstiger zu haben gibt.

## 2. Vorbereitung
### 2.1 EZO Module auf I2C umstellen
Die Atlas Scientific EZO Module befinden sich bei Auslieferung im RS232 Kommunikationsmodus, dieser muss umgestellt werden. EzoGateway kommuniziert per I2C mit den Modulen.
Am einfachsten geht dies mit dem [I2C Toggler](https://www.whiteboxes.ch/shop/i2c-toggler/) von Whitbox Labs.
* Dokumentation: [I2C Toggler - Documentation](https://www.whiteboxes.ch/docs/i2c-toggler/#/) 

### 2.2 Windows IoT
Um das Windows 10 IoT Image auf die SD Karte zu kopieren wird das Tool [Windows 10 IoT Core-Dashboard](https://docs.microsoft.com/de-de/windows/iot-core/downloads) benötigt. Microsoft stellt dieses Tool frei zum Download bereit.
* Download-Link: [Windows 10 IoT Core-Dashboard](https://docs.microsoft.com/de-de/windows/iot-core/downloads)

TODO! Image auf SD-Karte brennen

## 3. Aufbau
Der Aufbau umfasst lediglich das Zusammenstecken von Raspberry Pi, [Tentacle T3](https://www.whiteboxes.ch/shop/tentacle-t3-for-raspberry-pi/) und den EZO Modulen. Zu beachten ist hierbei, dass das pH und ORP Modul auf den ersten beiden Steckplätzen (links und mitte) des [Tentacle T3](https://www.whiteboxes.ch/shop/tentacle-t3-for-raspberry-pi/) sitzen. Das RTD Modul kommt auf Steckplatz 3 (rechts).

## 4. Systemeinrichtung
### 4.1 Windows Installation abschließen
### 4.2 EzoGateway App übertragen
Wahlweise 4.2.1 oder 4.2.2
#### 4.2.1 Fertig kompilierte App
TODO
#### 4.2.2 Code selber kompilieren (mit Visual Studio)
Da das initiale Einrichten der Toolchain leider nicht Trivial ist, gibt es hierzu eine seperate Wiki-Seite:

[Setup Visual Studio](Setup-Visual-Studio)

Nachdem Visual Studio installiert ist, wird das Projekt (Quellcode) benötigt. Das [Projekt-Repository](https://github.com/100prznt/EzoGateway/archive/master.zip) kann dazu direkt herunter geladen werden oder per "git clone" auf den eigenen Rechner übertragen werden.   
Um verfügbare Aktualisierungen schnell beziehen zu können, ist das Clonen dem klassischem Download vorzuziehen. Das Vorgehen wird ebenfalls auf einer seperaten Wiki-Seite beschrieben:

[Clone EzoGateway](Git-Clone-EzoGateway)

Nun kann die Projektmappe mit Visual Studio geöffnet werden ´EzoGateway/source/EzoGateway.sln´

## 5. EzoGateway einrichten
### 5.1 Hardware prüfen
Um sicher zustellen das die EZO Module ordnungsgemäß kommunizieren ist ein Verbindungstest durchzuführen. Hierzu reicht es die "Sensor Übersicht" der Web Oberfläche aufzurufen.
- URL: `http://<EzoGateway IP>/web/sys/sensors.html` (<EzoGateway IP> ist durch die IP Adresse des EzoGateway zu ersetzen.)
### 5.2 Sensoren kalibrieren
TODO!