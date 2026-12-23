# MRMS-F17: Expense Management

- **Feature ID:** MRMS-F17
- **Module:** Expenses & Cashbook
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Record, categorize, void, and analyze market expenses.

## 2. Business Problem & Real-World Use Case
- **Problem:** Tracking market operational costs alongside rent collections is essential for true net income.
- **Use Case:** Recording PKR 4,500 cash electricity expense and viewing monthly net operating position.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `Expenses.tsx`
- **Backend Services/Endpoints:** `expenses.ts`
- **Database Entities:** `expenses`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Positive amount, valid category (`ELECTRICITY`, `MAINTENANCE`, `SALARY`, `OTHER`), payment method.
- **Financial / Business Logic:** Only `POSTED` expenses reduce cash/bank balances and net income.
- **Security & Privacy Controls:** Owner-only `payments.view` / `payments.manage` + audit log.

## 5. Verification & Evidence
- **Screenshot:** ![Expense Management](../02-PROJECT-SCREENSHOTS/12-expenses-and-cashbook/expenses-list.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/expenses-and-cashbook/08-expenses-cashbook.webm)
- **Bugs Fixed:** Fixed AI expense analysis to compare current vs previous month instead of single-month totals.
- **Known Limitations:** None.
