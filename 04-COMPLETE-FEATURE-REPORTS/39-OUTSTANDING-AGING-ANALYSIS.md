# MRMS-F39: Outstanding Aging & Asset Valuation

- **Feature ID:** MRMS-F39
- **Module:** Risk & BI
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Bucket unpaid rent into aging bands (0–30, 31–60, 61–90, 90+ days) alongside asset valuation.

## 2. Business Problem & Real-World Use Case
- **Problem:** Knowing total arrears is not enough without knowing how old the unpaid rent is.
- **Use Case:** Identifying 90+ day overdue arrears for immediate recovery priority.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `OwnerAssets.tsx, OutstandingRent.tsx`
- **Backend Services/Endpoints:** `intelligence.service.ts (`getOutstandingAging`), owner.ts (GET /api/owner/aging, /assets)`
- **Database Entities:** `rent_records, property_valuations, units`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Read-only aggregation.
- **Financial / Business Logic:** Uses `Asia/Karachi` current date for exact days overdue.
- **Security & Privacy Controls:** Protected by `reports.financial`.

## 5. Verification & Evidence
- **Screenshot:** ![Outstanding Aging & Asset Valuation](../02-PROJECT-SCREENSHOTS/25-aging-analysis/owner-assets-overview.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/rent-and-billing/05-rent-billing.webm)
- **Bugs Fixed:** Verified aging endpoint and Owner Assets screen.
- **Known Limitations:** None.
