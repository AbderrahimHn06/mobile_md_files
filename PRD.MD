# PRD — Occ Rentals (v5)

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
- The system informs the agency of business-relevant events and conflicts; it never automatically confirms, cancels, or completes anything that requires human judgment, with exactly one exception: the automatic Confirmed → Overdue transition defined in §9.2. Every other conflict the system detects — maintenance conflicts, competing bookings, reassignment conflicts — surfaces to the operator for a manual decision; the system never resolves them on its own.

## 4. Target Users

### 4.1 Agency Owner

Owns the agency subscription. Has unrestricted access to every dashboard area, including billing and team management, across every desk. Owner accounts are never subject to permission checks.

### 4.2 Agency Admin

Invited by the Owner into the agency. Has access mirroring the Owner's in every respect — across every desk, including billing and subscription management — with one exception: an Admin cannot manage or act upon the Owner (cannot remove or demote the Owner, cannot force an ownership transfer).

### 4.3 Agency Employee

Invited by the Owner or an Admin into the agency and assigned to one or more specific desks. Has access only to the dashboard areas and actions explicitly granted through permissions, and only within their assigned desk(s) — never agency-wide.

- An Employee holds exactly one permission snapshot, applied uniformly across every desk they are assigned to. There is no per-desk variation in an individual Employee's permissions.
- Even at the fullest possible permission grant, an Employee's access is capped at their assigned desk(s): they cannot reach agency-level Settings, billing, or any desk they are not assigned to. This ceiling is what distinguishes an Employee from an Admin — an Admin is agency-wide by definition, no matter how a desk-scoped Employee's permissions are configured.
- The one exception to desk-scoping: the Car catalog (brand, model, images, base and seasonal pricing — §7.1) is visible to every Employee agency-wide, regardless of desk assignment, since Cars are shared across desks and are not owned by any single desk. Only Vehicle Unit- and booking-level data are desk-restricted.

### 4.4 Customer

Browses agency vehicles, checks availability, creates a booking, and manages a booking by reference code. No account required.

## 5. Product Scope

### 5.1 In Scope

- Public agency landing page
- Availability search (browse by car with desk shown as a result, or browse by a chosen desk directly — see §8.1)
- Booking flow
- Booking management by reference code
- Agency dashboard
- Vehicle management (Car & Vehicle Unit model)
- Desk management
- Rental management, including Reschedule and Move (§9.4)
- Client profiles
- Role-based access control for agency team members (Owner / Admin / Employee, desk-scoped for Employees)
- Maintenance tracking, including the maintenance-conflict resolution flow (§8.4, §9.2)
- Notifications, tiered as Alert / Warning / Information
- Subscription and billing
- PDF generation for booking and rental documents
- Email and WhatsApp-assisted sending
- Audit logging of business-critical actions, including manual price overrides (captured and stored; no viewer UI — see §5.2)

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
- Complex automation beyond the defined MVP rules (the sole automated status change anywhere in the system is the Confirmed → Overdue transition defined in §9.2)
- Maintenance receipt/invoice attachments
- Maintenance record export
- Per-agency custom document templates (branding customization via logo/colors stays in scope — see §14.6; full template editing is deferred)
- Self-service subscription cancellation (see §18.5)
- Late-pickup detection and status (Overdue, per §9.2, covers late return only; a customer who has not shown up for a scheduled pickup is not tracked by any dedicated mechanism in the MVP)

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
- a pricing section with the standard plans and founding offer,
- a clear agency sign-up flow,
- a sign-in link for existing agencies,
- trust and clarity elements such as FAQs, support contact, and simple explanations of how the platform works.

The public page must stay simple, fast, mobile-friendly, and easy to understand. It should focus on conversion and should not expose internal dashboard details.

### 6.2 Dashboard Area

A secure internal dashboard where operators can:

- view overall status,
- manage rentals, including rescheduling or moving a booking to a different Vehicle Unit (§9.4),
- manage fleet, including an availability check area to search available cars by date, time, and maximum price (see §14.3),
- manage desks,
- manage clients,
- manage maintenance,
- send documents,
- manage team members and permissions (Owner or Admin),
- update settings.

### 6.3 Landing Page

A public agency page where customers can:

- search vehicles by date and time, either browsing across all desks or filtering to a specific desk (see §8.1),
- see available vehicles,
- start a booking,
- manage an existing booking using booking reference + full name.

## 7. Vehicle Model: Car, Vehicle Unit & Desk

To avoid duplicated data across identical vehicles, the platform separates the commercial offer from the physical inventory, and separates the physical inventory from the operational locations that serve it.

### 7.1 Car (Commercial Offer)

Represents what the customer books. Shared across every identical physical vehicle, across every desk in the agency:

- brand, model, display name, description,
- images,
- fuel type, transmission, seats, doors,
- base daily price,
- seasonal pricing.

Customers only ever see and interact with Cars — never plate numbers or individual vehicle identities. There is exactly one price record per Car (base price plus any seasonal pricing); price never varies by desk.

### 7.2 Vehicle Unit (Physical Inventory)

Represents one physical vehicle owned by the agency. Belongs to exactly one Car and, at any given time, exactly one Desk. Stores information unique to that vehicle:

- plate number (unique per agency),
- insurance start/end dates,
- registration start/end dates,
- current desk,
- permanent status (Active or Retired),
- activation status (Active or Inactive, driven by subscription capacity — see §18.2).

Maintenance history and operational history are linked to the Vehicle Unit, not the Car.

### 7.3 Desk (Operational Location)

Represents one physical operating point of the agency — the place a customer picks up and returns a vehicle. A Desk is a first-class entity with:

- name and address,
- coordinates, for display on the public booking page map (see §15),
- assigned Vehicle Units,
- assigned Employees,
- airport pickup/return settings (see §14.6),
- active/inactive status.

There is no separate "pickup desk" and "return desk." A booking has exactly one Desk, used for both ends of the rental — a Vehicle Unit is always picked up and returned at its own Desk; a Unit's Desk assignment can be changed by an operator (see §7.4), but a single booking never spans two Desks.

### 7.4 Rules

- A Car is created once; Vehicle Units are added to it afterward. Ten identical vehicles means one Car and ten Vehicle Units, not ten separate vehicle records.
- Images and pricing belong to the Car only, and are shared across all desks.
- Insurance, registration, current desk, and maintenance belong to the Vehicle Unit only.
- Billing (subscription capacity, §18.1) attaches to the Vehicle Unit, not the Car — a Car with three Units counts as three units of capacity, not one.
- A Car appears on the public booking page if at least one of its Vehicle Units, at any desk, is available for the requested dates; otherwise it is hidden.
- **Desk reassignment.** A Vehicle Unit's Desk assignment is mutable: an Owner, Admin, or permitted Employee can reassign a Unit to a different Desk at any time, **except** while that Unit has one or more bookings in Confirmed or Overdue status whose dates have not yet fully passed. In that case, reassignment is hard-blocked — the operator gets a message, not a resolution popup. The block clears only through one of the following:
  1. **Move** every blocking booking to a different Vehicle Unit at the same Desk (§9.4) — available for Confirmed bookings only, not for Overdue ones.
  2. **Cancel** every blocking booking.
  3. **Wait** for every blocking booking to reach Completed naturally.

  Rescheduling a blocking booking's dates does **not** clear this block — date changes alone do not resolve a Desk-reassignment conflict.

- Reassigning an **Inactive** Vehicle Unit's Desk is unrestricted by activation status — an Inactive Unit can be reassigned exactly like an Active one, and reassignment does not itself change activation status.
- Retiring a Vehicle Unit removes only that physical vehicle. The Car remains active as long as at least one active Vehicle Unit exists, anywhere in the agency. Historical bookings against a retired unit are preserved.
- The dashboard may show a per-Car breakdown (e.g. "Picanto — 3 Units: 2 Available, 1 Reserved") that expands into individual units, and may show which Desk each Unit currently belongs to.
- A Desk can be deactivated (see §18.1 for the billing-driven case). A deactivated Desk's in-progress rentals continue through to completion; it stops accepting new bookings, and Employees assigned to it lose desk-scoped access once deactivation takes effect.

## 8. Main Workflows

### 8.1 Customer Booking Flow

The customer reaches the same result — an available Car at a specific Desk, for a chosen period — through one of two entry paths.

**Option 1 — Car first, no Desk chosen upfront:**

1. Customer opens the agency public page.
2. Customer selects pickup date, return date, and a single time that applies to both pickup and return (the system enforces pickup time = return time; see §11.1). No Desk is selected at this step.
3. Customer may optionally filter results to only Desks offering airport pickup and/or return, without naming a specific Desk.
4. System shows available Cars (Cars with at least one available Vehicle Unit, at any Desk, for the requested period, checked against Confirmed and Overdue bookings only — see §10). Each Car's result shows which Desks — with their cities — currently have an available Unit of that Car.
5. Customer selects a Car, then selects one Desk from that Car's list of available Desks.

**Option 2 — Desk chosen upfront:**

1. Customer opens the agency public page.
2. Customer selects a specific Desk, then pickup date, return date, and a single shared pickup/return time.
3. If the selected Desk has airport pickup and/or return enabled, the customer may enable those options and sees the associated fees (§14.6).
4. System shows only Cars with at least one available Vehicle Unit at that Desk for the requested period.
5. Customer selects a Car.

**Both options converge on the same next steps:**

6. Customer enters contact phone number (required), WhatsApp number (optional, for international contact), Driver License Number, and notes.
7. Customer accepts the agency conditions.
8. System creates the booking with status New and generates a public booking reference, associated with the chosen Desk and Car. The booking does not reserve a Vehicle Unit at this stage — no specific Unit is attached to a New booking (see §9.2, §9.4).
9. Customer sees a confirmation page and can download a booking summary PDF.

Because a New booking is only checked against Confirmed and Overdue bookings at the moment of search and submission (§10), two customers can legitimately submit overlapping New bookings against the same limited Car/Desk capacity if both search before either is confirmed. This is expected behavior, not a defect — see §9.2 and §9.4 for how it is surfaced and resolved.

### 8.2 Booking Management Flow

Customer can use the booking reference code and full name to:

- view booking details,
- cancel the booking (available at any time before pickup — there is no cancellation cutoff),
- update contact phone number,
- update WhatsApp number,
- update the special note.

When a customer cancels their own booking, the operator receives a Warning-tier notification (§12), and the booking becomes inaccessible through the customer's self-service lookup afterward.

No date changes, vehicle changes, or Desk changes are allowed through self-service. (Rescheduling and Move, §9.4, are operator-only actions.)

### 8.3 Operator Rental Flow

1. Operator creates a booking directly, or reviews an incoming customer request (status New). Nothing about a New booking requires the operator to call the customer, but a call button is available on every booking, at every stage, for the operator to use at their discretion — verifying that a booking is genuine before confirming it is a normal part of how operators work, independent of any specific conflict.
2. If the New booking is one where **every** Vehicle Unit capable of fulfilling it is currently unavailable — whether because each is maintenance-blocked, or because a competing booking has already claimed the last remaining Unit — the booking is visibly flagged in the booking list (§9.2, §9.4), and clicking the call button surfaces the same conflict as a warning before the operator picks up the phone.
3. Operator confirms the booking: the system re-validates availability, the operator assigns a specific Vehicle Unit from the list of Units for that Car, a pricing snapshot is generated, and the vehicle becomes reserved. Status changes to Confirmed. If the operator selects a Unit that conflicts with a scheduled maintenance block, the maintenance-conflict flow (§8.4, §9.2) resolves before Confirm can complete. If the operator instead finds zero Units available at all for this booking, they resolve it via Cancel or Reschedule (§9.4) rather than Confirm.
4. Operator records vehicle handover when the customer picks up the vehicle. This is logged as a timestamp on the Confirmed booking, not a separate status.
5. If the vehicle is not returned by its scheduled return time, the booking automatically becomes Overdue (§9.2) — this is the one automated status change in the system.
6. Operator records the return and marks the booking Completed once the vehicle is back, from either Confirmed or Overdue. Completion is always manual, so the agency can apply the Manual Override (§11.4) for early or late actual returns, discounts, or notes first.
7. Operator can add notes, fees, and documents at any stage.
8. Any status change is reversible and always shown with a confirmation prompt before applying (e.g. Confirmed → Canceled → Confirmed again), except the automatic Confirmed → Overdue transition itself, which the operator resolves forward (to Completed) rather than reversing.

### 8.4 Fleet Flow

1. Operator creates a Car (commercial offer) with shared details and images.
2. Operator adds one or more Vehicle Units to the Car (plate, insurance, registration, Desk).
3. Operator sets the Car's base price and seasonal pricing — both are editable at any time; changes never affect the pricing snapshot of an already-Confirmed booking (see §11.5).
4. Operator can block a Vehicle Unit for maintenance, provided the Unit is Active (maintenance-blocking is unavailable for Inactive Units — see §7.2, §18.2 — since an Inactive Unit already cannot be booked for an unrelated reason, and the action is hidden in the UI rather than offered with no effect). Maintenance-blocking removes the Unit from public-facing availability search and from being shown as available for a New booking (see §10).

   **Maintenance-conflict resolution, at Confirm:** if an operator selects, at the Confirm step, a Vehicle Unit that has a maintenance block overlapping the booking's dates, a popup appears before Confirm completes, offering two paths:
   - **Path A (manual):** the popup shows that Unit's full activity calendar (bookings and maintenance both). The operator picks a new maintenance date directly. The system runs a final server-side validation before accepting it, to catch any overlap the operator may have missed reading the calendar.
   - **Path B (automatic):** the operator accepts, via a separate confirming popup, an automatic reschedule that moves the maintenance block to start the day after the booking's return date, keeping its original length. If that immediate slot is already occupied by something else, the system searches forward for the first available block of matching length on that Unit.

   Once either path resolves the conflict, Confirm proceeds. If the operator instead selects a non-conflicting Unit, none of this fires.

5. Operator can retire a Vehicle Unit without affecting the Car or its booking history.

### 8.5 Client Flow

1. A client profile is created automatically during booking (public page or dashboard) by matching Driver License Number within the agency, or manually from the Clients page.
2. Operator edits contact details, ID/license data, status, and notes. Driver License Number is the client's identifier within the agency and is what the system uses to detect returning customers. This matching is scoped per agency: the same person may hold separate, unlinked client profiles at different agencies on the platform.
3. Operator sets client status: Active, VIP, or Blocked. Blocked clients cannot complete new bookings through any channel, including the public booking page. On the public page, a blocked client's booking attempt is rejected at submission, and the operator receives a Warning-tier notification (since a block may have been applied in error) rather than a live decision prompt, since no operator is present at the time of the attempt. From the dashboard, an operator attempting to create a booking for a Blocked client is warned directly and decides whether to unblock.
4. System keeps rental history linked to the client profile. Clients are archived rather than deleted, and historical bookings continue referencing archived clients.

## 9. Booking Lifecycle & Statuses

### 9.1 Statuses

- New
- Confirmed
- Overdue
- Completed
- Canceled

### 9.2 Rules

- A booking is created as New from either the public page or the dashboard. Both paths use the same validation rules. A New booking is associated with a Car and a Desk, never a specific Vehicle Unit — Unit assignment happens only at Confirm (§9.4). A New booking does not reserve a vehicle and never affects availability.
- Only the agency confirms a booking. Confirmation re-validates availability, assigns a specific Vehicle Unit, generates a pricing snapshot, and reserves the vehicle — protected by a database transaction so two simultaneous confirmations for the same Vehicle Unit cannot both succeed.
- **Maintenance conflicts are detected and resolved at Confirm, not at New-booking creation** — a New booking has no Unit attached yet, so there is nothing to check for a maintenance conflict until the operator picks a Unit. See §8.4 for the full Path A/B resolution flow.
- **Zero-availability conflicts** (every Unit capable of fulfilling a New booking is currently unavailable, whether from maintenance or from a competing booking having claimed the last Unit) are flagged before Confirm is even attempted: the booking is visibly badged in the booking list, and the same conflict surfaces as a warning if the operator uses the call button. The operator resolves this via Cancel or Reschedule (§9.4) — not via Confirm, since there is nothing to confirm against.
- There is no automated cancellation of a New booking under any circumstance. Two New bookings may legitimately coexist for overlapping dates against the same limited capacity; this is expected, not an error condition (see §8.1, §9.4).
- Vehicle handover is recorded as a timestamp within a Confirmed booking.
- **Overdue.** The system checks every 2 hours for Confirmed bookings whose scheduled return timestamp has passed with no actual-return timestamp recorded. The instant this is detected, the system automatically transitions the booking from Confirmed to Overdue — no grace window, no operator action required. **This is the sole automated status change anywhere in the system.** Becoming Overdue fires an Alert-tier notification (§12). For every other purpose, Overdue inherits Confirmed's behavior:
  - it blocks its Vehicle Unit for availability purposes, exactly like Confirmed (§10);
  - it blocks Desk reassignment on its Unit, exactly like Confirmed (§7.4);
  - it exits to Completed the same way Confirmed does, once the operator records the actual return.

  Two actions are narrowed once a booking is Overdue, since the vehicle has already left: **Move is not available at all** on an Overdue booking (§9.4) — reassigning which Unit or Car fulfills a booking is meaningless once a specific vehicle is already out with the customer. **Reschedule is narrowed to the return date/time only** — pickup has already happened and cannot be changed.

  Late pickup (a customer who has not shown up by the scheduled pickup time) is a distinct situation with no equivalent detection or status in the MVP — see §5.2.

- The agency manually marks a booking Completed after the vehicle is returned, from either Confirmed or Overdue. This never happens automatically.
- A customer may cancel their own booking at any time before pickup. There is no cancellation cutoff. When a self-service cancellation occurs, the operator is notified (Warning tier) and the booking becomes inaccessible via the customer's self-service lookup afterward (see §8.2).
- The agency can change a booking's status at any time, always behind a confirmation prompt — status changes are reversible, since human mistakes must stay recoverable, with the sole exception of the automatic Confirmed → Overdue transition described above, which the operator resolves forward rather than reversing. This is the only automated status change the system performs anywhere.
- A confirmed pricing snapshot never changes after the fact, even if the Car's base price or seasonal pricing changes later — except where the operator deliberately recalculates it via Reschedule or Move (§9.4), which is a manual, operator-initiated action, not an automatic change.

### 9.3 Booking Identifiers

Every booking has two identifiers:

- an internal UUID, used only inside the system,
- a public booking reference (e.g. `RNT-2026-000154`), used by customers, the agency, documents, and search.

Customers never see the internal UUID.

### 9.4 Reschedule & Move

Two operator-only actions let a booking's assignment change after creation without canceling it outright.

**Reschedule** — changes a booking's dates.

- Available on New and Confirmed bookings for any reason, not only to resolve a conflict. On an Overdue booking, only the return date/time may be changed — pickup has already occurred.
- Changing dates always re-checks availability: for a Confirmed or Overdue booking, against its assigned Vehicle Unit; for a New booking (which has no Unit yet), by re-running the same Car-level availability search used at creation.
- If the new dates conflict with a **maintenance block**, the standard maintenance-conflict popup applies (Path A/B, §8.4).
- If the new dates conflict with a **competing Confirmed or Overdue booking** on the same Unit, the reschedule fails outright with a message. There is no alternate resolution path — the operator must choose different dates.
- If the new dates are valid, the price is recalculated (base, seasonal, adjustments) against the new dates. The operator is shown a popup comparing the original and recalculated price and chooses one:
  - accepting the new price updates both dates and price;
  - keeping the old price still moves the booking to the new dates, but holds the price at its original value — functionally a Manual Override (§11.4) applied against the new dates.
- Rescheduling a booking's dates does **not** clear a Desk-reassignment block on its Unit (§7.4) — that block requires Move, Cancel, or natural completion.

**Move** — reassigns a Confirmed booking to a different Vehicle Unit at the same Desk, which may belong to a different Car entirely.

- Available on Confirmed bookings only. Not available on New bookings (which have no Unit to move from) or Overdue bookings (the vehicle has already left with the customer, so reassignment no longer means anything).
- Re-checks availability on the target Unit for the booking's exact dates. If the target Unit is busy (Confirmed, Overdue, or maintenance-blocked) for that period, the move is refused. If no Unit at the Desk is available at all, Move fails with a message — there is no dedicated resolution mechanism for this case; the operator falls back to Cancel or waiting.
- If Move changes the booking's Car, the operator chooses to keep the original price or update it to match the new Car's pricing — same old-vs-new choice pattern as Reschedule.
- The customer is **not** notified when Move changes their Car. This is treated as an internal operational action, resolved verbally at pickup if needed. One consequence of this: a previously issued confirmation document (§16.1) can become inaccurate about which vehicle the customer will actually receive, with nothing in the system flagging that mismatch before pickup. This trade-off is accepted for MVP.

Both actions create a standard audit-log entry when executed, under the same unconditional rule as any other business action (§13) — previous value, new value, timestamp, operator. There is no exception for Reschedule or Move.

## 10. Availability Rules

Availability is never stored — it is computed on demand from Vehicle Units.

A Vehicle Unit is unavailable for a given period when:

- it is retired,
- it falls inside a Confirmed **or Overdue** booking during the requested period,
- it is blocked for maintenance during the requested period,
- it is inactive due to subscription capacity limits (see §18.2).

This hard filter always applies to public-facing availability search and to any Car/Unit shown as available before a booking exists — a maintenance-blocked Unit never advertises as available to a customer. It does not prevent a new booking from being created against an already maintenance-blocked Unit; that case is resolved at Confirm, not at search time (see §8.4, §9.2).

A Car is available if at least one of its Vehicle Units, at any Desk, is available for the requested dates.

New (unconfirmed) bookings never block inventory or affect what other customers see in search results — this is deliberate (see §8.1, §9.2). The system must never allow two overlapping Confirmed-or-Overdue bookings against the same Vehicle Unit; this guarantee is enforced identically whether the conflicting attempt comes through Confirm, Reschedule, or Move (§9.4).

## 11. Pricing Rules

Pricing must be easy to understand and consistent.

### 11.1 Base Logic

- Each Car has a base daily rate, inherited by every Vehicle Unit under it.
- Return time is always equal to pickup time at booking creation (see §8.1) — the system enforces this and does not offer an independent return-time input during booking. Every scheduled rental is therefore a whole number of days by construction, with no fractional-day or hours-based proration anywhere in the pricing model.
- The system calculates the total from the number of rental days.
- If the vehicle's actual return differs from the scheduled return (early or late, by hours or by full days), the price is adjusted using the Manual Override (§11.4) at the point of return — there is no automatic late-fee or partial-refund calculation in the MVP.

### 11.2 Seasonal Pricing

- A Car may define seasonal pricing periods. A seasonal price overrides the base price for that day only.
- A rental spanning both seasonal and non-seasonal periods is priced day-by-day.
- Seasonal pricing periods for the same Car must never overlap.
- Because every scheduled rental is a whole number of days (§11.1), a rental never contains a fractional day that could straddle a seasonal boundary ambiguously.
- Rescheduling or Moving a booking (§9.4) triggers the same day-by-day seasonal calculation against the new dates or new Car.

### 11.3 Adjustments

The system may apply:

- duration discounts,
- Desk-level fees, if any,
- airport pickup and/or return fees, set independently per Desk (see §14.6),
- manual price override by operator.

### 11.4 Manual Override

If an operator sets a manual final price, the system uses that value going forward — the booking record itself retains only the current (overridden) price, not the pre-override calculated value. A justification note may optionally be added and is stored with the booking record if provided, but is not required. Setting a manual override always creates a standard audit-log entry (§13) — previous price, new price, timestamp, operator — with no exception; this is how the original calculated price remains recoverable, through the audit trail rather than the booking record itself. This mechanism is also used to adjust price for early or late actual returns (§11.1), and to hold a booking's price steady across a Reschedule or Move that the operator chooses not to accept the recalculated price for (§9.4) — there is no separate late-fee or proration formula in the MVP.

### 11.5 Pricing Snapshot

When a booking is Confirmed, the fully calculated price (base amount, seasonal result, discounts, fees, final total) is stored inside the booking. Later changes to the Car's base price or seasonal pricing never affect existing Confirmed bookings, unless the operator deliberately triggers a recalculation via Reschedule or Move (§9.4) — an operator-initiated action, never automatic.

### 11.6 Pricing Output

Every quote, booking, contract, invoice, and confirmation page must show:

- base amount
- discounts
- extra fees
- final total
- amount paid
- remaining balance

## 12. Notifications

Notifications are grouped into three tiers:

- **Alert** — something is actively blocking an action or is actively wrong right now, and needs prompt attention. Alerts must be visually distinct in the dashboard and cannot be silently dismissed without at least one click acknowledging them.
- **Warning** — something is resolved or not yet urgent, but is worth the operator's attention soon.
- **Information** — a routine event, no action implied.

| Trigger                                                                                                   | Tier        |
| --------------------------------------------------------------------------------------------------------- | ----------- |
| Booking created                                                                                           | Information |
| Booking confirmed                                                                                         | Information |
| Customer self-cancels a booking                                                                           | Warning     |
| A Blocked client attempted a booking on the public page                                                   | Warning     |
| Rental becomes Overdue                                                                                    | Alert       |
| Vehicle maintenance due                                                                                   | Warning     |
| A booking conflicts with a scheduled maintenance block at Confirm, pending operator resolution (Path A/B) | Alert       |
| A New booking has zero available Units (maintenance or competing booking) and cannot be confirmed as-is   | Alert       |
| Subscription expiring (3-day warning)                                                                     | Warning     |
| Subscription expiration (1-day alert)                                                                     | Alert       |
| Compliance dates approaching                                                                              | Warning     |
| Compliance dates expired                                                                                  | Alert       |

Notifications are informational or action-prompting only — the system never automatically confirms, cancels, or completes anything based on them, aside from the single automated exception in §9.2 (the Confirmed → Overdue transition). Notification content must be short, clear, and linked to the relevant record.

## 13. Team & Access Control (RBAC)

- Personal accounts belong to people, not agencies. A person creates an account once; the agency Owner or an Admin invites that account into the agency.
- Three roles: Owner, Admin, and Employee.
  - The Owner always has unrestricted access across the whole agency and bypasses permission checks.
  - An Admin has access mirroring the Owner's across the whole agency, including billing, with one exception: an Admin cannot manage or act upon the Owner.
  - An Employee only gets the permissions explicitly assigned to them, and only within the Desk(s) they are assigned to. An Employee holds one uniform permission snapshot across all their assigned Desks — not a different set per Desk. Even with every permission granted, an Employee cannot reach agency Settings, billing, or any Desk they are not assigned to. The sole exception to Desk-scoping is the Car catalog (§7.1), which every Employee can view agency-wide regardless of Desk assignment.
- Permissions use stable `feature.action` identifiers, independent of display language — e.g. `vehicle.create`, `booking.confirm`, `booking.reschedule`, `booking.move`, `client.edit`, `settings.desks`, `reports.export`.
- Permission changes take effect immediately on the next request — nothing is cached.
- If an Employee loses agency access, their personal account is not deleted; they simply lose access to that agency.
- An Owner cannot delete their account while they still own an agency — ownership must be transferred, or the agency deleted, first.
- Every important business action (vehicle changes, booking status changes, price changes including manual overrides, Reschedule, Move, client edits, settings changes) creates an immutable audit record: user, agency, timestamp, action, entity, previous value, new value. This rule is unconditional — no business action is exempted from audit logging in the MVP. In the MVP this record is captured and stored only — no dashboard view of the audit log is built; a viewer is planned post-MVP (see §5.2).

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

- filter rentals by status (including Overdue) and source,
- open a rental detail view,
- edit booking details,
- reschedule a booking's dates, or move it to a different Vehicle Unit (§9.4),
- add notes,
- cancel a booking,
- generate documents,
- create invoices,
- send messages.

Bookings that cannot currently be confirmed as-is — because every Unit capable of fulfilling them is maintenance-blocked or already claimed by a competing booking — are visibly flagged in this list (§9.2, §9.4).

### 14.3 Fleet

The Fleet section contains two pages:

**Fleet Management** — operators can:

- create a Car (commercial offer) with shared attributes and images,
- add, edit, or retire individual Vehicle Units under a Car, including assigning or reassigning a Unit's Desk (subject to the reassignment rules in §7.4),
- view a per-Car availability breakdown and expand into individual units,
- block an Active Vehicle Unit's dates for maintenance (unavailable for Inactive Units — §7.4, §18.2),
- review vehicle activity.

**Availability Check** — operators can:

- search for available Cars agency-wide by entering a date/time period and an optional maximum price,
- see results across all Desks, with per-Desk unit availability shown for each matching Car.

This reuses the same underlying availability computation defined in §10.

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

- create maintenance tasks against Active Vehicle Units,
- block Vehicle Unit availability for maintenance dates,
- resolve maintenance conflicts raised at Confirm (§8.4) via the Path A/B flow.

### 14.6 Settings

Settings should include:

- agency information
- operating hours
- active desks
- currencies
- languages
- rental conditions
- brand colors and logo
- booking enable/disable switch
- landing page configuration
- **Airport Pickup**, configured per Desk:
  - enable airport pickup (on/off)
  - airport(s) served
  - airport pickup fee
  - enable airport return (on/off, independent of pickup)
  - airport return fee (independent of the pickup fee)

Billing is not part of Settings; it is its own top-level dashboard section (see §18).

### 14.7 Team & Permissions

Owner or Admin. This role can:

- invite people into the agency as Employees or Admins,
- assign an Employee to one or more Desks,
- assign or revoke permissions per Employee, within their assigned Desk(s),
- grant or revoke Admin status.

Only the Owner can transfer ownership or remove/demote the Owner's own account — this stays outside what Admin access grants.

## 15. Public Booking Page

Each agency is reachable at a dedicated URL of the form `occ-rent.com/agency_slug`. The slug is lowercase, alphanumeric with hyphens only, unique platform-wide, and excludes reserved words (e.g. `dashboard`, `admin`, `api`, `app`, `login`, `signup`, `settings`).

The public booking page is the customer-facing reservation flow for each agency. It must be conversion-focused, fast, and easy to use on mobile.

It should include:

- agency branding and a clear agency identity,
- a hero section with the key booking message,
- a search form for pickup/return date and time — interpreted as Africa/Algiers time regardless of the customer's own location or browser timezone (see §20.2) — with the choice to browse all Desks or filter to one specific Desk (see §8.1),
- available vehicle results sorted by relevance and availability,
- vehicle cards with key details such as image, model, daily rate, category, and availability badge — and, when browsing without a specific Desk chosen, which Desks (with cities) currently have an available Unit,
- a booking button for each available vehicle,
- a map showing the location of the selected Desk, once one is chosen,
- contact links for the agency,
- agency rental policies and conditions,
- a WhatsApp contact button, sticky-positioned at the bottom-right of the viewport, visible throughout the public booking page,
- language and currency selectors only when enabled by the agency.

Vehicle cards show Car-level information only. Plate numbers and other internal vehicle identifiers are never exposed to customers.

The page should be organized so that the customer can complete the search and booking flow without confusion. It should stay simple, readable, and consistent with the agency brand.

## 16. Documents

### 16.1 Document Generation Model

Documents are not stored as static files. Each document type has an underlying template that defines its layout and branding. When a document is generated, the system creates a snapshot of the relevant data (client, vehicle, dates, pricing, etc.) at that moment and associates it with the template version used. The rendered document is produced from this snapshot plus its template whenever it is viewed, printed, or sent — it is not pre-generated and stored as a fixed file.

This guarantees that a document always reflects the data as it was at the moment of generation, even if the underlying booking, client, or pricing information changes afterward — consistent with the pricing snapshot rule in §11.5. If agency branding or template design is updated later, previously generated documents continue to render using the template version that was current when they were created, not the updated one.

A previously generated document can become inaccurate about which vehicle a customer will receive if the booking is later reassigned to a different Car via Move (§9.4), since Move does not notify the customer or regenerate prior documents. This is an accepted trade-off for MVP, not an oversight.

For MVP, templates are platform-controlled; agencies apply branding only through existing Settings (logo, colors — §14.6). Per-agency custom templates are deferred (see §5.2).

### 16.2 Document Types

The system must generate:

- booking confirmation
- rental contract
- invoice
- receipt

### 16.3 Document Rules

- use agency branding
- include client, vehicle, date, Desk, and pricing details
- reference the public booking reference, never the internal UUID
- support Arabic RTL when Arabic is selected
- include a manual signature block for contract PDFs
- keep the layout printable and clean

## 17. Communication

The system should support operator-triggered communication:

- email with PDF attachment
- WhatsApp deep link with prefilled message
- a call button, available on every booking at every stage, for the operator to contact the customer at their discretion — used routinely to verify a booking is genuine before confirming, and specifically flagged with a conflict warning when the booking has zero available Units (§9.2, §9.4)

The system does not send automated WhatsApp Business messages in the MVP, and does not require or enforce that a call takes place before any status change — the call button is a convenience, never a system gate.

## 18. Subscription & Billing

### 18.1 Plans

- **Plan 1 — Vehicle Capacity** — prepaid per billing cycle, 10 DZD per Vehicle Unit per day. The agency selects a number of Vehicle Units to activate for the current cycle; cost = (selected units) × (days in the cycle) × 10 DZD — e.g. 10 units for a 30-day cycle = 3,000 DZD. This capacity is valid only for that billing cycle and must be reselected and paid again at each renewal; it does not carry over automatically. No limit on the number of Desks.
- **Plan 2 — Unlimited Units, 3 Desks** — flat 6,000 DZD/month. No Vehicle Unit capacity restriction. Capped at 3 active Desks; creating a 4th Desk while on this plan is blocked outright, with a message directing the agency to upgrade to Plan 3. There is no proration mechanism for Desks under this plan — it is a hard cap, not a per-day cost.
- **Plan 3 — Unlimited Units, Unlimited Desks** — flat 12,000 DZD/month. No Vehicle Unit or Desk capacity restriction.

### 18.2 Mid-Cycle Capacity & Plan Changes

- If the agency adds a Vehicle Unit beyond their currently-paid capacity mid-cycle (Plan 1 only), the new Unit is created **Inactive**. It becomes Active once the agency pays a prorated activation fee: 10 DZD × days remaining in the current cycle. An Inactive Unit cannot be confirmed against a new booking and cannot be blocked for maintenance (§7.4, §8.4), but can still be reassigned to a different Desk (§7.4) and does not interrupt any rental already in progress.
- **Mid-cycle upgrade between Plan 2 and Plan 3:** the agency pays the flat price difference between the two plans (e.g. Plan 2 → Plan 3 = 12,000 − 6,000 = 6,000 DZD), regardless of how many days remain in the current cycle. This payment converts the agency's unused plan value into a new day-balance at the new plan's daily-equivalent rate, which sets a fresh subscription-end date, calculated as follows:
  1. Value already consumed from the current plan: `current_plan_price × days_elapsed / cycle_length`.
  2. Remaining value pool after upgrading: `current_plan_price + price_difference − value_already_consumed`.
  3. New day-balance: `remaining_days = pool × cycle_length / new_plan_price`.
  4. New subscription-end date: `today + remaining_days`.

  This can extend the effective subscription-end date meaningfully past what the original cycle boundary would have been; this is intentional and is not capped.

- This mid-cycle conversion mechanism applies only between Plan 2 and Plan 3. An agency on Plan 1 cannot switch to Plan 2 or Plan 3 mid-cycle — a plan change away from Plan 1 is only available at renewal, since Plan 1 has no single fixed plan price for the formula to use (its cost scales with selected unit count).
- At renewal, if the agency selects fewer Vehicle Units than their current active count (Plan 1), the agency manually chooses which specific Units go inactive before the downgrade takes effect. Deactivation blocks new confirmations against that Vehicle Unit; it does not interrupt a rental already in progress.
- At renewal, if the agency moves to a plan with a lower (or newly-imposed) Desk cap than their current active Desk count, the agency manually selects which Desks go inactive before the downgrade takes effect, following the same pattern as Vehicle Unit downgrades (§7.4).

### 18.3 Activation & Billing Cycle

- Dashboard and public booking page access activate immediately after a verified payment.
- The billing cycle itself starts at the next Africa/Algiers midnight (see §20.2); the remaining hours of the payment day are free. Every billing period runs Africa/Algiers midnight-to-midnight.
- Subscription changes only after a verified payment gateway webhook (Chargily for the MVP). The frontend payment result is never trusted.

### 18.4 Expiration Lifecycle

- 3 days before expiration: warning notification.
- 1 day before expiration: alert notification.
- After expiration: the agency enters read-only mode — viewing dashboard data and reports stays available; creating, editing, confirming, canceling, rescheduling, moving, and generating or accessing documents (including previously generated ones) are blocked.
- The Owner or an Admin may use a one-time, two-hour grace period per billing cycle to avoid accidental downtime from late payment. During a lapse, this grace period is the only way to access documents, since document access is otherwise blocked in read-only mode.
- 7 days after expiration, the public booking page is disabled — customers can no longer create new bookings.

### 18.5 Billing Access, History & Cancellation

- Every payment creates an immutable billing history record.
- Only the Owner or an Admin can view billing history, upgrade plans, purchase capacity, or renew.
- Subscription cancellation is not a self-service dashboard action in the MVP. There is no "Cancel Subscription" control anywhere in the product. An Owner or Admin who wants to cancel the agency's billing plan must contact support externally (phone or email, outside the product). This is a business process, not a product feature.

## 19. Data Handling and Limits

- Uploaded files must have file type validation.
- Image and attachment size should be limited to prevent abuse.
- Vehicle photo count is limited to a maximum of 5 images per Car.
- Business entities (Vehicle Units, Desks, clients) are never hard-deleted — they are retired, deactivated, or archived, so historical bookings, reports, and documents stay intact.
- Every important business action creates an immutable audit record, with no exceptions (see §13).

## 20. Non-Functional Requirements

### 20.1 Reliability

- Daily background jobs check compliance dates and subscription dates.
- A dedicated job checks every 2 hours for bookings that have become Overdue (§9.2) — a separate, more frequent cadence than the daily job, since overdue detection has no grace window.
- The system fails safely and avoids generating conflicting bookings.
- Booking confirmation, Reschedule, and Move are all protected by the same database-transaction guarantee, so concurrent attempts to reserve the same Vehicle Unit for overlapping dates cannot both succeed, regardless of which action is used to attempt it.

### 20.2 Timezone

- The entire platform uses a single fixed timezone: **Africa/Algiers**. There is no per-agency timezone configuration.
- Every date/time picker on the public booking page represents Africa/Algiers time directly. A customer's selected pickup/return time is exactly what happens at the desk — the interface does not convert to or display the customer's own browser/local timezone.
- Every "day" referenced in billing calculations (§18) — cycle boundaries, mid-cycle proration, the mid-cycle upgrade formula — is an Africa/Algiers calendar day, midnight-to-midnight, consistent with §18.3.
- Overdue detection (§9.2) compares the current Africa/Algiers time against the booking's scheduled return timestamp, itself set in Africa/Algiers time per the booking flow.

## 21. Acceptance Criteria

The MVP is ready when:

- a customer can search vehicles and complete a booking through either entry path in §8.1 (car-first or Desk-first),
- an operator can confirm, manage, and complete rentals, and only Confirmed or Overdue bookings reserve inventory,
- confirmation always re-validates availability and assigns a specific Vehicle Unit,
- a Car with multiple Vehicle Units correctly aggregates availability across all Desks and hides only when every unit is unavailable,
- availability prevents double-booking at the Vehicle Unit level, and this guarantee holds identically across Confirm, Reschedule, and Move,
- a maintenance conflict detected when an operator selects a Unit at Confirm resolves via Path A (manual date, server-validated) or Path B (automatic reschedule to the first available slot) before Confirm can complete,
- a New booking with zero available Units (maintenance or competing booking) is visibly flagged in the booking list and surfaced again if the operator uses the call button, and is resolved via Cancel or Reschedule rather than Confirm,
- a rental automatically transitions from Confirmed to Overdue exactly 2 hours or less after its scheduled return time passes with no return recorded, and this is the only automated status change anywhere in the system,
- Reschedule and Move both re-check availability, apply the correct conflict-resolution path (maintenance popup, or flat failure for a competing booking), and correctly handle the old-price-vs-new-price choice,
- a Vehicle Unit's Desk cannot be reassigned while it has a blocking Confirmed or Overdue booking, and the block only clears via Move (Confirmed bookings only), Cancel, or natural completion — never via Reschedule alone,
- an Inactive Vehicle Unit can be reassigned to a different Desk but cannot be blocked for maintenance, and the maintenance action is hidden, not merely ineffective, in that state,
- every price change, including manual overrides, Reschedule, and Move, creates a standard audit-log entry with no exceptions,
- client profiles, Driver License matching (scoped per agency), and rental history work correctly, and Blocked clients cannot create bookings through any channel, including the public page,
- documents can be generated and reference the public booking reference, not internal identifiers, and are correctly reconstructed from a data snapshot plus the template version active at generation time,
- an Owner or Admin can invite Employees and assign permissions and Desk assignments, and permission changes apply immediately,
- an Admin has Owner-equivalent access, including billing, except for managing the Owner,
- an Employee's access is correctly restricted to their assigned Desk(s), with the Car catalog remaining visible agency-wide as the sole exception,
- Vehicle Capacity (Plan 1) billing correctly charges per cycle, prorates mid-cycle additions, and lets the agency choose which vehicles go inactive on downgrade,
- Plan 2's 3-Desk cap blocks new Desk creation once reached, mid-cycle Plan 2 ↔ Plan 3 upgrades correctly apply the day-conversion formula in §18.2, and Desk downgrades follow the same manual-selection pattern as Vehicle Unit downgrades,
- an agency's public booking page is reachable at its assigned `occ-rent.com/agency_slug` URL,
- an expired subscription puts the agency into read-only mode, blocks all document access and Reschedule/Move outside the grace period, and disables the public page after 7 days,
- no self-service subscription cancellation flow exists anywhere in the product,
- every date and time across the platform is interpreted and displayed in Africa/Algiers time with no exceptions,
- the UI stays simple and consistent across public and dashboard views.

## 22. Product Direction

Occ Rentals should remain focused on one promise: help car rental agencies run faster with less manual work, fewer booking errors, and a clear booking experience for customers.
