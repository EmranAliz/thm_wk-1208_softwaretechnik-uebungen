```mermaid
classDiagram
    class Person {
        <<abstract>>
    }

    class Hochschulkonto {
        +Kennung kennung
        +Name name
    }
    class Lehrperson {
        +Titel titel
    }
    class Studierende {
        +Studiengang studiengang
    }
    class Sprechstunde {
        +Datum datum
        +Uhrzeit beginn
        +Uhrzeit ende
        +Ort ort
    }
    class Zeitfenster
    class Buchung {
        +Zeitpunkt zeitpunkt
        +Anliegen anliegen
    }
    class Sekretariat {
        +Bezeichnung bezeichnung
        +Raum raum
    }

    Person <|-- Lehrperson
    Person <|-- Studierende

    Person "1" -- "1" Hochschulkonto : hat (Rollen Person / Hochschulkonto)
    Lehrperson "1" --> "0..*" Sprechstunde : bietet an (Rollen anbietende Lehrperson / angebotene Sprechstunden)
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus (Rollen Sprechstunde / Zeitfenster)
    Zeitfenster "1" --> "0..1" Buchung : hat (Rollen Zeitfenster / Buchung)
    Buchung "0..*" --> "1" Studierende : gebucht von (Rollen Buchungen / buchende Person)
    Sekretariat "0..1" --> "1..*" Lehrperson : betreut (Rollen Sekretariat / betreute Lehrpersonen)
```
