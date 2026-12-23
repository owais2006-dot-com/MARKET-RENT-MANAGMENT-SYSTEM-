# MRMS-F12: Advance Credit Ledger

- **Feature ID:** MRMS-F12
- **Module:** Advance & Deposits
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Segregate overpayments into a dedicated `advance_credits` ledger until applied to future bills.

## 2. Business Problem & Real-World Use Case
- **Problem:** Counting overpayments as immediate rent income distorts monthly revenue.
- **Use Case:** Tracking PKR 3,000 excess payment as available advance credit.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `AdvanceCredits.tsx`
- **Backend Services/Endpoints:** `advanceCredits.ts`
- **Database Entities:** `advance_credits`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Status lifecycle (`AVAILABLE`, `PARTIALLY_USED`, `EXHAUSTED`).
- **Financial / Business Logic:** Excluded from earned rent income until allocated.
- **Security & Privacy Controls:** Audit-logged balance adjustments.

## 5. Verification & Evidence
- **Screenshot:** ![Advance Credit Ledger](../02-PROJECT-SCREENSHOTS/10-advance-and-deposits/advance-credits.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/payment-and-collection/06-payment-collection.webm)
- **Bugs Fixed:** Verified overpayment split in Scenario #9.
- **Known Limitations:** None.
