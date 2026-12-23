# Hajez v3 - changelog

**Version 3: the working version.** The same screens, against the seeded dataset, with saving.

## What changed from v2, and why

- **A real dataset.** 24 patients, 37 bookings, 24 visits, 19 outcomes, 16 appointment slots and a
  seeded audit trail. Every booking's dates follow from its state, so an attended booking has a
  confirmation before its attendance and a cancelled one has no outcome.
- **One place for the words.** Booking, service line, patient reference, visit and outcome come from
  the project configuration, not the code.
- **Persistence.** A booking raised in the intake screen appears in the list, survives a reload, and
  carries its audit entries. Reset returns the seed.
- **The visit and the outcome stay linked.** The visit panel and the outcome come from the same record,
  so an outcome cannot cite a visit that was never recorded.
- **The checks.** `node build/check.mjs` drives a browser through the flows end to end: create, validate,
  close, add a follow-up note, reset. Fifteen checks, all passing on the shipped data.

## What a reviewer should look at first

1. Open an attended booking, read the visit panel, then the outcome.
2. Close an outcome and confirm the booking becomes Closed on the list.
3. Switch to the referring clinic in the header and confirm the outcome is readable and not editable.
4. Try to close with an empty outcome text, and with the attestation unticked.

## Known limits

- No clinic system is called. The visit panel is a stand-in for the clinic record.
- Slot availability is seeded, not read from the clinics' own systems.
- The role switch is a demo convenience: it changes who the screen thinks you are, not what you may do.
