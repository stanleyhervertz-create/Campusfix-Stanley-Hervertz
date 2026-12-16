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

    ST -->|"Problem reports and progress queries"| UI
    US -->|"Problem reports and progress queries"| UI
    MS -->|"Work updates and resolution details"| UI
    UM -->|"Management instructions and queries"| UI

    UI -->|"Request information"| RS
    UI -->|"Viewing requests"| RV
    UI -->|"Prioritization instructions"| PR
    UI -->|"Assignment instructions"| AS
    UI -->|"Status updates"| SM
    UI -->|"Tracking queries"| TR
    UI -->|"Closure instructions"| RC

    RS -->|"New request records"| DB
    RV -->|"Request retrieval"| DB
    PR -->|"Priority information"| DB
    AS -->|"Assignment records"| DB
    SM -->|"Status and resolution updates"| DB
    TR -->|"Progress information requests"| DB
    RC -->|"Closure records"| DB

    classDef external stroke-dasharray: 5 5;
    class ST,US,MS,UM external;
```
