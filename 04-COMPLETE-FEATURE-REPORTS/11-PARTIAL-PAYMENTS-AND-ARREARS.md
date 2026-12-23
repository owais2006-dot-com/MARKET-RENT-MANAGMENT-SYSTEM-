# MRMS-F11: Partial Payments & Arrears Tracking

- **Feature ID:** MRMS-F11
- **Module:** Rent & Billing
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Treat partial payments as first-class records leaving exact remaining `PARTIAL` balances.

## 2. Business Problem & Real-World Use Case
- **Problem:** Systems that reject partial payments block real-world market collections.
- **Use Case:** Demo Merchant Beta pays PKR 10,000 against a PKR 15,000 bill, leaving PKR 5,000 PARTIAL.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `OutstandingRent.tsx, Rent.tsx`
- **Backend Services/Endpoints:** `rent.ts, payments.ts`
- **Database Entities:** `rent_records, payment_allocations`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Generated `balance` column (`amount_due - amount_paid`) stays non-negative.
- **Financial / Business Logic:** Automatically transitions bill status between `PENDING`, `PARTIAL`, `OVERDUE`, and `PAID`.
- **Security & Privacy Controls:** Owner-only `rent.view` / `payments.create`.

## 5. Verification & Evidence
- **Screenshot:** ![Partial Payments & Arrears Tracking](../02-PROJECT-SCREENSHOTS/07-rent-management/outstanding-rent.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/rent-and-billing/05-rent-billing.webm)
- **Bugs Fixed:** Verified partial-payment accounting in unit & integration tests.
- **Known Limitations:** None.
