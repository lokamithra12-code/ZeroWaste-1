# ZeroWaste
*Restoring Value. Reducing Waste.*

Impact edition — working website prototype for the Tatweer hackathon, Environment track. Designed for restaurants, cafeterias and commercial kitchens in Madinat Zayed, Al Dhafra, Abu Dhabi.

## Open the website
Double-click `index.html` or serve this directory using any static web server. No dependencies, installation or API key are required. Upload `index.html`, this README and `TESTING.md` to your GitHub repository to publish with GitHub Pages (Settings → Pages → Deploy from a branch → main → / (root)).

## What it does
- Public landing page with animated original SVG artwork, feature navigation, FAQ and live illustrative savings calculator.
- Kitchen advisor: five real, data-grounded decision questions using rule-based answers (not a live AI chatbot).
- Light/dark workspace themes, persistent preference, action completion progress and inventory sorting.
- Dashboard and daily action centre: prioritised waste risk and preparation actions.
- Inventory: add, edit, delete, search and filter ingredient batches, including cost, expiry, expected use and staff-confirmed safety status.
- Waste early warning: calculate predicted surplus before expiry and value at risk.
- Demand and purchasing: update recent sales and preparation buffer, generate a meal forecast and three-day purchasing suggestions.
- Menu rescue: rank illustrative recipes by potential at-risk stock usage.
- What-if simulator: compare preparation scenarios, ingredient costs, waste and potential shortages.
- Waste and outcomes: record measured waste, reasons and confirmed prevention outcomes; analyse root causes.
- Impact reporting: food quantities, ingredient values and optional user-provided environmental factors with sources; export CSV.
- Local workspace settings: change kitchen name, export JSON, restore demo data or clear all data.

## Calculation and safety notes
Predicted surplus = max(0, stock - daily expected batch use × days before expiry). Expiry-day use is conservatively excluded and stock is held for review. Held/expired stock is not eligible for use. Staff must confirm actual food safety, storage, handling and allergens; the app does not certify safety. Forecast = average of sales entries × (1 + preparation buffer), rounded up. Purchasing estimates use a three-day horizon and batch-level consumption. Recipes are examples, not complete recipes; verify demand and preparation safety. The simulator assumes unsold meals are wasted, and does not claim actual savings. Impact factors are optional, supplied by users with a source. Footprint retained estimates embodied resources, not directly measured local water or carbon savings. Do not sum overlapping recommendations or treat predictions as confirmed prevention. Logs do not automatically reduce inventory; update stock manually.

## Status and privacy
The initial data is fictional and clearly labelled. The site uses rule-based calculations, not a trained AI model or live AI API. Data stays in browser localStorage; there is no server, login, cloud sync or confidential-data protection. Browser storage may differ by browser/origin. Export a backup before clearing data. Advanced AI, integrations, approved surplus redistribution and multi-user access are future plans. Real-user validation remains pending.

## Suggested demo
1. Open Overview and inspect ingredient risks.
2. Add or edit a tomato batch and see risk recomputed.
3. Update historical meal sales and preparation buffer.
4. Open Menu rescue and compare suggested dishes.
5. Change values in the simulator and observe costs and shortages.
6. Log actual waste or a confirmed prevention outcome. Optionally enter environmental factors with a documented source.
7. Download the CSV report.

## Impact edition upgrades
- Interactive resource illustration and live surplus-gap calculator.
- Rescue Planner: enter a cap on **additional** confirmed portions and choose food mass or ingredient value as the priority. A greedy allocation tracks batch stock and risk across all chosen recipe portions, avoiding double-counting within a mission. Plans are not globally optimal, reservations, safety approvals or verified savings. Supporting ingredients may also be needed for normal production; verify stock and demand before acting. Save plans to the mission journal, mark reviewed, and record measured outcomes separately.
- Custom recipe book: enter kitchen-specific dishes, ingredient kg per portion and safety/allergen notes; both rescue tools use these templates alongside built-in examples.
- Evidence Lab: measured waste (kg) divided by meals served × 100; compare baseline and after-intervention intensity. Percentage reduction = (baseline − after)/baseline × 100, undefined at zero baseline. Save comparisons with method/limitations and user confirmation, then export a dedicated CSV. Example values are illustrative. Before/after results alone do not establish causation.
- Mobile workspace page selector, enhanced responsive design, light/dark mode and locally persisted journals.
- Core backup restore validates JSON and requires confirmation. This edition uses a separate storage key; to migrate Studio records, export JSON in Studio and restore core records in Impact. Restore replaces core records and clears custom recipes, mission and trial journals; full JSON export retains all data for reference, but the added journals are not re-imported by this prototype.

## AI disclosure
ChatGPT assisted in creating and testing the source code, documentation, design and deterministic calculation logic. No live AI API is used. Registered team members should review, understand and commit their own work and disclose AI assistance in the submission.

## Appearance and accessibility update
Both the landing page and workspace have labeled Light/Dark mode and Larger/Standard text controls. Preferences are saved in local storage when available; the choice follows the user between sections. The default remains light with standard text. Existing records and features are preserved.
---

## Latest Working Prototype

The team has since developed an updated version using Base44.

[Open the latest Zero Waste application](https://zero-waste-paradox.base44.app/)
