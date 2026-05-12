# Budget Template Specification

This describes the exact structure and formatting for the production travel budget .xlsx output.

## General formatting rules

- Font: Arial throughout
- Grid lines: hidden on all sheets
- Blue text (0,0,255) for editable input cells
- Yellow background (FFFDE7) for key assumption cells the user should change
- Green text (0,128,0) for cross-sheet references
- Dark navy (1B2A4A) for header bars and grand totals
- Medium blue (2D4A7A) for column headers
- Light gray (E8EDF5) for section dividers
- Alternating row backgrounds for readability (F5F7FA and FFFFFF)
- Green background (E8F5E9) for "on the ground" shooting days in itinerary
- Orange background (FFF3E0) for contingency line item
- All money values use $#,##0 format
- Percentages use 0.0% format
- All calculations must use Excel formulas, never Python-computed values

## Tab 1: Trip Overview

### Column layout
| Col | Width | Content |
|-----|-------|---------|
| A | 3 | Spacer |
| B | 6 | Leg number |
| C | 22 | Route / description |
| D | 22 | Carrier / flight info |
| E | 14 | Base fare / depart date |
| F | 12 | Bag 1 / arrive date |
| G | 12 | Bag 2 / stops |
| H | 16 | Per person total / flight time |
| I | 3 | Spacer |

### Sections (top to bottom)

1. **Title bar** (rows 2-3) - merged across B:H, dark navy background
2. **Key assumptions** (row 5+)
   - Crew size (editable, yellow highlight)
   - Checked bags per person (editable, yellow highlight)
   - Days on ground per location (editable, yellow highlight)
   - Total trip days (formula: days_on_ground * num_locations + travel_days)
3. **Itinerary table** - columns: Leg, Route, Carrier/Flight, Depart, Arrive, Stops, Flight Time
   - Flight legs get regular alternating backgrounds
   - Shooting days get green background
   - Include carrier name and flight number (or "nonstop" / "1 stop via [hub]")
4. **Flight costs per person** - columns: Leg, Route, Carrier, Base Fare, Bag 1, Bag 2, Per Person Total
   - Base fares in blue (editable)
   - Bag costs in blue (editable)
   - Per person total formula: =BaseFare + IF($BagsInput>=1, Bag1, 0) + IF($BagsInput>=2, Bag2, 0)
   - Subtotal row: sum of per person totals
   - Grand total row: subtotal * crew size (dark navy bar)
5. **Alternative carriers** - color-coded by leg, showing carrier, estimated fare, stops, notes
6. **Source note** - italic gray text noting where prices came from and search date
7. **Notes** - numbered list of practical tips

### Key formulas
- Total trip days: `=DaysOnGround*NumLocations+TravelDays`
- Per person flight total: `=BaseFare+IF($Bags>=1,Bag1Cost,0)+IF($Bags>=2,Bag2Cost,0)`
- Flights per person: `=SUM(all per person totals)`
- Total flights all crew: `=FlightsPerPerson*CrewSize`

## Tab 2: Full Budget

### Column layout
| Col | Width | Content |
|-----|-------|---------|
| A | 3 | Spacer |
| B | 32 | Category / line item |
| C | 16 | Per person or per unit cost |
| D | 14 | Quantity / nights |
| E | 14 | Crew or multiplier |
| F | 16 | Line total |
| G | 3 | Spacer |

### Sections

1. **Title bar** (rows 2-3)
2. **Crew size reference** (row 5) - pulls from Trip Overview with green text
3. **Flights** - references per-person totals from Trip Overview tab
   - Line total = per_person * qty * crew
4. **Accommodation** - per room/night rate
   - Rooms needed = ROUNDUP(crew_size/2, 0) for double occupancy
   - Line total = rate * nights * rooms
5. **Ground transport** - per vehicle, not per person
   - Airport transfers (round trip per location)
   - Daily transport (per day per location)
   - Crew multiplier = 1 (shared vehicles)
6. **Per diem / meals** - per person per day
   - Separate rates for each location (costs of living differ)
   - Travel day per diem (typically lower)
   - Crew multiplier pulls from crew size
7. **Miscellaneous**
   - Travel insurance (per person)
   - Visa / entry fees (per person, $0 if visa-free)
   - SIM / connectivity (per person)
   - Contingency: 10% of all subtotals above, orange background
8. **Grand total** - dark navy bar, sum of all subtotals
9. **Per person average** - grand total / crew size
10. **Budget breakdown** - category, amount, % of total

### Key formulas
- Flight line totals: `='Trip Overview'!PerPersonTotal * 1 * CrewSize`
- Accommodation: `=Rate * Nights * ROUNDUP(CrewSize/2,0)`
- Transport: `=Rate * Days * 1` (shared vehicles)
- Per diem: `=Rate * Days * CrewSize`
- Contingency: `=(FlightsSub + AccomSub + TransportSub + PerDiemSub + OtherMiscItems) * 0.10`
- Grand total: `=AllSubtotals`
- Per person: `=GrandTotal / CrewSize`

## Tab 3: Scenarios

A quick reference table comparing different crew sizes and bag configurations. This tab uses static values (not formulas) calculated from the model, because it represents hypothetical alternatives to the main budget.

### Layout
- 3-4 scenario columns (e.g., "2 crew / 1 bag", "4 crew / 2 bags", "6 crew / 2 bags")
- Rows: Flights, Accommodation, Ground Transport, Per Diem, Misc + Contingency
- Total row with dark navy background
- Per person row in italic gray

## Visa and weather flags

If the skill identifies visa requirements or weather risks, add a section between the itinerary and the flight costs sections (or as a separate row of callout boxes at the top of the Full Budget tab). Use distinct formatting:

- **Visa flags:** Orange/amber background with text like "Japan: No visa needed (90 days). Commercial filming may require work visa."
- **Weather flags:** Blue background with text like "Riviera Maya in May: Pre-hurricane season. Low rain risk. Best hotel rates."
- **Timing flags:** Yellow background with text like "Golden Week ends May 5. Depart Japan on/after this date to avoid peak pricing."
