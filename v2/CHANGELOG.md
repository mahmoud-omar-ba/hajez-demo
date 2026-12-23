# Hajez v2 - changelog

**Version 2: the functional requirements.** Every screen, every state, every rule. Nothing is saved.

## What changed from v1, and why

- **Patient search and registration.** Most bookings are for someone already known. Search first, so a
  second record is not created for the same patient, which is how appointment histories get lost.
- **The eight booking states.** v1 showed three. A booking is requested, holds a slot for ten minutes,
  is confirmed, is attended, gets an outcome, and can be cancelled or missed. Each has an owner.
- **Appointment types and service lines.** A first visit, a follow-up, an urgent slot and a telephone
  consultation behave differently: slot length, referral need and reminders all change.
- **The booking checks.** Identity, referral, interpreter or access need, and the patient told what to
  bring. Without them a booking that needs a referral is held.
- **Escalations.** A booking that cannot be met through the normal route is escalated with a name and a
  time, not left in a queue.
- **Follow-up notes instead of edits.** A closed booking is read-only; what follows is a note.
- **Roles.** A referring clinic raises bookings and reads outcomes. A booking officer confirms and records
  attendance. A care navigator writes and closes outcomes. An administrator does neither.

## What is still missing

Nothing is saved. Every screen resets on reload and the numbers are sample values. Version 3 runs the
same screens against the dataset, saves changes, and writes the audit trail.
