# Flüsse und Blockschaltbild

Energie-, Stoff- und Informationsfluss einer Anlage erkennen und als Pfeile in ein Blockschaltbild eintragen, mit 3D-Modellen. Für Mechatroniker und Produktionstechnologen, Lernfeld 1. Passt nach „Funktionseinheiten färben“.

**Starten:** `index.html` im Browser öffnen. Läuft ohne Internet, braucht für die Modelle WebGL 2 (Hardwarebeschleunigung). Ohne 3D lassen sich alle Aufgaben trotzdem lösen.

**Ablauf:** Ein- und Ausgangsgrößen an der Black Box zuordnen, Pfeile im Blockschaltbild legen, Störungen einem unterbrochenen Pfeil zuordnen, Übersicht ansehen und drucken. „Anlage starten“ prüft das Blockschaltbild und zeigt, wo der Fluss abreißt. Jeder Schritt öffnet sich erst, wenn der vorige stimmt.

| Stufe | Anlage | Was schwerer wird |
| --- | --- | --- |
| 1 | Transportband | 10 Pfeile, drei sind vorgegeben, die fehlende Verbindung wird genannt |
| 2 | Ständerbohrmaschine | 12 Pfeile, zwei Energiequellen, beim ersten Start nur das Störbild |
| 3 | Schiebetor | 13 Pfeile ohne Stofffluss, nur die Gesamtzahl steht dabei, Hinweise nennen die Lösung nicht |
| 4 | Sortieranlage | 15 Pfeile, keine Anzahl |

**Bedienen:** Karte und Feld oder zwei Blöcke nacheinander anklicken, am Rechner und an der Tafel auch ziehen. Ein Klick auf einen Pfeil löscht ihn. „Englische Begriffe“ schaltet Blöcke, Karten und Flüsse um. Auf dem Handy lässt sich das Blockschaltbild seitlich schieben.

**Anpassen:** Blöcke, Pfeile, Karten und Störungen stehen in `index.html` im Abschnitt „1 INHALT“. Pfeile unter `auch` gelten als richtig, werden aber nicht verlangt, zum Beispiel die Stromversorgung der Lichtschranke. Energie darf auch vom Netz über die Steuerung zum Motor laufen.
