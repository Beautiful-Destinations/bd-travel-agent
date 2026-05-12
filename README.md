# BD Travel Agent Plugin

Full-service production travel planning for Beautiful Destinations. Handles multi-city routing, gear logistics, visa and drone regulations, seasonal intelligence, accommodation, ground transport, per diem, filming permits, carbon offsets, and multi-trip optimization.

## Components

### Command

- **/plan-production** - Run a full production planning workflow across all skills. Provide locations and constraints, get back a complete plan with budget spreadsheet.

### Skills (10)

| Skill | What it does |
|-------|-------------|
| **route-planner** | Find cheapest multi-city flight routing. Solves a constrained travelling salesman problem. Generates a .xlsx budget spreadsheet. |
| **seasonal-intel** | Weather, sunrise/sunset, cultural events, connectivity, and pricing impact for any destination. |
| **visa-and-regs** | Visa requirements, drone regulations and import taxes, special equipment rules by country. |
| **gear-logistics** | Compare checked baggage vs freight shipping vs local rental for production equipment. |
| **accommodation** | Hotel rate estimates, production-friendly criteria, and booking strategies for short windows. |
| **ground-transport** | Airport transfers, daily shoot transport, vehicle selection, and fixer recommendations. |
| **per-diem** | Meal and incidental expense rates by city (US State Dept M&IE rates). |
| **carbon-offsets** | CO2 emissions calculation for flights and ground transport, offset provider comparison. |
| **multi-trip** | Cross-production routing optimization, shared leg detection, back-to-back scheduling. |
| **permits** | Filming permit requirements, costs, lead times, and tracking by country and city. |

## Usage

### Full production plan
Type `/plan-production` followed by your locations and constraints:
```
/plan-production Mayan Riviera, LA, and Kyoto from NYC, May 2026, 4 crew
```

### Individual questions
Each skill triggers on natural language. Examples:
- "Do we need a visa for Bali?" (visa-and-regs)
- "What's the per diem for Tokyo?" (per-diem)
- "Should we ship gear or check it to Mexico?" (gear-logistics)
- "When's the best time to shoot in Iceland?" (seasonal-intel)
- "Do we need a filming permit in Dubai?" (permits)
- "How do we get around in Marrakech?" (ground-transport)

## Defaults

The plugin assumes BD's typical production profile unless told otherwise:
- Crew size: 4
- Checked bags: 2 per person
- Booking window: 2-4 weeks ahead
- Date flexibility: narrow (+/- 3 days)
- Days on ground: 3 per location
- Fare class: economy
- Origin: NYC

## Setup

No external API keys or configuration needed. The plugin uses web search for current flight prices and permit information.

## Version

2.0.0 - Full plugin with 10 skills and 1 orchestrator command.
