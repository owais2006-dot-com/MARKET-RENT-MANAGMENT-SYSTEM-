# MRMS — Verified Project Facts & Evidence Baseline

Every metric in this showcase is directly verified against the live repository and isolated `mrms_test` / read-only `mrms` checks:

| Dimension | Verified Count / Value | Source |
|---|---:|---|
| Frontend Pages | 42 TSX pages | `frontend/src/pages/*.tsx` |
| Frontend Routes | 53 declared routes | `frontend/src/App.tsx` |
| Backend Modules | 30 modules | `backend/src/modules/` |
| Backend API Endpoints | 199 route handlers | `backend/src/modules/**/*.ts` |
| MySQL Tables | 53 tables (`mrms` & `mrms_test`) | `SHOW TABLES` |
| AI Business Tools | 40 Zod-validated read-only tools | `aiTools.registry.ts` |
| Local AI Model | `qwen2.5:3b` (`Q4_K_M`, 1.9 GB) via Ollama `0.34.2` | `ollama list` |
| Unit Test Suite | 17 files, 89/89 tests PASS | `npm run test:unit` |
| MySQL Integration Suite | 16/16 live scenarios PASS (`mrms_test`) | `verify-40-scenarios-mysql.ts` |
| Chrome E2E Suite | 61/61 live browser checks PASS (`0` pageErrors, `0` 5xx) | `e2e-phase4-complete.ts` |
| Phase 12–16 AI Continuity Suite | 10/10 synthetic zero-hallucination tests PASS | `verify-phase12-synthetic.ts` |
| Backup & Isolated Restore Drill | AES-256-GCM verified + 37 tables restored cleanly | `verify-ultimate-mfa-backup.ts` |
| Production Reconciliation (`mrms`) | `VERIFIED` (`0` discrepancies, read-only) | `verify-phase7-prod-readonly.ts` |
