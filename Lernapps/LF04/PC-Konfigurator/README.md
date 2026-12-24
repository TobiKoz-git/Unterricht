# PC-Konfigurator

Einen passenden Rechner zusammenstellen, prüfen, einschalten und begründen (LF 4, LS01, UE03 und UE04).

**Start:** `index.html` im Browser öffnen. Kein Internet nötig. Bedienung mit Maus, Finger oder Tastatur. Der Stand bleibt im Browser gespeichert, „Neu beginnen“ löscht ihn.

| Bereich | Inhalt |
| --- | --- |
| CAD-Platz | Auftrag von Herrn Seidel in fünf Schritten: Teile nach Datenblatt wählen, Zusammenpassen prüfen, Netzteil mit 30 % Reserve berechnen, einschalten, Auswahl begründen und drucken |
| Büroplatz | Gleicher Ablauf für Frau Kretzschmar. Hier geht es darum, nichts Überflüssiges zu kaufen. |
| Fehler finden | 10 fertige Vorschläge beurteilen, zum Üben |

Im Testlauf sieht man die Folgen der Auswahl: Das Modell dreht flüssig, ruckelt oder zeigt Fehler, und jeder Kern rechnet an einer eigenen Kachel. Die Lesezeit ist aus dem Datenblatt gerechnet, Drehen und Rendern sind ein vereinfachtes Modell.

Links steht der Rechner als drehbares 3D-Modell und füllt sich mit den gewählten Teilen. Ohne WebGL 2 erscheint stattdessen eine einfache Zeichnung.

## Inhalte anpassen

Bauteile, Aufträge und Fehlerfälle stehen in `index.html` im Abschnitt **1 KATALOG**, die Bewertung im Abschnitt **3 PRÜFREGELN**. Neue Prozessoren, Mainboards und RAM-Riegel zeigt das 3D-Modell von selbst. Neue Grafikkarten und Datenspeicher brauchen eine eigene Form im Abschnitt **4 3D-MODELL**.

## Quellen

Prozessor, Grafikkarte und Netzteil haben bewusst andere Werte als das Arbeitsblatt in UE04 (hier 285 W, mit Reserve 370,5 W). Die App verrät dessen Ergebnis also nicht und eignet sich auch zum Üben vorher.

Herstellerangaben nach Anlage 4 und 5 der Mappe: Samsung 990 PRO, SOLIDWORKS-Systemanforderungen (abgerufen 15.12.2026). Teile mit „Beispiel“ sind typische Werte und keine bestimmten Produkte.
