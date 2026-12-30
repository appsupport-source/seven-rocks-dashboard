# Seven Rocks GmbH — Internal Staff & Operations Guide

> **Confidential / Internal Use Only:** This manual documents internal Seven Rocks staff workflows, role-based access controls, and operational tools. Do not share with residents.

Interactive in-app staff documentation (protected behind staff authentication) is available at **`/dashboard/docs`**.

---

## 1. Staff Login & Account Roles

- **Staff Portal Login (`/staff-login`):** Team members (`super_admin`, `operations`, `finance`, `admin`, `staff`) sign in exclusively on `/staff-login` using their staff email and password (Google OAuth is disabled for staff accounts) to open `/dashboard`. Visiting `/dashboard/*` unauthenticated redirects to `/staff-login`.
- **Password Recovery (`/reset-password?token=...`):** Click **Forgot Password?** on `/staff-login`, enter your staff email, and follow the emailed link.

| Role / Tier | Accessible Screens | Restrictions |
| :--- | :--- | :--- |
| **Super Admin (`super_admin`)** | All `/dashboard/*` modules, Billing, Staff & Admins, Settings, Docs | Unrestricted staff access. |
| **Operations (`operations`)** | Overview, Tenants, Notifications, Add-ons, Housekeeping & Tickets, Verification, Document Generator, Staff & Admins, Settings, Docs | No Billing access unless `finance` or `billing` department is also assigned. |
| **Finance (`finance`)** | Overview, Billing & Invoices, Document Generator (Invoices & Addendums), Staff Verification, Staff & Admins, Docs | Operational settings/directory editing restricted. |
| **Limited Staff (`staff`)** | Overview Dashboard, Housekeeping & Tickets, Add-on Services, Usage Guide & Docs | Cannot access Tenants, Verification, Billing, Settings, or Admins. |
| **Department Admin (`admin`)** | Overview, Usage Guide & Docs, plus routes mapped to granted `departments[]` (`tenants`, `notifications`, `addons`, `housekeeping`/`maintenance`, `billing`/`finance`, `operations`) | All unassigned module routes redirect to `/dashboard`. |

---

## 2. Overview Dashboard, Header Tools & CSV Exports

- Monitor **Active Residents**, **Pending Check-Ins**, **Open Tickets**, and **Pending Add-ons**.
- Track verification readiness under **Staff Verification Overview**, read **Key Policy Reminders**, and review the **System Activity Feed**.
- Use top header controls on any `/dashboard` page to search globally, export CSV datasets (**Monthly**, **Custom Range**, or **All-Time**), open **Policies & FAQ**, or open **App Guide**.

---

## 3. Tenants Directory & Suite Inventory

- Approve or decline **Stay Extension Requests** directly from the top review queue.
- Filter by `All`, `Checked-In`, `Pending`, `Ended Leases`, `Checked-Out`, use the **Check-In & Check-Out Calendar Filter**, or configure **Multi-Column Sort Manager**.
- Expand any row for **Resident Profile**, **Pending Suite Allocation**, **Document & Contract Vault** (including 48h auto-wiped ID upload/review), **Stay & Extension History**, **Active Add-on Subscriptions**, and **Handover & Suite Inventory Manager**.
- To extend leases directly outside the resident queue, use **Staff Verification** or **Document Generator (Contract Extension Addendum)**.

---

## 4. Staff Verification Checklist, Lease Extensions & Check-Out TTL

- Verify each resident across 5 checkpoints (**Rent Received**, **Security Deposit**, **Admin Setup Fee**, **Handover Inspected**, **Departure Clearance**), each recording reviewer identity and timestamp under the **Zero-Calculation Verification Policy**.
- Use **Resident Lease Extension** to directly modify/extend lease duration, monthly/total rent, recalculated end date, deposit, and stay history.
- Use **Resident Departure & Check-Out** to set a **30-day** or **90-day** GDPR retention period and generate the resident `/retention` link.
- Run **Run TTL Purge** anytime to process expired checked-out accounts immediately.

---

## 5. Housekeeping Calendar & Maintenance Kanban Board

- **Housekeeping Schedule:** Switch between **List View** (showing the 24–48h Notice Check) and **Calendar View** (highlighting **Busy** days and clickable daily tasks), or click **Book Cleaning Service**.
- **Maintenance Tickets Board:** Manage tickets across **Kanban Board** lanes (*Unassigned / Open*, *Active Progress*, *Resolved logs*) or toggle **Status Dashboard** and **Unresolved Incident Visualizer** charts. Create tickets and assign responsible staff members.

---

## 6. Add-on Services Queue & Catalog

- Approve or reject items in the **Incoming Services Request Queue** (`Pending`, `Approved`, `Rejected`, `All`).
- Manage the **Seven Rocks Add-on Services Directory**: add new items, **Pause**/**Activate** visibility to residents, edit pricing/descriptions, or delete items.

---

## 7. Billing & Invoices

- Track **Paid Online**, **Paid at Desk**, and **Total Active Receivables**.
- Use the **Automated Due-Date Monitor System** (15-second polling) to spot nearing due dates and dispatch reminders.
- Filter by `Generated`, `Desk Requested`, `Paid`, `Pending`, or `Overdue`; sort across multiple columns (`Shift`+click headers); **Raise Manual Invoice** or **Upload Monthly Rental Invoice**.
- Select an invoice to **Send Invoice to Tenant** via email or open **Front Desk Payment Settlement** to confirm Cash/Card/Bank settlement and log the reference in **Desk Settlement Log**.

---

## 8. Internal Document Generator

- Switch between **Official Invoice Generator** (Finance/Super Admin) and **Contract Extension Addendum**.
- Enter resident details, dates, amounts, and VAT, review the live print-ready preview, export/print PDF, and sync extensions or save/send invoices to resident records.

---

## 9. Notification Center & Cloud Storage Audit

- **Email Broadcast Center:** Target `All Tenants`, `Specific Building`, `Specific Tenant`, or `Bulk Tenants`, optionally apply a preset template, and dispatch both in-app alerts and emails.
- **Cloud Storage & Email Audit:** Inspect Neon Postgres DB footprint, record counts, Cloudinary status, and SMTP/email delivery status.

---

## 10. Staff & Admins + Task Assignment

- Filter across `All Team`, `Staff`, and `Admins & Finance`.
- Super Admins can invite/manage staff roles and department arrays, toggle active status, and click **Assign Task to Staff** to track operational tasks.

---

## 11. Property Settings, Operational Locks & Policy CMS

- Configure **Enforce Long-Stay Focus Lock (6M - 1Y)** and **Enforce Housekeeping 24-48h Advance Window Notice**.
- Review mandatory active locks for **GDPR Check-Out Erasure & Anonymization** and **§ 50 DSG Audit Logging**.
- Update service pricing tiers and manage resident-visible vs internal staff Policy FAQs.
