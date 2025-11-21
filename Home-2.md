```mermaid
graph TD
    %% Nodes Styling - High Contrast (Black Backgrounds / White Text)
    classDef angular fill:#dd0031,stroke:#fff,stroke-width:2px,color:white;
    classDef net fill:#512bd4,stroke:#fff,stroke-width:2px,color:white;
    classDef db fill:#4db33d,stroke:#fff,stroke-width:2px,color:white;
    classDef component fill:#000,stroke:#fff,stroke-width:1px,color:white;

    subgraph FE [Frontend - Angular]
        direction TB
        Search[Entity Search Component]:::component
        Details[Entity Details Component]:::component
        History[Entity History Component]:::component
        
        Context["Entity Context Service
State Management"]:::component

        APIService["Entity Data Service
API Calls"]:::component

        Handler["Entity Instance Handler Service
Save orchestration
Snapshot logic"]:::component

        Detectors["Module-Specific Usage Detectors
ComplaintEntityUsage
WarrantUsage"]:::component

        Search & Details & History --> Context
        Context --> APIService
        APIService --> Handler
        Handler --> Detectors
    end

    subgraph BE [Backend - ASP.NET Core]
        direction TB
        EC[Entity Controller]:::component
        CC[Complaint Controller]:::component

        Factory["Entity Factory Business Logic
Snapshot creation
Branching"]:::component

        DAL["Data Access Layer Facades
EntityCollection
ComplaintCollection"]:::component

        EC & CC --> Factory
        Factory --> DAL
    end

    subgraph DB [MongoDB Database]
        direction TB

        EntCol[("Entity Collection
Snapshots
Branches")]:::db

        CompCol[("Complaint Collection
InvolvedEntities
Incidents")]:::db
        
        EntCol -.-> CompCol
    end

    %% Cross-System Connections
    Detectors -- "HTTP Requests" --> EC
    Detectors -- "HTTP Requests" --> CC
    DAL --> EntCol
    DAL --> CompCol

    %% Styling Subgraphs (Darker Tan/Browns)
    style FE fill:#D2B48C,stroke:#333,stroke-width:2px
    style BE fill:#C19A6B,stroke:#333,stroke-width:2px
    style DB fill:#BDB76B,stroke:#333,stroke-width:2px

    %% FORCE BLACK ARROWS
    linkStyle default stroke:#000,stroke-width:2px,fill:none;
```