# SaaS Billing Admin

Admin console for a SaaS business: client accounts, users, subscriptions, upgrade requests and invoices in one place, with dashboards for usage and revenue.

> Status: the UI is built and runs on mock data (`src/services/mockData.ts`). The PostgreSQL data model is designed in Prisma (`prisma/schema.prisma`); wiring the UI to a real API is the next step.

## Features

- **Dashboards:** an overview dashboard and an analytics dashboard with charts (Recharts)
- **Accounts and users:** client account list and detail pages, user management with roles and status
- **Subscriptions:** plans and tiers, subscription list, an upgrade flow, and a queue of upgrade or change requests to approve
- **Invoices:** invoice list with line items and an invoice detail modal
- **Audit log** panel for account changes
- Light and dark themes, responsive layout, toasts

## Data model (Prisma, PostgreSQL)

`User`, `Account`, `Subscription`, `SubscriptionRequest`, `Invoice`, `InvoiceLineItem`, `AccountModule`, `SubscriptionModule`, `UsageSnapshot` and `AuditLog`, with enums for roles, statuses, plans and tiers.

## Tech stack

React 19, TypeScript, Vite, Tailwind CSS 4, shadcn/ui (Radix UI), React Hook Form, Recharts, Prisma schema for PostgreSQL

## Run it locally

```bash
git clone https://github.com/Mayank-SDE/saas-billing-admin.git
cd saas-billing-admin
npm install
npm run dev
```

## Project structure

```
src/
  components/      dashboards, lists, detail pages, modals
  components/ui/   shadcn/ui primitives
  services/        data services and mock data
prisma/
  schema.prisma    PostgreSQL data model
```
