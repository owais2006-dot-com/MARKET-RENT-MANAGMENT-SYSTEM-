# MRMS-F01: Dashboard & Executive Overview

- **Feature ID:** MRMS-F01
- **Module:** Dashboard
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Provide a single-screen KPI command center with live MySQL aggregation and quick drill-down links.

## 2. Business Problem & Real-World Use Case
- **Problem:** Owners need an immediate daily, monthly, and yearly pulse of cash collected, pending rent, occupancy, and overdue risks without opening multiple spreadsheets.
- **Use Case:** Hammad opens MRMS each morning to verify today’s cash/bank collections, occupancy rate, and urgent follow-ups.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `Dashboard.tsx, FollowupDashboardPanel.tsx`
- **Backend Services/Endpoints:** `dashboard.ts (GET /api/dashboard)`
- **Database Entities:** `payments, rent_records, expenses, units, contracts, tenant_followups`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Period/date Zod validation (`daily`, `monthly`, `yearly`, Asia/Karachi dates).
- **Financial / Business Logic:** Collections count only POSTED payments; generated rent bills and deposits remain segregated.
- **Security & Privacy Controls:** Protected by `authenticate`, `enforcePasswordChange`, and `dashboard.view` permission.

## 5. Verification & Evidence
- **Screenshot:** ![Dashboard & Executive Overview](../02-PROJECT-SCREENSHOTS/01-dashboard/dashboard-overview.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/dashboard-and-analytics/02-dashboard-analytics.webm)
- **Bugs Fixed:** Reconciled dashboard cash totals against ledger postings with 0 discrepancies.
- **Known Limitations:** Static 1366x768 desktop capture shown; mobile responsive widths verified separately.
