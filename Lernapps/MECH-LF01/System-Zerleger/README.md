# System-Zerleger

Technische Systeme in Teilsysteme zerlegen und jedem Teilsystem seine Teilfunktion zuordnen, mit 3D-Modellen. Für Mechatroniker und Produktionstechnologen, Lernfeld 1.

**Starten:** `index.html` im Browser öffnen. Läuft ohne Internet, braucht WebGL 2 (Hardwarebeschleunigung). Ohne 3D lassen sich die Aufgaben über die Liste lösen.

**Ablauf:** Hauptfunktion bestimmen, Teilfunktionen zuordnen und prüfen, Anlage im Modell zerlegen, ein Teilsystem eine Ebene tiefer zerlegen, Strukturplan ansehen und drucken. Jeder Schritt öffnet sich erst, wenn der vorige stimmt.

| Stufe | Anlage | Was schwerer wird |
| --- | --- | --- |
| 1 | Akkuschrauber | Namen bekannt, jede Karte passt, Auftrag nennt Name und Teilfunktion |
| 2 | Ständerbohrmaschine | zwei falsche Karten, Auftrag nennt nur die Teilfunktion |
| 3 | Schiebetor | Teile erst benennen, drei falsche Karten, Hinweise erst ab dem zweiten Prüfen, Auftrag beschreibt eine Störung |
| 4 | Eigene Anlage | ohne Karten und Modell, selbst formulieren |

**Bedienen:** Ziehen dreht das Modell, Mausrad oder zwei Finger zoomen. Pfeiltasten, Plus und Minus gehen auch.

**Anpassen:** Teile, Funktionen, Hinweise und Aufträge stehen in `index.html` im Abschnitt „1 INHALT“, die 3D-Formen in Abschnitt 4. Welche Anlage zu welcher Stufe gehört, legt dort die Zahl bei `stufe` fest.
