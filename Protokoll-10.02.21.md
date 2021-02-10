# 10.02.2021 - William

## Allgemein:
### Andre:
* Beleuchtung und post-processing überarbeitet
  * Charakter ist nun zu erkennen
* Tageszeit ändern möglich
* Nebeldichte kann eingestellt werden
* Hat probiert, das Gras zu erstellen, aber funktioniert noch nicht gut
* Auto-aim funktioniert noch nicht richtig

### Maurice:
* Tutorial Theme Sound eingebaut
* Altar ist nun interaktiv
  * Teleportation in andere Szene möglich
* Mit Arvid Input System umgesetzt
* Mit "G" zeigt man interactable objects in der Umgebung an (von Jonas)
* Rotation des Charakters sollte noch angepasst werden
* Onscreen Tutorial HUD fehlen noch im Tutoriallevel

### Bene:
* Hat sich mit dem Feuertempel beschäfigt
* Fackeln hinzugefügt
* Fackel lässt sich herumtragen und schmeißen
* Mit einer Fackel lassen sich Eisblöcke schmelzen
  * Eisblöcke besitzen dazu eine Triggerbox
* Eisblöcke haben noch einen Bug
  * verformen sich komisch, wenn man sie verschiebt
* Noch zu implementieren: Fackeln standardmäßig aus
  * Man muss es z.B. erst in Öl tunken und anzünden (oder nur mit der Feuerfertigkeit anzünden)

### Yannik:
* Layout wie in den alten Konzepten aufgebaut
* Experimentiert noch rum, die Räume/Szenen anzupassen oder zu füllen 

### Leon:
* Skalierung des Erdtempels angepasst
* Boxen eingefügt 
* Steinplatten für das letzte Rätsel eingefügt
* Wasser eingefügt
* Range der Magnete lässt sich nun einstellen (André)
* Noch zu implementieren: mit Magnetfähigkeit zielen
* Waage funktioniert

### Helena:
* Beschäftigt sich mit Türen (nicht sicher, da sie nicht da war)

### Katja:
* Charakter hat momentan keine Materialien
* Animation ist da, aber wird noch nicht getriggered

### Alex & Kristina:
* Grober Entwurf für den Wassertempel ausgearbeitet
* Wasser verdeckt erst den Wassertempel (Nur kleine "Insel" sichtbar, um Rätsel zu triggern)
* Mehrere Rätsel/Aktionen sind nötig, um den Wassertempel freizuschalten

### Arvid:
* Hat das Scaling im Main Menu fertig gestellt

### William:
* Ist an der Feuertempel Musik dran

## Anmerkungen/TODOs:
### Overworld:
* Wird nach hinten verschoben
* Wenn keine Zeit mehr für die Overworld da ist, wird der Spieler von den Steinen am Altar im Tutoriallevel zu den jeweiligen Tempeln teleportiert
* Ansonsten eventuell kleine Insel als Overworld
* Oder Tutoriallevel als Overworld
  *Tempel sind als fliegende Inseln in der Weite sichtbar

### Charakter:
* **Jump**
  * Momentan wenn man im Sprung in eine Richtung drückt und loslässt, wird der Charakter noch weiter in die Richtung bewegt
  * Spieler soll sich nicht mehr in der Luft bewegen oder langsamer werden, wenn Movement Input losgelassen wird (Luftwiderstand)

* **Rotation**
  * Rotation des Charakters anpassen