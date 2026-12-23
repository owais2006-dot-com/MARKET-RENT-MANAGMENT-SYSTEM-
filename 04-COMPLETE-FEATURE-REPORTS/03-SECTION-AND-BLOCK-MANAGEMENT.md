# MRMS-F03: Section & Block Management

- **Feature ID:** MRMS-F03
- **Module:** Markets & Sections
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Provide section detail views with unit breakdowns, occupancy counts, and section-level rent totals.

## 2. Business Problem & Real-World Use Case
- **Problem:** Large markets need logical sections/blocks to organize shops and stalls cleanly.
- **Use Case:** Inspecting all shops and stalls inside a specific plaza wing.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `Sections.tsx, SectionDetail.tsx`
- **Backend Services/Endpoints:** `sections.ts (GET /api/sections/:id)`
- **Database Entities:** `sections, units, unit_types`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** UUID parameter validation and soft-delete protection when active units exist.
- **Financial / Business Logic:** Excludes deleted units and demo flags in production aggregations.
- **Security & Privacy Controls:** JWT + `sections.view` authorization.

## 5. Verification & Evidence
- **Screenshot:** ![Section & Block Management](../02-PROJECT-SCREENSHOTS/03-section-management/section-detail.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/market-and-unit-management/03-market-unit.webm)
- **Bugs Fixed:** Excluded zero-unit test sections from production market rankings.
- **Known Limitations:** None.
