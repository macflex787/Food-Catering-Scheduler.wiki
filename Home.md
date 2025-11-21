Entity System Wiki - Comprehensive Guide

Table of Contents

Overview & Introduction
High-Level Architecture Overview
Core Concepts
User Guide
Developer Guide
Implementation Guide for New Modules
QA Testing Guide
Appendix


## 1. Overview & Introduction

### 1.1 Purpose
The Entity System is the backbone of TrackCrime's data management, providing a unified way to manage people, businesses, staff, and other entities across all modules (Complaints, Warrants, Use of Force, etc.). This system ensures data integrity, maintains historical records, and provides intelligent relationship tracking across the application.

### 1.2 Key Features
* **Snapshot Versioning:** Automatically creates historical snapshots of entities when edits occur past a threshold
* **Usage Detection:** Tracks where entities are used across different modules
* **Selective Updates:** Allows users to choose which complaints receive entity updates
* **Entity Branching:** Enables complaint-specific edits to expired entities without affecting other records
* **Reference Management:** Automatically updates entity references across the system to maintain data integrity

### 1.3 Target Audience
* **Developers:** Engineers joining the team who need to understand the entity architecture or implement usage detection in new modules
* **QA/Testing:** Team members responsible for validating entity behavior across different scenarios

1.4 Key Terminology
## 1.4 Key Terminology

| Term | Definition |
| :--- | :--- |
| **Entity** | Any person, business, staff member, or organization tracked in the system |
| **Snapshot** | A point-in-time copy of an entity's data |
| **Grouping ID** | Unique identifier that links all snapshots of the same entity together |
| **Expired Entity** | An entity snapshot that has been superseded by a newer version |
| **Current Entity** | The most recent, unexpired snapshot of an entity (Expired = false) |
| **Branched Entity** | A complaint-specific copy of an entity that exists outside the main timeline |
| **Snapshot Threshold** | Time-based rule determining whether edits create a new snapshot (currently 5 minutes for testing, 7 days in production) |
| **In-Place Update** | Editing an entity within the threshold period, updating the existing snapshot |
| **Usage Detection** | System that identifies where an entity is referenced across modules |
| **Selective Update** | User choosing specific complaints to receive entity updates |
| **Involvement Flags** | Attributes like `isVictim`, `isSuspect`, `isComplainant`, `isArrestee` that define an entity's role in a complaint |

## 2. High-Level Architecture Overview

### 2.1 System Architecture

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
        
        Context["Entity Context Service<br/>State Management"]:::component
        APIService["Entity Data Service<br/>API Calls"]:::component
        Handler["Entity Instance Handler Service<br/>Save orchestration, snapshot logic"]:::component
        Detectors["Module-Specific Usage Detectors<br/>ComplaintEntityUsage, WarrantUsage"]:::component

        Search & Details & History --> Context
        Context --> APIService
        APIService --> Handler
        Handler --> Detectors
    end

    subgraph BE [Backend - ASP.NET Core]
        direction TB
        EC[Entity Controller]:::component
        CC[Complaint Controller]:::component
        Factory["Entity Factory Business Logic<br/>Snapshot creation, Branching"]:::component
        DAL["Data Access Layer Facades<br/>EntityCollection, ComplaintCollection"]:::component

        EC & CC --> Factory
        Factory --> DAL
    end

    subgraph DB [MongoDB Database]
        direction TB
        EntCol[("Entity Collection<br/>Snapshots, Branches")]:::db
        CompCol[("Complaint Collection<br/>InvolvedEntities, Incidents")]:::db
        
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

### 2.2 Component Relationships

```mermaid
graph TD
    %% STYLING DEFINITIONS (Black Background / White Text)
    classDef component fill:#000,stroke:#fff,stroke-width:1px,color:white;
    classDef actor fill:#000,stroke:#fff,stroke-width:2px,color:white,shape:circle;

    %% FRONTEND FLOW
    subgraph FE [Frontend Flow]
        direction TB
        User((User)):::actor
        UI[Entity Search / Details Component]:::component
        Context["Entity Context Service<br/>(State Management)"]:::component
        Data["Entity Data Service<br/>(API Calls)"]:::component
        Handler["Entity Instance Handler<br/>(Orchestrates Save/Update)"]:::component
        Detectors["Usage Detectors<br/>(Checks Usage)"]:::component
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
        Factory["EntityFactory<br/>(Business Logic)"]:::component
        Facades["Facades<br/>(MongoDB Operations)"]:::component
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

### 2.3 Data Flow Overview

#### Entity Save Flow

```mermaid
graph TD
    %% STYLING DEFINITIONS (Black Background / White Text)
    classDef component fill:#000,stroke:#fff,stroke-width:1px,color:white;
    classDef decision fill:#000,stroke:#fff,stroke-width:1px,color:white,shape:rhombus;
    classDef start fill:#000,stroke:#fff,stroke-width:2px,color:white,shape:circle;

    %% PHASE 1: FRONTEND LOGIC & ORCHESTRATION
    subgraph Logic [1. Frontend Logic & Orchestration]
        direction TB
        Start((User)):::start
        Save[Click Save Button]:::component
        
        Handler["Instance Handler Checks:<br/>• Expired? (Branch)<br/>• Threshold? (Update In-Place)<br/>• Past Threshold? (New Snapshot)"]:::component
        
        Usage["Usage Detection:<br/>Find complaints using entity"]:::component
        
        UserDec{User Decision}:::decision

        Start --> Save
        Save --> Handler
        Handler --> Usage
        Usage --> UserDec
    end

    %% PHASE 2: BACKEND EXECUTION
    subgraph Backend [2. Backend Updates]
        direction TB
        BE_Snap["1. Create/Update Snapshot"]:::component
        BE_Ref["2. Update Complaint References<br/>(Involved, Incidents, Officers)"]:::component
        BE_Ret["3. Return Updated Entity"]:::component

        BE_Snap --> BE_Ref
        BE_Ref --> BE_Ret
    end

    %% PHASE 3: FRONTEND SYNC
    subgraph Sync [3. Frontend Sync]
        FE_Reload["Reload Complaint Data"]:::component
        FE_UI["Update UI & Flags"]:::component
        
        FE_Reload --> FE_UI
    end

    %% CONNECTIONS BETWEEN SUBGRAPHS
    UserDec -- "Update All / Specific" --> BE_Snap
    UserDec -- "No Usage Detected" --> BE_Snap
    BE_Ret --> FE_Reload

    %% STYLING (Darker Beige/Brown Palette)
    style Logic fill:#D2B48C,stroke:#333,stroke-width:2px
    style Backend fill:#C19A6B,stroke:#333,stroke-width:2px
    style Sync fill:#D2B48C,stroke:#333,stroke-width:2px

    %% FORCE BLACK ARROWS
    linkStyle default stroke:#000,stroke-width:2px,fill:none;