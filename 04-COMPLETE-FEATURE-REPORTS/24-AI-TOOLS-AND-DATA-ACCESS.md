# MRMS-F24: 40 Zod-Validated Read-Only AI Tools

- **Feature ID:** MRMS-F24
- **Module:** Local AI
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Expose 40 typed, read-only MySQL tools with Zod schema validation, timeouts, and deduplication.

## 2. Business Problem & Real-World Use Case
- **Problem:** Allowing an LLM to write raw SQL risks SQL injection and financial corruption.
- **Use Case:** AI calls `get_recovery_priority_list` or `get_market_intelligence` safely.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `OwnerAssistantModal.tsx`
- **Backend Services/Endpoints:** `aiTools.registry.ts (`ToolExecutor`)`
- **Database Entities:** `All read-only reporting views/tables`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Zod schema parsing per tool, 8s per-tool timeout, `calledKeys` deduplication.
- **Financial / Business Logic:** Intent-based subsetting (<= 6 schemas) + `discover_tools` progressive discovery.
- **Security & Privacy Controls:** Strict read-only queries; zero unrestricted SQL.

## 5. Verification & Evidence
- **Screenshot:** ![40 Zod-Validated Read-Only AI Tools](../02-PROJECT-SCREENSHOTS/15-ai-business-advisor/ai-advisor-chat.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/ai-business-advisor/10-ai-business-advisor.webm)
- **Bugs Fixed:** Added `verificationEnvelope` and `verifyTenantProfileOwnership` gate.
- **Known Limitations:** None.
