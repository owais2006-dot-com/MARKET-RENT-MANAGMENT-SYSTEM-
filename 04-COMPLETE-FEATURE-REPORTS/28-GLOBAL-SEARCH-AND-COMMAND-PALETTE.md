# MRMS-F28: Global Search & Ctrl+K Command Palette

- **Feature ID:** MRMS-F28
- **Module:** Search & Navigation
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Provide instant cross-entity search (tenants, units, contracts, receipts) and `Ctrl+K` command palette.

## 2. Business Problem & Real-World Use Case
- **Problem:** Navigating deep menus slows down daily operations.
- **Use Case:** Pressing `Ctrl+K` to jump straight to any page or search `"Alpha"`.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `SearchPage.tsx, AppLayout.tsx`
- **Backend Services/Endpoints:** `search.ts (GET /api/search)`
- **Database Entities:** `tenants, units, contracts, payments, sections`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Query string trimming and safe parameterized `LIKE` queries.
- **Financial / Business Logic:** Groups results by entity type with direct navigation links.
- **Security & Privacy Controls:** Authenticated endpoint.

## 5. Verification & Evidence
- **Screenshot:** ![Global Search & Ctrl+K Command Palette](../02-PROJECT-SCREENSHOTS/17-global-search/command-palette-ctrl-k.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/notifications-and-search/11-notifications-search.webm)
- **Bugs Fixed:** Verified keyboard shortcut and global search results in E2E.
- **Known Limitations:** None.
