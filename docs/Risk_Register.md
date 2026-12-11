# Boehm Spiral Risk Register & Mitigation Log (ESRS-REQ-002)
**Project:** Examination Submission Record System (ESRS)  
**Model:** Boehm's Spiral Model  
**Owner:** System / Security Architect  
**Baseline Version:** v1.0.0  

## 1. Identified Development & Security Risks

| Risk ID | Risk Description | Related FR | Likelihood | Impact | Mitigation Strategy |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **RSK-01** | **Unauthorised Access:** Unauthorized users viewing, editing, or approving examination submission records. | FR1, FR3–FR5 | Medium | High | Enforce role-based access control (Student vs. Administrator) and verified session authentication. |
| **RSK-02** | **Incorrect Status Changes:** Modification or deletion of records after an administrator has marked them `Accepted` or `Rejected`. | FR3–FR5 | Medium | High | Lock update and delete operations strictly to records with `Pending` status; restrict status transitions to administrators. |
| **RSK-03** | **Inconsistent Validation:** Incomplete or malformed subject codes, dates, or submission references stored in records. | FR2, FR4 | High | Medium | Implement server-side input validation and standardized schema constraints before database commits. |
| **RSK-04** | **Data Loss & Overwriting:** Concurrent edits or unreviewed changes overwriting valid submission records or source code. | All FRs | Medium | High | Apply three-tier Git branching (`feature/*`, `develop`, `main`), peer PR reviews, and transactional database writes. |

## 2. Spiral Cycle Evaluation Summary
- **Cycle 1 (Planning & Risk Analysis):** Defined core functional boundaries (`FR1`–`FR5`) and excluded physical document uploads to eliminate file-upload vulnerabilities and storage overhead.
- **Cycle 2 (Engineering & Verification):** Aligned access control rules, status state machine (`Pending` → `Accepted` / `Rejected`), and baseline controls prior to release tagging.
