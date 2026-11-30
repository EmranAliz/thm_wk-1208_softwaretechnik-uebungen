# Von Hand und mit dem Agenten — Terminplaner für die THM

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

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 1 | 1 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** 
es ist alles gleich geblieben, die falsche multiplizität bei sekreteriat zu lehrperson von 1..* ist gleichgeblieben, obwohl der text aussagt dass das sekreteriat mehrere lehrpersonen betreut, weshalb 2..* richtig sein sollte weil man mindestens 2 hat was mehrere ist und 1 ist nicht mehrere sondern nur einzahl. der Agent hat alle regeln befolgt und den genannten fehler nicht behoben. 

### Meine Regeln für Datenmodelle
- suche zuerst die abstrakte klasse dann alle klassen und zeichne sie auf mit all ihren attributen und operationen
- erstelle die Generalisierung
- erstelle assoziationen, gerichtete assoziationen und kompositionen zwischen den klassen
- erweitere die assoziaitionen um einen name und deren multiplizität
- beschreibe falls vorhanden die assoziationsenden

## Aufgabe 4 — Zustandsdiagramm

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| oberzustand heißt sprechstunde, oberzustand soll drei zustände des zeitfensters zusammenfassen und deshalb ist sprechstunde hier fälschlich als zustand des zeitfensters | berechtigt | ich nenne es um zu zustande des zeitfensters damit der oberzustand zu den unteren zuständen passt |
| freiwählbar --> gebucht : gebucht, hinter dem doppelpunkt steht das ereignis des übergangs, nicht der Name des zielzustands | nicht berechtigt | bei mir heißt es absichtlich gleich und ich habe nicht den zielzustand nach dem : geschrieben |
| sprechstunde --> abgesagt : abgesagt, das ereignis ist absagen, abgesagt ist der folgezustand | berechtigt | ich habe es umgeändert zu absagen damit es weniger konflikte gibt |
| verfällt und wahrgenommen werden in den Block state Sprechstunde { … } hineingezogen und damit als Unterzustände des Oberzustands gezeichnet (beim Rendern liegen beide innerhalb der Cluster-Grenze). Beschreibung 4: „Solange ein Zeitfenster angeboten wird, d.h. frei, gebucht oder gesperrt ist …“ — der Oberzustand umfasst genau diese drei — und: „Abgesagte, wahrgenommene und verfallene Zeitfenster ändern sich nicht mehr.“ UML-Regel (auch im Übungsblatt ausdrücklich genannt): Ein Übergang vom zusammengesetzten Zustand gilt aus jedem seiner Unterzustände. Der Absage-Übergang aus Zeile 14 würde damit auch aus verfällt und wahrgenommen ausgelöst. | berechtigt | wenn man es nicht ändert müsste verfällt und wahrgenommen auch zu abgesagt führen |
| Zustandsname freiwählbar statt frei. Beschreibung 4: „Ein Zeitfenster ist nach dem Anlegen frei“, „ist es wieder frei“, „ein freies oder gesperrtes verfällt“. | unberechtigt | der zustand ist freiwählbar deshalb hab ich ihn so genannt. |
| Zustandsname frei_gesperrt statt gesperrt.Beschreibung 4: „d.h. frei, gebucht oder gesperrt“, „Lehrende können ein freies Zeitfenster sperren und wieder freigeben“, „ein freies oder gesperrtes verfällt“. | berechtigt | die erklärung des agenten genügt |

## Ein System, vier Sichten

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Studierende | Studierende | Studierende | Studierende | - |
| lehrende | Akteur | lehrende | lehrende | - |
| Terminplaner | oberzustand (Terminplaner) | - | Terminplaner | - |
| sprechstunde (auswählen/buchen) | use case | - | buchung | frei,wählbar und gebucht und gesperrt |
| sekreteriat | Akteur | - | sekreteriat | - |
| Zeitfenster | buche Zeitfenster | aktion | Zeitfenster | frei/gebucht/gesperrt/wahrgenommen/verfallen |

### Wo passt es nicht zusammen?

- in aufgabe 1 hieß es buche zeitfenster als use case une in aufgabe 2 heißt es wählt sprachhstunde
- sprechstunden werden von aufgabe 3 zu aufgabe 4 in 3 verschiedene aufgeteilt: frei/gesperrt/gebucht
- in der ersten aufgabe gibt es keine unterteilung frei/gesperrt/gebucht

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 27 in 5 Dateien
