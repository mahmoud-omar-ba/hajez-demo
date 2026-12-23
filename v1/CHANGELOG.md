# Hajez v1 - changelog

**Version 1: the proposed model.** Static screens, no data, no saving.

## What this version contains

- Three screens: booking intake, bookings and visits, outcome and close.
- One record per patient, one booking per appointment, one outcome per visit.
- The outcome keeps what was done and what happens next apart, and a signature is what sends it to the patient.
- The priority of a booking is visible wherever the booking appears.

## Why this shape

A patient books once and then deals with a clinic that did not take the booking. Version 1 puts the
booking, the visit and the outcome in one record, so the patient, the clinic and the region read the
same thing. The outcome is a signed document rather than a free-text note, because it is what the
patient keeps.

## What it leaves out

- Patient search and registration.
- The eight states a booking passes through, and who may move it.
- Validation, empty states and error handling.
- Escalations, follow-up notes, and the audit trail.

Version 2 specifies all of it. Version 3 makes it work against a seeded dataset.
