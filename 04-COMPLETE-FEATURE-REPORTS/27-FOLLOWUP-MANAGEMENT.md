# MRMS-F27: Smart Tenant Follow-Up & Visit Manager

- **Feature ID:** MRMS-F27
- **Module:** Notifications & Follow-ups
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Track scheduled calls, WhatsApp contacts, physical visits, and promise-to-pay dates with AI proposal support.

## 2. Business Problem & Real-World Use Case
- **Problem:** Owners forget which tenant promised to pay on which date.
- **Use Case:** Logging a physical visit for Demo Merchant Gamma and tracking overdue/missed promises on the dashboard.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `FollowupDashboardPanel.tsx, TenantDetail.tsx`
- **Backend Services/Endpoints:** `followups/`
- **Database Entities:** `tenant_followups, followup_logs`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Asia/Karachi dates, outstanding snapshot at creation, confirmation required before AI saves a follow-up.
- **Financial / Business Logic:** Classifies `SCHEDULED`, `DUE_TODAY`, `OVERDUE`, `PAYMENT_PROMISED`, `COMPLETED`.
- **Security & Privacy Controls:** Audit-logged status updates.

## 5. Verification & Evidence
- **Screenshot:** ![Smart Tenant Follow-Up & Visit Manager](../02-PROJECT-SCREENSHOTS/01-dashboard/dashboard-overview.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/notifications-and-search/11-notifications-search.webm)
- **Bugs Fixed:** Verified overdue & missed-promise tracking in Scenario #16.
- **Known Limitations:** None.
