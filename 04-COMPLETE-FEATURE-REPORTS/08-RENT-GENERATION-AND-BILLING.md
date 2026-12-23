# MRMS-F08: Idempotent Rent Generation & Billing

- **Feature ID:** MRMS-F08
- **Module:** Rent & Billing
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Generate monthly rent bills idempotently with configurable mid-month proration and late fees.

## 2. Business Problem & Real-World Use Case
- **Problem:** Running monthly billing twice can create duplicate rent charges.
- **Use Case:** Generating 2026-12 rent bills once; re-running produces 0 duplicates.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `Rent.tsx`
- **Backend Services/Endpoints:** `rent.ts, rentHistory.ts, rentSql.ts`
- **Database Entities:** `rent_records, rent_history, contracts`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Validates `YYYY-MM` period format and unique `(contract_id, period_month)` constraint.
- **Financial / Business Logic:** Mid-month contract starts prorate accurately; generated bills are receivables, not cash income.
- **Security & Privacy Controls:** Transactional DB writes + audit logging.

## 5. Verification & Evidence
- **Screenshot:** ![Idempotent Rent Generation & Billing](../02-PROJECT-SCREENSHOTS/07-rent-management/rent-monthly.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/rent-and-billing/05-rent-billing.webm)
- **Bugs Fixed:** Verified exact proration math on mid-month starts (`2026-12-05`).
- **Known Limitations:** None.
