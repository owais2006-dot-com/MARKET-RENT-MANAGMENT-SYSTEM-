# MRMS-F14: PDF Receipts & Hammad Signature

- **Feature ID:** MRMS-F14
- **Module:** Receipts & Documents
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Generate A4, A5, and 58mm/80mm thermal PDF receipts embedding Hammad’s signature.

## 2. Business Problem & Real-World Use Case
- **Problem:** Tenants require official branded receipts with owner signature for every payment.
- **Use Case:** Downloading a signed A4 PDF receipt (`MR-YYYY-NNNNNN`) immediately after payment.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `Receipts.tsx, PaymentDetail.tsx, SignaturePad.tsx`
- **Backend Services/Endpoints:** `receiptPdf.ts, payments.ts`
- **Database Entities:** `payments, settings`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** PDFKit stream validation; PNG signature decoding with fallback to `hammad-signature.png`.
- **Financial / Business Logic:** Includes itemized unit allocations, prior balance, advance used/created, and balance after payment.
- **Security & Privacy Controls:** Authenticated download endpoint with `Cache-Control: no-store`.

## 5. Verification & Evidence
- **Screenshot:** ![PDF Receipts & Hammad Signature](../02-PROJECT-SCREENSHOTS/11-receipts-and-documents/receipts-list.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/receipts-and-whatsapp/07-receipts-whatsapp.webm)
- **Bugs Fixed:** Extracted transparent `hammad-signature.png` and wired into `receiptPdf.ts` (21,435-byte signed PDF verified).
- **Known Limitations:** None.
