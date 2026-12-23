# MRMS-F20: Cross-Ledger Financial Reconciliation

- **Feature ID:** MRMS-F20
- **Module:** Reports & Analytics
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Provide a read-only diagnostic engine verifying zero discrepancies across all ledgers.

## 2. Business Problem & Real-World Use Case
- **Problem:** Silent discrepancies between payments, allocations, and rent balances can corrupt books.
- **Use Case:** Running diagnostic reconciliation check via UI or AI assistant.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `OwnerFinancialProfile.tsx`
- **Backend Services/Endpoints:** `reconciliation.ts, intelligence.service.ts (`runFinancialReconciliation`)`
- **Database Entities:** `rent_records, payments, payment_allocations, advance_credits`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Read-only diagnostic; never mutates financial tables.
- **Financial / Business Logic:** Checks bill balance conservation, payment allocation sums, duplicate allocations, and advance credit consistency.
- **Security & Privacy Controls:** Protected by `reports.financial` permission.

## 5. Verification & Evidence
- **Screenshot:** ![Cross-Ledger Financial Reconciliation](../02-PROJECT-SCREENSHOTS/24-risk-radar/owner-financial-profile.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/financial-reports/09-financial-reports.webm)
- **Bugs Fixed:** Verified `discrepancyCount === 0` on both `mrms` (read-only) and `mrms_test`.
- **Known Limitations:** None.
