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
    %% STYLING DEFINITIONS
    classDef component fill:#000,stroke:#fff,stroke-width:1px,color:white;
    classDef decision fill:#000,stroke:#fff,stroke-width:1px,color:white,shape:rhombus;
    classDef start fill:#000,stroke:#fff,stroke-width:2px,color:white,shape:circle;

    %% ---------------------------------------------------------
    %% PHASE 1: FRONTEND LOGIC
    %% ---------------------------------------------------------
    subgraph P1 [Phase 1: Frontend Logic & Checks]
        direction TB
        Start((User Edits)):::start
        Save[Save Button Clicked]:::component
        
        %% Logic Fork
        Check{Instance Handler Checks}:::decision
        
        %% Detailed Conditions
        Cond1["If Expired -> Branch (Complaint Context)"]:::component
        Cond2["If Within Threshold -> Update In-Place"]:::component
        Cond3["If Past Threshold -> Create New Snapshot"]:::component
        
        %% Usage Detection
        Usage["Usage Detection: Find all complaints using entity"]:::component
        
        %% User Decision
        Decide{User Decision}:::decision
        Opt1["Update All -> All complaints get new Snapshot ID"]:::component
        Opt2["Select Specific -> Only chosen complaints updated"]:::component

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
        Step1["1. Create/Update Entity Snapshot"]:::component
        Step2["2. Update Complaint References<br/>(Involved, Incidents, Officers)"]:::component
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
## 3. Core Concepts

### 3.1 Entity Snapshots & Versioning

#### What Are Snapshots?
Entities in TrackCrime use a snapshot-based versioning system. Instead of directly overwriting entity data, the system creates new "snapshots" (copies) at specific points in time. This provides:
* **Complete audit trail:** Every change is preserved.
* **Historical accuracy:** Past records reference the entity data as it existed at that time.
* **Data integrity:** Prevents unintended changes to historical records.

#### Snapshot Structure
Each entity snapshot contains:

```typescript
{
  id: "unique-snapshot-id",           // Unique to this specific snapshot
  groupingId: "shared-entity-id",     // Links all snapshots of same entity
  expired: false,                     // true = superseded, false = current
  createdDate: "2025-01-15T10:00:00Z",
  updatedDate: "2025-01-15T10:05:00Z",
  createdBy: "John Doe",
  updatedBy: "Jane Smith",
  dataHash: "hash-of-entity-data",
  coreInfoHash: "hash-of-core-fields",
  // Entity-specific data (firstName, lastName, etc.)
}
```

#### Key Rules
* **One Current Snapshot Per Entity:** Only one snapshot can have `expired: false` per `groupingId`.
* **Immutable After Threshold:** Once past the threshold, old snapshots become read-only (expired).
* **Grouping ID Consistency:** All snapshots of the same entity share a `groupingId`.

---

### 3.2 Snapshot Threshold Logic

#### The Threshold Concept
The system uses a time-based threshold to determine whether to:
* **Update in-place:** Edit the existing snapshot.
* **Create new snapshot:** Preserve the old record and create a new one.

#### Current Configuration
| Environment | Duration |
| :--- | :--- |
| **Testing** | 5 minutes (0.083 hours) |
| **Production** | 7 days (TBD) |

**Code Location:** `EntitySnapshotExtensions.cs`

#### How It Works

```mermaid
graph TD
    %% STYLING DEFINITIONS
    classDef component fill:#000,stroke:#fff,stroke-width:1px,color:white;
    classDef decision fill:#000,stroke:#fff,stroke-width:1px,color:white,shape:rhombus;

    subgraph Logic [Snapshot Logic Flow]
        direction TB
        Check{Time < Threshold?}:::decision
        
        %% YES PATH
        Yes["YES: Update in-place<br/>(Same snapshot ID)"]:::component

        %% NO PATH sequence
        No["NO: Create new snapshot"]:::component
        Step1["1. Expire old snapshot<br/>(expired = true)"]:::component
        Step2["2. Create new snapshot<br/>(new ID, expired = false)"]:::component
        Step3["3. Update all references"]:::component

        %% CONNECTIONS
        Check -->|Yes| Yes;
        Check -->|No| No;
        
        No --> Step1;
        Step1 --> Step2;
        Step2 --> Step3;
    end

    %% STYLING (Tan/Brown Background)
    style Logic fill:#C19A6B,stroke:#333,stroke-width:2px;

    %% FORCE BLACK ARROWS
    linkStyle default stroke:#000,stroke-width:2px,fill:none;
```
#### Why This Matters
* **Within Threshold:** Quick corrections (like fixing typos) don't clutter the history with unnecessary versions.
* **Past Threshold:** Creates a solid audit trail and prevents overwriting historical data that other reports might currently reference.

#### Example Scenarios

| Scenario | Action | Result |
| :--- | :--- | :--- |
| **Officer creates Person entity at 10:00 AM,<br>fixes typo at 10:03 AM** | In-place update | Same snapshot, no new ID is created. |
| **Officer edits Person entity 5 days later** | New snapshot | Old snapshot expires; a new snapshot is created with a new ID. |
| **User edits expired entity from complaint** | Branch created | A complaint-specific copy is created; it does not affect other records. |
### 3.3 Entity Branching System

#### What Is Branching?
Branching allows complaint-specific edits to expired entities without affecting other complaints or the main entity timeline. This is critical when:

* **Multiple complaints** reference different versions of the same entity.
* An officer needs to update entity info for **one specific complaint**.
* **Historical accuracy** must be preserved for other records.
#### Branch Characteristics
```typescript
{
  id: "new-branch-id",
  groupingId: "shared-entity-id",      // Same as parent
  expired: true,                        // Always expired (not on main timeline)
  isBranch: true,                       // Marks as branch
  branchedFromSnapshotId: "parent-id",  // Tracks origin
  branchComplaintId: "complaint-123",   // Which complaint uses this
  branchComplaintNumber: "25-000456",   // For display in history
  // ... entity data
}
```
#### **When Branches Are Created**

This occurs automatically when all of the following conditions are met:
1. User edits an **expired entity** (expired = true)
2. From a **complaint context** (editing from Involved Entities, Victims, Suspects)
3. System detects complaint ID in routing info

**Code Location**: `EntityFactory.CreateBranchedSnapshotForComplaint()`

#### **Branch Workflow**
```
User clicks "Edit Entity" on expired entity in complaint
    ↓
System detects:
  - Entity is expired (expired = true)
  - Editing from complaint (complaintId present in route)
    ↓
Backend creates branch:
  1. Duplicate entity with edits
  2. Set isBranch = true, expired = true
  3. Store complaint context (complaintId, complaintNumber)
  4. Update only that complaint's references
    ↓
Result:
  - Complaint uses new branch
  - Other complaints unchanged
  - Branch appears in entity history timeline
```

#### **Visual Representation in History**
```
Main Timeline:
  [Current] ● Person: John Doe (unexpired)
            |
  [Old]     ● Person: John D. (expired, 2 weeks ago)
            |
            ├─ 🌿 Branch: Complaint 25-000123 (Currently Used)
            |
            └─ 🌿 Branch: Complaint 25-000098 (Superseded)
```
```mermaid
graph TD
    %% STYLING DEFINITIONS
    classDef component fill:#000,stroke:#fff,stroke-width:1px,color:white;
    classDef start fill:#000,stroke:#fff,stroke-width:2px,color:white,shape:circle;

    subgraph Workflow [Branch Creation Workflow]
        direction TB
        User((Start)):::start
        Click[User clicks Edit on Expired Entity]:::component
        
        Check["System Detects:<br/>1. Entity is Expired<br/>2. Complaint Context Present"]:::component
        
        Action["Backend Creates Branch:<br/>1. Duplicate entity with edits<br/>2. Set isBranch=true, expired=true<br/>3. Store complaint context<br/>4. Update ONLY that complaint ref"]:::component
        
        Result["Result:<br/>• Complaint uses new branch<br/>• Other complaints unchanged<br/>• Branch appears in history"]:::component

        User --> Click;
        Click --> Check;
        Check --> Action;
        Action --> Result;
    end

    %% STYLING
    style Workflow fill:#D2B48C,stroke:#333,stroke-width:2px;

    %% FORCE BLACK ARROWS
    linkStyle default stroke:#000,stroke-width:2px,fill:none;
```
```mermaid
graph TD
    %% STYLING DEFINITIONS
    classDef main fill:#000,stroke:#fff,stroke-width:2px,color:white;
    classDef old fill:#333,stroke:#fff,stroke-width:1px,color:white;
    classDef branch fill:#000,stroke:#fff,stroke-width:1px,color:white,stroke-dasharray: 5 5;

    subgraph History [Entity History Tree]
        direction TB
        
        %% Nodes
        Current[Current: John Doe<br/>(Unexpired)]:::main
        Old[Old: John D.<br/>(Expired 2 weeks ago)]:::old
        
        Branch1[Branch: Complaint 25-000123<br/>(Currently Used)]:::branch
        Branch2[Branch: Complaint 25-000098<br/>(Superseded)]:::branch

        %% Connections
        Current --> Old;
        Old -.-> Branch1;
        Old -.-> Branch2;
    end

    %% STYLING
    style History fill:#C19A6B,stroke:#333,stroke-width:2px;

    %% FORCE BLACK ARROWS
    linkStyle default stroke:#000,stroke-width:2px,fill:none;
```