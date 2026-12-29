importance: 5

---

# Shipping cost

An online shop offers three delivery options:

- **Pickup** from the store: free.
- **Standard**: 40, plus 10 per kilogram.
- **Express**: 80, plus 20 per kilogram. Same-day express costs 150 plus 20 per kilogram.

Model the options as a sealed interface `Delivery` with three records, and write `static double shippingCost(Delivery delivery)` using a `switch` with no `default`.

For a 2 kg parcel, the costs should be `60.0` (standard), `120.0` (express) and `190.0` (same-day express).

Then answer: what happens if someone later adds a `Drone` record to the `permits` list?
