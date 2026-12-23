# Building a Local-First, AI-Powered Market Rent Management System (MRMS)

Managing multiple commercial markets, dozens of shops/stalls, multi-unit tenants, partial rent payments, advance credits, and security deposits in spreadsheets quickly leads to reconciliation errors and missed follow-ups.

To solve this, I engineered **MRMS (Market Rent Management System)** — a full-stack, local-first property management and financial intelligence platform built with **React 19, TypeScript, Express, MySQL 8, and a 100% offline Local AI Business Advisor powered by Ollama (`qwen2.5:3b`)**.

### What MRMS Solves & Delivers
- **Financial Integrity First:** Exact `BigInt` paisa arithmetic prevents floating-point drift. Generated rent bills, security deposits, and advance credits are strictly segregated so unpaid bills or deposits are never miscounted as cash income.
- **Multi-Unit Tenancy & Smart Allocation:** Tenants renting multiple shops/stalls have unit-level ledgers alongside unified tenant summaries, supporting FIFO/manual payment allocation, partial payments, and auditable reversals.
- **Professional Receipts & Reporting:** Generates branded A4 & thermal PDF receipts with authorized owner signature, click-to-send WhatsApp summaries, and 15+ exportable reports (PDF, XLSX, CSV, JSON).
- **Zero-Cloud Local AI Business Advisor:** Runs entirely on localhost (`127.0.0.1:11434`) with 40 Zod-validated read-only MySQL tools, supporting English, Roman Urdu, and Urdu script with persistent business memory, conversation state continuity, and strict tenant-identity verification.
- **Security & Disaster Recovery:** Single-owner (`SUPER_ADMIN`) access with Argon2id hashing, RFC 6238 TOTP MFA + recovery codes, CSRF & SQLi protection, hash-chained audit logs, pre-parse XLSX Zip-Slip/ZIP-bomb validation, and AES-256-GCM encrypted backups verified through isolated schema restore drills.

### Verified Engineering Metrics
- **42** frontend pages · **53** routes · **199** backend API endpoints · **53** MySQL tables · **40** AI tools
- **89/89** backend unit tests · **16/16** isolated MySQL integration scenarios · **61/61** headless Chrome E2E checks · **0** ledger discrepancies

All demo media in this showcase uses synthetic records in an isolated test environment — zero production data or source code is exposed.

#SoftwareEngineering #FullStackDevelopment #TypeScript #React #NodeJS #MySQL #LocalAI #Ollama #FinTech #CyberSecurity #BSCS #Portfolio
