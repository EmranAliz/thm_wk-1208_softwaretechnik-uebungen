# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm
**Erfundenes und Fehlendes:**
Alle Akteure und use cases sind enthalten. Bei mir hat der use-case gebuchte
Person benachrichtigen und Lehrperson benachrichtigen aber eine gerichtete Assoziation zu jeweils der gemeinten Person. Außerdem ist bei mir Buchung als ical Datei herunterladen direkt mit extend verbunden an zeitfenster buchen.
**Use-Case oder Schritt?**
ja
**«include» und «extend»**
der extend zu warteliste ist bei mir ebenfalls vorhanden. ansonsten hab ich den include zu anmeldung anders gelöst und so nicht. ich hab ebenfalls ein extend von buche zeitfenster zu ical-datei download. die Pfeile zeigen nicht in dieselbe richtung
**Der Anmeldedienst**
ist ein Akteur


**Meine Korrektur in `usecase.puml`:** …
ich habe eine gerichteten assoziation von den jeweiligen benachrichtigungen zu den akteuren gemacht, damit man erkennt das die benachrichtigung an einen akteur geht und nicht in beide richtungen. Man erkennt auch, dass die person gemeint ist in der benachrichtigung. außerdem habe ich geändert, dass die gerichtete assoziation von anmeldung prüfen zum anmeldedienst jetzt eine binäre assoziation ist, weil der anmeldedienst beim fall der falschen anmeldung auch eine nachricht zurück senden soll, dass die anmeldung schiefgelaufen ist. 

## Aufgabe 2 — Aktivitätsdiagramm
in meinem diagramm hab ich 'wählt aus + anliegen' zum zeitfenster in einem geschrieben, während der Agent beide einzeln macht. die bestätigung mit ical datei ist ebenfalls beim agenten im Terminplaner und nicht bei dem Studenten wie bei mir eingetragen. 
jede verzweigung wird zusammengeführt, der Rückweg „ist inzwischen vergeben“ führt an die richtige Stelle, zugleich ist als gabelung mit verzweigung gekennzeichnet

**Die Änderung um die Warteliste:** …
der agent hat nur das getan was der auftrag verlangte. Der Weg über die Warteliste endet in einen endknoten. Die Verzweigung ist falsch, aktuell würde sobald es mindestens 1 freien fenster gibt die ausführung von zeitfenster wählen und anliegen eintragen starten und sobald das zeitfenster nicht mehr frei ist würde man wieder zurückgehen und ein zeitfenster auswählen, aber da es keinen nächsten zeitfenster gibt zum auswählen hat man ein problem und kann nicht zur warteliste.

## Aufgabe 3 — Klassendiagramm

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | … | … |
| technische statt fachlicher Datentypen | … | … |
| Erfundenes (Attribute, Klassen, Operationen) | … | … |
| fehlende oder abweichende Multiplizitäten | … | … |
| Assoziation statt Komposition | … | … |

**Was die Regeln behoben haben und was nicht:** …

### Meine Regeln für Datenmodelle

<!-- Schritt 5: knapp und eindeutig, als Liste. Der Agent liest diesen
     Abschnitt in Schritt 6. -->

- …

## Aufgabe 4 — Zustandsdiagramm

<!-- Schritt 5: jede Abweichung, welche der Agent gemeldet hat, mit Ihrem
     Urteil (berechtigt / nicht berechtigt) und einem Satz Begründung. -->

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| … | … | … |

## Ein System, vier Sichten

<!-- Vor der nächsten Vorlesung. -->

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| … | … | … | … | … |

<!-- Je Zelle: unter welchem Namen und in welcher Form das Element dort
     vorkommt (Akteur, Use-Case, Aktion, Klasse, Zustand …), oder „—“. -->

### Wo passt es nicht zusammen?

- …

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** … in … Dateien
