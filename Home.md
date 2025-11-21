Entity System Wiki - Comprehensive Guide

Table of Contents

[Overview & Introduction](https://github.com/macflex787/Food-Catering-Scheduler/wiki/_new#1-overview--introduction)
[High-Level Architecture Overview](https://github.com/macflex787/Food-Catering-Scheduler/wiki/_new#2-high-level-architecture-overview)
[Core Concepts](https://github.com/macflex787/Food-Catering-Scheduler/wiki/_new#3-core-concepts)
[User Guide](https://github.com/macflex787/Food-Catering-Scheduler/wiki/_new#4-user-guide)
[Developer Guide](https://github.com/macflex787/Food-Catering-Scheduler/wiki/_new#5-developer-guide)
[Implementation Guide for New Modules](https://github.com/macflex787/Food-Catering-Scheduler/wiki/_new#6-implementation-guide-for-new-modules)
[QA Testing Guide](https://github.com/macflex787/Food-Catering-Scheduler/wiki/_new#7-qa-testing-guide)
[Appendix](https://github.com/macflex787/Food-Catering-Scheduler/wiki/_new#8-appendix)


1. Overview & Introduction
1.1 Purpose
The Entity System is the backbone of TrackCrime's data management, providing a unified way to manage people, businesses, staff, and other entities across all modules (Complaints, Warrants, Use of Force, etc.). This system ensures data integrity, maintains historical records, and provides intelligent relationship tracking across the application.
1.2 Key Features

Snapshot Versioning: Automatically creates historical snapshots of entities when edits occur past a threshold
Usage Detection: Tracks where entities are used across different modules
Selective Updates: Allows users to choose which complaints receive entity updates
Entity Branching: Enables complaint-specific edits to expired entities without affecting other records
Reference Management: Automatically updates entity references across the system to maintain data integrity

1.3 Target Audience

Developers: Engineers joining the team who need to understand the entity architecture or implement usage detection in new modules
QA/Testing: Team members responsible for validating entity behavior across different scenarios

<html>
<body>
<!--StartFragment--><h3 class="font-claude-response-subheading text-text-100 mt-1 -mb-1.5"><strong>1.4 Key Terminology</strong></h3>
<pre class="font-ui border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Term | Definition
-- | --
Entity | Any person, business, staff member, or organization tracked in the system
Snapshot | A point-in-time copy of an entity's data
Grouping ID | Unique identifier that links all snapshots of the same entity together
Expired Entity | An entity snapshot that has been superseded by a newer version
Current Entity | The most recent, unexpired snapshot of an entity (Expired = false)
Branched Entity | A complaint-specific copy of an entity that exists outside the main timeline
Snapshot Threshold | Time-based rule determining whether edits create a new snapshot (currently 5 minutes for testing, 7 days in production)
In-Place Update | Editing an entity within the threshold period, updating the existing snapshot
Usage Detection | System that identifies where an entity is referenced across modules
Selective Update | User choosing specific complaints to receive entity updates
Involvement Flags | Attributes like isVictim, isSuspect, isComplainant, isArrestee that define an entity's role in a complaint

</pre>
<hr class="border-border-300 my-2">
<h2 class="font-claude-response-heading text-text-100 mt-1 -mb-0.5"><strong>2. High-Level Architecture Overview</strong></h2><!--EndFragment-->
</body>
</html>

2.1 System Architecture
┌─────────────────────────────────────────────────────────────────┐
│                         Frontend (Angular)                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────┐ │
│  │ Entity Search    │  │ Entity Details   │  │ Entity History│ │
│  │ Component        │  │ Component        │  │ Component     │ │
│  └────────┬─────────┘  └────────┬─────────┘  └───────┬───────┘ │
│           │                     │                     │         │
│  ┌────────▼─────────────────────▼─────────────────────▼───────┐ │
│  │           Entity Context Service (State Management)        │ │
│  └────────┬───────────────────────────────────────────────────┘ │
│           │                                                       │
│  ┌────────▼───────────────────────────────────────────────────┐ │
│  │              Entity Data Service (API Calls)               │ │
│  └────────┬───────────────────────────────────────────────────┘ │
│           │                                                       │
│  ┌────────▼───────────────────────────────────────────────────┐ │
│  │          Entity Instance Handler Service                   │ │
│  │  (Save orchestration, snapshot logic, usage detection)     │ │
│  └────────┬───────────────────────────────────────────────────┘ │
│           │                                                       │
│  ┌────────▼───────────────────────────────────────────────────┐ │
│  │         Module-Specific Usage Detectors                    │ │
│  │  (ComplaintEntityUsageService, WarrantUsageService, etc.)  │ │
│  └────────┬───────────────────────────────────────────────────┘ │
│           │                                                       │
└───────────┼───────────────────────────────────────────────────────┘
            │
            │ HTTP Requests
            │
┌───────────▼───────────────────────────────────────────────────────┐
│                       Backend (ASP.NET Core)                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌────────────────────┐          ┌────────────────────┐           │
│  │ Entity Controller  │          │ Complaint Controller│          │
│  └─────────┬──────────┘          └─────────┬───────────┘          │
│            │                               │                       │
│  ┌─────────▼───────────────────────────────▼───────────┐          │
│  │              Entity Factory (Business Logic)        │          │
│  │  - Snapshot creation & expiration                   │          │
│  │  - Branch creation                                  │          │
│  │  - Threshold logic                                  │          │
│  └─────────┬───────────────────────────────────────────┘          │
│            │                                                        │
│  ┌─────────▼───────────────────────────────────────────┐          │
│  │          Data Access Layer (Facades)                │          │
│  │  - EntityCollection (MongoDB operations)            │          │
│  │  - ComplaintCollection (Reference updates)          │          │
│  └─────────┬───────────────────────────────────────────┘          │
│            │                                                        │
└────────────┼────────────────────────────────────────────────────────┘
             │
             │
┌────────────▼────────────────────────────────────────────────────────┐
│                        MongoDB Database                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────────┐     ┌──────────────────┐                    │
│  │ Entity Collection│     │Complaint Collection│                   │
│  │                  │     │                    │                   │
│  │ • Snapshots      │     │ • InvolvedEntities │                   │
│  │ • Branches       │────▶│ • Incidents        │                   │
│  │ • History        │     │   - Victims        │                   │
│  │                  │     │   - Suspects       │                   │
│  └──────────────────┘     │ • Officers         │                   │
│                           └──────────────────────┘                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
2.2 Component Relationships
Frontend Flow

User Interaction → Entity Search/Details Component
Component → Entity Context Service (state management)
Context Service → Entity Data Service (API calls)
Data Service → Entity Instance Handler (orchestrates save/update logic)
Instance Handler → Usage Detectors (checks entity usage across modules)
Instance Handler → Backend API (sends update requests)

Backend Flow

Controller receives request
EntityFactory applies business logic (snapshot threshold, branching)
Facades execute MongoDB operations
Response returns updated entity to frontend

2.3 Data Flow Overview
Entity Save Flow
User edits entity → Save button clicked
    ↓
Instance Handler checks:
  - Is entity expired? → Branch if from complaint context
  - Is within threshold? → Update in-place
  - Past threshold? → Create new snapshot
    ↓
Usage Detection runs:
  - Find all complaints using this entity
    ↓
User Decision (if usage detected):
  - Update All → All complaints get new snapshot ID
  - Select Specific → Only chosen complaints updated
    ↓
Backend updates:
  1. Creates/updates entity snapshot
  2. Updates complaint references (involvedEntities, incidents, officers)
  3. Returns updated entity
    ↓
Frontend syncs:
  - Reloads complaint data
  - Updates UI
  - Preserves involvement flags

3. Core Concepts