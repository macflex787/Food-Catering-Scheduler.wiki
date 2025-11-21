```mermaid
graph TD
    %% STYLING DEFINITIONS (Black Background / White Text)
    classDef component fill:#000,stroke:#fff,stroke-width:1px,color:white;
    classDef actor fill:#000,stroke:#fff,stroke-width:2px,color:white,shape:circle;

    %% FRONTEND FLOW
    subgraph FE [Frontend Flow]
        direction TB
        User((User)):::actor
        UI["Entity Search /\nDetails Component"]:::component
        Context["Entity Context Service\n(State Management)"]:::component
        Data["Entity Data Service\n(API Calls)"]:::component
        Handler["Entity Instance Handler\n(Orchestrates Save/Update)"]:::component
        Detectors["Usage Detectors\n(Checks Usage)"]:::component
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
        Controller[Controller Receives Request]:::component
        Factory["EntityFactory\n(Business Logic)"]:::component
        Facades["Facades\n(MongoDB Operations)"]:::component
        Response[Return Updated Entity]:::component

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