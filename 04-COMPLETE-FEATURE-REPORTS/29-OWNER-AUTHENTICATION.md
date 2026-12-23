# MRMS-F29: Single-Owner Authentication & Session Control

- **Feature ID:** MRMS-F29
- **Module:** Security & Auth
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Enforce Hammad-only `SUPER_ADMIN` authentication with Argon2id, JWT, rate limiting, and session revocation.

## 2. Business Problem & Real-World Use Case
- **Problem:** Multi-user role pages or public signup would violate MRMS’s strict single-owner model.
- **Use Case:** Secure login from laptop or mobile with ability to revoke active sessions.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `Login.tsx, PasswordRecovery.tsx, Profile.tsx`
- **Backend Services/Endpoints:** `auth.routes.ts, auth.service.ts, authenticate.ts`
- **Database Entities:** `users, user_sessions, roles`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Argon2id password verification, brute-force lockout, CSRF `x-requested-with` header.
- **Financial / Business Logic:** Zero public signup, zero staff/manager/accountant roles.
- **Security & Privacy Controls:** Verified in Scenarios #1–#2 and `verify-phase4-security.ts`.

## 5. Verification & Evidence
- **Screenshot:** ![Single-Owner Authentication & Session Control](../02-PROJECT-SCREENSHOTS/18-security-and-mfa/login-screen.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/security-and-authentication/12-security-auth.webm)
- **Bugs Fixed:** Verified unauthenticated `401`, invalid JWT rejection, and CSRF enforcement.
- **Known Limitations:** None.
