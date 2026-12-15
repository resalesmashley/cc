# Careconnext Three Login Build

This version restores the public Careconnext landing page style and sets up three login paths:

- Organization Login: `org / org`
- Volunteer Login: `volunteer / volunteer`
- Admin Login: `admin / admin`

## Included
- Public landing page
- Organization dashboard
- Volunteer portal
- Admin dashboard
- Expanded volunteer management
- Volunteer intake form
- Events page
- Resource pages:
  - Resources to Share
  - Resources Requested
  - General Resources Available
  - Resources Utilized / Received with YTD counts

## How to run
Open `index.html` in your browser.

This version uses browser localStorage so you can test right away. It is ready to connect later to Supabase for real accounts and shared data.

## Case Management
Organization users now have a **Case Management** section in the left navigation. Select an existing client to maintain section-by-section service coordination records. Entries are stored locally in the browser under `cc_case_management_v1`, alongside the existing local client directory data.
## No-Account Client Intake

A new public `client-intake.html` page allows a client to complete intake without creating or signing into an account. On submission, the prototype automatically:

- creates a new record in the existing Clients directory with status `New`;
- records `Client Self-Intake` as the referral source;
- stores custom intake fields in the existing customizable client schema;
- pre-populates the Client Snapshot, Case Summary, and Priority Needs sections in Case Management; and
- keeps a local intake-submission audit record in `cc_client_intake_submissions_v1`.

### Important prototype limitation

This project currently has no backend server or shared database. Existing Careconnext records are stored in the browser's `localStorage`, so a client submission is available to the organization only when the public intake and organization portal are being used in the same browser storage context. A production deployment where clients submit from their own phones/computers requires a secure backend/database/API and authenticated organization access. The new intake flow intentionally preserves the current browser-only architecture instead of pretending cross-device transmission exists.


## Client account portal (updated)
- Public intake still works without an account.
- Clients can optionally create/login to an account from the intake header.
- Logged-in client pages: Dashboard, My Assistance, Messages, Documents, Resources, My Profile, and New Assistance Request.
- Browser demo persistence uses localStorage, consistent with the existing project architecture.
