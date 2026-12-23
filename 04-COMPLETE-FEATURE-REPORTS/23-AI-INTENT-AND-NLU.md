# MRMS-F23: AI Intent Router & Multilingual NLU

- **Feature ID:** MRMS-F23
- **Module:** Local AI
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Classify English, Roman Urdu, Urdu script, typos, and multi-intent queries accurately before DB calls.

## 2. Business Problem & Real-World Use Case
- **Problem:** Keyword-only matchers previously turned greetings and educational questions into tenant searches.
- **Use Case:** Understanding `"uzair ka stole btao"`, `"data science kia ha"`, and `"complete plan bna do. hi uzair..."`.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `OwnerAssistantModal.tsx`
- **Backend Services/Endpoints:** `aiRouter.service.ts, aiNlu.service.ts`
- **Database Entities:** `tenants, sections (read-only fuzzy match)`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Confidence-scored categories + multi-intent splitter.
- **Financial / Business Logic:** Separates `GENERAL_CONVERSATION`, `GENERAL_KNOWLEDGE`, `CLARIFICATION_REQUIRED`, and BI workflows.
- **Security & Privacy Controls:** Blocks direct SQL/mutation attempts before routing.

## 5. Verification & Evidence
- **Screenshot:** ![AI Intent Router & Multilingual NLU](../02-PROJECT-SCREENSHOTS/15-ai-business-advisor/ai-advisor-chat.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/ai-business-advisor/10-ai-business-advisor.webm)
- **Bugs Fixed:** Fixed 306-query Phase 3 benchmark + 240-query Phase 2 benchmark + 18-query Phase 9 router tests.
- **Known Limitations:** None.
