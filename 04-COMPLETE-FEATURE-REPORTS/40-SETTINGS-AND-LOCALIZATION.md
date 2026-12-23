# MRMS-F40: Settings, PKR & Asia/Karachi Localization

- **Feature ID:** MRMS-F40
- **Module:** Configuration
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Centralize market identity, PKR currency formatting, `Asia/Karachi` dates, receipt footer, and AI runtime mode.

## 2. Business Problem & Real-World Use Case
- **Problem:** Timezone drift and currency formatting errors break financial reporting.
- **Use Case:** Configuring receipt prefix, footer, and owner signature.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `Settings.tsx`
- **Backend Services/Endpoints:** `settings.ts`
- **Database Entities:** `settings`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Zod schema validation per setting key.
- **Financial / Business Logic:** Consistent `PKR` formatting and `Asia/Karachi` date helpers across backend/frontend.
- **Security & Privacy Controls:** Owner-only `settings.manage` + audit log.

## 5. Verification & Evidence
- **Screenshot:** ![Settings, PKR & Asia/Karachi Localization](../02-PROJECT-SCREENSHOTS/26-settings-and-configuration/settings-overview.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/additional-workflows/15-additional-workflows.webm)
- **Bugs Fixed:** Persisted Hammad signature into receipt settings.
- **Known Limitations:** None.
