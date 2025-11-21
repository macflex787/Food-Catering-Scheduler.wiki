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

1.4 Key Terminology
<img width="1622" height="924" alt="image" src="https://github.com/user-attachments/assets/990c40e7-0087-4f5c-8dc5-b44e510a52e4" />

2. High-Level Architecture Overview