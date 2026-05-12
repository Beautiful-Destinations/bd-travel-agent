---
name: per-diem
description: >
  Look up per diem rates for meals and incidentals by city or country. Use when anyone asks
  "what's the per diem for [location]", "meal budget", "M&IE rates", "food costs",
  "daily allowance", "per diem rates", "how much should we budget for food",
  or any question about meal and incidental expenses for crew travel.
---

# Per Diem

Provide meal and incidental expense (M&IE) rates for production budgeting.

## Default source

US State Department M&IE rates. Read `references/per-diem-rates.md` for the full table covering ~25 international cities and US domestic.

Rates change yearly. For locations not in the reference table, search for the current US State Dept rate.

## Budget formula

```
Per diem = (Daily rate x Shoot days x Crew) + (Daily rate x 0.75 x Travel days x Crew)
```

Travel days get 75% of the full rate (partial day).

## Scale check

Per diem is a big line item. A 4-city, 12-day, 4-person production easily hits $4,000-6,000. Flag this to the user.

## Saving tips

- All-inclusive hotels in beach destinations can eliminate per diem
- Serviced apartments with kitchens cut per diem 30-40%
- Southeast Asia and Latin America: actual spend is often 50-70% of the official rate
- Japan convenience stores (7-Eleven, Lawson) serve full meals for $5-8

## UK crew note

HMRC rates are much lower than US State Dept rates and are tax thresholds, not cost guides. For budgeting UK crew, use State Dept rates for actual costs and note HMRC rates separately for tax purposes.
