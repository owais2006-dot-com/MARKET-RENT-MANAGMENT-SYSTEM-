# MRMS-F05: Tenant Management & Profiles

- **Feature ID:** MRMS-F05
- **Module:** Tenants
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Provide a unified tenant directory and 9-tab tenant profile (rent, payments, advances, deposits, contracts, history, timeline, documents, activity).

## 2. Business Problem & Real-World Use Case
- **Problem:** Scattered tenant phone numbers, contracts, and balances make recovery slow.
- **Use Case:** Reviewing a tenant’s complete ledger and contact history in one screen.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `Tenants.tsx, TenantDetail.tsx`
- **Backend Services/Endpoints:** `tenants.ts (GET/POST/PATCH /api/tenants)`
- **Database Entities:** `tenants, contracts, rent_records, payments, advance_credits, security_deposits`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Required full name, duplicate CNIC/phone guards, soft-delete to Recycle Bin.
- **Financial / Business Logic:** Aggregates unit-wise balances without double-counting.
- **Security & Privacy Controls:** CNICs and private documents never sent to Ollama AI prompts.

## 5. Verification & Evidence
- **Screenshot:** ![Tenant Management & Profiles](../02-PROJECT-SCREENSHOTS/05-tenant-management/tenants-list.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/tenant-and-contract-management/04-tenant-contract.webm)
- **Bugs Fixed:** Fixed tenant search & AI resolution to prevent nonexistent tenants from inheriting prior tenant balances.
- **Known Limitations:** None.
