# MRMS-F18: Cashbook & Cash-Flow Ledger

- **Feature ID:** MRMS-F18
- **Module:** Expenses & Cashbook
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Provide a chronological cashbook separating Cash and Bank movements.

## 2. Business Problem & Real-World Use Case
- **Problem:** Cash-in-hand and bank balances must reconcile with posted rent, deposits, and expenses.
- **Use Case:** Verifying exact liquid cash vs bank balance at month end.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `Cashbook.tsx`
- **Backend Services/Endpoints:** `reconciliation.ts, intelligence.service.ts`
- **Database Entities:** `payments, security_deposits, expenses`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Date range validation.
- **Financial / Business Logic:** `Cash = Rent(CASH) + NetDeposit(CASH) - Expense(CASH)`.
- **Security & Privacy Controls:** Requires `reports.financial` or `payments.view`.

## 5. Verification & Evidence
- **Screenshot:** ![Cashbook & Cash-Flow Ledger](../02-PROJECT-SCREENSHOTS/12-expenses-and-cashbook/cashbook-ledger.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/expenses-and-cashbook/08-expenses-cashbook.webm)
- **Bugs Fixed:** Verified cash/bank reconciliation in Scenario #12.
- **Known Limitations:** None.
