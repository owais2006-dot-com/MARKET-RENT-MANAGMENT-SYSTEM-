# MRMS-F35: Database Health & Readiness Monitoring

- **Feature ID:** MRMS-F35
- **Module:** Operations & Backup
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Provide `/api/health` readiness probes and table-level MySQL diagnostics.

## 2. Business Problem & Real-World Use Case
- **Problem:** Production deployments need instant DB connectivity and table-size visibility.
- **Use Case:** Monitoring MySQL `up` status and table row counts from Maintenance Center.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `MaintenanceCenter.tsx`
- **Backend Services/Endpoints:** `app.ts (GET /api/health), maintenanceCenter/`
- **Database Entities:** `information_schema.tables`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Read-only health probe.
- **Financial / Business Logic:** Returns `{"status":"ok","database":"up"}`.
- **Security & Privacy Controls:** Health endpoint exposes zero credentials or table contents.

## 5. Verification & Evidence
- **Screenshot:** ![Database Health & Readiness Monitoring](../02-PROJECT-SCREENSHOTS/21-maintenance-center/maintenance-center.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/maintenance-and-storage/14-maintenance-storage.webm)
- **Bugs Fixed:** Verified live `/api/health` HTTP 200.
- **Known Limitations:** None.
