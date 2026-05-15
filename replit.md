# CA Office Manager

## Overview

A full-stack CA (Chartered Accountant) office management system with Admin and Employee panels.

## Features

- **Employee Panel**: Login, daily work submission, client selection, work type, status, notes
- **Admin Panel**: Dashboard, all work logs, attendance tracking, employee management, client management
- **Database**: Employees, Clients (140+), Work Logs, Attendance
- **Authentication**: Session-based login with role-based access (admin/employee)

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React + Vite + Tailwind CSS + shadcn/ui (at `/`)
- **API framework**: Express 5 (at `/api`)
- **Database**: PostgreSQL + Drizzle ORM
- **Auth**: express-session + bcryptjs
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)

## Default Credentials

- Admin: `admin` / `admin123`
- Employee: `priya`, `rahul`, or `sneha` / `emp123`

## Work Types

Purchase, Sale, BankStatement, GSTR1, GSTR2B, GSTR3B, Other

## Task Workflow

- **Status**: pending → working → done (employee toggles)
- **Priority**: high / medium / low (set at creation)
- **Verification** (GSTR-1 style): when employee marks task `done`, `verificationStatus` becomes `pending_review`. Admin or any employee with `tasks.verify` permission can call `POST /tasks/:id/verify` with `{approved, note?}`:
  - Approve → `verificationStatus = "verified"`
  - Reject → `verificationStatus = "rejected"`, `status = "pending"`, `seen = false`, `reworkCount++`. Note is required and shown to assignee in a red rework popup + banner on their task card.

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally
- `pnpm --filter @workspace/ca-office run dev` — run frontend locally
- `pnpm --filter @workspace/api-server run seed` — seed initial data (after build)

## File Structure

- `artifacts/ca-office/` — React + Vite frontend
- `artifacts/api-server/` — Express API backend
- `lib/db/src/schema/` — Drizzle ORM schemas
- `lib/api-spec/openapi.yaml` — OpenAPI contract
- `lib/api-client-react/` — Generated React Query hooks
- `lib/api-zod/` — Generated Zod validation schemas

## Pages

### Employee
- `/` — Login
- `/employee/dashboard` — Daily work submission + today's entries
- `/employee/worklogs` — View and manage own work logs

### Admin
- `/admin/dashboard` — Overview with stats, work type breakdown, employee productivity
- `/admin/worklogs` — All work logs with filters (date, employee, status)
- `/admin/attendance` — Daily and monthly attendance tracking
- `/admin/employees` — Employee management (add/edit/deactivate)
- `/admin/clients` — Client management (140+ clients, searchable)
