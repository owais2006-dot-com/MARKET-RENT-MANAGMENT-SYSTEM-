# MRMS-F34: Maintenance Center & Safe Storage Cleanup

- **Feature ID:** MRMS-F34
- **Module:** Operations & Backup
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Inspect disk/DB storage and safely clean only disposable non-financial records with preview.

## 2. Business Problem & Real-World Use Case
- **Problem:** Old AI chat logs, read notifications, and temp files accumulate over time, while financial/audit data must never be deleted.
- **Use Case:** Previewing cleanup eligibility for stale notifications or old AI chat history.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `MaintenanceCenter.tsx`
- **Backend Services/Endpoints:** `maintenanceCenter/`
- **Database Entities:** `ai_conversations, ai_messages, notifications, temp files`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Hard-blocks deletion of tenants, units, contracts, payments, rent_records, audit_logs, and backups.
- **Financial / Business Logic:** Dry-run preview before execution.
- **Security & Privacy Controls:** Owner-only `settings.manage` + audit logging.

## 5. Verification & Evidence
- **Screenshot:** ![Maintenance Center & Safe Storage Cleanup](../02-PROJECT-SCREENSHOTS/21-maintenance-center/maintenance-center.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/maintenance-and-storage/14-maintenance-storage.webm)
- **Bugs Fixed:** Verified financial and audit tables are strictly protected from cleanup.
- **Known Limitations:** None.
