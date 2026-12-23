# MRMS-F26: Notifications & Alert Deduplication

- **Feature ID:** MRMS-F26
- **Module:** Notifications & Follow-ups
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Deliver deduplicated notifications for overdue rent, missed promises, contract expiry, and backup status.

## 2. Business Problem & Real-World Use Case
- **Problem:** Repeated background checks can spam duplicate alerts.
- **Use Case:** Reviewing unread alerts in the Notifications Center.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `Notifications.tsx`
- **Backend Services/Endpoints:** `notifications.ts, scheduler.ts`
- **Database Entities:** `notifications`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Unique `dedupe_key` upsert logic.
- **Financial / Business Logic:** Tracks read/unread state and links directly to affected records.
- **Security & Privacy Controls:** Protected by `notifications.view`.

## 5. Verification & Evidence
- **Screenshot:** ![Notifications & Alert Deduplication](../02-PROJECT-SCREENSHOTS/16-notifications-and-followups/notifications-center.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/notifications-and-search/11-notifications-search.webm)
- **Bugs Fixed:** Verified alert deduplication in Scenario #16.
- **Known Limitations:** None.
