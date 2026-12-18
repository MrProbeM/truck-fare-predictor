# Truck Fare & Demand Predictor — Bangladesh routes (Demo)

**Live demo:** https://mrprobem.github.io/truck-fare-predictor/

Pick a route, truck type, load, date, season and booking urgency, and see an
estimated truck fare for Bangladesh routes with a **factor-by-factor
breakdown** — plus a 7-day demand outlook for the route — so both shipper and
truck owner can see *why* the price moved, not just one opaque number.

> **Demo with sample data.** Distances, coefficients and demand effects are
> illustrative sample values, labelled as such on the page. This is not a real
> fare quote and does not use any logistics company's live data.

## The problem

Truck fares in Bangladesh are negotiated trip by trip, mostly by phone. The
shipper does not know whether a quote is fair; the truck owner does not know
whether accepting today beats waiting for tomorrow's demand, or how much an
empty return trip should cost. Distance, load, fuel, season (harvest, Eid,
monsoon), day of week, urgency and backhaul probability all move the price —
but neither side sees the breakdown.

## What the demo does

- **Fare estimate with a likely range** for 14 Bangladesh hubs (Dhaka,
  Chattogram, Khulna, Rajshahi, Sylhet, Barishal, Rangpur, Cumilla,
  Narayanganj, Gazipur, Mymensingh, Bogura, Jashore, Cox's Bazar) and 5 truck
  types (1.5t pickup to 15t large truck, plus covered van).
- **Transparent breakdown table** — base fare (base + per-km × distance),
  load/utilisation factor, season/event, demand adjustment, urgency premium,
  backhaul discount and fuel adjustment vs a stated baseline. Every taka is
  attributed to a named factor.
- **7-day demand outlook** — demand index (0–100) per day from the trip date,
  with peak and cheapest-looking day called out; the Fri–Sat weekend dip is
  modelled.
- **Negotiation levers, stated plainly** — confirmed backhaul ≈ 12% off on
  long routes, urgency premium removed by booking ahead, half-empty truck
  warning, overload warning when load exceeds capacity.
- **Unit economics** — fare per km, per ton-km, and truck utilisation.
- **Four labelled sample trips** (normal corridor, pre-Eid urgent, harvest
  with backhaul, short-haul pickup) so the model's behaviour is visible
  immediately.
- **Copyable estimate summary** for sharing the numbers.

## How it works

**This demo:** a single self-contained `index.html` (hand-written CSS/JS, no
frameworks, no backend). The model is **rule-based with hand-set
coefficients**, stated on the page and visible in the source:

```
fare = (base + per-km × distance) × load factor
       × demand multiplier × urgency × backhaul discount
       + fuel adjustment vs ৳109/litre baseline
```

Demand index combines hub heat (port/industrial corridors run hotter),
day-of-week shape, season/event and truck-type adjustments, plus a small
deterministic per-route variation.

**Production concept:** the same product shape trained on real completed-trip
data — gradient-boosted regression on route, truck, load, day, season and
fuel features; backhaul probability estimated from the return market; and a
calibrated prediction interval (quantile regression) instead of this demo's
fixed ± band. The explanation layer (breakdown + outlook) stays, because that
is what makes a fare trustworthy to both sides.

## Honest limits

- This is a **rule-based demo, not a trained ML model**. Coefficients are
  illustrative, not fitted to real fares; sample distances are rounded road
  approximations, and non-Dhaka pairs use a rough triangle approximation.
- Tolls, loading labour, waiting time, permits and multi-drop trips are
  excluded. Festival/disruption effects are illustrative multipliers, not
  measured ones.
- The ± range is a fixed demo band, not a calibrated confidence interval.
- No real trip, customer or company data is in this repo.

## Built by

**Yeasin Ahammed** — Product Manager (fintech & logistics), Dhaka.
[yeasinahammed.com](https://yeasinahammed.com) ·
[GitHub](https://github.com/MrProbeM)

Part of AI Projects Week (13–19 December 2026): one AI project shipped to
GitHub every day.
