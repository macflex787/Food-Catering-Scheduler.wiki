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

<details>
<summary><strong>1. Overview & Introduction</strong></summary>
<br>

### 1.1 Purpose
The Entity System is the backbone of TrackCrime's data management...

### 1.2 Key Features
* **Snapshot Versioning:** Automatically creates historical snapshots...
* **Usage Detection:** Tracks where entities are used...

</details>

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
### 1.4 Key Terminology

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

Entity Save Flow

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

What Are Snapshots?
Entities in TrackCrime use a snapshot-based versioning system. Instead of directly overwriting entity data, the system creates new "snapshots" (copies) at specific points in time. This provides:
* **Complete audit trail:** Every change is preserved.
* **Historical accuracy:** Past records reference the entity data as it existed at that time.
* **Data integrity:** Prevents unintended changes to historical records.

Snapshot Structure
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

Key Rules
* **One Current Snapshot Per Entity:** Only one snapshot can have `expired: false` per `groupingId`.
* **Immutable After Threshold:** Once past the threshold, old snapshots become read-only (expired).
* **Grouping ID Consistency:** All snapshots of the same entity share a `groupingId`.

---

### 3.2 Snapshot Threshold Logic

The Threshold Concept
The system uses a time-based threshold to determine whether to:
* **Update in-place:** Edit the existing snapshot.
* **Create new snapshot:** Preserve the old record and create a new one.

Current Configuration
| Environment | Duration |
| :--- | :--- |
| **Testing** | 5 minutes (0.083 hours) |
| **Production** | 7 days (TBD) |

**Code Location:** `EntitySnapshotExtensions.cs`

How It Works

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
Why This Matters
* **Within Threshold:** Quick corrections (like fixing typos) don't clutter the history with unnecessary versions.
* **Past Threshold:** Creates a solid audit trail and prevents overwriting historical data that other reports might currently reference.

Example Scenarios

| Scenario | Action | Result |
| :--- | :--- | :--- |
| **Officer creates Person entity at 10:00 AM,<br>fixes typo at 10:03 AM** | In-place update | Same snapshot, no new ID is created. |
| **Officer edits Person entity 5 days later** | New snapshot | Old snapshot expires; a new snapshot is created with a new ID. |
| **User edits expired entity from complaint** | Branch created | A complaint-specific copy is created; it does not affect other records. |
### 3.3 Entity Branching System

What Is Branching?
Branching allows complaint-specific edits to expired entities without affecting other complaints or the main entity timeline. This is critical when:

* **Multiple complaints** reference different versions of the same entity.
* An officer needs to update entity info for **one specific complaint**.
* **Historical accuracy** must be preserved for other records.
Branch Characteristics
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
**When Branches Are Created**

This occurs automatically when all of the following conditions are met:
1. User edits an **expired entity** (expired = true)
2. From a **complaint context** (editing from Involved Entities, Victims, Suspects)
3. System detects complaint ID in routing info

**Code Location**: `EntityFactory.CreateBranchedSnapshotForComplaint()`

**Branch Workflow**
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
### 3.4 Usage Detection & Reference Management

What Is Usage Detection?
Usage detection identifies where an entity is referenced across the entire application *before* allowing updates. This prevents breaking relationships and gives users control over how changes propagate.

Architecture
The system uses a universal interface-based architecture to decouple the core entity system from specific modules (like Complaints or Warrants).

* **Interface:** `IEntityUsageDetector`


**Current Implementations:**
- ✅ `ComplaintEntityUsageService` (Complaints module)
- 🔲 `WarrantUsageService` (To be implemented)
- 🔲 `CitationUsageService` (To be implemented)

**Usage Detection Flow**
```
User clicks "Save" on entity
    ↓
Instance Handler checks for existing entity
    ↓
Queries all registered usage detectors:
  - ComplaintEntityUsageService.getEntityUsage(groupingId)
  - WarrantUsageService.getEntityUsage(groupingId)  [future]
    ↓
Aggregates results:
  {
    moduleType: "Complaints",
    totalUsage: 3,
    records: [
      { recordNumber: "25-000123", usages: ["Victim in Incident #1"] },
      { recordNumber: "25-000124", usages: ["Suspect in Incident #2"] }
    ]
  }
    ↓
If usage > 0:
  - Show warning dialog
  - User chooses update strategy
```

**Update Orchestration**

After user decision, the system orchestrates updates across all modules:

**Scenario 1: Snapshot Created (ID changed)**
```
Old Entity ID: abc123 → New Entity ID: def456

Update Process:
1. ComplaintCollection.UpdateEntityReferencesWithGrouping()
   - Updates involvedEntities[].id
   - Updates incidents[].victims[].linkedEntityId
   - Updates incidents[].suspects[].linkedEntityId
   - Updates participatingStaffs[].linkedEntityId

2. WarrantCollection.UpdateEntityReferences()  [future]
   - Updates defendants[].linkedEntityId
```

**Scenario 2: In-Place Update (Same ID)**
```
Entity ID: abc123 (unchanged)

Update Process:
1. MongoDB replaces entity document
2. No reference updates needed (ID didn't change)
3. All complaints automatically see new data
```

### **3.5 Selective Updates**

**What Are Selective Updates?**

Selective updates give users **granular control** over which complaints receive entity changes. Instead of forcing an "all or nothing" approach, users can choose specific complaints to update.

**Use Cases**

1. **Partial Information Update**: Officer learns suspect's middle name but only wants to update the most recent complaint
2. **Sensitive Changes**: Name change should apply to new complaints but preserve historical records
3. **Data Correction**: Fix typo in one complaint without affecting closed cases

**User Interface**

When entity usage is detected, a dialog appears:
```
┌─────────────────────────────────────────────────────────────┐
│      Entity In Use - Choose Update Strategy                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ John Doe                                                    │
│ Used in 3 place(s) across 1 module(s)                       │
│                                                             │
│ ○ Update All (3 complaints)                                 │
│   Apply changes to all complaints using this entity         │
│                                                             │
│ ● Select Specific Complaints                                │
│   Choose which complaints should receive updates            │
│                                                             │
│ ─────────────────────────────────────────────────────────── │
│                                                             │
│ Select Complaints to Update:                                │
│                                                             │
│ [x] Complaint 25-000123                                     │
│     • Victim in Incident #1                                 │
│                                                             │
│ [x] Complaint 25-000124                                     │
│     • Suspect in Incident #2                                │
│     • Officer (Primary Investigating Officer)               │
│                                                             │
│ [ ] Complaint 25-000098                                     │
│     • Involved Entity (no specific role)                    │
│                                                             │
│ ─────────────────────────────────────────────────────────── │
│                                                             │
│  Saving will update this entity in 2 selected complaint(s)  │
│                                                             │
│                                  [Cancel] [Continue & Save] │
└─────────────────────────────────────────────────────────────┘
```
**Key Rule**: Selective updates **always create snapshots** regardless of threshold, ensuring non-selected complaints remain on the old version.

## **4. User Guide**

### **4.1 Searching for Entities**

**Basic Search**

1. Navigate to **Entity Search** page
2. Use filters:
   - **Entity Type**: Person, Business, Staff, etc.
   - **Keywords**: Name, address, or other identifying info
3. Click **Search**

**Fuzzy Search (Optional)**

For finding entities with potential typos or variations:

1. Check the **"Use Fuzzy Matching"** checkbox
2. Enter search term (e.g., "Xohn Doe" will find "John Doe")
3. Click **Search**

**Note**: Fuzzy search uses MongoDB Atlas Search and may return more results but with lower precision.

### **4.2 Creating New Entities**

1. Click **"+"** button on Entity Search page
2. Select **Entity Type** from dropdown
3. Fill in required fields
4. Click **Save** or **Save & Select** (if adding to complaint)

### **4.3 Editing Entities**

**From Entity Search**
1. Locate entity in search results
2. Click **Edit Entity** icon
3. Make changes
4. Click **Save**

**From Complaint Context**
1. Navigate to complaint → Involved Entities / Victims / Suspects
2. Click **Edit Entity** icon on entity row
3. Make changes
4. System detects if entity is expired and handles appropriately

### **4.4 Understanding Entity History**

**Viewing History**

1. Find entity in Entity Search
2. Click **View History** icon
3. View timeline of all snapshots

**History Timeline Elements**

**Main Timeline Snapshots:**
- **Green (Current)**: Active, unexpired snapshot
- **Red (Expired)**: Superseded by newer snapshot

**Branched Snapshots:**
- **Orange with branch icon**: Complaint-specific edit
- **Complaint link**: Click to view associated complaint
- **Status badge**: 
  - "Currently Used" = Complaint still references this branch
  - "Superseded" = Complaint moved to newer branch

**Audit Information:**
- Hover over **info icon** [i] to see:
  - Created by / Updated by
  - Created date / Updated date

### **4.5 Working with Expired Entities**

**Scenario: Editing Expired Entity from Complaint**

When you click "Edit Entity" on an expired entity in a complaint:

**What Happens:**
1. System detects entity is expired
2. System detects you're editing from complaint context
3. Automatically creates a **complaint-specific branch**
4. Your edits only affect this complaint
5. Other complaints remain unchanged

**Visual Indicator:**

You'll see a banner at the top of the entity edit page:
```
┌──────────────────────────────────────────────────────────────┐
│ ├─ Complaint-Specific Version                                │
│                                                              │
│ This is a complaint-specific edit. Changes made here only    │
│ affect this complaint and do not impact the main entity      │
│ record or other complaints.                                  │
└──────────────────────────────────────────────────────────────┘
```
### 4.6 Selective Updates

When to Use
Use selective updates when you want to:

- Update only recent complaints
- Preserve historical accuracy for closed cases
- Apply corrections to specific incidents

---

Workflow

1. **Edit entity as normal**
2. **Click Save**
3. **If entity is used in multiple places**, a dialog appears
4. **Choose strategy:**
    - **Update All:** All complaints get the changes
    - **Select Specific:** Choose which complaints to update

If "Select Specific":
- Check boxes next to complaints to update
- Click **Continue & Save**

---

Result

- [x] Selected complaints updated with new entity snapshot
- [x] Non-selected complaints remain on old version
- [x] Entity history shows which complaint uses which version

# 5. Developer Guide

## 5.1 Technical Implementation Details

Frontend Architecture

Key Services

- **EntityContextService** (`entity/services/context.service.ts`)
  - Manages entity state
  - Handles pristine/dirty tracking
  - Computes data hashes

- **EntityDataService** (`entity/services/data.service.ts`)
  - API communication layer
  - CRUD operations
  - Branch creation endpoint

- **EntityInstanceHandlerService** (`entity/services/instance-handler.service.ts`)
  - Orchestrates save logic
  - Runs usage detection
  - Shows warning dialog
  - Calls backend with selected complaint IDs

- **ComplaintEntityUsageService** (`complaint/services/complaint-entity-usage.service.ts`)
  - Implements `IEntityUsageDetector` interface
  - Detects entity usage in complaints
  - Updates entity references after snapshot

---

Key Components

- **EntityDetailsComponent** (`entity/components/details/details.component.ts`)
  - Main entity edit form
  - Integrates with Instance Handler
  - Handles save/saveSelect buttons
  - Detects complaint context for branching

- **EntityHistoryComponent** (`entity/components/entity-history/entity-history.component.ts`)
  - Displays snapshot timeline
  - Shows branches with complaint links
  - Renders audit information

- **EntityUsageWarningDialogComponent** (`entity/components/entity-usage-warning-dialog/`)
  - User interface for selective updates
  - Checkbox selection for complaints
  - "Update All" vs "Select Specific" toggle

---

Backend Architecture

Key Classes

- **EntityFactory** (`Business/EntityFactory.cs`)
  - `CreateAsync<T>()`: Creates new entities
  - `SaveAsNewSnapShotAsync<T>()`: Main save entry point
  - `UpdateEntity<T>()`: Handles snapshot logic and threshold
  - `CreateBranchedSnapshotForComplaint<T>()`: Creates branches

- **EntitySnapshotExtensions** (`Business/EntitySnapshotExtensions.cs`)
  - `HandleSnapshotDecision()`: Determines in-place vs snapshot
  - Overloads for Person, Business, Staff, etc.
  - Threshold configuration

- **EntityCollection** (`DataAccess/Facades/EntityCollection.cs`)
  - MongoDB operations for entities
  - `GetEntityHistoryWithContext()`: Fetches history with complaint info
  - `SearchAsync()`: Entity search with fuzzy matching

- **ComplaintCollection** (`DataAccess/Facades/ComplaintCollection.cs`)
  - `FindByEntityGroupingIdAsync()`: Finds complaints using entity
  - `UpdateEntityReferencesAsync()`: Updates references after snapshot
  - `UpdateEntityReferencesWithGroupingAsync()`: Handles in-place updates

---

Controllers

- **EntityController** (`WebApi/Controllers/EntityController.cs`)
  - `POST /api/entity/create`: Create new entity
  - `POST /api/entity/save?selectedComplaintIds=[]`: Save with selective updates
  - `POST /api/entity/branch-from-complaint`: Create branch
  - `GET /api/entity/history/paging`: Get entity history

- **ComplaintController** (`WebApi/Controllers/ComplaintController.cs`)
  - `GET /api/complaint/findByEntityGroupingId/{groupingId}`: Usage detection
  - `POST /api/complaint/updateEntityReferencesAfterSnapshot`: Update references
  - `POST /api/complaint/updateEntityReferencesWithGrouping`: Handle grouping updates

---

Data Models

Frontend

```typescript
// Entity base model (@tei/le-data-models)
export class Entity {
  id: string;
  groupingId: string;
  type: string;
  expired: boolean;
  isBranch: boolean;
  branchedFromSnapshotId: string;
  coreInfoHash: string;
  dataHash: string;
  createdBy: string;
  createdDate: Date;
  updatedBy: string;
  updatedDate: Date;
}

// Person extends Entity
export class Person extends Entity {
  firstName: string;
  lastName: string;
  middleName: string;
  dob: string;
  ssn: string;
  // ... additional fields
}

// Usage detection interface
export interface IEntityUsageDetector {
  readonly moduleType: string;
  getEntityUsage(groupingId: string): Promise<EntityUsageResult>;
  updateEntityReferences(oldId, newEntity, selectedIds?): Promise<void>;
  updateEntityReferencesWithGrouping(oldId, newId, groupingId, selectedIds?): Promise<void>;
}

// Usage result structure
export interface EntityUsageResult {
  moduleType: string;
  totalUsage: number;
  records: EntityUsageRecord[];
}

export interface EntityUsageRecord {
  recordId: string;
  recordNumber: string;
  recordType?: string;
  usages: string[];  // e.g., ["Victim in Incident #1", "Suspect in Incident #2"]
  metadata?: any;
}

```
Backend

```typescript
// Entity.cs (TEI.LawEnforcement.DataModels)
public class Entity : IAuditData, IDataHash
{
    [BsonId, BsonRepresentation(BsonType.ObjectId)]
    public string Id { get; set; }

    [BsonRepresentation(BsonType.ObjectId)]
    public string GroupingId { get; set; }

    public string Type { get; set; }
    public string CoreInfoHash { get; set; }
    public string DataHash { get; set; }
    
    [BsonDefaultValue(false)] 
    public bool Expired { get; set; }

    [BsonDefaultValue(false)]
    public bool IsBranch { get; set; }

    [BsonRepresentation(BsonType.ObjectId), BsonIgnoreIfNull]
    public string BranchedFromSnapshotId { get; set; }

    [BsonRepresentation(BsonType.ObjectId), BsonIgnoreIfNull]
    public string BranchComplaintId { get; set; }

    [BsonIgnoreIfNull]
    public string BranchComplaintNumber { get; set; }

    public string CreatedBy { get; set; }
    public DateTime CreatedDate { get; set; }
    public string UpdatedBy { get; set; }
    public DateTime? UpdatedDate { get; set; }
}

// Person.cs (extends Entity)
public class Person : Entity, IName
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string MiddleName { get; set; }
    public DateTime? Dob { get; set; }
    public string Ssn { get; set; }
    public List<Location> Locations { get; set; }
    public List<Phone> Phones { get; set; }
    // ... additional fields
}

// Request models
public class UpdateEntityReferencesRequest
{
    public string OldEntityId { get; set; }
    public string NewEntityId { get; set; }
    public string GroupingId { get; set; }
    public List<string> SelectedComplaintIds { get; set; }
}

public class BranchSnapshotRequest
{
    public string CurrentSnapshotId { get; set; }
    public string ComplaintId { get; set; }
    public string EntityType { get; set; }
    public object UpdatedEntityData { get; set; }
}
```

---

## **5.2 Key Workflows & Sequence Diagrams**

**Workflow 1: Entity Save (In-Place Update)**
```
User edits entity within threshold (e.g., 2 minutes after creation)
    │
    ├─ User: Clicks "Save"
    │
    ├─ EntityDetailsComponent
    │   └─ Captures form changes
    │   └─ Calls: InstanceHandlerService.save()
    │
    ├─ InstanceHandlerService
    │   └─ Detects: Existing entity (has ID)
    │   └─ Runs usage detection (optional, may skip if within threshold)
    │   └─ Calls: EntityContextService.save()
    │
    ├─ EntityContextService
    │   └─ POST /api/entity/save
    │   └─ Sends: Updated entity, force=false, selectedComplaintIds=[]
    │
    ├─ EntityController.Save()
    │   └─ Extracts user info from JWT
    │   └─ Sets updatedBy, updatedDate
    │   └─ Calls: EntityFactory.SaveAsNewSnapShotAsync()
    │
    ├─ EntityFactory.UpdateEntity()
    │   └─ Fetches old snapshot from database
    │   └─ Compares dataHash (staleness check)
    │   └─ Checks: IsDateWithinBounds(old.CreatedDate, entity.UpdatedDate)
    │       ├─ TRUE (within 5 min threshold)
    │       │   └─ Calls: UpdateInPlace()
    │       │       └─ Recomputes hashes
    │       │       └─ Replaces document in MongoDB (same ID)
    │       │
    │       └─ Returns: { status: "Ok", entities: [entity] }
    │
    ├─ EntityController
    │   └─ Returns: HTTP 200 with updated entity
    │
    ├─ EntityContextService
    │   └─ Updates pristine data
    │   └─ Recomputes pristine hash
    │
    └─ EntityDetailsComponent
        └─ Shows success message
        └─ Updates form state
```

**Key Points:**
- No usage detection needed (ID unchanged)
- No reference updates needed
- All complaints automatically see new data

---

**Workflow 2: Entity Save (Snapshot Creation - No Usage)**
```
User edits entity past threshold (e.g., 1 week after creation)
Entity has NO usage in any complaints
    │
    ├─ User: Clicks "Save"
    │
    ├─ [Same flow as Workflow 1 until EntityFactory.UpdateEntity()]
    │
    ├─ EntityFactory.UpdateEntity()
    │   └─ Fetches old snapshot
    │   └─ Checks: IsDateWithinBounds(old.CreatedDate, entity.UpdatedDate)
    │       └─ FALSE (past threshold)
    │           └─ Calls: CreateNewSnapshotAndExpireOld()
    │               │
    │               ├─ Step 1: Expire old snapshot
    │               │   └─ UPDATE entity SET expired = true WHERE id = old.id
    │               │
    │               ├─ Step 2: Generate new snapshot
    │               │   └─ entity.Id = ObjectId.GenerateNewId()
    │               │   └─ entity.Expired = false
    │               │   └─ entity.CreatedDate = DateTime.Now
    │               │   └─ Recomputes hashes
    │               │
    │               └─ Step 3: Insert new snapshot
    │                   └─ INSERT INTO entity
    │
    │       └─ Commits transaction
    │       └─ Returns: { status: "Ok", entities: [newEntity] }
    │
    ├─ EntityController
    │   └─ Returns: HTTP 200 with new entity (new ID)
    │
    ├─ EntityContextService
    │   └─ Detects: oldEntityId !== newEntityId
    │   └─ Note: No reference updates needed (no complaints using this entity)
    │
    └─ EntityDetailsComponent
        └─ URL updates to new entity ID
        └─ Shows success message
```

**Key Points:**
- New snapshot created (new ID)
- Old snapshot expired
- No complaints affected (entity not used)

---

**Workflow 3: Entity Save (Snapshot + Usage Detection + Selective Update)**
```
User edits entity past threshold
Entity IS used in 3 complaints
User selects to update only 2 complaints
    │
    ├─ User: Clicks "Save"
    │
    ├─ EntityDetailsComponent
    │   └─ Calls: InstanceHandlerService.save()
    │
    ├─ InstanceHandlerService.save()
    │   │
    │   ├─ Step 1: Detect usage
    │   │   └─ Calls: ComplaintEntityUsageService.getEntityUsage(groupingId)
    │   │       │
    │   │       ├─ ComplaintEntityUsageService
    │   │       │   └─ GET /api/complaint/findByEntityGroupingId/{groupingId}
    │   │       │   └─ Receives: [Complaint1, Complaint2, Complaint3]
    │   │       │   └─ Analyzes each complaint:
    │   │       │       • Complaint1: ["Victim in Incident #1"]
    │   │       │       • Complaint2: ["Suspect in Incident #2", "Officer"]
    │   │       │       • Complaint3: ["Involved Entity"]
    │   │       │
    │   │       └─ Returns: {
    │   │             moduleType: "Complaints",
    │   │             totalUsage: 3,
    │   │             records: [...]
    │   │           }
    │   │
    │   ├─ Step 2: Show warning dialog
    │   │   └─ Opens: EntityUsageWarningDialogComponent
    │   │       └─ Displays: All 3 complaints with checkboxes
    │   │       └─ User: Unchecks Complaint3
    │   │       └─ User: Clicks "Continue & Save (2)"
    │   │       └─ Returns: {
    │   │             confirmed: true,
    │   │             selectedComplaintIds: ["complaint1", "complaint2"],
    │   │             updateAll: false
    │   │           }
    │   │
    │   ├─ Step 3: Store selection
    │   │   └─ this.selectedComplaintIds = ["complaint1", "complaint2"]
    │   │
    │   ├─ Step 4: Call backend save
    │   │   └─ EntityContextService.save(callback, force, skipNav, selectedIds)
    │   │       └─ POST /api/entity/save?selectedComplaintIds=complaint1&selectedComplaintIds=complaint2
    │   │
    │   ├─ EntityController.Save()
    │   │   └─ Extracts: selectedComplaintIds = ["complaint1", "complaint2"]
    │   │   └─ Calls: EntityFactory.SaveAsNewSnapShotAsync(entity, force, selectedIds)
    │   │
    │   ├─ EntityFactory.UpdateEntity()
    │   │   │
    │   │   ├─ Check if selective update:
    │   │   │   └─ selectedComplaintIds.Count = 2
    │   │   │   └─ Total complaints using entity = 3
    │   │   │   └─ 2 < 3 → isSelectiveUpdate = TRUE
    │   │   │
    │   │   ├─ ALWAYS create snapshot (bypass threshold):
    │   │   │   └─ Calls: CreateNewSnapshotAndExpireOld()
    │   │   │       ├─ Expire old: old.expired = true
    │   │   │       ├─ Create new: entity.id = newId, entity.expired = false
    │   │   │       └─ Insert new snapshot
    │   │   │
    │   │   └─ Commits transaction
    │   │   └─ Returns: { status: "Ok", entities: [newEntity] }
    │   │
    │   ├─ EntityController
    │   │   └─ Returns: HTTP 200 { entities: [newEntity] }
    │   │
    │   ├─ InstanceHandlerService (callback)
    │   │   │
    │   │   ├─ Detects: oldEntityId (abc) !== newEntityId (def)
    │   │   │
    │   │   ├─ Step 5: Update references
    │   │   │   └─ Calls: ComplaintEntityUsageService.updateEntityReferences()
    │   │   │       └─ POST /api/complaint/updateEntityReferencesAfterSnapshot
    │   │   │       └─ Body: {
    │   │   │             oldEntityId: "abc",
    │   │   │             newEntityId: "def",
    │   │   │             groupingId: "xyz",
    │   │   │             selectedComplaintIds: ["complaint1", "complaint2"]
    │   │   │           }
    │   │   │
    │   │   ├─ ComplaintController.UpdateEntityReferencesAfterSnapshot()
    │   │   │   └─ Calls: ComplaintCollection.UpdateEntityReferencesAsync()
    │   │   │       │
    │   │   │       ├─ Filter: groupingId = "xyz" AND id IN ["complaint1", "complaint2"]
    │   │   │       │
    │   │   │       ├─ For Complaint1:
    │   │   │       │   └─ Update involvedEntities[].id: abc → def
    │   │   │       │   └─ Update incidents[].victims[].linkedEntityId: abc → def
    │   │   │       │   └─ PRESERVE involvement flags
    │   │   │       │   └─ ReplaceOne(complaint1)
    │   │   │       │
    │   │   │       ├─ For Complaint2:
    │   │   │       │   └─ Update involvedEntities[].id: abc → def
    │   │   │       │   └─ Update incidents[].suspects[].linkedEntityId: abc → def
    │   │   │       │   └─ Update participatingStaffs[].linkedEntityId: abc → def
    │   │   │       │   └─ PRESERVE involvement flags
    │   │   │       │   └─ ReplaceOne(complaint2)
    │   │   │       │
    │   │   │       └─ Returns: complaintsUpdated = 2
    │   │   │
    │   │   └─ Returns: { success: true, complaintsUpdated: 2 }
    │   │
    │   ├─ Step 6: Navigate (if snapshot created)
    │   │   └─ URL updates: /entities/abc → /entities/def
    │   │   └─ Uses location.replaceState() for in-place update
    │   │
    │   └─ Step 7: Show success
    │       └─ "Entity saved successfully"
    │
    └─ Result:
        • Complaint1: Now references newEntity (def) ✅
        • Complaint2: Now references newEntity (def) ✅
        • Complaint3: Still references oldEntity (abc) ✅
        • Entity history shows both snapshots
```

**Key Points:**
- Selective update ALWAYS creates snapshot (bypasses threshold)
- Only selected complaints updated
- Non-selected complaints remain on old snapshot
- Involvement flags preserved during update
- URL updated to new entity ID

---

**Workflow 4: Entity Branching (Expired Entity from Complaint)**
```
User edits EXPIRED entity from complaint context
System creates complaint-specific branch
    │
    ├─ User: In Complaint 25-000123
    │   └─ Clicks "Edit Entity" on expired entity (abc)
    │
    ├─ ComplaintEntitySelectionService.listenChanges(entityId)
    │   └─ Extracts complaint ID from URL
    │   └─ Sets localStorage routing info:
    │       {
    │         type: "editEntity",
    │         complaintId: "complaint123",
    │         returnUrl: "/complaints/123",
    │         destinationUrl: "/complaints/123/entities/abc"
    │       }
    │   └─ Navigates to: /complaints/123/entities/abc
    │
    ├─ EntityDetailsComponent.ngOnInit()
    │   └─ Detects: entity.expired = true
    │   └─ Fetches fresh entity from database (ensures correct expiration status)
    │   └─ Shows banner: "Editing from Complaint Context"
    │
    ├─ User: Makes edits, clicks "Save"
    │
    ├─ EntityDetailsComponent (save button handler)
    │   └─ Calls: getComplaintIdFromRoute()
    │       ├─ Checks localStorage for redirectInfo.complaintId
    │       └─ Returns: "complaint123"
    │   └─ Calls: InstanceHandlerService.save(callback, force, skipNav, complaintId)
    │
    ├─ InstanceHandlerService.save()
    │   │
    │   ├─ Detects:
    │   │   • complaintId = "complaint123" (provided)
    │   │   • entity.expired = true
    │   │
    │   ├─ Calls: createBranchedSnapshotForComplaint()
    │   │   └─ EntityDataService.createBranchedSnapshot()
    │   │       └─ POST /api/entity/branch-from-complaint
    │   │       └─ Body: {
    │   │             currentSnapshotId: "abc",
    │   │             complaintId: "complaint123",
    │   │             entityType: "Person",
    │   │             updatedEntityData: { ...editedEntity }
    │   │           }
    │   │
    │   ├─ EntityController.CreateBranchedSnapshotForComplaint()
    │   │   │
    │   │   ├─ Step 1: Fetch current snapshot (abc)
    │   │   │
    │   │   ├─ Step 2: Fetch complaint info
    │   │   │   └─ ComplaintCollection.GetComplaintAsync("complaint123")
    │   │   │   └─ Extract: complaintNumber = "25-000123"
    │   │   │
    │   │   ├─ Step 3: Create branch
    │   │   │   └─ EntityFactory.CreateBranchedSnapshotForComplaint()
    │   │   │       │
    │   │   │       ├─ Create new entity:
    │   │   │       │   • id = newId (def)
    │   │   │       │   • groupingId = same as parent (xyz)
    │   │   │       │   • expired = TRUE (always)
    │   │   │       │   • isBranch = TRUE
    │   │   │       │   • branchedFromSnapshotId = "abc"
    │   │   │       │   • branchComplaintId = "complaint123"
    │   │   │       │   • branchComplaintNumber = "25-000123"
    │   │   │       │   • createdBy, updatedBy = user name
    │   │   │       │   • Recompute hashes
    │   │   │       │
    │   │   │       ├─ Insert new branch into entity collection
    │   │   │       │
    │   │   │       ├─ Update complaint references:
    │   │   │       │   └─ Complaint.involvedEntities[].id: abc → def
    │   │   │       │   └─ Complaint.incidents[].victims[].linkedEntityId: abc → def
    │   │   │       │   └─ Complaint.incidents[].suspects[].linkedEntityId: abc → def
    │   │   │       │   └─ PRESERVE involvement flags
    │   │   │       │
    │   │   │       └─ Save updated complaint
    │   │   │
    │   │   └─ Returns: { status: "Ok", entities: [branchEntity], newSnapshotId: "def" }
    │   │
    │   ├─ InstanceHandlerService (callback)
    │   │   │
    │   │   ├─ Updates localStorage routing info:
    │   │   │   └─ destinationUrl: /complaints/123/entities/abc → /complaints/123/entities/def
    │   │   │
    │   │   ├─ Navigates: /complaints/123/entities/def (replaceUrl: true)
    │   │   │
    │   │   ├─ Shows success:
    │   │   │   └─ "Entity Updated - Changes saved for this complaint only"
    │   │   │
    │   │   └─ Calls: ComplaintEntitySelectionService.entityUpdatesHandler()
    │   │       └─ Updates complaint in-memory data
    │   │       └─ Reloads complaint from database (ensures fresh data)
    │   │       └─ Emits: entityUpdatesComplete$ = true
    │   │
    │   └─ EntityDetailsComponent (callback)
    │       └─ Listens for entityUpdatesComplete$
    │       └─ Navigates back to complaint with fragment
    │       └─ Auto-scrolls to #involvedEntities
    │
    └─ Result:
        • Branch entity (def) created ✅
        • Complaint 25-000123 now uses branch (def) ✅
        • Other complaints still use original (abc) ✅
        • Entity history shows branch with complaint link ✅
        • Main timeline unchanged ✅
```

**Key Points:**
- Branch creation triggered by: expired entity + complaint context
- Branch always marked: `expired: true`, `isBranch: true`
- Only the specific complaint updated
- Other complaints unaffected
- Branch appears in entity history with complaint link

---

**Workflow 5: Cross-Complaint Reference Sync (In-Place Update)**
```
User edits entity within threshold
Entity is used in 3 complaints on DIFFERENT old snapshot IDs
All complaints need to sync to current snapshot
    │
    ├─ Scenario Setup:
    │   • Entity groupingId: xyz
    │   • Current snapshot: def (expired: false)
    │   • Complaint1 references: abc (old snapshot)
    │   • Complaint2 references: def (current snapshot)
    │   • Complaint3 references: bcd (another old snapshot)
    │
    ├─ User: Edits entity (def) within threshold
    │   └─ Clicks "Save"
    │
    ├─ EntityFactory.UpdateEntity()
    │   └─ Determines: Within threshold → UpdateInPlace()
    │   └─ Replaces entity document (same ID: def)
    │   └─ Returns: { status: "Ok", entities: [def] }
    │
    ├─ InstanceHandlerService (callback)
    │   │
    │   ├─ Detects: oldEntityId (def) === newEntityId (def)
    │   │   └─ No snapshot created
    │   │
    │   ├─ BUT: Some complaints may be on old snapshots
    │   │
    │   ├─ Calls: ComplaintEntityUsageService.updateEntityReferencesWithGrouping()
    │   │   └─ POST /api/complaint/updateEntityReferencesWithGrouping
    │   │   └─ Body: {
    │   │         oldEntityId: "def",
    │   │         newEntityId: "def",
    │   │         groupingId: "xyz",
    │   │         selectedComplaintIds: []  // Empty = update all
    │   │       }
    │   │
    │   ├─ ComplaintController.UpdateEntityReferencesWithGrouping()
    │   │   └─ Calls: ComplaintCollection.UpdateEntityReferencesWithGroupingAsync()
    │   │       │
    │   │       ├─ Filter: involvedEntities.groupingId = "xyz"
    │   │       │   └─ Finds: [Complaint1, Complaint2, Complaint3]
    │   │       │
    │   │       ├─ For each complaint:
    │   │       │   │
    │   │       │   ├─ Collect all old entity IDs with this groupingId:
    │   │       │   │   • Complaint1: oldEntityIds = [abc]
    │   │       │   │   • Complaint2: oldEntityIds = [def]
    │   │       │   │   • Complaint3: oldEntityIds = [bcd]
    │   │       │   │
    │   │       │   ├─ Update involvedEntities:
    │   │       │   │   └─ IF involvedEntity.groupingId == "xyz" AND id != "def"
    │   │       │   │       └─ involvedEntity.id = "def"
    │   │       │   │       └─ PRESERVE involvement flags
    │   │       │   │
    │   │       │   ├─ Update incidents:
    │   │       │   │   └─ IF linkedEntityId IN oldEntityIds AND != "def"
    │   │       │   │       └─ linkedEntityId = "def"
    │   │       │   │
    │   │       │   └─ Save complaint
    │   │       │
    │   │       └─ Returns: complaintsUpdated = 3
    │   │
    │   └─ Result: All complaints now reference current snapshot (def)
    │
    └─ Final State:
        • Complaint1: abc → def ✅
        • Complaint2: def (no change) ✅
        • Complaint3: bcd → def ✅
        • All complaints synced to current snapshot ✅
```

**Key Points:**
- Handles complaints on different old snapshot versions
- Syncs all to current snapshot by `groupingId`
- Critical for in-place updates where ID doesn't change
- Preserves involvement flags during sync

---

# 6. Implementation Guide for New Modules

This section provides step-by-step instructions for integrating entity usage detection into other modules such as **Warrant**, **Citation**, etc.

---

## 6.1 Overview

To add entity usage detection to a new module, you must implement:

- **Frontend**
  - Create a service implementing `IEntityUsageDetector`
- **Backend**
  - Add API endpoints for usage detection and entity reference updates
- **Integration**
  - Register the new usage-detection service inside `EntityInstanceHandlerService`
- **Testing**
  - Validate snapshot/branch behavior and selective updates

---

## 6.2 Frontend Implementation

Step 1: Create Usage Detector Service

**File:**  
`src/app/[module]/services/[module]-entity-usage.service.ts`

Step 2: Register Service in Entity Instance Handler
**File:** 
`src/app/entity/services/instance-handler.service.ts`

Step 3: Provide Service in Module
**File:** 
`src/app/warrant/warrant.module.ts`

---

## 6.3 Backend Implementation

Step 1: Add Data Model (if needed) (TEI.LawEnforcement.DataModels repo)
If your module has custom entity references, update the model:

**File:** 
`TEI.LawEnforcement.DataModels/RMS/Warrant.cs`

Step 2: Add Collection Methods

**File:** 
`DataAccess/Facades/WarrantCollection.cs`

Step 3: Add Controller Endpoints

**File:** 
`WebApi/Controllers/WarrantController.cs`

---

# 7. Appendix

## 7.1 API Endpoint Reference

Entity Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| **POST** | `/api/entity/create` | Create new entity |
| **POST** | `/api/entity/save?selectedComplaintIds[]=` | Save entity with selective updates |
| **POST** | `/api/entity/branch-from-complaint` | Create branched snapshot for complaint |
| **GET** | `/api/entity?id={id}` | Get entity by ID |
| **POST** | `/api/entity/all/paging` | Search entities with filters |
| **GET** | `/api/entity/history/paging?primaryGroupingId={id}` | Get entity history with complaint context |
| **GET** | `/api/entity/getEntitiesByIds?id[]={ids}` | Get multiple entities by IDs |

Complaint Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| **GET** | `/api/complaint/findByEntityGroupingId/{groupingId}` | Find complaints using an entity |
| **POST** | `/api/complaint/updateEntityReferencesAfterSnapshot` | Update entity references after snapshot creation |
| **POST** | `/api/complaint/updateEntityReferencesWithGrouping` | Sync complaints to current snapshot |
| **POST** | `/api/complaint/search` | Search complaints |
| **GET** | `/api/complaint?id={id}&complaintNumber={number}` | Get complaint by ID or number |
| **POST** | `/api/complaint/save` | Save complaint |

## 7.2 Usage Detection Configuration

Registering Usage Detectors
**File:** `src/app/entity/services/instance-handler.service.ts`

```typescript
constructor(
  @Optional() private complaintUsageService: ComplaintEntityUsageService,
  @Optional() private warrantUsageService: WarrantUsageService,
) {
  this.usageDetectors = [
    this.complaintUsageService,
    this.warrantUsageService,
  ].filter(d => !!d);
}
```
---

---

End of Wiki Document

**Document Version:** 1.0

**Last Updated:** November 21, 2025