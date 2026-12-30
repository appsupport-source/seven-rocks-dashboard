# Seven Rocks GmbH — Application Documentation Index

Documentation for the **Seven Rocks Suite Operations Platform** is separated by audience so residents never see internal staff operational workflows:

1. **[Resident Portal Usage Guide](./RESIDENT_USAGE_GUIDE.md)** (`docs/RESIDENT_USAGE_GUIDE.md`)
   - In-app route: **`/docs`** (public & resident-accessible)
   - Covers Resident Login (`/`), Google Sign-Up/Login, 4-Step Onboarding & ID Upload, Stay Extensions, Add-on Services, Housekeeping, Support Tickets, and GDPR Export/Retention.

2. **[Internal Staff & Operations Guide](./STAFF_OPERATIONS_GUIDE.md)** (`docs/STAFF_OPERATIONS_GUIDE.md`) — *Internal Staff Only*
   - In-app route: **`/dashboard/docs`** (protected by staff authentication in `middleware.ts`)
   - Covers Staff Login (`/staff-login`), Role & Department Permissions, Tenants Directory, Staff Verification, Housekeeping & Maintenance Kanban, Add-ons Queue, Billing & Invoices, Internal Document Generator, Notification Center, Staff & Admins, and Settings/Policy CMS.
