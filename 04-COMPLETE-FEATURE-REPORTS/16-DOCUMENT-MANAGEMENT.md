# MRMS-F16: Private Document Vault

- **Feature ID:** MRMS-F16
- **Module:** Receipts & Documents
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Store documents privately outside public web root with authorized download endpoints.

## 2. Business Problem & Real-World Use Case
- **Problem:** Tenant agreements and ID scans must not be exposed publicly via static file hosting.
- **Use Case:** Uploading and retrieving signed lease scans per tenant/contract.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `Documents.tsx`
- **Backend Services/Endpoints:** `documents.ts`
- **Database Entities:** `documents`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** MIME type allowlist, file size limits, safe filename sanitization, path traversal guard.
- **Financial / Business Logic:** Associates documents with tenant, unit, or contract IDs.
- **Security & Privacy Controls:** Protected by JWT + path-traversal blocking (`verify-phase4-security.ts`).

## 5. Verification & Evidence
- **Screenshot:** ![Private Document Vault](../02-PROJECT-SCREENSHOTS/11-receipts-and-documents/documents-vault.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/receipts-and-whatsapp/07-receipts-whatsapp.webm)
- **Bugs Fixed:** Verified path-traversal protection in security suite.
- **Known Limitations:** None.
