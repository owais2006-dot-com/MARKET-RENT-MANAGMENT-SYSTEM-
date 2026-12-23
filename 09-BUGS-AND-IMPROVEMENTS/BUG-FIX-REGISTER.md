# Bug Fix Register

| Bug ID | Severity | Module | Root Cause | Fix & Regression Evidence |
|---|---|---|---|---|
| BUG-01 | High | Local AI | 40 schemas sent on CPU | Intent-based <=6 schema selection + single-pass synthesis (`verify-phase11-complete.ts`) |
| BUG-02 | High | AI Router | Missing general-knowledge pre-filter | `classifyIntentFast` (`phase9-router.test.ts`) |
| BUG-03 | Critical | AI State | Option label treated as tenant query | `PendingClarification` state machine (`verify-phase12-synthetic.ts`) |
| BUG-04 | Critical | AI Identity | Hardcoded tenant whitelist + stale context | Dynamic routing + `verifyTenantProfileOwnership` gate (`Test L`) |
| BUG-05 | High | Imports | Direct `wb.xlsx.load` without ZIP check | `assertSafeXlsxBuffer` (`xlsx-security.test.ts` 7/7 PASS) |
