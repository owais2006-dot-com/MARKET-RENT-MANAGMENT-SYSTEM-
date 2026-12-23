# MRMS-F13: Security Deposit Management

- **Feature ID:** MRMS-F13
- **Module:** Advance & Deposits
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Track deposit receipts, refunds, and rent adjustments separately.

## 2. Business Problem & Real-World Use Case
- **Problem:** Security deposits are refundable liabilities and must never inflate rental revenue.
- **Use Case:** Holding PKR 36,000 security deposit for Shop CP-S01 separately from rent collections.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `SecurityDeposits.tsx`
- **Backend Services/Endpoints:** `securityDeposits.ts`
- **Database Entities:** `security_deposits`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Validates transaction type (`RECEIVED`, `REFUNDED`, `ADJUSTED_TO_RENT`) and refund ceiling.
- **Financial / Business Logic:** Included in cash/bank liquidity reconciliation as a liability, never as rent revenue.
- **Security & Privacy Controls:** Owner-only `payments.view` / `payments.manage`.

## 5. Verification & Evidence
- **Screenshot:** ![Security Deposit Management](../02-PROJECT-SCREENSHOTS/10-advance-and-deposits/security-deposits.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/payment-and-collection/06-payment-collection.webm)
- **Bugs Fixed:** Verified deposit segregation in reconciliation and AI reports.
- **Known Limitations:** None.
