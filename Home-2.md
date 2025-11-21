```mermaid
graph TD
    %% STYLING DEFINITIONS
    classDef component fill:#000,stroke:#fff,stroke-width:1px,color:white;
    classDef decision fill:#000,stroke:#fff,stroke-width:1px,color:white,shape:rhombus;
    classDef start fill:#000,stroke:#fff,stroke-width:2px,color:white,shape:circle;

    %% ---------------------------------------------------------
    %% PHASE 1: FRONTEND LOGIC
    %% ---------------------------------------------------------
    subgraph P1 [Phase 1: Frontend Logic ]
        direction TB
        Start((User Edits)):::start
        Save[Save Button Clicked]:::component
        
        %% Logic Fork
        Check{Instance Handler Checks}:::decision
        
        %% Detailed Conditions (UPDATED WRAPPING)
        Cond1["If Expired -> Branch<br/>(Complaint Context)"]:::component
        Cond2["If Within Threshold -><br/>Update In-Place"]:::component
        Cond3["If Past Threshold -><br/>Create New Snapshot"]:::component
        
        %% Usage Detection (UPDATED WRAPPING)
        Usage["Usage Detection:<br/>Find all complaints using<br/> this entity"]:::component
        
        %% User Decision
        Decide{User Decision}:::decision
        Opt1["Update All -> All complaints<br/> get new Snapshot ID"]:::component
        
        %% (UPDATED WRAPPING)
        Opt2["Select Specific -><br/>Only chosen complaints<br/> updated"]:::component

        %% Connections
        Start --> Save;
        Save --> Check;
        Check --> Cond1;
        Check --> Cond2;
        Check --> Cond3;
        
        %% ONLY Cond2 and Cond3 go to Usage Detection now
        Cond2 & Cond3 --> Usage;
        
        Usage --> Decide;
        Decide --> Opt1;
        Decide --> Opt2;
    end

    %% ---------------------------------------------------------
    %% PHASE 2: BACKEND EXECUTION
    %% ---------------------------------------------------------
    subgraph P2 [Phase 2: Backend Updates]
        direction TB
        %% (UPDATED WRAPPING)
        Step1["1. Create/Update<br/>Entity Snapshot"]:::component
        
        %% (UPDATED WRAPPING & TEXT)
        Step2["2. Update Complaint<br/> References (Involved Entities,)<br/> Incidents, Officers)"]:::component
        
        Step3["3. Return Updated Entity"]:::component

        Step1 --> Step2;
        Step2 --> Step3;
    end

    %% ---------------------------------------------------------
    %% PHASE 3: FRONTEND SYNC
    %% ---------------------------------------------------------
    subgraph P3 [Phase 3: Frontend Syncs]
        direction TB
        Sync1["Reload Complaint Data"]:::component
        Sync2["Update UI"]:::component
        Sync3["Preserve Involvement Flags"]:::component

        Sync1 --> Sync2;
        Sync2 --> Sync3;
    end

    %% ---------------------------------------------------------
    %% GLOBAL CONNECTIONS
    %% ---------------------------------------------------------
    %% Cond1 (Branching) skips usage and goes straight to Backend
    Cond1 --> Step1;

    Opt1 --> Step1;
    Opt2 --> Step1;
    Step3 --> Sync1;

    %% ---------------------------------------------------------
    %% STYLING
    %% ---------------------------------------------------------
    style P1 fill:#D2B48C,stroke:#333,stroke-width:2px;
    style P2 fill:#C19A6B,stroke:#333,stroke-width:2px;
    style P3 fill:#D2B48C,stroke:#333,stroke-width:2px;

    %% FORCE BLACK ARROWS
    linkStyle default stroke:#000,stroke-width:2px,fill:none;
```