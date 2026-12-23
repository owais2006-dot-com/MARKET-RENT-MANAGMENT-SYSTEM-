# MRMS-F21: Business Analytics & Trend Charts

- **Feature ID:** MRMS-F21
- **Module:** Reports & Analytics
- **Status:** **IMPLEMENTED AND VERIFIED**

## 1. Introduction & Objective
Visualize collection vs expense trends, market performance, and occupancy using Recharts.

## 2. Business Problem & Real-World Use Case
- **Problem:** Raw tables hide multi-month collection trends and market occupancy patterns.
- **Use Case:** Comparing monthly performance across Crescent Plaza, Horizon Arcade, and Metro Galleria.

## 3. Architecture & Technical Mapping
- **Frontend Pages/Components:** `Analytics.tsx`
- **Backend Services/Endpoints:** `dashboard.ts, owner.ts`
- **Database Entities:** `payments, expenses, sections, units`

## 4. Workflow, Validation & Business Logic
- **Validation Rules:** Period & year validation.
- **Financial / Business Logic:** Trailing multi-month aggregation and growth percentages.
- **Security & Privacy Controls:** Protected by `dashboard.view`.

## 5. Verification & Evidence
- **Screenshot:** ![Business Analytics & Trend Charts](../02-PROJECT-SCREENSHOTS/14-analytics-and-insights/analytics-dashboard.png)
- **Related Demo Video:** [View Recording](../03-DEMO-VIDEOS/dashboard-and-analytics/02-dashboard-analytics.webm)
- **Bugs Fixed:** Fixed historical forecast backtesting unit test.
- **Known Limitations:** None.
