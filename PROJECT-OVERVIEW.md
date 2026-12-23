# MRMS — Project Overview

## Problem Statement
Commercial market and arcade owners managing dozens of shops, stalls, multi-unit tenants, partial payments, advance credits, security deposits, and recurring expenses often rely on error-prone spreadsheets or disconnected notebooks. Common real-world failures include:
- Counting generated rent bills or security deposits as collected cash income.
- Losing track of partial payments and unit-wise arrears for tenants renting multiple shops/stalls.
- Missing overdue follow-ups and payment promises.
- Sending private financial records to external cloud AI services.

## Solution: Market Rent Management System (MRMS)
MRMS is a **local-first, single-owner (`SUPER_ADMIN`)** commercial rental management and business intelligence platform built for **Hammad** using PKR currency and `Asia/Karachi` business dates.

### Key Capabilities
- **Portfolio & Tenancy:** Multi-market/section hierarchy, shops & stalls with unique unit codes, bulk unit generation, multi-unit tenant profiles, overlap-protected contracts, and unit transfers.
- **Paisa-Exact Financial Engine:** `BigInt` paisa arithmetic, idempotent monthly rent generation with configurable mid-month proration, FIFO/manual multi-unit payment allocation, segregated advance credits, segregated security deposits, auditable payment reversals (`VOID`), expenses, and live cashbook reconciliation.
- **Receipts & Reporting:** Branded A4 and 58mm/80mm thermal PDF receipts with Hammad's authorized signature, click-to-send WhatsApp summaries, and 15+ exportable reports (JSON, CSV, XLSX, PDF).
- **Local AI Business Advisor:** Powered by local **Ollama (`qwen2.5:3b` Q4_K_M)** with zero external AI API calls, 40 Zod-validated read-only MySQL tools, English/Roman Urdu/Urdu script understanding, multi-layer speed routing (`LEVEL_A`–`LEVEL_D`), persistent MySQL business memory, conversation state machine, and strict tenant identity verification.
- **Enterprise Security & Operations:** Argon2id password hashing, RFC 6238 TOTP MFA + one-time recovery codes, JWT + CSRF protection, hash-chained audit logs, AES-256-GCM encrypted backups with isolated schema restore drills, pre-parse XLSX Zip-Slip/ZIP-bomb validation, Recycle Bin, and Maintenance Center.
