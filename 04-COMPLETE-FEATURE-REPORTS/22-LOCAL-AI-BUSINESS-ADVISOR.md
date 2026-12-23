# MRMS-F22: Local AI Business Advisor (Ollama)

- **Feature ID:** MRMS-F22
- **Module:** Local AI
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Run a 100% local AI Business Advisor via Ollama (`qwen2.5:3b`) at `127.0.0.1:11434`.

## 2. Business Problem & Real-World Use Case
- **Problem:** Cloud AI APIs risk exposing private tenant and financial data and fail offline.
- **Use Case:** Asking natural-language questions, getting tenant plans, or general knowledge explanations offline.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `OwnerAssistantModal.tsx`
- **Backend Services/Endpoints:** `ollama.service.ts, aiOrchestrator.service.ts, aiSystemPrompt.ts`
- **Database Entities:** `ai_conversations, ai_messages, ai_memories`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Localhost-only URL assertion (`127.0.0.1`/`localhost`), 45s–95s bounded deadlines.
- **Financial / Business Logic:** Multi-layer speed routing (`LEVEL_A`–`LEVEL_D`) + truthful `providerBadge` attribution.
- **Security & Privacy Controls:** `AI_EXTERNAL_DATA_SHARING=false`, `AI_CLOUD_FALLBACK=false`.

## 5. Verification & Evidence
- **Screenshot:** ![Local AI Business Advisor (Ollama)](../02-PROJECT-SCREENSHOTS/15-ai-business-advisor/ai-advisor-chat.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/ai-business-advisor/10-ai-business-advisor.webm)
- **Bugs Fixed:** Fixed 45s tool-bloat timeout via intent-based 5–6 tool selection and single-pass synthesis.
- **Known Limitations:** CPU-only `qwen2.5:3b` takes 3.3–17.8s for general knowledge and 11–43s for multi-tool synthesis.
