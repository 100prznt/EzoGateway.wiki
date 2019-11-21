_LOGO! setup description currently only available in German language._

## Netzwerkprojekt anlegen
Ausgangspunkt für die Kommunikation zwischen LOGO! und EzoGateway ist LOGO!-seitig die Konfiguration der Netzwerkschnittstelle. Dazu muss ein neues Netzwerkprojekt angelegt werden. Nach dem Start von LOGO!Soft Comfort wechselt man direkt in den Reiter **Netzwerkprojekt**.

1. Start LOGO!Soft Comfort
2. Wechsel in den Reiter **Netzwerkprojekt**
3. LOGO! Steuerung hinzufügen <kbd>Neues Gerät hinzufügen</kbd>
4. Rechtsklick auf die <kbd>Serververbindung hinzufügen...</kbd> und <kbd>S7-Verbind.</kbd> wählen
5. Im Dialogfeld sind die folgenden Einstellungen vorzunehmen:

![Konfiguration S7-Verbindung](https://github.com/100prznt/EzoGateway/blob/master/docu/img/logo-soft-network-connection.png)

## Netzwerkein- und ausgänge
Im Diagrammeditor sind in Summe 5 Blöcke für die Kommunikation mit dem EzoGateway anzulegen:
* 4 Analoge Netzwerkeingänge
* 1 Digitaler Netzwerkausgang

### Beispiel
Übergabe und Skalierung des ph-Wertes

![Netzwerkeingang Parameter](https://github.com/100prznt/EzoGateway/blob/master/docu/img/logo-soft-network-input.png)


### Parameter
Über die Parameter der Blöcke muss die im EzoGateway konfigurierte VM-Adresse angegeben werden.

![Netzwerkeingang Parameter](https://github.com/100prznt/EzoGateway/blob/master/docu/img/logo-soft-network-input-params.png)