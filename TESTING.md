# Impact edition — verification notes

The website was rendered and exercised in Chromium with Playwright. JavaScript passed Node syntax checking. The browser sandbox blocked navigation to normal URLs, so HTML was injected into a test page with an in-memory Storage shim. Exports were inspected by intercepting the generated file content; native persistence, native downloads and hosting still require verification in a normal browser. No live user trial has been conducted.

## New feature checks
- Resource illustration buttons update their selected state and explanation; live surplus-gap sliders update quantities and advice.
- Rescue Planner: both priority modes tested with 0, 1, 30 and 500 portions; allocated quantities and rescue amounts checked against each eligible batch and the demand cap. Save, mark reviewed, delete, and empty plan tested.
- Custom recipe: create, edit, delete; verified custom recipe appears in rescue allocation.
- Evidence Lab: 40% reduction, 20% increase, zero baseline edge case, save, archive, CSV content and delete tested.
- Core backup import: valid and malformed JSON tested; confirmation and restored workspace checked.
- All 12 workspace pages and landing page checked for document overflow at 360, 768 and 1440 px; mobile navigation selector exercised.

## Regression checks
The previous Studio browser test suite was rerun against this edition: landing calculators/FAQ/feature links, inventory add/edit/delete/search/filter/sort, action completion, forecast, menu, simulator, advisor, waste and outcome entry, environmental calculations, CSV/JSON content, profile, themes, reset, and responsive layouts (360, 390, 768, 1024, 1440 px for original views). Storage logic was tested with the shim and reconstructed state. No uncaught JavaScript errors were observed in the tested workflows. Not every possible input, browser or animation was exhaustively tested.

## Remaining checks
Open in a regular browser and confirm local data survives a reload and download files open. Test with at least two real kitchen users, document consent/feedback without personal identifiers, verify calculations against actual data, and publish through the registered team's public GitHub repository. Advanced AI, server accounts, live integrations, and approved redistribution are not implemented.

## Appearance update tests
- JavaScript syntax: passed.
- Light/dark and larger/standard text controls on landing and dashboard: passed in Chromium render harness.
- Preference synchronization across navigation and storage writes: passed using in-memory storage shim.
- Landing and dashboard horizontal overflow checks at 360, 390, 768, 1024 and 1440 px in large-text mode: passed.
- No uncaught JavaScript errors observed in these tests.
- Direct file navigation is blocked by the test browser; native persistence across reload and full accessibility audit are not verified. Real older-user validation remains pending.
