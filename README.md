<div align="center">

# Enterprise Task Management System

**Assign work across locations, collect evidence, and route completed tasks through the right approvals.**

![React 19](https://img.shields.io/badge/React-19-087EA4)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6)
![ASP.NET Core 10](https://img.shields.io/badge/ASP.NET_Core-10-512BD4)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927)

[Features](#features) · [Approval workflow](#approval-workflow) · [Architecture](#architecture) · [Example walkthrough](docs/workflow-walkthrough.md)

</div>

## Overview

This full-stack application coordinates operational tasks across locations and sublocations. Workers get an assignment, a checklist, and a place to attach proof of completion. Reviewers see the submissions they are responsible for and can approve them or return them with feedback.

The approval route is calculated for each assignment from the creator and assignee roles. A task assigned by an immediate supervisor can go directly to that supervisor, while an assignment from higher in the hierarchy can pass through several reviewers.

## Features

| Area | What the application supports |
| --- | --- |
| Task planning | Create and assign tasks with due dates, priorities, categories, and checklists. Reuse task templates for repeatable work. |
| Work execution | Start assignments, update checklist progress, attach evidence, and submit work for review. |
| Review and revision | Route submissions through role-based approvals. Reviewers can record a reason when returning work for revision. |
| Location management | Organize work by location and sublocation and associate staff and reviewers with the areas they cover. |
| Operational visibility | Use role-specific dashboards, filtered task lists, notifications, and an administrative activity log. |

## Approval workflow

```mermaid
flowchart LR
    Assigned --> InProgress["In progress"]
    InProgress --> Submitted
    Submitted --> Review["Current reviewer"]
    Review -->|Intermediate approval| Next["Next reviewer"]
    Next --> Review
    Review -->|Final approval| Completed
    Review -->|Return with feedback| Revision["Needs revision"]
    Revision -->|Resubmit| Submitted
```

The API checks task state, checklist completion, and required evidence before initial submission. Each approval advances the task to the next reviewer or completes it after the final approval. Resubmission enters the approval route again.

See the [workflow walkthrough](docs/workflow-walkthrough.md) for a worked example with fictional task data.

## Architecture

```mermaid
flowchart LR
    Web["React and TypeScript web app"] -->|REST API| API["ASP.NET Core"]
    API --> Auth["Authentication and role policies"]
    API --> Workflow["Task and approval logic"]
    API --> EF["Entity Framework Core"]
    EF --> DB[("SQL Server")]
```

| Design decision | How it works |
| --- | --- |
| Centralized approval routing | The backend determines the next reviewer from the creator role, assignee role, and current state. |
| Role- and location-scoped access | The web app provides role-specific workspaces. The API applies authorization and checks assignment or location scope when serving task data. |
| Server-side task lists | The API applies search, filters, and pagination and provides separate totals for role-scoped summaries. |
| Traceable review history | Activity records and notifications capture key events such as submissions, approvals, and returns for revision. |

## Tech stack

| Layer | Technologies |
| --- | --- |
| Web app | React 19, TypeScript, Vite, Tailwind CSS 4, React Router, TanStack Query |
| API and data | ASP.NET Core 10, Entity Framework Core 10, SQL Server |
| Authentication | JWT bearer authentication and role-based authorization |
| Frontend testing | Vitest and React Testing Library |

This portfolio repository contains the project overview, architecture, and workflow documentation. The application source is private.
