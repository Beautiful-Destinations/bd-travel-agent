# Carbon Offset Reference

Calculate CO2 emissions for production travel and provide offset options for sustainability reporting.

## Why this matters for BD

Clients increasingly ask about the environmental impact of production travel. Having emissions data ready for proposals and wrap reports is becoming a standard expectation, especially for European and sustainability-focused clients.

## Calculating flight emissions

### ICAO methodology (simplified)

The International Civil Aviation Organization provides the standard methodology. The key factors are:

**Emissions per passenger per km (economy class):**
- Short-haul (under 1,500km): ~0.156 kg CO2 per km
- Medium-haul (1,500-4,000km): ~0.131 kg CO2 per km
- Long-haul (over 4,000km): ~0.115 kg CO2 per km

Long-haul is more efficient per km because takeoff and landing (the most fuel-intensive phases) are a smaller proportion of the total flight.

**Class multipliers:**
- Economy: 1x
- Premium economy: 1.5x
- Business: 2.5-3x
- First: 4x

These reflect the larger seat footprint - a business class seat takes up 2.5-3x the floor area of economy, so each passenger bears a proportionally larger share of the plane's emissions.

### Quick calculation

For each leg: Distance (km) x Emissions factor (kg CO2/km) x Class multiplier x Number of crew = Total kg CO2

**Common route distances (approximate great circle):**
| Route | Distance (km) | Category |
|-------|--------------|----------|
| NYC - London | 5,570 | Long-haul |
| NYC - LA | 3,970 | Medium-haul |
| NYC - Tokyo | 10,850 | Long-haul |
| LA - Tokyo | 8,820 | Long-haul |
| LA - Cancun | 2,500 | Medium-haul |
| London - Marrakech | 2,400 | Medium-haul |
| London - Dubai | 5,480 | Long-haul |
| London - Cape Town | 9,670 | Long-haul |
| Dubai - Bali | 6,370 | Long-haul |
| NYC - Cancun | 2,580 | Medium-haul |

### Example calculation

Production: 4 crew, economy, NYC > Tokyo > LA > Cancun > NYC

| Leg | Distance | Factor | CO2/person | CO2 total (4 crew) |
|-----|----------|--------|-----------|-------------------|
| NYC-Tokyo | 10,850 km | 0.115 | 1,248 kg | 4,992 kg |
| Tokyo-LA | 8,820 km | 0.115 | 1,014 kg | 4,058 kg |
| LA-Cancun | 2,500 km | 0.131 | 328 kg | 1,310 kg |
| Cancun-NYC | 2,580 km | 0.131 | 338 kg | 1,352 kg |
| **Total** | | | **2,928 kg** | **11,712 kg** |

That's roughly 11.7 tonnes of CO2 for the production's flights.

## Ground transport emissions

Much smaller than flights, but worth including for completeness:

- **Car/SUV:** ~0.21 kg CO2 per km
- **Van (Sprinter):** ~0.27 kg CO2 per km
- **Train:** ~0.04 kg CO2 per km (varies by country - electric trains in France/Japan are lower)

For most productions, ground transport adds 2-5% to the total carbon footprint.

## Offset options

### Voluntary offset providers

| Provider | Cost per tonne CO2 | Project types | Notes |
|----------|-------------------|---------------|-------|
| Gold Standard | $15-30 | Renewable energy, clean water, forest conservation | Most recognized standard globally. Good for client-facing reports. |
| Verra (VCS) | $10-20 | Various nature-based and technology solutions | Large registry. Variable project quality. |
| South Pole | $15-40 | Portfolio approach across project types | Swiss company. Works with many corporates. |
| Pachama | $15-25 | Forest conservation with satellite monitoring | Tech-forward approach. Transparent monitoring. |
| Climate Impact Partners | $20-50 | High-integrity offsets | Higher price but stronger verification. |

### Cost estimate for typical BD production

A 4-city international production generating 10-15 tonnes of CO2 would cost roughly $150-450 to offset through a recognized provider. This is a tiny fraction of the total production budget and is worth including as a line item.

## Presenting carbon data

### In the budget spreadsheet
Add a section in the Full Budget tab or a dedicated row:
- Line item: "Carbon offset (voluntary)"
- Calculation: Total tonnes CO2 x offset rate (suggest $25/tonne as default)
- This should appear in the Miscellaneous section, after travel insurance

### In client deliverables
If the client wants sustainability data, provide:
1. Total production travel CO2 (flights + ground transport)
2. Per-person average
3. Offset status (purchased/pending/not applicable)
4. Offset provider and project type
5. Comparison context: "This production's travel footprint of X tonnes is equivalent to Y average car-years of driving"

### Comparison benchmarks
For context:
- Average US person: ~16 tonnes CO2/year (all sources)
- Average European: ~6 tonnes CO2/year
- One transatlantic round trip (economy): ~1.5-2 tonnes CO2 per person
- Average new car: ~4.6 tonnes CO2/year

## Reducing emissions (beyond offsets)

Flag these options where relevant:
- **Direct flights over connections:** A nonstop emits 10-20% less than a one-stop on the same route (avoiding extra takeoff/landing cycle)
- **Newer aircraft:** A350 and 787 are roughly 25% more fuel-efficient than older 777s and 767s. When two routes are similar in price, note which has newer equipment.
- **Train alternatives:** For European legs under 4 hours (London-Paris, Barcelona-Madrid, Rome-Milan), trains produce ~80% less CO2 than flying and are often faster door-to-door.
- **Crew size discipline:** The single biggest lever is not sending more people than needed. Each additional crew member roughly adds another 2-3 tonnes for a multi-city international production.
