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
    %% ---------------------------------------------------------
    %% STYLING DEFINITIONS (High Contrast)
    %% ---------------------------------------------------------
    classDef angular fill:#dd0031,stroke:#fff,stroke-width:2px,color:white;
    classDef net fill:#512bd4,stroke:#fff,stroke-width:2px,color:white;
    classDef db fill:#4db33d,stroke:#fff,stroke-width:2px,color:white;
    classDef component fill:#000,stroke:#fff,stroke-width:1px,color:white;

    %% ---------------------------------------------------------
    %% FRONTEND SECTION
    %% ---------------------------------------------------------
    subgraph FE [Frontend - Angular]
        Search[Entity Search Component]:::component
        Details[Entity Details Component]:::component
        History[Entity History Component]:::component
        
        Context["Entity Context Service<br/>State Management"]:::component
        APIService["Entity Data Service<br/>API Calls"]:::component
        Handler["Entity Instance Handler Service<br/>Save orchestration"]:::component
        Detectors["Module-Specific Usage Detectors"]:::component

        %% Internal FE Connections
        Search & Details & History --> Context
        Context --> APIService
        APIService --> Handler
        Handler --> Detectors
    end

    %% ---------------------------------------------------------
    %% BACKEND SECTION
    %% ---------------------------------------------------------
    subgraph BE [Backend - ASP.NET Core]
        EC[Entity Controller]:::component
        CC[Complaint Controller]:::component
        Factory["Entity Factory Business Logic<br/>Snapshot creation"]:::component
        DAL["Data Access Layer Facades"]:::component

        %% Internal BE Connections
        EC & CC --> Factory
        Factory --> DAL
    end

    %% ---------------------------------------------------------
    %% DATABASE SECTION
    %% ---------------------------------------------------------
    subgraph DB [MongoDB Database]
        EntCol[("Entity Collection")]:::db
        CompCol[("Complaint Collection")]:::db
        
        %% Internal DB Connections
        EntCol -.-> CompCol
    end

    %% ---------------------------------------------------------
    %% GLOBAL CONNECTIONS (The "Glue" that forces Top-Down)
    %% ---------------------------------------------------------
    Detectors -- "HTTP Requests"