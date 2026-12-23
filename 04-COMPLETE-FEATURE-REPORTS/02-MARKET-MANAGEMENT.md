# MRMS-F02: Market Management

- **Feature ID:** MRMS-F02
- **Module:** Markets & Sections
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Allow creating, archiving, restoring, and comparing commercial markets.

## 2. Business Problem & Real-World Use Case
- **Problem:** Commercial portfolios span multiple markets/plazas that require independent occupancy and collection tracking.
- **Use Case:** Hammad tracks Crescent Plaza, Horizon Arcade, and Metro Galleria separately and compares performance.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `Markets.tsx`
- **Backend Services/Endpoints:** `sections.ts (GET/POST /api/sections)`
- **Database Entities:** `sections, units, contracts`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Unique market code (`code`), required name, archive/restore dependency checks.
- **Financial / Business Logic:** Market comparison aggregates occupied/vacant units, expected rent, collected rent, and outstanding arrears.
- **Security & Privacy Controls:** Owner-only `sections.view` / `sections.manage` + audit logging.

## 5. Verification & Evidence
- **Screenshot:** ![Market Management](../02-PROJECT-SCREENSHOTS/02-market-management/markets-overview.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/market-and-unit-management/03-market-unit.webm)
- **Bugs Fixed:** Fixed AI market comparison to aggregate all active markets instead of asking for `sectionId`.
- **Known Limitations:** Expense attribution at sub-market level depends on optional section tags.
