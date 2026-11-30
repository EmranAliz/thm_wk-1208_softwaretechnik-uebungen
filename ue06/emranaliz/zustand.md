```mermaid
stateDiagram-v2
    [*] --> Zustände_des_Zeitfensters
    state Zustände_des_Zeitfensters {
        [*] --> freiwählbar
        freiwählbar --> gebucht : gebucht
        gebucht --> freiwählbar : stornieren [bis 2 stunden vor Beginn]
        freiwählbar --> gesperrt : sperren
        gesperrt --> freiwählbar : freigeben
    }
    freiwählbar --> verfällt : beginn erreicht
    gesperrt --> verfällt : beginn erreicht
    gebucht --> wahrgenommen : beginn erreicht
    Zustände_des_Zeitfensters --> abgesagt : absagen
    abgesagt --> [*]
    verfällt --> [*]
    wahrgenommen --> [*]
```