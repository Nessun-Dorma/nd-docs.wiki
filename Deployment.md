## Overview

![Nessun Dorma - Komonentendiagram](https://raw.githubusercontent.com/Nessun-Dorma/nd-docs/main/images/nd-system-plan.png)

## Begriffe

**KRC**

Kuka Control Unit -> der grosse Computer

## Hardware deployment

### Robot

**Connections**

- Druckluft (blauer Femto Schlauch 20m) muss an den Kompressor angeschlossen werden
- Verbindungsleitung/Datenleitung
  - Stecker: X21
  - Verbindung zw. KRC und Roboter
- Verbindungsleitung/Motorleitung
  - Stecker: X20
  - Verbindung zw. KRC und Roboter
- Verbindungsleitung/smartPAD
  - wird an die KRC angeschlossen
- Potentialausgleich
  - ein Kabel zw. Roboter und KRC (beim Roboter ist das unten am Fuss an der Seite)
  - die Mutter lösen und dann den Ring (das Kabel ist bereits an der KRC) zwischen die Scheiben
- Netzanschluss (Strom) -> Kaltgerätekabel
- Netzwerk (LAN)
  - X66 (an der KRC)

**X11 Sicherheitsschnittstelle**

In einer Box gibt es ein D-SUB 50 Breakoutboard. Das ist aktuell so konfiguriert (verkabelt), dass der Roboter sich überhaupt bewegt (alle relevanten Sicherheitskreise sind dort mit Kabeln auf dem Board überbrückt). Das kann hinten in die KRC eingesteckt werden.
Wenn man die Laser anschliessen will, dann bitte Sebastian kontaktieren. Ich kenne die Belegung nicht und Sebastian hat das verkabelt. Ansonsten in die Doku schauen (X11-Sicherheitsschnittstelle).


### Network

(alles LAN-Kabel)

- Roboter zum Switch
- Computer (MBP mit der Arca Steuerung) zum Switch
- RaspberryPi 4 (Beamer) zum Switch
- RaspberryPi 3 (MQTT-Broker) zum Switch
- Router (GL-Net 150) zum Switch
  - der Router hat 2 LAN-Anschlüsse
  - WAN => Fall irgendwo Internet via LAN aus der Wand fällt (optional, wenn man Internet haben will)
  - LAN => geht zum Switch
- weitere Geräte können wahlweise via LAN an den Switch angeschlossen werden, oder via WiFi (SSID: Nessun Dorma)


### Putzini
- Anker für Putzini in vier Ecken des Raumes an Mikrofonständer geklebt aufstellen. Beschriftung hinten beachten die Maße sind dem Bühnenplan vor Ort zu entnehmen und unbedingt einzuhalten.
- Vor jeder Vorstellung Akku laden
- Bluetooth-Box einbauen (Klinke-Kabel anschließen und Box einschalten), Box nicht direkt an der Kastenwand platzieren, sondern etwas abstand zum Gewindestab lassen
- Putzini schließen, dabei auf Kabel achten
- Putzini über Kippschalter einschalten
- Motoren über Taster einschalten (ansteigende Tonfolge erklingt)

In ANACONDA POWERSHELL 1
- `cd .\nessundorma\`
- `python.exe .\plotLive.py`

In ANACONDA POWERSHELL 2
- `cd .\nessundorma\`
- `python.exe .\music_via_mqtt.py`

In Konsole Putzini
- `cd nessundorma`
- `python3 hover.py`

#### Aruco Marker Kalibrieren
- NoMachine starten
- Konsole Putzini: `sudo /usr/NX/bin/nxserver --restart`
- Konsole Putzini: `hover_manual.py`
- NoMachine starten, mit Putzini verbinden
- In NoMachine: Konsole starten
	- `cd ~/nessundorma`
	- `aruco_test live:0 -c microsoft.yml`
	- Mit Kamerabild herumfahren und testen, ob die Marker erkannt werden
	- Marker Matching starten: `mapper_from_video live microsoft.yml 0.183 -out essen -d ARUCO_MIP_16h3`
	- ESC, dann sollte das Mapping erstellt werden
	- wenn Mapping fertig, noch einmal ESC drücken



## Sofware/Start der Installation

**Hochfahren**

- KRC einschalten
  - wenn die KRC hochgefahen ist, dann am SmartPAD oben den Schlüssel nach rechts drehen und dann den "Externen Modus" aktivieren
  - danach den Schlüssel wieder in die Ausgangsstellung bringen 
  - => ab jetzt kann der Roboter "extern" über das Netzwerk gesteuert werden (Vorraussetzung für die Simulation)
- MPB einschalten
  - einloggen mit Username: Markus und Password: foobar2342..
- Simulation starten
  - UnityHub starten (ist ein Icon unten in der Windowsleiste)
  - dort dann Projekt: ArcaTest19 (oder so ähnlich - weiss nicht ganz genau wie das heisst) öffnen
    - hier ist es meistens so, dass UnityHub eine Fehlermeldung anzeigt. In diesem Fall einfach "Quit" drücken. Danach UnityHub nochmal starten und ArcaTest19 auswählen, dann sollte das ohne Probleme laden
  - in der Simulation zuerst "Connect" klicken (links oben in dem UI) um die Simulation mit dem Roboter zu verbinden (der Sockel in der 3D-Darstellung wird dann grün, wenn alles korrekt verbunden ist. 
  - auf der linken Seite gibt es mehrere Tabs
  - um eine Simulation zu laden, muss man das dritte Tab wählen. Dort kann man dann eine json-Datei laden, die die Anweisungen für eine "Show" enthält.

**Herunterfahren**

- auf dem smartPAD als Administrator einloggen (Password: kuka)
  - links im UI gibt es eine Reihe von Buttons untereinander, der relevante Bereich ist eher unten (vorletzter oder letzter Button). Dort erscheint dann eine Liste von Benutzern (Operator, ..., Administrator). Administrator auswählen, Password eingeben und bestätigen
- danach kann man die KRC herunterfahren (diesen Punkt findet man auch im Hauptmenu auf dem smartPAD)
