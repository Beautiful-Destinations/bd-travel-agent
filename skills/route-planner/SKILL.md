---
name: route-planner
description: >
  Find the cheapest multi-city flight routing for production travel. Use when anyone asks
  "what's the cheapest way to fly to these locations", "plan flights for a shoot",
  "route between production locations", "crew flights", "production flight budget",
  or lists cities and says "we need to shoot there". Also handles baggage cost modelling
  for production gear and builds the production travel budget spreadsheet.
---

# Route Planner

Find the most cost-effective flight routing for multi-city production shoots and build a budget spreadsheet.

## Inputs

### Required
- **Production locations** - cities/regions to shoot (order flexible unless specified)
- **Origin city** - departure and return point

### Has sensible defaults
- **Dates or date range** - Default: flexible/cheapest month
- **Date flexibility** - locked / narrow (+/- 3 days) / moderate (+/- 1 week) / wide (+/- 2 weeks). Default: narrow
- **Days on ground per location** - Default: 3 days
- **Crew size** - Default: 4
- **Checked bags per person** - Default: 2
- **Fare class** - Default: economy
- **Booking window** - BD typically books 2-4 weeks ahead, sometimes 1 week. Default: 2-4 weeks

### Optional
- **Must-hit dates** - locations locked to specific dates
- **Budget ceiling** - hard cap
- **Airline preferences** - loyalty programs, carriers to avoid

## Route optimization

Solve a constrained travelling salesman problem.

**Geographic logic is the first filter.** The biggest cost driver is creating illogical legs. Flying Cancun to Osaka costs far more than flying LA to Osaka - no direct service, the routing doubles back.

**Principles:**
- Keep legs flowing in one geographic direction
- Use hub cities as bridges (LA bridges Americas/Asia; Dubai bridges Europe/Asia; London bridges Americas/Europe)
- Identify and avoid the most expensive possible legs
- Transpacific and transatlantic legs dominate cost - optimise these first

**Process:**
1. List all location pairs. Estimate whether direct/nonstop service exists.
2. Identify expensive or impossible legs - cross-region connections with no directs.
3. Generate the 2-3 best candidate routes that avoid them.
4. Search current fares for each leg using web search. Search one-way tickets individually.
5. Compare total cost per route including baggage fees.
6. Recommend the winner with reasoning.

Search queries: "cheap flights [origin] to [destination] [month] [year] one way price" and check KAYAK, Expedia, Google Flights, Skyscanner.

## Short booking window strategies

Read `references/short-window-tactics.md` for detailed guidance. Key points:

- International fares hold steadier than domestic inside 3 weeks.
- US domestic spikes most at short notice. Southwest is the exception (prices hold, bags free).
- Search flexible dates aggressively - even 1-2 days of shift saves 20-30% close-in.
- Favour midweek travel (Tuesday/Wednesday).
- Check one-stop alternatives when nonstops have sold their cheap seats.
- Frame date flexibility as a concrete trade-off: "Flying 3 days later saves $X per person."

## Baggage cost rules

- **International long-haul:** Most full-service carriers include 1 free checked bag. Second bag $70-100.
- **US domestic:** $30-40 first bag, $40-50 second. Southwest: 2 free bags.
- **Ultra-low-cost:** Base fares look cheap but bags add $50-70 each.

For production crews, the cheapest base fare is often not the cheapest total cost. Always calculate all-in price.

## Budget spreadsheet

Generate a .xlsx using openpyxl. Read `references/budget-template.md` for the detailed spec. The spreadsheet has 4 tabs:

1. **Trip Overview** - assumptions, itinerary, flight costs, alternatives
2. **Full Budget** - all cost categories (flights, accommodation, transport, per diem, misc, contingency)
3. **Scenarios** - crew size and bag configuration comparisons
4. **Logistics Flags** - visa, weather, drone, connectivity, gear summaries

Use Excel formulas throughout, never hardcoded values. Run the xlsx skill's recalc script before delivering.

## Presenting results

Summarise conversationally before linking the spreadsheet:
1. Recommended route with reasoning (1-2 sentences)
2. Headline cost - total and per person
3. Key flags - visa, weather, timing issues
4. Booking advice - which legs to lock in first, date shifts worth considering. Don't say "book early" - focus on what's still controllable.
