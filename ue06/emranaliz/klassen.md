```mermaid
classDiagram
    Person <|-- Lehrperson
    Person <|-- Studierende

    class Person
    class Lehrperson {
        +Titel titel
    }
    class Studierende {
        +Studiengang studiengang
    }
    class Hochschulkonto {
        +Kennung kennung
        +Name name
    }
    Person "1" -- "1" Hochschulkonto : hat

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

    Sprechstunde "0..*" --> "1" Lehrperson : gehört zu
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Buchung "0..*" --> "1" Studierende : gebucht von
    Sekretariat "0..1" -- "1..*" Lehrperson : betreut
```
