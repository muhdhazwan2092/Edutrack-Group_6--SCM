# Software Design Document – Examination Submission Record System (ESRS-DES-004)
**Project:** Examination Submission Record System (ESRS)  
**Owner:** System / Security Architect  
**Baseline Version:** v1.0.0  

## 1. Architectural Overview
The Examination Submission Record System (ESRS) follows a layered modular architecture separating presentation, business logic/access control, and persistent storage:
- **Presentation Layer:** Role-specific interfaces for Students (record submission, update, delete) and Administrators (review, accept, reject).
- **Application & Security Layer:** Handles authentication (`auth_controller.py`), student CRUD rules (`student_records.py`), and administrator approval workflows (`admin_review.py`).
- **Data Layer:** Relational database (`schema.sql`) storing user accounts and examination submission metadata.

## 2. Security & Access Control Design
- **Authentication (`FR1`):** Only authenticated accounts with valid credentials can access system endpoints.
- **Role-Based Permissions (`FR2`–`FR5`):**
  - **Students:** Can create new submission records (`FR2`) and update (`FR4`) or delete (`FR3`) only their own records while status is `Pending`.
  - **Administrators:** Can review all `Pending` records and transition status to `Accepted` or `Rejected` (`FR5`).
- **Scope Boundary Enforcement:** No binary/document file uploads are accepted; only structured metadata (subject code, assessment title, submission date, submission reference) is processed.

## 3. State Transition Rules
- `Created` → `Pending` (Default state upon student submission)
- `Pending` → `Accepted` or `Rejected` (Administrator action only; record becomes read-only to students afterward)
