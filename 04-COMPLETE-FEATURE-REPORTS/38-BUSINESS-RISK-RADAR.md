# MRMS-F38: Business Risk Radar & What-If Simulator

- **Feature ID:** MRMS-F38
- **Module:** Risk & BI
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Compute live risk flags and read-only rent-increase / vacancy-fill simulations.

## 2. Business Problem & Real-World Use Case
- **Problem:** Owners need proactive warnings for high-arrears tenants, expiring contracts, and vacancy leakage.
- **Use Case:** Simulating a 10% rent increase impact on projected monthly roll and collection.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `OwnerFinancialProfile.tsx, OwnerAssistantModal.tsx`
- **Backend Services/Endpoints:** `intelligence.service.ts (`getBusinessRiskRadar`), owner.ts (POST /api/owner/simulate)`
- **Database Entities:** `rent_records, contracts, units, backup_logs`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Bounded percentage inputs (`-50%` to `+100%`), read-only simulation.
- **Financial / Business Logic:** Applies trailing 3-month collection rate to simulated roll.
- **Security & Privacy Controls:** Protected by `dashboard.view` / `reports.financial`.

## 5. Verification & Evidence
- **Screenshot:** ![Business Risk Radar & What-If Simulator](../02-PROJECT-SCREENSHOTS/24-risk-radar/owner-financial-profile.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/financial-reports/09-financial-reports.webm)
- **Bugs Fixed:** Verified 10% simulation in Chrome E2E & security suite.
- **Known Limitations:** None.
