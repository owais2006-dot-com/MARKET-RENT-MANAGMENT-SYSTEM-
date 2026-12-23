# MRMS-F09: Payment Collection & Reversals

- **Feature ID:** MRMS-F09
- **Module:** Payments
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Record posted payments with idempotency keys and reverse mistakes via auditable VOID transactions.

## 2. Business Problem & Real-World Use Case
- **Problem:** Deleting mistaken payments destroys audit trails; cash vs bank methods must be tracked accurately.
- **Use Case:** Recording cash or bank-transfer rent payments and voiding an erroneous entry safely.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `Payments.tsx, PaymentDetail.tsx, PaymentModal.tsx`
- **Backend Services/Endpoints:** `payments.ts (POST /api/payments, POST /api/payments/:id/void)`
- **Database Entities:** `payments, receipt_counters, payment_allocations`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Positive paisa amounts, valid payment method (`CASH`, `BANK_TRANSFER`, `CHEQUE`, `OTHER`), void reason required.
- **Financial / Business Logic:** VOIDed payments are excluded from collections and reverse allocations atomically.
- **Security & Privacy Controls:** Idempotency keys prevent double-submission; audit log hash-chained.

## 5. Verification & Evidence
- **Screenshot:** ![Payment Collection & Reversals](../02-PROJECT-SCREENSHOTS/08-payment-management/payments-list.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/payment-and-collection/06-payment-collection.webm)
- **Bugs Fixed:** Verified post-void ledger reconciliation returns 0 discrepancies.
- **Known Limitations:** None.
