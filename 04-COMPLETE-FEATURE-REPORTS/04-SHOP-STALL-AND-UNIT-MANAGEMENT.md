# MRMS-F04: Shop, Stall & Unit Management

- **Feature ID:** MRMS-F04
- **Module:** Units
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Manage shop/stall inventory with unique unit codes (`CP-S01`, `HA-ST01`), vacant unit views, and unit histories.

## 2. Business Problem & Real-World Use Case
- **Problem:** Tracking individual shops and stalls, their default rents, and live occupancy status manually causes double-booking.
- **Use Case:** Filtering vacant units to lease to a new merchant.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `Units.tsx, VacantUnits.tsx, UnitDetail.tsx`
- **Backend Services/Endpoints:** `units.ts (GET/POST/PATCH /api/units)`
- **Database Entities:** `units, unit_types, contracts, tenant_unit_history`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Unique `unit_code`, positive numeric `default_rent`, valid `unit_type_id`.
- **Financial / Business Logic:** Unit occupancy (`OCCUPIED` / `VACANT`) is driven by active contract lifecycle.
- **Security & Privacy Controls:** Owner-only `units.view` / `units.manage`.

## 5. Verification & Evidence
- **Screenshot:** ![Shop, Stall & Unit Management](../02-PROJECT-SCREENSHOTS/04-shop-and-unit-management/units-list.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/market-and-unit-management/03-market-unit.webm)
- **Bugs Fixed:** Fixed vacant unit AI table to display "Not configured" instead of PKR 0 when default rent is unset.
- **Known Limitations:** None.
