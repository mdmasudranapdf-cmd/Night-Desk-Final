# NightDesk — Night Customer Support Agency Management Platform

Private agency management web application for operating a night customer support agency in `Asia/Dhaka` timezone.

## Features Implemented (MVP v1.0)

- **Role-Based Workspaces**: Admin (`/admin`), Employee (`/employee`), and Client (`/client`) portals with route guards and scoped data views.
- **Admin Dashboard**: 10 KPI stat cards, Today / Yesterday / Last 7 Days / Last 30 Days / Custom date filters, 5 Recharts visualizations (Daily Conversation Trends, Client Volume, Employee Performance, Order Trends, Monthly Revenue Trends), tonight's shifts, and recent conversations.
- **Client Management**: Full CRUD, service package selection, support channels, employee assignment, and 7-tab Client Profile Drawer (Overview, Service Details, Conversations, Reports, Billing, Assigned Team, Activity).
- **Employee Management**: Staff directory, salary/joining details, client assignments, and live activity-calculated performance metrics.
- **Shift Management**: Overnight shift scheduling (`8 PM – 12 AM`, `12 AM – 4 AM`, `8 PM – 4 AM`) stored in UTC and anchored to `Asia/Dhaka` shift dates, attendance check-in/check-out, late/absent statuses, and shift handover reports.
- **Conversation Management**: Manual logging with category, channel, order status, complaint status, resolution status, first reply time validation, search/filters/pagination, CSV export, and Chatwoot-ready `external_conversation_id` & `source` schema fields.
- **Reporting & Immutable Snapshots**: Daily, Weekly, and Monthly report builder using the PRD Part 7 calculation engine, Draft → Reviewed → Published → Archived workflow, immutable frozen snapshots on publish, vector **PDF export** (`jsPDF` + `autoTable`), and **Printable HTML** report preview with charts.
- **Client Portal**: Published-only report access with PDF download, package details, client-to-agency support request submission, read-only invoices & payment history, and notifications.
- **Billing & Payments**: Invoice creation with discounts, overdue tracking, and manual payment recording (`bKash`, `Nagad`, `Bank Transfer`, `Cash`, `Other`).
- **Notifications & Immutable Audit Logs**: In-app notification center with unread counts and append-only audit log explorer.
- **Dark & Light Themes**: Exact PRD color palette with `Inter` and `Noto Sans Bengali` typography.

## Database & Security Setup (Supabase PostgreSQL)

SQL migrations and RLS policies are included in `supabase/`:

1. Create a new Supabase project.
2. Run [`supabase/migrations/001_initial_schema.sql`](./supabase/migrations/001_initial_schema.sql) in the SQL Editor.
3. Run [`supabase/migrations/002_rls_policies.sql`](./supabase/migrations/002_rls_policies.sql) to enable Row Level Security on all 15 tables with strict Admin, Employee, and Client isolation plus immutable audit log & report snapshot triggers.
4. Create Auth users in Supabase Auth, then adapt and run [`supabase/seed.sql`](./supabase/seed.sql).
5. Copy `.env.example` to `.env.local` and set:
   ```env
   VITE_SUPABASE_URL=https://your-project-ref.supabase.co
   VITE_SUPABASE_ANON_KEY=your-public-anon-key
   ```
   > **Security**: Never expose the `service_role` key in any `VITE_` variable or frontend code.

## Local Development

```bash
npm install
npm run dev
```

Without `.env.local` configured, NightDesk runs in **Interactive Local Workspace Mode** persisted in `localStorage` with realistic pre-seeded Bangladesh night support agency data and quick role sign-in buttons on `/login`.
