# MRMS-F10: Payment Allocation Engine

- **Feature ID:** MRMS-F10
- **Module:** Payments
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Allocate payments atomically across unit rent bills using BigInt paisa conservation.

## 2. Business Problem & Real-World Use Case
- **Problem:** Multi-unit lump-sum payments must settle oldest bills first or target specific units without over-allocating.
- **Use Case:** Allocating PKR 30,000 across Shop CP-S01 (PKR 18,000) and Stall HA-ST01 (PKR 9,000), leaving PKR 3,000 as advance.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `PaymentAllocation.tsx`
- **Backend Services/Endpoints:** `payments.ts`
- **Database Entities:** `payment_allocations, rent_records, advance_credits`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** `allocated + advance === payment` and `allocated + remaining === rentDue` invariants.
- **Financial / Business Logic:** FIFO oldest-first allocation inside MySQL transactions.
- **Security & Privacy Controls:** Prevents duplicate allocations via unique constraints and reconciliation checks.

## 5. Verification & Evidence
- **Screenshot:** ![Payment Allocation Engine](../02-PROJECT-SCREENSHOTS/09-payment-allocation/payment-allocations.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/payment-and-collection/06-payment-collection.webm)
- **Bugs Fixed:** Verified 100-case property-based paisa conservation tests.
- **Known Limitations:** None.
