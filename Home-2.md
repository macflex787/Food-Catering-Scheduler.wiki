```mermaid
graph TD
    %% STYLING DEFINITIONS (Black Background / White Text)
    classDef component fill:#000,stroke:#fff,stroke-width:1px,color:white;
    classDef actor fill:#000,stroke:#fff,stroke-width:2px,color:white,shape:circle;

    %% FRONTEND FLOW
    subgraph FE [Frontend Flow]
        direction TB
        User((User)):::actor

        UI["Entity Search /
Details Component"]:::component

        Context["Entity Context Service
(State Management)"]:::component

        Data["Entity Data Service
(API Calls)"]:::component

        Handler["Entity Instance Handler
(Orchestrates Save / Update)"]:::component

        Detectors["Usage Detectors
(Checks Usage)"]:::component

        APIReq[Backend API Request]:::component

        User --> UI
        UI --> Context
        Context --> Data
        Data --> Handler
        Handler --> Detectors
        Handler --> APIReq
    end

    %% BACKEND FLOW
    subgraph BE [Backend Flow]
        direction TB

        Controller["Controller
Receives Request"]:::component

        Factory["Entity Factory
(Business Logic)"]:::component

        Facades["Facades
(MongoDB Operations)"]:::component

        Response["Return
Updated Entity"]:::component

        Controller --> Factory
        Factory --> Facades
        Facades --> Response
    end

    %% LINKING
    APIReq -.-> Controller

    %% STYLE TWEAKS (Darker Tan/Browns)
    style FE fill:#D2B48C,stroke:#333,stroke-width:2px
    style BE fill:#C19A6B,stroke:#333,stroke-width:2px

    %% FORCE BLACK ARROWS
    linkStyle default stroke:#000,stroke-width:2px,fill:none;
```