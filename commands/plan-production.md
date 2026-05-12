---
description: Plan a full production trip with flights, hotels, transport, and budget
allowed-tools: Read, Write, Edit, Bash, WebSearch, WebFetch, Grep, Glob
argument-hint: [locations and any known constraints]
---

Plan a complete production trip for Beautiful Destinations. The user will provide production locations and may provide dates, crew size, budget, or other constraints.

## Gather inputs

Confirm these with the user (use sensible defaults where not specified):

- **Production locations** - cities/regions to shoot (required)
- **Origin city** - departure and return point (default: NYC)
- **Dates or flexibility** - locked / narrow / moderate / wide (default: narrow, +/- 3 days)
- **Days on ground per location** - default: 3
- **Crew size** - default: 4
- **Checked bags per person** - default: 2
- **Booking window** - BD typically books 2-4 weeks ahead

## Execute each skill in order

Work through each area, loading the relevant skill for detailed guidance:

### 1. Route optimization (route-planner skill)
Find the cheapest multi-city routing. Search current fares. Calculate baggage costs. Recommend a route with reasoning.

### 2. Seasonal intelligence (seasonal-intel skill)
For each location: weather, sunrise/sunset, cultural events, connectivity, pricing impact. Flag anything that affects the shoot schedule.

### 3. Visa and regulations (visa-and-regs skill)
For each location: visa requirements for the crew's nationalities, drone regulations and import taxes, special equipment rules. Flag anything that needs lead time.

### 4. Filming permits (permits skill)
For each location: who grants the permit, lead time, cost, insurance requirements. Flag fast-track options given BD's short booking window.

### 5. Gear logistics (gear-logistics skill)
Compare check-as-baggage vs freight vs local rental for the production's equipment. Recommend the hybrid approach where appropriate.

### 6. Accommodation (accommodation skill)
Estimate hotel costs per location using shoulder-season rates. Flag serviced apartment alternatives for longer stays.

### 7. Ground transport (ground-transport skill)
Plan airport transfers and daily transport. Recommend driver vs self-drive per location.

### 8. Per diem (per-diem skill)
Look up M&IE rates for each location. Calculate total per diem cost.

### 9. Carbon offsets (carbon-offsets skill)
Calculate total CO2 emissions for all flights and ground transport. Provide offset cost estimate.

### 10. Multi-trip check (multi-trip skill)
If the user mentions other upcoming productions, look for shared legs and back-to-back routing opportunities.

## Build the budget spreadsheet

After gathering all cost data, generate a .xlsx budget spreadsheet with 4 tabs:
1. Trip Overview - itinerary, flight costs, route alternatives
2. Full Budget - all cost categories with formulas
3. Scenarios - crew size and configuration comparisons
4. Logistics Flags - visa, weather, permits, gear, connectivity summaries

Use the route-planner skill's budget template reference for the exact spreadsheet spec.

## Present results

Summarise conversationally before linking the spreadsheet:
1. Recommended route with reasoning (1-2 sentences)
2. Headline cost - total and per person
3. Key flags - visa, permits, weather, timing
4. Booking advice - which legs to lock in first, date shifts worth considering
