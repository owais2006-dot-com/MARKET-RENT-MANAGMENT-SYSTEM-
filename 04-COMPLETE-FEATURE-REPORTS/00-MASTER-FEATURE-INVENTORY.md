# MRMS — Master Feature Inventory

Total Discovered & Documented Feature Areas: **41** (spanning **42** frontend pages, **53** routes, **30** backend modules, **199** API endpoints, **53** MySQL tables, and **40** AI tools).

| ID | Module | Feature | Page / API | Implemented | Verified | Report |
|---|---|---|---|---|---|---|
| MRMS-F01 | Dashboard | Dashboard & Executive Overview | `Dashboard.tsx, FollowupDashboardPanel.tsx` / `dashboard.ts (GET /api/dashboard)` | Yes | Yes | [Report](./01-DASHBOARD-AND-OVERVIEW.md) |
| MRMS-F02 | Markets & Sections | Market Management | `Markets.tsx` / `sections.ts (GET/POST /api/sections)` | Yes | Yes | [Report](./02-MARKET-MANAGEMENT.md) |
| MRMS-F03 | Markets & Sections | Section & Block Management | `Sections.tsx, SectionDetail.tsx` / `sections.ts (GET /api/sections/:id)` | Yes | Yes | [Report](./03-SECTION-AND-BLOCK-MANAGEMENT.md) |
| MRMS-F04 | Units | Shop, Stall & Unit Management | `Units.tsx, VacantUnits.tsx, UnitDetail.tsx` / `units.ts (GET/POST/PATCH /api/units)` | Yes | Yes | [Report](./04-SHOP-STALL-AND-UNIT-MANAGEMENT.md) |
| MRMS-F05 | Tenants | Tenant Management & Profiles | `Tenants.tsx, TenantDetail.tsx` / `tenants.ts (GET/POST/PATCH /api/tenants)` | Yes | Yes | [Report](./05-TENANT-MANAGEMENT.md) |
| MRMS-F06 | Tenants | Multi-Unit Tenant & Unit Grouping | `TenantDetail.tsx, UnitGroupsPanel.tsx` / `unitGroups.ts, tenants.ts` | Yes | Yes | [Report](./06-MULTI-UNIT-TENANT-MANAGEMENT.md) |
| MRMS-F07 | Contracts | Contract & Tenancy Lifecycle | `Contracts.tsx, ContractDetail.tsx` / `contracts.ts (GET/POST /api/contracts)` | Yes | Yes | [Report](./07-CONTRACT-MANAGEMENT.md) |
| MRMS-F08 | Rent & Billing | Idempotent Rent Generation & Billing | `Rent.tsx` / `rent.ts, rentHistory.ts, rentSql.ts` | Yes | Yes | [Report](./08-RENT-GENERATION-AND-BILLING.md) |
| MRMS-F09 | Payments | Payment Collection & Reversals | `Payments.tsx, PaymentDetail.tsx, PaymentModal.tsx` / `payments.ts (POST /api/payments, POST /api/payments/:id/void)` | Yes | Yes | [Report](./09-PAYMENT-COLLECTION.md) |
| MRMS-F10 | Payments | Payment Allocation Engine | `PaymentAllocation.tsx` / `payments.ts` | Yes | Yes | [Report](./10-PAYMENT-ALLOCATION-ENGINE.md) |
| MRMS-F11 | Rent & Billing | Partial Payments & Arrears Tracking | `OutstandingRent.tsx, Rent.tsx` / `rent.ts, payments.ts` | Yes | Yes | [Report](./11-PARTIAL-PAYMENTS-AND-ARREARS.md) |
| MRMS-F12 | Advance & Deposits | Advance Credit Ledger | `AdvanceCredits.tsx` / `advanceCredits.ts` | Yes | Yes | [Report](./12-ADVANCE-CREDIT-MANAGEMENT.md) |
| MRMS-F13 | Advance & Deposits | Security Deposit Management | `SecurityDeposits.tsx` / `securityDeposits.ts` | Yes | Yes | [Report](./13-SECURITY-DEPOSIT-MANAGEMENT.md) |
| MRMS-F14 | Receipts & Documents | PDF Receipts & Hammad Signature | `Receipts.tsx, PaymentDetail.tsx, SignaturePad.tsx` / `receiptPdf.ts, payments.ts` | Yes | Yes | [Report](./14-RECEIPTS-AND-PDF-GENERATION.md) |
| MRMS-F15 | Receipts & Documents | WhatsApp Click-to-Send Integration | `PaymentDetail.tsx, TenantDetail.tsx` / `owner.ts (POST /api/owner/reminders/send)` | Yes | Yes | [Report](./15-WHATSAPP-INTEGRATION.md) |
| MRMS-F16 | Receipts & Documents | Private Document Vault | `Documents.tsx` / `documents.ts` | Yes | Yes | [Report](./16-DOCUMENT-MANAGEMENT.md) |
| MRMS-F17 | Expenses & Cashbook | Expense Management | `Expenses.tsx` / `expenses.ts` | Yes | Yes | [Report](./17-EXPENSE-MANAGEMENT.md) |
| MRMS-F18 | Expenses & Cashbook | Cashbook & Cash-Flow Ledger | `Cashbook.tsx` / `reconciliation.ts, intelligence.service.ts` | Yes | Yes | [Report](./18-CASHBOOK-AND-CASH-FLOW.md) |
| MRMS-F19 | Reports & Analytics | 15+ Financial & Operational Reports | `Reports.tsx` / `reports.ts (GET /api/reports/:key)` | Yes | Yes | [Report](./19-FINANCIAL-REPORTS.md) |
| MRMS-F20 | Reports & Analytics | Cross-Ledger Financial Reconciliation | `OwnerFinancialProfile.tsx` / `reconciliation.ts, intelligence.service.ts (`runFinancialReconciliation`)` | Yes | Yes | [Report](./20-FINANCIAL-RECONCILIATION.md) |
| MRMS-F21 | Reports & Analytics | Business Analytics & Trend Charts | `Analytics.tsx` / `dashboard.ts, owner.ts` | Yes | Yes | [Report](./21-BUSINESS-ANALYTICS.md) |
| MRMS-F22 | Local AI | Local AI Business Advisor (Ollama) | `OwnerAssistantModal.tsx` / `ollama.service.ts, aiOrchestrator.service.ts, aiSystemPrompt.ts` | Yes | Yes | [Report](./22-LOCAL-AI-BUSINESS-ADVISOR.md) |
| MRMS-F23 | Local AI | AI Intent Router & Multilingual NLU | `OwnerAssistantModal.tsx` / `aiRouter.service.ts, aiNlu.service.ts` | Yes | Yes | [Report](./23-AI-INTENT-AND-NLU.md) |
| MRMS-F24 | Local AI | 40 Zod-Validated Read-Only AI Tools | `OwnerAssistantModal.tsx` / `aiTools.registry.ts (`ToolExecutor`)` | Yes | Yes | [Report](./24-AI-TOOLS-AND-DATA-ACCESS.md) |
| MRMS-F25 | Local AI | AI Conversation State & Persistent Memory | `OwnerAssistantModal.tsx (Memory & History tabs)` / `aiMemory.service.ts, aiOrchestrator.service.ts` | Yes | Yes | [Report](./25-AI-MEMORY-AND-CONTEXT.md) |
| MRMS-F26 | Notifications & Follow-ups | Notifications & Alert Deduplication | `Notifications.tsx` / `notifications.ts, scheduler.ts` | Yes | Yes | [Report](./26-NOTIFICATIONS-AND-REMINDERS.md) |
| MRMS-F27 | Notifications & Follow-ups | Smart Tenant Follow-Up & Visit Manager | `FollowupDashboardPanel.tsx, TenantDetail.tsx` / `followups/` | Yes | Yes | [Report](./27-FOLLOWUP-MANAGEMENT.md) |
| MRMS-F28 | Search & Navigation | Global Search & Ctrl+K Command Palette | `SearchPage.tsx, AppLayout.tsx` / `search.ts (GET /api/search)` | Yes | Yes | [Report](./28-GLOBAL-SEARCH-AND-COMMAND-PALETTE.md) |
| MRMS-F29 | Security & Auth | Single-Owner Authentication & Session Control | `Login.tsx, PasswordRecovery.tsx, Profile.tsx` / `auth.routes.ts, auth.service.ts, authenticate.ts` | Yes | Yes | [Report](./29-OWNER-AUTHENTICATION.md) |
| MRMS-F30 | Security & Auth | RFC 6238 TOTP MFA & Recovery Codes | `Profile.tsx` / `security/ (MFA endpoints)` | Yes | Yes | [Report](./30-MFA-AND-RECOVERY.md) |
| MRMS-F31 | Security & Auth | Live Security Posture & Diagnostics | `SecurityDashboard.tsx` / `security/` | Yes | Yes | [Report](./31-SECURITY-POSTURE-AND-DIAGNOSTICS.md) |
| MRMS-F32 | Security & Auth | Tamper-Evident Hash-Chained Audit Logs | `AuditLogs.tsx` / `audit.service.ts (GET /api/audit-logs/verify)` | Yes | Yes | [Report](./32-AUDIT-LOGS-AND-INTEGRITY.md) |
| MRMS-F33 | Operations & Backup | AES-256-GCM Encrypted Backups & Restore Drills | `Backups.tsx` / `backups.service.ts, scheduler.ts` | Yes | Yes | [Report](./33-BACKUP-AND-RESTORE.md) |
| MRMS-F34 | Operations & Backup | Maintenance Center & Safe Storage Cleanup | `MaintenanceCenter.tsx` / `maintenanceCenter/` | Yes | Yes | [Report](./34-MAINTENANCE-AND-STORAGE.md) |
| MRMS-F35 | Operations & Backup | Database Health & Readiness Monitoring | `MaintenanceCenter.tsx` / `app.ts (GET /api/health), maintenanceCenter/` | Yes | Yes | [Report](./35-DATABASE-HEALTH.md) |
| MRMS-F36 | Import & Export | Hardened CSV & XLSX Import / Export | `Import.tsx` / `imports.ts (`assertSafeXlsxBuffer`), reports.ts` | Yes | Yes | [Report](./36-IMPORT-AND-EXPORT.md) |
| MRMS-F37 | Operations & Backup | Soft Delete & Recycle Bin | `RecycleBin.tsx` / `recycle.ts` | Yes | Yes | [Report](./37-RECYCLE-BIN-AND-RECORD-LIFECYCLE.md) |
| MRMS-F38 | Risk & BI | Business Risk Radar & What-If Simulator | `OwnerFinancialProfile.tsx, OwnerAssistantModal.tsx` / `intelligence.service.ts (`getBusinessRiskRadar`), owner.ts (POST /api/owner/simulate)` | Yes | Yes | [Report](./38-BUSINESS-RISK-RADAR.md) |
| MRMS-F39 | Risk & BI | Outstanding Aging & Asset Valuation | `OwnerAssets.tsx, OutstandingRent.tsx` / `intelligence.service.ts (`getOutstandingAging`), owner.ts (GET /api/owner/aging, /assets)` | Yes | Yes | [Report](./39-OUTSTANDING-AGING-ANALYSIS.md) |
| MRMS-F40 | Configuration | Settings, PKR & Asia/Karachi Localization | `Settings.tsx` / `settings.ts` | Yes | Yes | [Report](./40-SETTINGS-AND-LOCALIZATION.md) |
| MRMS-F41 | Additional Modules | Additional Discovered Features (Inspections, Unit Maintenance, Installments, Help & OpenAPI) | `Inspections.tsx, Maintenance.tsx, Help.tsx, OwnerAssets.tsx` / `installments/, maintenance/, recovery/, app.ts (/api/openapi.json)` | Yes | Yes | [Report](./ADDITIONAL-DISCOVERED-FEATURES.md) |
