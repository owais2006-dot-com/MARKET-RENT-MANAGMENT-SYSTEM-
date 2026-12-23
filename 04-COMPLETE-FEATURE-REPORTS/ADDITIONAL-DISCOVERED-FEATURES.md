# MRMS-F41: Additional Discovered Features (Inspections, Unit Maintenance, Installments, Help & OpenAPI)

- **Feature ID:** MRMS-F41
- **Module:** Additional Modules
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Document all additional implemented pages and backend modules discovered during full audit.

## 2. Business Problem & Real-World Use Case
- **Problem:** Operational workflows beyond rent collection—such as unit inspections, physical repairs, installment plans, built-in user manual, and OpenAPI docs—are vital for daily management.
- **Use Case:** Logging a unit inspection, tracking repair tickets, viewing Help manual, or inspecting `/api/openapi.json`.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `Inspections.tsx, Maintenance.tsx, Help.tsx, OwnerAssets.tsx`
- **Backend Services/Endpoints:** `installments/, maintenance/, recovery/, app.ts (/api/openapi.json)`
- **Database Entities:** `unit_inspections, maintenance_requests, installment_plans`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Zod schemas on all endpoints.
- **Financial / Business Logic:** Integrated into the same single-owner Nexora Dark navigation.
- **Security & Privacy Controls:** All routes protected by owner authentication and CSRF.

## 5. Verification & Evidence
- **Screenshot:** ![Additional Discovered Features (Inspections, Unit Maintenance, Installments, Help & OpenAPI)](../02-PROJECT-SCREENSHOTS/99-additional-features/unit-inspections.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/additional-workflows/15-additional-workflows.webm)
- **Bugs Fixed:** Verified `/api/openapi.json` (`3.0.3`) and all 53 routes in Chrome E2E.
- **Known Limitations:** Installments UI is accessible through tenant/rent workflows rather than a separate top-level tab.
