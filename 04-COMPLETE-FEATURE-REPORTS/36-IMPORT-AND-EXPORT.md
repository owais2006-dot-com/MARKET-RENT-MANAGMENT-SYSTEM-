# MRMS-F36: Hardened CSV & XLSX Import / Export

- **Feature ID:** MRMS-F36
- **Module:** Import & Export
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Support CSV and XLSX bulk imports with pre-parse ZIP Central Directory validation and dry-run previews.

## 2. Business Problem & Real-World Use Case
- **Problem:** Bulk onboarding via `.xlsx` spreadsheets exposes apps to Zip-Slip and ZIP bomb attacks.
- **Use Case:** Importing tenants, units, existing market data, or historical rent safely.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `Import.tsx`
- **Backend Services/Endpoints:** `imports.ts (`assertSafeXlsxBuffer`), reports.ts`
- **Database Entities:** `tenants, units, contracts, rent_records, payments`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** 5 MB Multer limit, max 5000 rows, `PK\x03\x04` signature, <=500 entries, <=50 MB uncompressed, no ZIP64/Zip-Slip/duplicates.
- **Financial / Business Logic:** Transactional import with row-level error reporting.
- **Security & Privacy Controls:** Mitigates `unzipper` `GHSA-2756-j7rr-9464` prior to `ExcelJS` parsing (`xlsx-security.test.ts` 7/7 pass).

## 5. Verification & Evidence
- **Screenshot:** ![Hardened CSV & XLSX Import / Export](../02-PROJECT-SCREENSHOTS/22-import-and-export/bulk-import.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/additional-workflows/15-additional-workflows.webm)
- **Bugs Fixed:** Hardened `assertSafeXlsxBuffer` against ZIP64 sentinels, duplicate entries, and >100x compression ratios.
- **Known Limitations:** Upstream `exceljs@4.4.0` advisories remain in `npm audit --omit=dev`.
