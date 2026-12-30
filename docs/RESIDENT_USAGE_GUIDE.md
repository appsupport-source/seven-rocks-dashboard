# Seven Rocks GmbH — Resident Portal Usage Guide

Welcome to the official resident guide for the **Seven Rocks Resident Portal**.

Interactive in-app help is available at **`/docs`**.

---

## 1. Resident Login, Registration & Password Recovery

- **Resident Portal Login (`/`):** Enter your registered email and password, or click **Continue with Google** on `/` to open `/portal`. Authenticated sessions visiting `/` redirect automatically to `/portal`.
- **New Resident Application (`/`):** Click **New Resident? Sign Up & Apply Online** on `/` and optionally click **Sign up with Google (no password needed)** to pre-fill your verified Name and Email without setting a password, then complete **Apply for Resident Portal** to enter the Pending Onboarding Portal.
- **Invitation Onboarding (`/onboard?token=...`):** Invited residents use their secure one-time token link to set an account password meeting password complexity requirements.
- **Password Recovery (`/reset-password?token=...`):** Click **Forgot Password?** on `/`, enter your registered email address, and follow the emailed link to choose a new password.

---

## 2. 4-Step Onboarding Journey & Step 2 ID Upload

While your status is `Pending`, `/portal` shows a 4-step tracker:
1. **Apply Online:** Completed on application submission.
2. **Identity & PII Review:** Upload a clear **PDF, JPG, PNG, or WEBP** scan (max **25 MB**) of your passport or government ID using **Upload ID / Passport**. Documents are automatically wiped within **48 hours of upload** (or once reviewed by operations) under Austrian GDPR/DSG policy. If flagged, a rejection reason displays and you may re-upload.
3. **Unit Assignment:** Operations allocates your building and suite/room number.
4. **Check-in Verification:** Front desk verifies check-in (or escrow payment when billing is active) to transition your account to `Checked-In` and unlock all portal tabs.

---

## 3. Overview, Stay Extensions & Early Departure

- Check your **Checked-In Date**, **Contract End date**, **Monthly Base Rent**, **Lease Length**, **Escrow Deposit**, and **Co-Occupancy** status.
- **Stay Extension Request:** Propose extra months (`1–12`) or a custom end date with optional notes. While awaiting approval, a **Stay Extension Request Pending** notice displays. Approved extensions automatically update your Contract End date, lease length, and **Stay & Extension History**.
- **Early Departure Request:** Notify management if you plan to depart prior to your lease end date.
- Preview **Your Signed Lease Agreement & Documents**, **Active Add-on Services**, **Property Handover & Suite Inventory**, and **Seven Rocks Announcements**.

---

## 4. Add-on Services

- Browse **Seven Rocks Add-on Services Directory** across categories (*Fitness & Wellness*, *Equipment Kits*, *Bike & Mobility*, *Utilities & Laundry*, *Specialty / Others*).
- Submit requests and track status updates. Note the **24 hours to 48 hours** Subscription Activation Window.

---

## 5. Housekeeping Scheduling

- Book cleaning under **Book Professional Clean** choosing **Single Use**, **Bi-Monthly**, or **Monthly** frequency.
- Note the **24 hours to 48 hours** Housekeeping & Cleaning Activation Window; short-notice bookings may be flagged under advance notice rules.

---

## 6. Rent Invoices & Front Desk Settlement

- When resident billing is enabled (`FEATURES.residentBilling`), inspect the **Rent Invoices Ledger** with 5.5% residential rental VAT details, preview/print itemized PDFs, or submit a front desk settlement request (**Desk Payment Requested**).

---

## 7. Support Tickets, Terms & GDPR Export / Retention

- **Open Support Ticket:** Choose from 13 categories (*Plumbing*, *Electrical*, *Heating*, *Internet/Wi-Fi*, *Appliance*, *Key/Access*, *Payment/Billing*, *Cleaning*, *Pests*, *Noise*, *Lease/Extension*, *Check-out*, *Other*) and urgency level.
- **Terms & Policies:** Search house guidelines and FAQs.
- **Download My Data (GDPR Art. 15/20):** Export your structured JSON personal data archive directly from Overview or Terms & Policies.
- **Post-Checkout Retention (`/retention`):** Checked-out residents can open their retention link to verify their scheduled deletion date and toggle between **30-day** and **90-day** retention windows. (Invoices remain archived for 7 years per Austrian **BAO § 132**.)
