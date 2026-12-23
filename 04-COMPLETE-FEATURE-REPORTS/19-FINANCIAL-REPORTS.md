# MRMS-F19: 15+ Financial & Operational Reports

- **Feature ID:** MRMS-F19
- **Module:** Reports & Analytics
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Deliver 15+ parameterized reports with live JSON preview and XLSX/PDF/CSV export.

## 2. Business Problem & Real-World Use Case
- **Problem:** Owners need audit-ready reports in Excel, PDF, and CSV formats.
- **Use Case:** Exporting monthly collection or defaulter aging reports to PDF/XLSX.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `Reports.tsx`
- **Backend Services/Endpoints:** `reports.ts (GET /api/reports/:key)`
- **Database Entities:** `All core financial tables`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Date range (`from <= to`), UUID `sectionId`, format enum (`json`, `csv`, `xlsx`, `pdf`).
- **Financial / Business Logic:** Uses canonical paisa totals with `TOTAL` summary rows.
- **Security & Privacy Controls:** Audit-logged exports (`REPORT_EXPORTED`) with `Cache-Control: no-store`.

## 5. Verification & Evidence
- **Screenshot:** ![15+ Financial & Operational Reports](../02-PROJECT-SCREENSHOTS/13-financial-reports/reports-center.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/financial-reports/09-financial-reports.webm)
- **Bugs Fixed:** Round-trip verified ExcelJS exports through `assertSafeXlsxBuffer`.
- **Known Limitations:** ExcelJS upstream transitive advisories mitigated by pre-parse validation.
