# MRMS-F07: Contract & Tenancy Lifecycle

- **Feature ID:** MRMS-F07
- **Module:** Contracts
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Create, inspect, renew, transfer, and terminate lease contracts with overlap prevention.

## 2. Business Problem & Real-World Use Case
- **Problem:** Expired or overlapping leases cause billing errors and legal ambiguity.
- **Use Case:** Checking contract expiry dates and renewing terms.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `Contracts.tsx, ContractDetail.tsx`
- **Backend Services/Endpoints:** `contracts.ts (GET/POST /api/contracts)`
- **Database Entities:** `contracts, contract_counters, tenant_unit_history`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Start date <= end date; rejects overlapping ACTIVE contracts for the same unit.
- **Financial / Business Logic:** Tracks monthly rent, security deposit, and automatic unit status transitions.
- **Security & Privacy Controls:** Audit-logged contract creation, renewal, and termination.

## 5. Verification & Evidence
- **Screenshot:** ![Contract & Tenancy Lifecycle](../02-PROJECT-SCREENSHOTS/06-contract-management/contracts-list.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/tenant-and-contract-management/04-tenant-contract.webm)
- **Bugs Fixed:** Added real contract expiry and renewal risk analysis (`TENANT_CONTRACT_RENEWAL`) to AI advisor.
- **Known Limitations:** Optional escalation clauses are not yet structured columns.
