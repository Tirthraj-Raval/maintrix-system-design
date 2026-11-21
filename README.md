<div align="center">

# Maintrix

### Maintenance Management System for Manufacturing Plants

Maintrix digitises the full breakdown-maintenance cycle of a factory, from the moment a machine fails<br/>
on the shop floor to the final, tamper-proof sign-off by maintenance management.

<br/>

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express_5-000000?style=for-the-badge&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

</div>

<br/>

> [!NOTE]
> The Maintrix source code is private. This repository documents the system: the problem it addresses, how it works, how it is designed and the technologies behind it. A guided code walkthrough or a live demonstration is available on request.

<br/>

## Contents

1. [Overview](#1-overview)
2. [Background: Maintenance on the Factory Floor](#2-background-maintenance-on-the-factory-floor)
3. [The Maintrix Approach](#3-the-maintrix-approach)
4. [A Breakdown, Start to Finish](#4-a-breakdown-start-to-finish)
5. [Roles and Workspaces](#5-roles-and-workspaces)
6. [System Architecture](#6-system-architecture)
7. [Maintenance Workflow Engine](#7-maintenance-workflow-engine)
8. [Database Design](#8-database-design)
9. [Security and Access Control](#9-security-and-access-control)
10. [Shift and Workforce Planning](#10-shift-and-workforce-planning)
11. [Notifications](#11-notifications)
12. [Analytics and Reporting](#12-analytics-and-reporting)
13. [Plant Setup and Administration](#13-plant-setup-and-administration)
14. [Engineering Challenges and Solutions](#14-engineering-challenges-and-solutions)
15. [Technology Stack](#15-technology-stack)
16. [Development Practices](#16-development-practices)
17. [System Footprint](#17-system-footprint)
18. [Glossary](#18-glossary)
19. [Roadmap](#19-roadmap)

<br/>

---

## 1. Overview

Maintrix is a full-stack maintenance management system for manufacturing plants that still run their maintenance department on paper registers, spreadsheets and messaging groups.

It models a plant the way it is actually organised (units, divided into departments, which contain machines) and the people who keep it running: machine operators, technicians, supervisors, maintenance administrators, the maintenance head and a system administrator. When a machine breaks down, the fault is recorded immediately and routed to a technician who has the right skill and is on duty. It is tracked through repair and handover, confirmed by the operator who reported it, and finally verified by maintenance management. Once verified, the record is locked and preserved as an immutable snapshot that nobody can change.

Because every step is captured as it happens, with the person, the time and the shift attached, the plant gets things it never had on paper: accurate downtime, a complete repair history for every machine, live dashboards for supervisors and management, and reports that are ready for an audit without anyone re-typing a single entry.

| | |
|---|---|
| **Domain** | Industrial maintenance (breakdown maintenance in manufacturing plants) |
| **Type** | Full-stack web application: single-page client, REST API, relational database |
| **Users** | Six roles, from shop-floor operators to plant administration |
| **Architecture** | Three-tier system with a modular monolith backend and database-enforced business rules |
| **Core cycle** | Report → Assign → Repair → Hand over → Operator confirmation → Verification → Lock |
| **Highlights** | Skill- and shift-aware assignment, multi-skill repairs, reopen chains, rotating shift rosters, notifications, analytics, PDF memos and CSV exports, bulk onboarding |
| **Languages** | TypeScript (frontend and backend), SQL and PL/pgSQL (database) |
| **Status** | Functionally complete. Source code private |

<br/>

---

## 2. Background: Maintenance on the Factory Floor

In a typical plant without a digital system, a breakdown goes like this. The operator notices the machine has stopped, writes an entry in the maintenance register (often much later), and calls or messages someone. The job is posted in a WhatsApp group and picked up by whoever replies first. After the repair, the technician fills in a handwritten memo. At the end of the week or month, someone sits down and re-types the register and the memos into an Excel sheet so management can see a summary.

Every step of that chain loses information. Times are estimated after the fact, so downtime figures are guesses. Machine numbers get copied wrong. Pages go missing. Nobody can say for certain who took a job, or when. A supervisor who wants to know what is happening in their department has to walk the floor and ask. And because entries can be rewritten at any time, the records cannot be trusted for accountability or for planning.

The deeper cost is that the plant never builds a usable history. Without clean data, nobody can see that the same machine has failed four times this month, that one shift has far slower response times, or that a single trade is overloaded. Preventive maintenance needs exactly this kind of information, so it never gets planned.

| Area | How it works today | What goes wrong |
|---|---|---|
| Record keeping | Paper registers and handwritten memos | Records are lost, damaged, unreadable or incomplete |
| Data accuracy | Time, shift and machine details written by hand, often late | Wrong timestamps, wrong machine numbers, unreliable downtime |
| Data entry | Every ticket re-typed into Excel | Hours of duplicate work and a second chance for errors |
| Job assignment | Faults posted in WhatsApp groups | No clear owner, messages get buried, no record of who took the job |
| Visibility | No live view for supervisors or management | Status is only known by walking to the shop floor |
| Accountability | Entries can be edited or rewritten later | Downtime and responsibility can be changed after the event |
| Decision making | No structured history | Repeat failures go unnoticed, so preventive maintenance cannot be planned |

<br/>

---

## 3. The Maintrix Approach

Maintrix replaces the chain of paper, chat messages and spreadsheets with a single system of record. Everyone involved in a breakdown works on the same live data, each from a workspace designed for their role.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/01-paper-to-platform-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/diagrams/01-paper-to-platform-light.svg">
  <img alt="From paper-based process to Maintrix" src="assets/diagrams/01-paper-to-platform-light.svg">
</picture>
</div>

The design follows six goals:

1. **Capture every breakdown when it happens.** The operator reports it from their own workspace, with a photo. The system, not a person, records the time, shift and location.
2. **Give every job one clear owner.** Faults reach technicians who have the matching skill and are on duty, and every assignment is recorded along with who made it.
3. **Stop calculating by hand.** Shift, downtime and status are worked out from events, so there is nothing to estimate and nothing to get wrong.
4. **Show supervisors and management what is happening** in their area without anyone having to be on the floor.
5. **Make verified history impossible to alter.** A verified fault is locked and copied into a snapshot that the database itself protects.
6. **Turn history into decisions.** Structured records feed analytics on failures, response times, workload and repeat breakdowns.

| Problem | How Maintrix handles it |
|---|---|
| Lost or unreadable records | Every fault lives in one database, with a photo attached at the time of reporting |
| Estimated times and downtime | Report time and shift are captured automatically. Downtime is calculated from report to handover |
| Repetitive Excel entry | Data is structured from the start and exports as CSV or printable PDF memos |
| Unclear job ownership | Skill-matched self-assignment or maintenance assignment, with full assignment history |
| No live visibility | Role-specific dashboards, KPIs and notifications that refresh automatically |
| Records changed after the event | Verified faults are locked and snapshotted, and the database rejects any change |
| No basis for preventive planning | Analytics on top failing machines, repeat failures, MTTR and technician workload |

<br/>

---

## 4. A Breakdown, Start to Finish

The clearest way to understand Maintrix is to follow a single breakdown through the system.

**02:40, night shift.** A motor on an extrusion line trips. The operator opens the app on the floor, picks the machine (operators can be responsible for several), chooses the fault category and describes the problem in plain words: *"motor tripping, burning smell near the panel"*. They attach a photo and submit. Maintrix stamps the report time and the shift (Shift 3), and records the unit and department automatically.

**Shortly after**, the electrical technicians on the night shift see the fault in their pool of available jobs. The supervisor of that department and the maintenance team are notified too. One technician picks it up. The system confirms the technician's skill matches the fault and that the fault is still open, and the status changes to *In Progress* on its own.

**During the repair**, the technician finds that the motor coupling has also worn through, which is mechanical work. They flag that a mechanical skill is needed as well. A fitter is notified, takes the mechanical part of the job, and both technicians record their observations, corrective actions and spares used. Each also records whether the machine is in good condition and has been cleared for use.

**When both parts are done**, the system marks the fault as completed and calculates the downtime from report to handover. Nobody types it in. The operator is asked to confirm the repair.

**In the morning**, the operator confirms the line is running properly. A maintenance admin reviews the record and verifies it. At that moment the database locks the fault and writes a permanent snapshot. From now on the record can be read, printed as a breakdown memo or exported, but never changed.

**If the repair had failed**, the operator would have rejected it with a reason. Maintenance would then reopen the fault as a new attempt linked to the original, so the history shows honestly that the first repair did not hold.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/02-end-to-end-flow-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/diagrams/02-end-to-end-flow-light.svg">
  <img alt="End-to-end maintenance workflow" src="assets/diagrams/02-end-to-end-flow-light.svg">
</picture>
</div>

<br/>

---

## 5. Roles and Workspaces

Maintrix is built around the real structure of a plant. Each role works on a defined part of it and has a workspace designed around its daily work.

| Role | Scope | Responsibility |
|---|---|---|
| **Operator** | Assigned machines (one marked as primary) | Reports breakdowns, follows progress, confirms or rejects repairs |
| **Technician** | Own skills, within their unit and shift | Picks up matching faults, records the repair, hands the machine back |
| **Supervisor** | Assigned departments | Oversees the department, reports faults for operators, manages shift and operator cover |
| **Maintenance Admin** | Entire plant | Assigns technicians, manages required skills, verifies and reopens faults, analytics and reports |
| **Maintenance Head** | Entire plant | Same authority as Maintenance Admin, acting as the senior maintenance authority |
| **System Admin** | Platform configuration | Users and profiles, plant structure, skills, shift patterns, bulk onboarding |

### What each role works with

**Operator.** A personal list of the operator's fault reports, filtered by status, with a dedicated view of repairs waiting for their confirmation. Raising a fault takes three choices: machine, category and description, plus an optional photo. A report can be corrected or withdrawn within a short grace window, as long as no technician has taken it. When a repair is finished, the operator accepts it or rejects it with a reason.

**Technician.** Three views: available faults that match the technician's skills, their active jobs, and their completed work. On a multi-skill fault, the technician chooses which of their skills they are taking on. The workspace knows the technician's roster: outside their shift hours, or on a day off, it explains why work cannot be opened instead of letting them start it. The job screen collects observations, corrective actions, spares used, machine condition and clearance, and the repair and handover times.

**Supervisor.** A department view with fault counts, status filters and the department's team members. A guided three-step form lets the supervisor raise a fault on behalf of an operator (choose the operator, the fault type, then describe the problem), with the operator's current shift status shown while choosing. Supervisors also manage shift overrides and see department-level analytics.

**Maintenance Admin and Head.** A plant-wide dashboard with headline counts (total, open, in progress, completed, verified, unassigned), status filters, search by fault, description or machine, and filtering by fault age. The verification queue collects everything that needs a decision: completed repairs, operator-confirmed repairs and operator rejections. The fault detail screen brings together assignment (including several technicians at once), required skills, a refined problem statement, category correction, the full chain of attempts, verification and reopening. Analytics, reports and shift overrides each have their own screens.

**System Admin.** A single console with four areas: users and role profiles, plant structure (units, departments, machines), shift scheduling with a visual pattern builder, and CSV bulk onboarding.

Every role has a notification centre, a profile page, and light and dark themes.

### Permission matrix

| Capability | Operator | Technician | Supervisor | Maint. Admin / Head | System Admin |
|---|:---:|:---:|:---:|:---:|:---:|
| Report a fault | ● | | ● | | |
| Edit or withdraw own report (grace window, before assignment) | ● | | | | |
| Self-assign a skill-matched fault | | ● | | | |
| Assign or unassign technicians | | | | ● | |
| Request or add a required skill | | ● | | ● | |
| Record repair details and handover | | ● | | | |
| Refine the problem statement or correct the category | | ● | | ● | |
| Confirm or reject a completed repair | ● | | | | |
| Final verification | | | | ● | |
| Reopen a fault | | | | ● | |
| Create or approve shift overrides | | | ● | ● | ● |
| Department analytics | | | ● | | |
| Plant-wide analytics | | | | ● | |
| PDF memos and CSV exports | | | | ● | |
| Manage users, plant structure and shift patterns | | | | | ● |
| Bulk onboarding from CSV | | | | | ● |

<br/>

---

## 6. System Architecture

### 6.1 Overview

Maintrix uses a three-tier architecture. A single-page React application talks to a stateless REST API written in Express and TypeScript. The API is organised as a modular monolith and stores its data in PostgreSQL. The database does more than store data: a layer of triggers enforces the rules that must never be broken, such as status changes, downtime calculation, locking and snapshots.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/03-system-architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/diagrams/03-system-architecture-light.svg">
  <img alt="Maintrix high-level system architecture" src="assets/diagrams/03-system-architecture-light.svg">
</picture>
</div>

| Principle | How it is applied |
|---|---|
| **Separation of concerns** | Each tier has one job: presentation, application logic, or persistence and integrity |
| **Stateless API** | Sessions are signed tokens, so any server instance can handle any request |
| **Rules enforced twice** | The service layer checks rules to give users clear feedback. The database enforces the critical ones again, so they hold no matter what |
| **Modular monolith** | Features are self-contained modules with the same internal layering, deployed as one unit |
| **Single source of truth** | Status, downtime and locking are owned by the database. Neither the client nor the API calculates them independently |
| **Type safety end to end** | TypeScript models on both sides mirror the database's enumerated types |

### 6.2 How a request is handled

Every request to the API passes through the same pipeline, so security and validation can never be skipped by accident:

1. The request arrives over HTTPS carrying a bearer token, and is checked against the cross-origin rules and parsed.
2. The token's signature and expiry are verified, and the user's identity and role are attached to the request.
3. A role guard confirms that this role may perform this operation.
4. The request body is validated against a Zod schema. Invalid input is rejected before any business logic runs.
5. A thin controller passes the validated input to a service, which applies business rules such as ownership, current fault state and skill match.
6. A repository runs parameterised SQL. Database triggers then derive values and enforce invariants within the same transaction.
7. The service raises domain events, and the notification engine stores targeted notifications for the right recipients.
8. The response goes back as JSON. Errors from any step go through one central handler, so they all look the same and never expose internal details.

### 6.3 Backend modules

The backend has fifteen modules: fourteen business modules, grouped below into six domains, and a health-check module for monitoring. The fault workflow sits at the centre. The other domains supply it with identity, plant structure and shift information, and consume the events and data it produces.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/04-backend-modules-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/diagrams/04-backend-modules-light.svg">
  <img alt="Backend module design grouped by business domain" src="assets/diagrams/04-backend-modules-light.svg">
</picture>
</div>

Every module is built from the same layers, which keeps a large codebase predictable:

| Layer | Responsibility |
|---|---|
| **Routes** | Bind endpoints to the authentication, role and validation middleware |
| **Controller** | Translate between HTTP and the service layer, with no business logic |
| **Service** | Business rules, coordination across modules, notification hooks |
| **Repository** | Hand-written, parameterised SQL against a pooled connection |
| **Schemas and types** | Zod validation schemas and typed domain contracts |

### 6.4 Frontend

The client is a React 19 single-page application built with Vite. Every route sits behind two guards: one checks that the user is signed in, the other checks that their role may open that view. A user who reaches a screen meant for another role is sent back to their own workspace. Inside the application shell (top bar, sidebar and notification centre), each role gets its own set of pages built from a shared foundation:

- a component library built on shadcn/ui and Radix primitives, covering data tables, KPI cards, status and shift badges, photo upload, confirmation dialogs and fault summaries
- custom hooks for auto-refreshing data, shift calculation, file uploads and cached master data
- a small set of Zustand stores for the session, users, schedules, notifications and theme
- a typed API layer that attaches the session token and handles expired sessions in one place

Technician work pages have an extra guard that checks the technician's roster and current time before opening any work.

### 6.5 Repository layout

The project is an npm workspaces monorepo:

```
maintrix/
├── apps/
│   ├── web/          React single-page application
│   └── server/       Express REST API (feature modules, middleware, utilities)
├── database/         Base schema and ordered, idempotent migrations
└── packages/         Space for shared code between workspaces
```

<br/>

---

## 7. Maintenance Workflow Engine

### 7.1 Fault lifecycle

Every fault moves through an explicit state machine. Few transitions are set by hand. Database triggers apply most of them in response to real events: an assignment, the removal of the last technician, a handover, the last required skill being completed, or a verification.

A record never moves backwards. Reopening a fault creates a new attempt, which starts its own life at *Open*. The earlier attempt keeps its state as evidence until a later attempt in the same chain is verified, and at that point it becomes *Superseded*.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/05-fault-lifecycle-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/diagrams/05-fault-lifecycle-light.svg">
  <img alt="Fault lifecycle state machine" src="assets/diagrams/05-fault-lifecycle-light.svg">
</picture>
</div>

| State | Meaning | Reached through |
|---|---|---|
| **Open** | Reported and waiting for a technician | Fault creation, a new attempt created by a reopen, or removal of the last technician |
| **Assigned / In Progress** | One or more technicians are working on it | Assignment trigger |
| **Completed** | Repair finished, machine handed back, downtime calculated | Handover trigger, or every required skill completed |
| **Operator Verified** | The reporting operator confirmed the repair | Operator decision |
| **Operator Rejected** | The reporting operator rejected the repair. It cannot be verified, so maintenance reopens it as a new attempt | Operator decision |
| **Verified** | Final maintenance sign-off. The record is locked and snapshotted | Verification trigger |
| **Superseded** | An earlier, reopened attempt that was replaced when a later attempt in the same chain was verified | Chain supersede trigger |

### 7.2 Assignment rules

Assignment decides who owns the work, so its rules are strict.

- **Self-assignment** is open to technicians only, and only when their skills match the fault's category or the specific skill they are taking on. A technician without a complete profile cannot take work.
- **Maintenance assignment** lists available technicians filtered by skill and shift. Several technicians can be assigned to one fault.
- **Locked faults** (verified, or otherwise closed) reject any new assignment.
- **Every assignment is recorded** with who made it and when. Removing a technician closes their record instead of deleting it, so the history of who worked on a fault is never lost.
- **When the last technician is removed**, the fault returns to *Open* automatically, and maintenance and the department supervisors are alerted that it is now unattended.
- **Work happens on shift.** Technicians can only open their work while they are on duty according to their resolved roster.

### 7.3 Multi-skill repairs

Real breakdowns often need more than one trade. A failed motor may need an electrician for the windings and a fitter for the coupling. Maintrix treats each required skill as its own unit of work, with its own technician, completion time and notes, while keeping a single fault record.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/06-multi-skill-faults-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/diagrams/06-multi-skill-faults-light.svg">
  <img alt="Multi-skill fault coordination" src="assets/diagrams/06-multi-skill-faults-light.svg">
</picture>
</div>

| Aspect | Behaviour |
|---|---|
| Supported skills | Mechanical, Electrical, Utility, Hydraulic, Pneumatic, Software |
| Adding skills | The primary skill comes from the fault category. Technicians can request more, and maintenance can add or remove them |
| Ownership | Each skill has its own technician, completion time, completion notes and completing user |
| Completion | The fault completes automatically only when every required skill is done |
| Safety net | If one skill is finished while another still has no technician, the fault returns to *Open* so it cannot stall unnoticed |
| Notifications | Technicians holding a newly required skill are told. Maintenance and fellow technicians hear when a skill is completed, and maintenance and the operator hear when all are done |

### 7.4 Reopen and fault chains

When a repair does not hold, the original record is never edited. Maintrix creates a new attempt linked to the root fault, with an incremented attempt number and a note explaining why. The full chain can be viewed as one timeline and exported as a single PDF report. When the latest attempt is finally verified, the earlier unverified attempts are marked as superseded automatically.

| Rule | Detail |
|---|---|
| Who can reopen | Maintenance Admin and Maintenance Head |
| When it is allowed | The operator rejected the repair, or the machine's condition or clearance was recorded as not OK at handover |
| What cannot be reopened | Verified (locked) faults and superseded attempts |
| What carries over | Location, machine, reporter and category (which can be changed), plus a link to the previous attempt |
| Traceability | Every reopen is logged with the user, time and note. Reopen statistics feed the analytics |

### 7.5 Anatomy of a fault record

By the time a fault is verified, its record holds the complete story of the breakdown:

| Stage | What is captured |
|---|---|
| **Report** | Plant location and machine, reporter and their role, time of report, shift at that time, category, the operator's own description, photo |
| **Refinement** | A refined problem statement written by maintenance or a technician, kept alongside the original |
| **Assignment** | Each technician, who assigned them, when, the skill they handled, and who removed them and when |
| **Skills** | Required skills, primary skill, per-skill technician, completion time and notes |
| **Repair** | Observation, corrective action and spares used, from each technician, with a full history of updates |
| **Handover** | Machine condition and clearance (OK / not OK), repair completion time, handover time, calculated downtime |
| **Operator decision** | Accept or reject, when, and the reason for any rejection |
| **Verification** | Verifier, their role at the time, time of verification and comment |
| **Chain** | Root fault, previous attempt, attempt number, and whether the attempt was superseded |

<br/>

---

## 8. Database Design

### 8.1 Entity model

The relational schema is organised into four areas: **plant structure**, **people and responsibilities**, **workforce scheduling** and the **fault workflow**. The diagrams below show the conceptual entities and how they relate. Physical tables and columns are intentionally left out.

**Organisation and workforce**

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/07-entity-model-organisation-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/diagrams/07-entity-model-organisation-light.svg">
  <img alt="Entity model: organisation and workforce" src="assets/diagrams/07-entity-model-organisation-light.svg">
</picture>
</div>

**Fault workflow**

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/08-entity-model-fault-workflow-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/diagrams/08-entity-model-fault-workflow-light.svg">
  <img alt="Entity model: fault workflow" src="assets/diagrams/08-entity-model-fault-workflow-light.svg">
</picture>
</div>

### 8.2 Design decisions

| Decision | Rationale |
|---|---|
| **Enumerated types** for roles, statuses, categories, skills, shifts and override reasons | Invalid values are rejected by the database itself, and the application types mirror them exactly |
| **Assignments are closed, never deleted** | The full history of who worked on a fault, and who assigned or removed them, is kept |
| **Repair log plus current-state record** | Every update is kept as history, while dashboards read one current row quickly |
| **Separate snapshot of verified faults** | A frozen copy of the final record, protected against updates and deletes, gives an audit-grade trail |
| **Self-referencing fault chains** | Repeat failures become linked attempts under one root instead of overwriting the original |
| **Partial indexes** (such as active assignments only) | Fast lookups on live work without scanning historical rows |
| **Composite indexes** on location and time, status and time, machine and time | Keep dashboards and filters responsive as history grows |
| **Full-text index** on refined descriptions | Supports searching and analysing problem statements |
| **JSONB** for rotating shift cycles and notification context | Flexible structure where fixed columns would be restrictive |
| **Version counter** on faults | Supports detecting concurrent edits |

### 8.3 Logic inside the database

A significant part of the workflow runs inside PostgreSQL as PL/pgSQL triggers and functions. This is deliberate. The rules that protect the integrity of the record are enforced in the one place every write must pass through, so they hold no matter which part of the application writes the data.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/09-database-automation-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/diagrams/09-database-automation-light.svg">
  <img alt="Database automation layer: events, triggers and guards" src="assets/diagrams/09-database-automation-light.svg">
</picture>
</div>

### 8.4 Integrity guarantees

| Guarantee | How it is enforced |
|---|---|
| Report time and shift cannot be falsified | Captured and derived by the database when the fault is created |
| Downtime cannot be manipulated | Calculated by a trigger from report time to handover time |
| Status follows real events | Driven by assignment, unassignment, handover, skill completion and verification triggers |
| Only maintenance can verify | Checked by the API and again inside the verification trigger |
| No double sign-off | An existence check combined with a transaction-level advisory lock per fault |
| Verified history is permanent | The fault is locked, and its snapshot rejects any update or delete |
| The operator's complaint is preserved | Refined descriptions sit alongside the original, which is never overwritten |
| Plant mappings stay consistent | Unit, department and machine relationships are validated on every write |
| Schedule changes need authority | Only authorised roles can create shift overrides or temporary operator cover, and database triggers reject any recorded approver without the right role |

<br/>

---

## 9. Security and Access Control

### 9.1 Passwordless sign-in

Shop-floor users sign in with their mobile number and a one-time code sent by SMS. There are no passwords to forget, share or write on a sticky note.

1. The user enters their mobile number. The API normalises it and checks the format.
2. Supabase Auth sends a one-time code by SMS.
3. The user enters the code, and the API verifies it with Supabase Auth.
4. A verified phone number is not enough on its own. The API also checks that the number belongs to a user the System Admin has onboarded, and that the account is active.
5. Only then does the API issue its own signed, expiring session token carrying the user's identity and role. The client sends the user to their role's workspace.

Changing a user's mobile number follows the same principle: the new number must be confirmed with a one-time code before it takes effect.

### 9.2 Layers of protection

| Layer | Control | Implementation |
|:---:|---|---|
| 1 | **Transport** | HTTPS between client and API, SSL between API and database |
| 2 | **Authentication** | A signed, expiring session token verified on every protected request |
| 3 | **Authorisation** | A role guard on every operation on the server, mirrored by route guards in the client |
| 4 | **Validation** | Zod schemas on request bodies. Uploads restricted to images, limited in size and renamed by the server |
| 5 | **Ownership and scope** | Operators act only on their own faults, supervisors only within their departments, technicians only on jobs they are assigned to |
| 6 | **Database** | Enumerated types, foreign keys, role checks inside triggers, record locking and immutable snapshots |

Every database query is parameterised. Deactivating a user blocks any new sign-in straight away. Configuration and credentials are validated when the server starts and are never committed to the repository.

<br/>

---

## 10. Shift and Workforce Planning

Factories run around the clock in rotating shifts, and a maintenance system that ignores the roster will send work to people who are at home. Maintrix includes a scheduling engine that works out, for any person on any date, which shift they are working, if any. The answer decides whether a technician can open work right now, which technicians are alerted when a new fault is reported, which candidates maintenance is offered when assigning a job, and the shift status supervisors see for each operator.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/10-shift-resolution-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/diagrams/10-shift-resolution-light.svg">
  <img alt="Shift resolution logic" src="assets/diagrams/10-shift-resolution-light.svg">
</picture>
</div>

| Shift 1 | Shift 2 | Shift 3 | General |
|:---:|:---:|:---:|:---:|
| 07:00 – 15:00 | 15:00 – 23:00 | 23:00 – 07:00 | 09:00 – 18:00 |

Each fault is also stamped with the shift it was reported in. If the reporting operator has a configured shift, that shift is used. Otherwise it is derived from the report time in the plant's local time. Shift 3 runs across midnight, so a fault reported at 02:40 belongs to the night shift that started the previous evening.

| Capability | Description |
|---|---|
| **Rotating patterns** | Multi-day cycles of shifts and off days, built in a visual pattern builder, scoped by role, unit and department, and previewed before saving |
| **Pattern assignment** | A pattern applies to a person from an effective date, anchored so the rotation starts at the right point in the cycle |
| **Daily overrides** | Single or bulk exceptions for leave, vacation, sickness, training, emergency swaps, replacements, absences and corrections |
| **Temporary operator cover** | A replacement operator for a specific machine and shift on a given day |
| **Access control** | Only supervisors, maintenance management and the System Admin can create or change overrides |
| **Shift calendar** | A calendar view of resolved shifts for planning |
| **Change notices** | The affected person is notified when an override is created, changed or removed |

<br/>

---

## 11. Notifications

Notifications replace the WhatsApp group. Instead of broadcasting every message to everyone, Maintrix works out exactly who needs to know about each event and stores a notification for each of them. Every notification carries its context (fault, machine, unit, department and status), so one click takes the recipient to the record. Users see an unread count on a bell, a drawer of recent items and a full notifications page, and can mark items as read or delete them. Workspaces refresh automatically, so new work appears without reloading the page.

| Event | Who is notified |
|---|---|
| Fault reported by an operator | Technicians currently on shift, supervisors of the department, maintenance |
| Fault reported by a supervisor | Maintenance |
| Technician assigned by maintenance | The assigned technician |
| Technician self-assigns | Maintenance, supervisors of the department |
| Technician removed | The removed technician |
| Fault left with no technician | Maintenance, supervisors of the department |
| Repair completed | Maintenance, supervisors of the department |
| Operator confirmation needed | The reporting operator |
| Operator accepts or rejects | Maintenance |
| Fault verified | Technicians who worked on it, supervisors of the department |
| Fault reopened | Maintenance, supervisors, technicians who worked on the chain |
| New skill required | Technicians holding that skill |
| Skill completed | Maintenance, other technicians on the fault |
| All skills completed | Maintenance, the reporting operator |
| Shift override created, changed or removed | The affected employee |
| Temporary operator cover arranged | The covering operator, supervisors of the department |
| Technician deactivated with active faults | Maintenance, supervisors of the affected departments |

<br/>

---

## 12. Analytics and Reporting

Because every step of every fault is recorded as structured data, Maintrix can answer questions a paper register never could. Dashboards aggregate live and verified records, with filters for date range, unit, department and shift.

| Metric | Question it answers | Audience |
|---|---|---|
| Headline KPIs: total, today, open, in progress, completed, verified, total and average downtime | Where does maintenance stand right now? | Maintenance, Supervisor |
| Daily downtime trend | Is lost production time rising or falling? | Maintenance |
| Daily fault trend | How often are machines failing? | Maintenance, Supervisor |
| Category split | Are failures mostly mechanical, electrical or utility? | Maintenance, Supervisor |
| Top failing machines | Which machines need attention or preventive work? | Maintenance, Supervisor |
| Response-time distribution | How quickly are faults picked up after being reported? | Maintenance |
| Technician workload, with drill-down | Is work spread evenly, and who is overloaded? | Maintenance |
| Skill demand and multi-skill statistics | Which trades are in demand, and how often do jobs cross trades? | Maintenance |
| Operator confirmation rates | How often do operators accept or reject repairs? | Maintenance |
| Reopen statistics | How often do repairs fail to hold? | Maintenance |
| MTTR trend | Is the mean time to repair improving? | Maintenance |
| Operator breakdown | Which operators and machines report most often? | Supervisor |

These figures support concrete decisions. A machine that keeps appearing among the top failures is a candidate for preventive maintenance or replacement. A shift with consistently slow response times may need more technicians. A rising reopen rate points to repairs being closed too early.

| Report | Format | Purpose |
|---|---|---|
| **Breakdown memo** | PDF | The digital version of the traditional paper maintenance memo: complaint, repair details, timings, downtime and sign-off for one fault |
| **Fault chain report** | PDF | The complete history of a fault across all its reopen attempts, with the combined work history |
| **Verified faults export** | CSV | Verified records, including both the original and the refined problem statements, for audits or further analysis |

<br/>

---

## 13. Plant Setup and Administration

Before the first fault can be reported, the plant has to exist in the system. The System Admin builds this digital model of the plant and onboards the people who work in it.

| Area | Capabilities |
|---|---|
| **Plant structure** | Create, edit, activate and deactivate units, departments and machines, with consistency checks between them |
| **Users** | Create users in all six roles, activate and deactivate them, and change mobile numbers with confirmation |
| **Role profiles** | Operators with one or more machines (one primary). Technicians with a unit and skills. Supervisors with their departments |
| **Onboarding overview** | User counts by role, plus a list of users whose profile setup is incomplete |
| **Safe deactivation** | Deactivating a technician who still holds active faults alerts maintenance and the affected supervisors |
| **Bulk onboarding** | CSV import for every master and profile entity, with errors reported row by row |

For a new plant, bulk onboarding is the fastest route. Each kind of record has its own upload, and they are imported in dependency order (units, then departments, machines, users, role profiles and finally supervisor scopes), so every reference points to something that already exists.

<br/>

---

## 14. Engineering Challenges and Solutions

Several parts of Maintrix were harder than they first appeared. These are the most significant problems and how they were solved.

### Keeping status correct when many people act at once

**Problem.** A fault's status is affected by several people: operators, technicians, maintenance and supervisors, sometimes within seconds of each other. If every screen and endpoint worked out the status on its own, the rules would drift apart and records would end up in impossible states.

**Approach.** Status changes were moved into the database. Triggers react to the events that matter (assignment, the last technician leaving, handover, the last skill being completed, verification) and set the status inside the same transaction as the event. The API and client only read the result.

**Outcome.** One authoritative implementation of the lifecycle, consistent regardless of which feature caused the change.

### Making verified history tamper-proof

**Problem.** The main promise to the plant is that a signed-off record cannot be changed. Application-level checks alone cannot guarantee that.

**Approach.** Verification is an insert into a verifications table. A trigger checks the verifier's role, takes a transaction-level advisory lock on the fault, confirms it has not already been verified, copies the complete record into a separate snapshot table, and locks the fault. The snapshot table rejects every update and delete, and locked faults reject edits.

**Outcome.** Verified records are protected by the database itself, and two people verifying at the same moment cannot produce a double sign-off.

### Fitting multi-skill repairs into a single-owner workflow

**Problem.** The original workflow assumed one completion per fault, and verification required that completion record to exist. When per-skill completion was introduced, multi-skill faults never produced that record, so they could never be verified. Faults could also sit in progress while one required skill had nobody working on it.

**Approach.** A trigger on skill completion creates the fault's completion record automatically once every required skill is done. A second trigger returns the fault to *Open* when a skill is completed while another required skill is still unstaffed.

**Outcome.** Multi-skill and single-skill faults share the same verification path, and partially staffed jobs surface to maintenance instead of stalling silently.

### Recording repeat failures without rewriting history

**Problem.** When a repair fails, the easy option is to reopen and edit the original record. That destroys the evidence that the first repair did not hold.

**Approach.** Reopening creates a new attempt linked to a root fault, with an attempt number and a reason. Verifying the latest attempt supersedes the earlier ones, and superseded attempts can no longer be verified.

**Outcome.** An honest, auditable history of repeat failures that can be viewed as one chain and analysed.

### Resolving rotating shifts, including the night shift

**Problem.** Plants use multi-day rotating rosters with day-level exceptions, and the night shift crosses midnight. The system has to know who is on duty at any moment.

**Approach.** A database function resolves a person's shift for any date in a fixed order: a day-level override, then the rotating pattern (the position in the cycle is the number of days since the anchor date, modulo the cycle length), then the default shift on their profile, then the general shift. Separately, each fault records the shift it was reported in: the operator's configured shift, or the shift derived from the plant's local time, which handles the night shift crossing midnight.

**Outcome.** Alerts reach the technicians who are actually on duty, assignment candidates match the real roster, and technicians can only work during their shift.

### Evolving the schema without losing data

**Problem.** Major features (operator confirmation, operators running several machines, multi-skill repairs) arrived after the core schema was in use.

**Approach.** Each feature was introduced through an ordered, idempotent migration: new enum values added only if missing, columns and tables created only if absent, functions replaced in place.

**Outcome.** The schema grew feature by feature without breaking existing data, and every migration can safely be run more than once.

### Preserving the operator's own words

**Problem.** Operators describe problems in everyday language, which is valuable as evidence but hard to analyse. Overwriting it with technical wording would lose the original complaint.

**Approach.** Maintenance and technicians can add a refined problem statement next to the operator's text, which is never changed. The refined statement is indexed for full-text search, and both appear in exports.

**Outcome.** The original evidence stays intact while the analysable data gets better.

<br/>

---

## 15. Technology Stack

### Frontend

| Technology | Role in Maintrix |
|---|---|
| **React 19** with **TypeScript** | Component-based interface with static typing throughout |
| **Vite 7** | Development server and production builds |
| **React Router 7** | Routing with authentication and role guards |
| **Zustand** | Lightweight global state: session, users, schedules, notifications, theme |
| **Tailwind CSS** | Utility-first styling, responsive layouts, light and dark themes |
| **shadcn/ui** on **Radix UI** | Accessible primitives for dialogs, menus, tabs, popovers and tables |
| **React Hook Form** with **Zod** | Form state and schema validation |
| **Recharts** and **Chart.js** | Analytics charts and KPI visualisations |
| **Framer Motion**, **Lucide** | Interface transitions and a consistent icon set |
| **date-fns**, **React Day Picker** | Date handling, calendars and shift views |

### Backend

| Technology | Role in Maintrix |
|---|---|
| **Node.js** with **TypeScript** | Server runtime with end-to-end typing |
| **Express 5** | HTTP framework and middleware pipeline |
| **node-postgres** | Pooled PostgreSQL connections and hand-written, parameterised SQL. No ORM |
| **Zod** | Validation of request payloads and server configuration |
| **JSON Web Tokens** | Stateless, expiring session tokens |
| **Supabase Auth** | SMS one-time code verification |
| **Multer** | Photo uploads |
| **PDFKit** | Server-side breakdown memos and chain reports |
| **json2csv**, **csv-parser** | CSV export and bulk CSV import |

### Database and tooling

| Technology | Role in Maintrix |
|---|---|
| **PostgreSQL** on **Supabase** | Relational data store |
| **PL/pgSQL** | Triggers and functions for workflow automation and integrity |
| **Enumerated types, partial / composite / full-text indexes, JSONB, advisory locks** | Correctness, performance and concurrency control |
| **npm workspaces** | Monorepo holding the client and server |
| **ts-node-dev**, **ESLint**, **concurrently** | Hot-reload development, linting and parallel dev servers |

### Why these choices

| Choice | Reasoning |
|---|---|
| **Plain SQL instead of an ORM** | The design depends on PostgreSQL features (triggers, enums, partial indexes, advisory locks) that are clearer and easier to control in plain SQL |
| **Business rules in triggers** | Integrity holds regardless of which code path writes the data |
| **Modular monolith** | One deployable unit that is simple to run, with firm boundaries between domains |
| **Zustand** | Very little boilerplate for a dashboard-heavy app with a few well-defined global stores |
| **Passwordless sign-in** | Fits shop-floor users who identify by mobile number and should not have to manage passwords |
| **TypeScript everywhere** | One language and one shared vocabulary from database enums to UI components |

<br/>

---

## 16. Development Practices

| Practice | Detail |
|---|---|
| **Typed contracts** | Shared TypeScript models and enums keep the client, API and database aligned |
| **Validated configuration** | The server validates its environment configuration at startup and refuses to run with anything missing |
| **Consistent module structure** | Every backend feature follows the same routes, controller, service, repository and schema layout |
| **Uniform error handling** | A single error handler produces consistent, user-safe error responses, including clear messages for upload problems |
| **Ordered migrations** | Schema changes are idempotent scripts with a documented order of application |
| **Realistic demo plant** | A seed script builds a complete demo plant (3 units, 9 departments, 90 machines and 117 users in every role) with generated fault history covering reassignments, multi-technician jobs, repairs, completions, verifications and notifications |
| **Linting** | ESLint with TypeScript and React hooks rules on the client |
| **One-command development** | Client and server start together from the repository root |

<br/>

---

## 17. System Footprint

| Dimension | Size |
|---|---|
| User roles | 6 |
| Backend modules | 15 (14 business modules and a health check) |
| Database tables | 25 |
| Database triggers | 20 |
| PL/pgSQL functions | 25+ |
| Enumerated types | 9 |
| Frontend pages | 26 |
| Application components (excluding UI primitives) | 80+ |
| Notification event types | 20 |
| Analytics views | 17 |
| Report formats | 3 (breakdown memo PDF, chain report PDF, CSV export) |
| Languages | TypeScript, SQL, PL/pgSQL |

<br/>

---

## 18. Glossary

| Term | Meaning in Maintrix |
|---|---|
| **Breakdown maintenance** | Repair work carried out after a machine fails, as opposed to planned preventive work |
| **Fault** | A reported breakdown on a specific machine |
| **Handover** | The moment the repaired machine is handed back to production |
| **Downtime** | Time from the fault being reported to the machine being handed over, calculated by the system |
| **Machine condition / clearance** | The technician's OK / not OK checks that the machine is healthy and cleared to run |
| **Operator confirmation** | The reporting operator accepting or rejecting the repair |
| **Verification** | Final sign-off by maintenance, which locks the record |
| **Snapshot** | The frozen, unchangeable copy of a fault taken at verification |
| **Fault chain** | A root fault and all of its reopened attempts |
| **Superseded** | An earlier attempt replaced by a later, verified attempt in the same chain |
| **MTTR** | Mean time to repair: the average time taken to restore machines |
| **Shift override** | A day-level exception to a person's rotating roster |

<br/>

---

## 19. Roadmap

| Area | Planned extension |
|---|---|
| Real-time delivery | Push notifications and live dashboard updates over WebSockets |
| Shop-floor access | An installable progressive web app, and QR codes on machines for instant reporting |
| Preventive maintenance | Scheduled inspection checklists and planned maintenance calendars |
| Predictive insight | Failure prediction from historical breakdown patterns |
| Inventory | Spare-parts stock linked to repair records |
| Scale | Multi-plant and multi-tenant support |
| Quality | An automated test suite and a CI/CD pipeline |
| Accessibility | Interfaces in regional languages for shop-floor staff |

<br/>

---

<div align="center">

**Maintrix** brings transparency, accountability and data-driven decisions to factory maintenance.

Designed and developed by **Tirthraj Raval**

</div>
