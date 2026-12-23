# MRMS-F06: Multi-Unit Tenant & Unit Grouping

- **Feature ID:** MRMS-F06
- **Module:** Tenants
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Maintain separate contracts and unit ledgers while offering combined tenant totals and unit groups.

## 2. Business Problem & Real-World Use Case
- **Problem:** Merchants renting multiple shops/stalls often pay a lump sum that must be tracked per unit.
- **Use Case:** Demo Merchant Alpha rents both Shop CP-S01 and Stall HA-ST01 with combined PKR 27,000/mo rent.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `TenantDetail.tsx, UnitGroupsPanel.tsx`
- **Backend Services/Endpoints:** `unitGroups.ts, tenants.ts`
- **Database Entities:** `contracts, unit_groups, rent_records, payment_allocations`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Prevents overlapping active contracts on the same unit.
- **Financial / Business Logic:** Combined payments allocate cleanly across multiple unit bills without double-counting.
- **Security & Privacy Controls:** Strict tenant primary-key scoping.

## 5. Verification & Evidence
- **Screenshot:** ![Multi-Unit Tenant & Unit Grouping](../02-PROJECT-SCREENSHOTS/05-tenant-management/tenant-multiunit-detail.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/tenant-and-contract-management/04-tenant-contract.webm)
- **Bugs Fixed:** Fixed AI follow-ups ("Show his other shops") to exclude the currently focused unit.
- **Known Limitations:** None.
