# MRMS-F25: AI Conversation State & Persistent Memory

- **Feature ID:** MRMS-F25
- **Module:** Local AI
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Maintain 3 isolated layers: conversation working state, persistent MySQL business memory, and live MySQL truth.

## 2. Business Problem & Real-World Use Case
- **Problem:** AI previously lost tenant context on follow-ups (`"uski"`, `"payment schedule"`) or leaked old tenants.
- **Use Case:** Pending clarification (`"complete plan"` -> `"Payment Schedule"`) and persistent memory survival across restarts.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `OwnerAssistantModal.tsx (Memory & History tabs)`
- **Backend Services/Endpoints:** `aiMemory.service.ts, aiOrchestrator.service.ts`
- **Database Entities:** `ai_conversations, ai_messages, ai_memories`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** 15-minute expiry on `pendingClarification`; strict tenant-switch invalidation.
- **Financial / Business Logic:** Live financial figures always come from MySQL, never from stale memory.
- **Security & Privacy Controls:** Owner-scoped CRUD + audit logging for memory edits/deletions.

## 5. Verification & Evidence
- **Screenshot:** ![AI Conversation State & Persistent Memory](../02-PROJECT-SCREENSHOTS/15-ai-business-advisor/ai-memory-tab.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/ai-business-advisor/10-ai-business-advisor.webm)
- **Bugs Fixed:** Fixed cross-tenant leakage on nonexistent tenants (`Abdul Ahad`) and option concatenation (`shan bhai schedule`).
- **Known Limitations:** None.
