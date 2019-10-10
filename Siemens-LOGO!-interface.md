_Siemens LOGO! interface reference currently only available in German language._

Mit der Siemens LOGO! Schnittstelle können die erfassten Messwerte per Ethernat an einen Siemens LOGO! Kleinsteuerung übertragen werden.

## Konfiguration
Aktiviert und Konfiguriert wird die Schnittstelle über die generellen Einstellungen, welche per Web Oberfläche verwaltet werden können.

* `http://<IP EzoGateway>/web/sys/config.html`

Hier sind folgende Einstellungen vorzunehmen:

### Aktivierung
Über die Checkbox links neben dem Eintrag **Siemens LOGO! Interface** lässt sich die Schnittstelle aktivieren bzw. deaktivieren.

### IP Adresse
Im Feld **IP address of the Siemens LOGO! PLC** ist die IP Adresse der LOGO! einzutragen. Zu beachten ist, dass sich LOGO! und EzoGateway im selben Netz befinden, bzw. eine Kommunikation beider Geräte untereinander möglich ist.

### VM Adressen der Ein- und Ausgänge
Für die Interaktion mit der LOGO! Schreibt bzw. liest das EzoGateway Werte aus dem internen Speicher der LOGO! aus. Für sollche Zwecke ist in der LOGO! ein Speicherbereich von 850 Byte vorgesehen (Adressiert von 0 bis 850).
Im LOGO! Programm lässt sich auf die Speicherzellen über sogenannte Netzwerk-Blöcke zugreifen. 