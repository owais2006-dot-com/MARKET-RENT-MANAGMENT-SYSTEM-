# MRMS-F37: Soft Delete & Recycle Bin

- **Feature ID:** MRMS-F37
- **Module:** Operations & Backup
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Soft-delete non-financial master records to Recycle Bin with one-click restore.

## 2. Business Problem & Real-World Use Case
- **Problem:** Accidental deletion of master records (markets, units, tenants) can break references.
- **Use Case:** Archiving and restoring a market or unit safely.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `RecycleBin.tsx`
- **Backend Services/Endpoints:** `recycle.ts`
- **Database Entities:** `sections, units, tenants, contracts`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Prevents permanent deletion when linked financial records exist.
- **Financial / Business Logic:** Uses `record_status = DELETED` filtering across queries.
- **Security & Privacy Controls:** Protected by `recycle.view` / `recycle.manage` + audit logging.

## 5. Verification & Evidence
- **Screenshot:** ![Soft Delete & Recycle Bin](../02-PROJECT-SCREENSHOTS/23-recycle-bin/recycle-bin.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/additional-workflows/15-additional-workflows.webm)
- **Bugs Fixed:** Verified market archive & restore in Scenario #3.
- **Known Limitations:** None.
