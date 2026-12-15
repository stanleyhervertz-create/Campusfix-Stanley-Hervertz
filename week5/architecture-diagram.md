# CampusFix Architecture Diagram

## Layered Architecture Pattern

```mermaid
flowchart TB

    subgraph ACTORS["External Actors"]
        direction LR
        ST["Student"]
        US["University Staff"]
        MS["Maintenance Staff"]
        UM["University Management"]
    end

    subgraph PRESENTATION["Presentation Layer"]
        UI["User Interface"]
    end

    subgraph APPLICATION["Application Layer"]
        direction LR
        RS["Request Submission"]
        RV["Request Viewing"]
        PR["Request Prioritization"]
        AS["Staff Assignment"]
        SM["Status Management"]
        TR["Request Tracking"]
        RC["Request Closure"]
    end

    subgraph DATA["Data Layer"]
        DB["Request Database"]
    end

    ST --> UI
    US --> UI
    MS --> UI
    UM --> UI

    UI --> RS
    UI --> RV
    UI --> PR
    UI --> AS
    UI --> SM
    UI --> TR
    UI --> RC

    RS --> DB
    RV --> DB
    PR --> DB
    AS --> DB
    SM --> DB
    TR --> DB
    RC --> DB
```
