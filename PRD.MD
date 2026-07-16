# PRD — Occ Rentals

## 1. Product Summary

Occ Rentals is a SaaS platform for car rental agencies in Algeria. It combines:

- a public marketing page for the platform,
- an internal dashboard for agency operators,
- a public booking page for customers (one per agency).

The product helps agencies manage vehicles, bookings, clients, availability, maintenance, documents, and subscription access in one place, alongside a public booking page for their customers.

## 2. Product Goal

The main goal is to reduce manual work and booking mistakes while keeping the system simple enough for agencies to use on desktop and mobile.

The product must:

- make it easy for customers to find and book available vehicles,
- help operators manage the fleet and rental lifecycle,
- prevent booking conflicts,
- generate clean documents and booking records,
- show only the information needed for the current workflow.

## 3. MVP Principles

The MVP must follow these rules:

- Keep the user flow short and obvious.
- Prefer deterministic rules over complex automation.
- Do not invent data or assume missing values.
- Show only the fields and actions needed for the current step.
- If a rule cannot be applied safely, block the action and show a clear message.
- Keep all dates, prices, and statuses consistent across dashboard, booking flow, PDFs, and notifications.
- The backend is the final authority on every business rule (availability, pricing, permissions, subscription limits). The frontend may pre-validate for UX but never decides.
- The system informs the agency of business-relevant events and conflicts; it never automatically confirms, cancels, or completes anything that requires human judgment. The single exception to this rule is defined in §9.2.

## 4. Target Users

### 4.1 Agency Owner

Owns the agency subscription. Has unrestricted access to every dashboard area, including billing and team management. Owner accounts are never subject to permission checks.

### 4.2 Agency Employee

Invited by the Owner into the agency. Has access only to the dashboard areas and actions explicitly granted through permissions — unless granted Full Access, in which case access mirrors the Owner's in every respect, including billing and subscription management, with one exception: a Full Access Employee cannot manage or act upon the Owner (cannot remove or demote the Owner, cannot force an ownership transfer).

### 4.3 Customer

Browses agency vehicles, checks availability, creates a booking, and manages a booking by reference code. No account required.

## 5. Product Scope

### 5.1 In Scope

- Public agency landing page
- Availability search
- Booking flow
- Booking management by reference code
- Agency dashboard
- Vehicle management (Car & Vehicle Unit model)
- Rental management
- Client profiles
- Role-based access control for agency team members (Owner / Employee, permission-based)
- Maintenance tracking
- Notifications
- Subscription and billing
- PDF generation for booking and rental documents
- Email and WhatsApp-assisted sending
- Audit logging of business-critical actions (captured and stored; no viewer UI — see §5.2)

### 5.2 Out of Scope

- Full customer accounts and login (customers continue to use booking reference + name; no customer login)
- Custom domain support
- Drag-and-drop page builder
- Free-form landing page editing
- SMS automation
- WhatsApp Business API integration
- Electronic signatures
- Advanced analytics dashboards
- Audit log viewer/UI (business-critical actions are still captured and stored per §13/§19; a way to view that history is planned post-MVP)
- Complex automation beyond the defined MVP rules (no automatic confirmation or completion; the sole automatic cancellation case is defined in §9.2)

## 6. Core Information Architecture

The product has 3 main areas:

### 6.1 Public Page

The public page is the marketing and acquisition area for the product. It is the first place agencies visit to understand what Occ Rentals does, compare plans, and create an account.

The public page must:

- present the product clearly in a professional, conversion-focused way,
- explain the value of Occ Rentals for car rental agencies,
- show the available subscription plans and pricing,
- make registration fast and obvious,
- let existing agencies sign in to their dashboard,
- provide a simple way to contact support or request a demo if needed.

The public page should include:

- a strong hero section with a short value proposition and primary call to action,
- product overview sections that explain the main benefits,
- a features section that highlights the core platform capabilities,
- a pricing section with the standard plan and founding offer,
- a clear agency sign-up flow,
- a sign-in link for existing agencies,
- trust and clarity elements such as FAQs, support contact, and simple explanations of how the platform works.

The public page must stay simple, fast, mobile-friendly, and easy to understand. It should focus on conversion and should not expose internal dashboard details.

### 6.2 Dashboard Area

A secure internal dashboard where operators can:

- view overall status,
- manage rentals,
- manage fleet,
- manage clients,
- manage maintenance,
- send documents,
- manage team members and permissions (Owner or Full Access Employee),
- update settings.

### 6.3 Landing Page

A public agency page where customers can:

- search vehicles by date and location,
- see available vehicles,
- start a booking,
- manage an existing booking using booking reference + full name.

## 7. Vehicle Model: Car & Vehicle Unit

To avoid duplicated data across identical vehicles, the platform separates the commercial offer from the physical inventory.

### 7.1 Car (Commercial Offer)

Represents what the customer books. Shared across every identical physical vehicle:

- brand, model, display name, description,
- images,
- fuel type, transmission, seats, doors,
- base daily price,
- seasonal pricing.

Customers only ever see and interact with Cars — never plate numbers or individual vehicle identities.

### 7.2 Vehicle Unit (Physical Inventory)

Represents one physical vehicle owned by the agency. Belongs to exactly one Car. Stores information unique to that vehicle:

- plate number (unique per agency),
- insurance start/end dates,
- registration start/end dates,
- current location,
- permanent status (Active or Retired).

Maintenance history and operational history are linked to the Vehicle Unit, not the Car.

### 7.3 Rules

- A Car is created once; Vehicle Units are added to it afterward. Ten identical vehicles means one Car and ten Vehicle Units, not ten separate vehicle records.
- Images and pricing belong to the Car only.
- Insurance, registration, current location, and maintenance belong to the Vehicle Unit only.
- A Car appears on the public booking page if at least one of its Vehicle Units is available for the requested dates; otherwise it is hidden.
- Retiring a Vehicle Unit removes only that physical vehicle. The Car remains active as long as at least one active Vehicle Unit exists. Historical bookings against a retired unit are preserved.
- The dashboard may show a per-Car breakdown (e.g. "Picanto — 3 Units: 2 Available, 1 Reserved") that expands into individual units.

## 8. Main Workflows

### 8.1 Customer Booking Flow

1. Customer opens the agency public page.
2. Customer selects pickup location, return location, pickup date/time, and return date/time.
3. System shows available Cars (Cars with at least one available Vehicle Unit).
4. Customer selects a Car.
5. Customer enters contact details, Driver License Number, and notes.
6. Customer accepts the agency conditions.
7. System creates the booking with status New and generates a public booking reference. The booking does not reserve a vehicle at this stage.
8. Customer sees a confirmation page and can download a booking summary PDF.

### 8.2 Booking Management Flow

Customer can use the booking reference code and full name to:

- view booking details,
- cancel the booking only if the cancellation cutoff has not passed,
- update contact phone number,
- update the special note.

No date changes, vehicle changes, or location changes are allowed through self-service.

### 8.3 Operator Rental Flow

1. Operator creates a booking directly, or reviews an incoming customer request (status New).
2. Operator confirms the booking: the system re-validates availability, the operator assigns a specific Vehicle Unit, a pricing snapshot is generated, and the vehicle becomes reserved. Status changes to Confirmed.
3. Operator records vehicle handover when the customer picks up the vehicle. This is logged as a timestamp on the Confirmed booking, not a separate status.
4. Operator records the return and marks the booking Completed once the vehicle is back. Completion is always manual, so the agency can apply late fees, discounts, or notes first.
5. Operator can add notes, fees, and documents at any stage.
6. Any status change is reversible and always shown with a confirmation prompt before applying (e.g. Confirmed → Canceled → Confirmed again), with one exception: if the agency confirms a competing manual booking for the same Car and period while a customer's request is still New, the system automatically cancels that customer's New booking and notifies the operator. This is the sole automated status change in the system — see §9.2 and §3.

### 8.4 Fleet Flow

1. Operator creates a Car (commercial offer) with shared details and images.
2. Operator adds one or more Vehicle Units to the Car (plate, insurance, registration, location).
3. Operator sets the Car's base price and seasonal pricing.
4. Operator can block a Vehicle Unit for maintenance; the system prevents new confirmations against that unit during blocked dates.
5. Operator can retire a Vehicle Unit without affecting the Car or its booking history.

### 8.5 Client Flow

1. A client profile is created automatically during booking (public page or dashboard) by matching Driver License Number within the agency, or manually from the Clients page.
2. Operator edits contact details, ID/license data, status, and notes. Driver License Number is the client's identifier within the agency and is what the system uses to detect returning customers.
3. Operator sets client status: Active, VIP, or Blocked. Blocked clients cannot complete new bookings through any channel, including the public booking page. On the public page, a blocked client's booking attempt is rejected at submission, and the operator receives a warning notification — since a block may have been applied in error — rather than a live decision prompt, since no operator is present at the time of the attempt. From the dashboard, an operator attempting to create a booking for a Blocked client is warned directly and decides whether to unblock.
4. System keeps rental history linked to the client profile. Clients are archived rather than deleted, and historical bookings continue referencing archived clients.

## 9. Booking Lifecycle & Statuses

### 9.1 Statuses

- New
- Confirmed
- Completed
- Canceled

### 9.2 Rules

- A booking is created as New from either the public page or the dashboard. Both paths use the same validation rules. A New booking does not reserve a vehicle and never affects availability.
- Only the agency confirms a booking. Confirmation re-validates availability, assigns a specific Vehicle Unit, generates a pricing snapshot, and reserves the vehicle — protected by a database transaction so two simultaneous confirmations for the same Vehicle Unit cannot both succeed.
- Vehicle handover and return are recorded as timestamps within a Confirmed booking, not as separate statuses. This is what "rental overdue" detection is computed from.
- The agency manually marks a booking Completed after the vehicle is returned. This never happens automatically.
- A customer may cancel their own booking only before the cancellation cutoff. The cutoff is configured per agency in Settings (§14.6); if an agency has not set one, it defaults to 24 hours before pickup.
- The agency can change a booking's status at any time, always behind a confirmation prompt — status changes are reversible, since human mistakes must stay recoverable. The sole exception: if a competing manual booking is confirmed for the same Vehicle Unit and period while a customer's request is still New, the system automatically cancels that New booking and notifies the operator. This is the only automated status change the system performs anywhere, and the only exception to the principle in §3 that the system never automatically confirms, cancels, or completes.
- A confirmed pricing snapshot never changes after the fact, even if the Car's base or seasonal pricing changes later.

### 9.3 Booking Identifiers

Every booking has two identifiers:

- an internal UUID, used only inside the system,
- a public booking reference (e.g. `RNT-2026-000154`), used by customers, the agency, documents, and search.

Customers never see the internal UUID.

## 10. Availability Rules

Availability is never stored — it is computed on demand from Vehicle Units.

A Vehicle Unit is unavailable for a given period when:

- it is retired,
- it falls inside a Confirmed booking during the requested period,
- it is blocked for maintenance during the requested period,
- it is inactive due to subscription capacity limits (see §18.1).

A Car is available if at least one of its Vehicle Units is available for the requested dates.

New (unconfirmed) bookings never block inventory. The system must never allow two overlapping Confirmed bookings against the same Vehicle Unit.

## 11. Pricing Rules

Pricing must be easy to understand and consistent.

### 11.1 Base Logic

- Each Car has a base daily rate, inherited by every Vehicle Unit under it.
- The system calculates the total from the number of rental days.

### 11.2 Seasonal Pricing

- A Car may define seasonal pricing periods. A seasonal price overrides the base price for that day only.
- A rental spanning both seasonal and non-seasonal periods is priced day-by-day.
- Seasonal pricing periods for the same Car must never overlap.

### 11.3 Adjustments

The system may apply:

- duration discounts,
- location fees,
- airport pickup fees,
- manual price override by operator.

### 11.4 Manual Override

If an operator sets a manual final price, the system uses that value and stores a justification note in the booking record.

### 11.5 Pricing Snapshot

When a booking is Confirmed, the fully calculated price (base amount, seasonal result, discounts, fees, final total) is stored inside the booking. Later changes to the Car's base price or seasonal pricing never affect existing Confirmed bookings.

### 11.6 Pricing Output

Every quote, booking, contract, invoice, and confirmation page must show:

- base amount
- discounts
- extra fees
- final total
- amount paid
- remaining balance

## 12. Notifications

The system should show notifications for operational events such as:

- booking created
- booking confirmed
- booking automatically canceled because a competing manual booking was confirmed first for the same Vehicle Unit and period (the only automated cancellation the system performs)
- a Blocked client attempted a booking on the public page (flagged for the operator in case the block was applied in error)
- rental overdue
- vehicle maintenance due
- subscription expiring (3-day warning) and expiration alert (1-day)
- compliance dates approaching or expired

Notifications are informational only — the system never automatically confirms, cancels, or completes anything based on them, aside from the single exception in §9.2. Notification content must be short, clear, and linked to the relevant record.

## 13. Team & Access Control (RBAC)

- Personal accounts belong to people, not agencies. A person creates an account once; the agency Owner invites that account into the agency.
- Two roles: Owner and Employee. The Owner always has unrestricted access and bypasses permission checks. Employees only get the permissions explicitly assigned to them.
- Permissions use stable `feature.action` identifiers, independent of display language — e.g. `vehicle.create`, `booking.confirm`, `client.edit`, `settings.locations`, `reports.export`.
- An Employee may optionally be granted Full Access, which mirrors Owner-level access in every respect — including billing and subscription management — with one exception: a Full Access Employee cannot manage or act upon the Owner (cannot remove or demote the Owner, cannot force an ownership transfer).
- Permission changes take effect immediately on the next request — nothing is cached.
- If an Employee loses agency access, their personal account is not deleted; they simply lose access to that agency.
- An Owner cannot delete their account while they still own an agency — ownership must be transferred, or the agency deleted, first.
- Every important business action (vehicle changes, booking status changes, price changes, client edits, settings changes) creates an immutable audit record: user, agency, timestamp, action, entity, previous value, new value. In the MVP this record is captured and stored only — no dashboard view of the audit log is built; a viewer is planned post-MVP (see §5.2).

## 14. Dashboard Areas

### 14.1 Overview

Show a simple operational summary:

- revenue
- active rentals
- available vehicles
- vehicles in maintenance
- overdue rentals
- new bookings

### 14.2 Rentals

Operators can:

- filter rentals by status and source,
- open a rental detail view,
- edit booking details,
- add notes,
- cancel a booking,
- generate documents,
- create invoices,
- send messages.

### 14.3 Fleet

Operators can:

- create a Car (commercial offer) with shared attributes and images,
- add, edit, or retire individual Vehicle Units under a Car,
- view a per-Car availability breakdown and expand into individual units,
- block a Vehicle Unit's dates for maintenance,
- review vehicle activity.

### 14.4 Clients

Operators can:

- create and edit client profiles (also created automatically during booking via Driver License Number matching),
- set client status: Active, VIP, or Blocked,
- review rental history,
- view uploaded documents,
- add notes,
- archive a client (no hard delete).

### 14.5 Maintenance

Operators can:

- create maintenance tasks,
- attach receipts or invoices,
- block Vehicle Unit availability for maintenance dates,
- export maintenance records.

### 14.6 Settings

Settings should include:

- agency information
- operating hours
- active locations
- currencies
- languages
- rental conditions
- brand colors and logo
- booking enable/disable switch
- landing page configuration
- cancellation cutoff (hours before pickup; defaults to 24 if unset)
- subscription and billing settings

### 14.7 Team & Permissions

Owner or Full Access Employee. This role can:

- invite people into the agency as Employees,
- assign or revoke permissions per Employee,
- grant or revoke Full Access.

Only the Owner can transfer ownership or remove/demote the Owner's own account — this stays outside what Full Access grants.

## 15. Public Booking Page

Each agency is reachable at a dedicated URL of the form `occ-rent.com/agency_slug`. The slug is lowercase, alphanumeric with hyphens only, unique platform-wide, and excludes reserved words (e.g. `dashboard`, `admin`, `api`, `app`, `login`, `signup`, `settings`).

The public booking page is the customer-facing reservation flow for each agency. It must be conversion-focused, fast, and easy to use on mobile.

It should include:

- agency branding and a clear agency identity,
- a hero section with the key booking message,
- a search form for pickup and return location, date, and time,
- available vehicle results sorted by relevance and availability,
- vehicle cards with key details such as image, model, daily rate, category, and availability badge,
- a booking button for each available vehicle,
- contact links for the agency,
- agency rental policies and conditions,
- a WhatsApp contact button,
- language and currency selectors only when enabled by the agency.

Vehicle cards show Car-level information only. Plate numbers and other internal vehicle identifiers are never exposed to customers.

The page should be organized so that the customer can complete the search and booking flow without confusion. It should stay simple, readable, and consistent with the agency brand.

## 16. Documents

The system must generate:

- booking confirmation
- rental contract
- invoice
- receipt

Document rules:

- use agency branding
- include client, vehicle, date, location, and pricing details
- reference the public booking reference, never the internal UUID
- support Arabic RTL when Arabic is selected
- include a manual signature block for contract PDFs
- keep the layout printable and clean

## 17. Communication

The system should support operator-triggered communication:

- email with PDF attachment
- WhatsApp deep link with prefilled message

The system does not send automated WhatsApp Business messages in the MVP.

## 18. Subscription & Billing

### 18.1 Plans

- **Vehicle Capacity plan** — prepaid per billing cycle, 10 DZD per vehicle per day. The agency selects a number of vehicles to activate for the current cycle; cost = (selected vehicles) × (days in the cycle) × 10 DZD — e.g. 10 vehicles for a 30-day cycle = 3,000 DZD. This capacity is valid only for that billing cycle and must be reselected and paid again at each renewal; it does not carry over automatically.
- If the agency adds a vehicle beyond their currently-paid capacity mid-cycle, the new vehicle is created inactive. It becomes active once the agency pays a prorated activation fee: 10 DZD × days remaining in the current cycle.
- At renewal, if the agency selects fewer vehicles than their current active count, the agency manually chooses which specific vehicles go inactive before the downgrade takes effect. Deactivation blocks new confirmations against that Vehicle Unit; it does not interrupt a rental already in progress.
- **Unlimited plan** — flat 6,000 DZD/month, no capacity restriction or per-vehicle proration.

### 18.2 Activation & Billing Cycle

- Dashboard and public booking page access activate immediately after a verified payment.
- The billing cycle itself starts at the next local midnight; the remaining hours of the payment day are free. Every billing period runs midnight-to-midnight.
- Subscription changes only after a verified payment gateway webhook (Chargily for the MVP). The frontend payment result is never trusted.

### 18.3 Expiration Lifecycle

- 3 days before expiration: warning notification.
- 1 day before expiration: alert notification.
- After expiration: the agency enters read-only mode — viewing, printing, and reports stay available; creating, editing, confirming, and canceling are blocked.
- The Owner or a Full Access Employee may use a one-time, two-hour grace period per billing cycle to avoid accidental downtime from late payment.
- 4 days after expiration, the public booking page is disabled — customers can no longer create new bookings.

### 18.4 Billing Access & History

- Every payment creates an immutable billing history record.
- Only the Owner or a Full Access Employee can view billing history, upgrade plans, purchase capacity, or renew.

## 19. Data Handling and Limits

- Uploaded files must have file type validation.
- Image and attachment size should be limited to prevent abuse.
- Vehicle photo count is limited to a maximum of 5 images per Car.
- Business entities (Vehicle Units, clients) are never hard-deleted — they are retired or archived, so historical bookings, reports, and documents stay intact.
- Every important business action creates an immutable audit record (see Section 13).

## 20. Non-Functional Requirements

### 20.1 Reliability

- Daily background jobs check compliance dates and subscription dates.
- The system fails safely and avoids generating conflicting bookings.
- Booking confirmation is protected by database transactions so concurrent confirmation attempts for the same Vehicle Unit cannot both succeed.

## 21. Acceptance Criteria

The MVP is ready when:

- a customer can search vehicles and complete a booking,
- an operator can confirm, manage, and complete rentals, and only Confirmed bookings reserve inventory,
- confirmation always re-validates availability and assigns a specific Vehicle Unit,
- a Car with multiple Vehicle Units correctly aggregates availability and hides only when every unit is unavailable,
- availability prevents double-booking at the Vehicle Unit level,
- maintenance blocks scheduling on the affected Vehicle Unit only,
- client profiles, Driver License matching, and rental history work correctly, and Blocked clients cannot create bookings through any channel, including the public page,
- documents can be generated and reference the public booking reference, not internal identifiers,
- an Owner can invite Employees and assign permissions, and permission changes apply immediately,
- a Full Access Employee has Owner-equivalent access, including billing, except for managing the Owner,
- a superseded New booking is automatically canceled with the operator notified, and no other automated status change occurs anywhere in the system,
- Vehicle Capacity billing correctly charges per cycle, prorates mid-cycle additions, and lets the agency choose which vehicles go inactive on downgrade,
- an agency's public booking page is reachable at its assigned `occ-rent.com/agency_slug` URL,
- an expired subscription puts the agency into read-only mode and disables the public page after 4 days,
- the UI stays simple and consistent across public and dashboard views.

## 22. Product Direction

Occ Rentals should remain focused on one promise: help car rental agencies run faster with less manual work, fewer booking errors, and a clear booking experience for customers.
