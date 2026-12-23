# MRMS-F33: AES-256-GCM Encrypted Backups & Restore Drills

- **Feature ID:** MRMS-F33
- **Module:** Operations & Backup
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Create scheduled/manual AES-256-GCM encrypted backups with SHA-256 checksums and isolated schema restore drills.

## 2. Business Problem & Real-World Use Case
- **Problem:** Unencrypted SQL dumps leak sensitive data; untested backups may fail during disaster recovery.
- **Use Case:** Creating a pre-change backup and restoring 37 tables into an isolated verification schema.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `Backups.tsx`
- **Backend Services/Endpoints:** `backups.service.ts, scheduler.ts`
- **Database Entities:** `backup_logs (all 53 tables snapshotted)`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** AES-256-GCM auth tag verification + SHA-256 integrity check.
- **Financial / Business Logic:** Rejects wrong keys, corrupted ciphertexts, and missing files (`backup-resilience.test.ts`).
- **Security & Privacy Controls:** Requires `backups.view` / `backups.manage`.

## 5. Verification & Evidence
- **Screenshot:** ![AES-256-GCM Encrypted Backups & Restore Drills](../02-PROJECT-SCREENSHOTS/20-backup-and-restore/backups-console.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/backup-and-restore/13-backup-restore.webm)
- **Bugs Fixed:** Verified isolated 37-table restore drill in `verify-ultimate-mfa-backup.ts`.
- **Known Limitations:** None.
