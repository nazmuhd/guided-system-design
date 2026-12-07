# Examples reference

Open when: writing the data model or a crash-safe write flow.

### Good vs Bad Examples

**Example 1 - data model.**

**Bad:**
> Tables: users, events, bookings. Add indexes for performance. Handle concurrency with locks.

**Good:**
> `events(id, organizer_id, capacity, seats_taken, price_cents, starts_at, status)`
>
> `bookings(id, event_id, user_id, status, expires_at)`
>
> - Invariant: `seats_taken = confirmed + unexpired holds`, enforced by a check constraint plus the conditional update below.
> - One active booking per attendee: partial unique index on `(event_id, user_id) WHERE status IN ('held','confirmed')`.
> - `held` requires `expires_at` (check constraint).
> - Seat grab: `UPDATE events SET seats_taken = seats_taken + 1 WHERE id = $1 AND seats_taken < capacity` - 0 rows means sold out.
> - Rejected: advisory locks per event. Correct but more moving parts for the same guarantee.

The difference is not length. The good version has an invariant, a mechanism, a rejected alternative, and a failure signal.

**Example 2 - a write flow that survives a crash.**

**Bad:**
> Reserve the seat, then create the booking, then charge the card and mark it confirmed.

**Good:**
> 1. One transaction: insert the `held` booking and its idempotency row, then `UPDATE events SET seats_taken = seats_taken + 1 WHERE id = $1 AND seats_taken < capacity`. Zero rows rolls back all three.
> 2. Commit. A retry with the same key resumes at the payment step; it never re-enters step 1.
> 3. Create the PaymentIntent, store it, then fill in the stored response. A crash here leaves a `held` booking and a resumable key, not a seat leak.
> 4. Webhook: insert the event id, process, then set `processed_at`. A duplicate is ignored only once `processed_at` is set.

The bad version has no answer to "the process died between the seat and the booking". The good version names the transaction boundary, the resume point and the acknowledgement point.

