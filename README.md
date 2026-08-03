# LeaveHub

**An end-to-end employee leave management system built on the Microsoft Power Platform.**

LeaveHub is a full leave-request-and-approval system designed for a ~70-person organization, built entirely on SharePoint, Power Automate, and Power Apps (Canvas, Responsive). It replaces manual, email-based leave tracking with a structured digital workflow covering submission, manager approval, HR approval, live leave-balance tracking, and team-wide visibility.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Data Model](#data-model)
- [Approval Workflow](#approval-workflow)
- [Application Screens](#application-screens)
- [Notable Engineering Challenges](#notable-engineering-challenges)
- [Lessons Learned](#lessons-learned)
- [Known Limitations / Roadmap](#known-limitations--roadmap)
- [Screenshots](#screenshots)
- [Author](#author)

---

## Overview

Most small-to-mid-size organizations manage leave requests through email chains, spreadsheets, or verbal approvals — processes that are hard to audit, easy to lose track of, and offer no visibility into team-wide availability. LeaveHub solves this with a single, self-contained system built entirely on tools already available in a standard Microsoft 365 tenant, requiring no external hosting or premium licensing.

The system supports four leave types (Annual, Sick, Casual, Maternity), a two-stage approval chain (Manager → HR), automatic leave-balance tracking, a searchable team calendar, and role-based dashboards for employees, managers, and HR administrators.

**Scale:** ~70 employees
**Approval model:** Every request is routed through both a Manager and HR, regardless of leave type
**Build philosophy:** No-code/low-code, built entirely on standard (non-premium) Power Platform connectors to keep licensing costs at zero

---

## Key Features

- 📝 **Self-service leave requests** — employees submit requests with automatic working-day calculation (excludes weekends and configured public holidays)
- ✅ **Two-stage approval chain** — Manager approval, followed by mandatory HR approval, with full audit trail (action dates, comments, approver identity)
- 📊 **Live leave balance tracking** — balances update automatically on final approval; auto-provisions a new balance record for an employee's first request of a given leave type/year
- 📅 **Team calendar view** — a grid view showing which team members are on approved leave, by day, color-coded by leave type
- 🔄 **Handover support** — requesters can designate a colleague and leave notes for coverage during their absence
- 👥 **Role-based access** — distinct views and permissions for Employees, Managers, and HR Administrators
- 📧 **Automated email notifications** — approval, rejection, and stage-transition emails sent automatically at each step
- 🏢 **HR administration tools** — manage employee records, leave types, public holidays, and final approvals from dedicated screens
- 📤 **Data export** — HR can export employee records for offline reporting

---

## Architecture

LeaveHub follows a classic three-layer Power Platform architecture:

```
┌─────────────────────────────────────────────┐
│              Power Apps (UI Layer)           │
│  Canvas app, Responsive layout, role-based   │
│  screens for Employee / Manager / HR views   │
└───────────────────┬───────────────────────────┘
                    │  Direct read/write (Patch)
                    ▼
┌─────────────────────────────────────────────┐
│         SharePoint Lists (Data Layer)        │
│  Employees · LeaveTypes · LeaveBalances ·    │
│  LeaveRequests · Holidays                    │
└───────────────────┬───────────────────────────┘
                    │  Triggers on item events
                    ▼
┌─────────────────────────────────────────────┐
│      Power Automate (Workflow Layer)         │
│  Status-change handlers for Manager/HR       │
│  decisions, balance updates, notifications   │
└─────────────────────────────────────────────┘
```

A key architectural decision was ensuring approval actions can be triggered from **either** the Power Apps UI **or** a decision made through email/Teams, with both paths converging on the same downstream logic (balance updates, notifications, status propagation) — avoiding duplicate or diverging business logic between channels.

---

## Tech Stack

| Layer | Technology |
|---|---|
| UI | Power Apps (Canvas, Responsive/Container-based layout) |
| Workflow / Automation | Power Automate (Cloud Flows) |
| Data storage | SharePoint Online Lists |
| Notifications | Office 365 Outlook connector |
| Licensing | Standard Microsoft 365 — no premium/Dataverse connectors required |

---



## Data Model

The system is backed by five SharePoint lists:

### `Employees`
Stores the employee directory, including manager relationships, department, join date (used for tenure-gated leave eligibility), and HR-flag for approver routing.

### `LeaveTypes`
Configurable leave categories (Annual, Sick, Casual, Maternity) with default annual entitlement and whether supporting documentation is required at submission.

### `LeaveBalances`
Per-employee, per-leave-type, per-year balance tracking. Automatically created on an employee's first approved request of a given type/year; incremented on every subsequent approval.

### `LeaveRequests`
The core transactional list — captures the request itself, both approval stages (Manager and HR) with independent status/comments/action-dates, computed working-day totals, optional handover details, and overall request status.

### `Holidays`
Organization-wide public holidays, excluded automatically from working-day calculations across the app.

> **Design note:** Balance deduction is deferred until *final* (HR) approval — a Manager approval alone does not touch the balance, since the request isn't complete until both approval stages clear.

---

## Approval Workflow

Every leave request follows the same path:

1. **Submission** — Employee submits a request via the app; working days are calculated client-side (excluding weekends/holidays) and validated against their current balance before submission is allowed.
2. **Manager Stage** — Routed to the employee's assigned manager.
   - **Approved →** proceeds to HR stage
   - **Rejected →** request closed, employee notified immediately
3. **HR Stage** — *Every* request reaches HR, regardless of leave type or whether supporting documentation was required — this was a deliberate policy decision, not a technical default.
   - **Approved →** leave balance is updated (or created, if this is the employee's first request of that type/year), employee notified
   - **Rejected →** request closed, employee notified
4. **Notification at every transition** — HTML-formatted emails are sent at each stage change, including any comments left by the approver.

**Dual-channel approval:** Approvals can be actioned either directly within the app (Manager/HR approval screens) or via traditional email/Teams notification — both paths write to the same underlying status fields, so downstream automation (balance updates, notifications) behaves identically regardless of which channel was used.

---

## Application Screens

| Screen | Audience | Purpose |
|---|---|---|
| Dashboard | All employees | Personal leave balances at a glance, pending request status, recent activity |
| New Request | All employees | Submit a leave request with live balance checking and working-day calculation |
| My Requests | All employees | View history and status of submitted requests |
| Team Calendar | Managers | Grid view of team-wide approved leave by day, color-coded by type |
| Team Approvals | Managers | Review and action pending requests from direct reports |
| HR Overview | HR | Org-wide metrics — pending approvals, monthly approvals, who's on leave today |
| HR — Employees | HR | Employee directory management |
| HR — Leave Types | HR | Configure leave categories and entitlements |
| HR — Holidays | HR | Manage the organization's public holiday calendar |
| HR — Final Approvals | HR | Action requests awaiting HR-stage decision |

---

## Notable Engineering Challenges

Building on the Power Platform surfaced a number of non-obvious constraints, each solved deliberately rather than worked around superficially:

- **Dual-channel approval convergence** — ensuring a request approved via Teams/email and one approved via the in-app button trigger identical downstream logic (balance updates, notifications), rather than maintaining two parallel, drifting implementations.
- **SharePoint internal field-name drift** — display names renamed after column creation don't update the underlying internal (schema) name, requiring careful verification of every field reference via the dynamic content picker rather than assumption.
- **Responsive-layout gallery scoping** — container-based (Responsive) galleries don't support classic `Parent.Parent`-style formula chaining reliably; resolved using explicit `With()`-scoped value capture instead of relying on the visual control hierarchy.
- **Tenure-gated eligibility** — Annual leave is only available to employees past their one-year anniversary; implemented via day-count comparison (not calendar-year comparison, which would misclassify employees who joined late in a calendar year) and enforced at the data-filtering level so ineligible options never render, rather than being shown and then blocked.
- **Working-day calculation** — a client-side formula computes leave duration by generating a date sequence and filtering out weekends and configured holidays, kept fully in Power Fx to avoid a round-trip to the workflow layer for something the UI needs live, on every date change.

---

## Lessons Learned

- **Prefer native error output over AI-based error explainers** inside low-code tools — repeated testing showed AI-generated error explanations inside the platform itself were frequently inaccurate, while the raw platform error output was reliably correct.
- **Test formulas incrementally**, one condition at a time, rather than building and debugging a complex filter/patch formula all at once — isolates the true source of a failure far faster.
- **Verify internal schema names directly, never assume from the display name** — renamed columns, typo'd internal names, and inconsistent Person-field access patterns were a recurring source of otherwise-mysterious failures throughout the build.
- **Blocking workflow actions and direct-database-write UI actions don't mix well** — any workflow step that "waits" for a specific external event has no visibility into changes made through a different channel; system design needs to account for this from the start rather than retrofitting it later.

## Known Limitations / Roadmap
 
- Attachment upload on leave requests (e.g. medical documentation) is not yet implemented — SharePoint's native Attachments field type has compatibility constraints with the current Canvas app controls that require a two-step patch pattern still to be finalized.
- Automated reminder notifications for requests pending longer than a set threshold are planned but not yet built.
- A formal cancellation/withdrawal flow for already-submitted requests is planned but not yet built.
- Data export currently produces a structured file suitable for internal use; a polished, presentation-ready export format is a future improvement.
These features will be worked on in upcoming updates.
 
*These features are planned for upcoming updates.*
 
---

## Screenshots

<img width="1358" height="763" alt="image" src="https://github.com/user-attachments/assets/f7cc89af-323e-4e1e-b284-92e1f0595253" />
<img width="875" height="720" alt="image" src="https://github.com/user-attachments/assets/48b6ec66-a55c-43e2-9a95-47415b466c67" />
<img width="891" height="720" alt="image" src="https://github.com/user-attachments/assets/da89f5c4-3f87-4273-a7bc-714e76ddc396" />
<img width="886" height="720" alt="image" src="https://github.com/user-attachments/assets/7e8bd101-4a5e-4e5e-abef-5f772576c37c" />
<img width="1279" height="720" alt="image" src="https://github.com/user-attachments/assets/fbdc6618-8a8a-42bb-b296-b61e0c916101" />
<img width="1023" height="720" alt="image" src="https://github.com/user-attachments/assets/236f1442-9114-49fb-a0db-4fdb3a1bfca5" />
<img width="902" height="720" alt="image" src="https://github.com/user-attachments/assets/1c3a3094-d937-4ac6-bd52-c04f93ae11b5" />

HR Views
<img width="1058" height="720" alt="image" src="https://github.com/user-attachments/assets/9c2668db-b7ea-428c-a002-773c04a8f2cb" />
<img width="1058" height="720" alt="image" src="https://github.com/user-attachments/assets/6a060b6a-7daa-4aa6-9db8-b9dff45ed58c" />
<img width="1058" height="720" alt="image" src="https://github.com/user-attachments/assets/fb010a6f-2449-46b2-a2d6-4318e0e434e9" />
<img width="1058" height="720" alt="image" src="https://github.com/user-attachments/assets/384da277-122c-4fcc-9030-5ec0fffa63b9" />
...etc.

Power Automate Flow

<img width="1920" height="947" alt="image" src="https://github.com/user-attachments/assets/29bb77ee-ed0f-4fd9-8c7d-f3c922d491e4" />

---

## Author

Built and maintained as an internal Power Platform project.
Feel free to reach out with questions about the architecture or implementation approach.
