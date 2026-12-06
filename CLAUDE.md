# Runner Fuel & Fluid Calculator

A single-page calculator for race and long-run fuelling. Everything is in `index.html` (inline CSS and JS, no build step, no dependencies). Open the file in a browser to use it.

## How it works

Inputs: body mass, distance, pace, temperature, sweat-rate category and a humid or full-sun toggle. `calc()` recomputes everything on each change and stores the result in `plan`, which the race card (`buildCard()`) and the sodium panel (`renderSodium()`) read.

The page has these sections: Your session, Conditions, Your plan (results, banners, gel timing, copy race card), then the gel recipe and sodium panel.

Fluid model (keep the on-page "How it is calculated" list in step with the code):
- Adjusted sweat rate = baseline x (1 + 0.025 x (temp - 18)), floored at 50% of baseline, x 1.15 with the sun or humidity toggle.
- Allowable deficit is a range: 2% to 3% of body mass.
- Replacement need = sweat loss - deficit, floored at 0. The 2% deficit gives the upper intake bound (`recMl`) and the 3% deficit the lower bound (`recMlLo`).
- Both bounds are capped at the gut absorption ceiling, `CEILING_L_HR` = 0.75 L/hr. `capped` refers to the upper bound.
- Cups assume 90 mL ingested per cup (`CUP_ML`).
- The "No fixed drinking plan needed" banner shows only when sweat loss fits inside the 2% envelope.

Carbohydrate: none under 45 min, 15 to 30 g at 45 to 75 min, 30 to 60 g/hr up to 150 min, then 60 to 90 g/hr. Gels are dosed in thirds of a 70 g flask.

Sodium: none under 90 min, optional up to 300 mg/hr at 90 to 150 min, then 300 to 600 mg/hr. The higher band also applies from 90 min if sweat loss reaches 2 L or it is 26 degrees C or hotter.

## Conventions

- Australian metric units (mL, L, g, mg, km, degrees C). Dates DD/MM/YYYY in prose.
- `index.html` uses CRLF line endings. Keep them, or the diff will touch every line.
- Ranges display as `lo-hi`, or as a single value when the two are equal (`rng()` helper).
- Keep it a single self-contained file.

## Change log

- 06/12/2026: the allowable deficit changed from a fixed 2% to a 2 to 3% range. Fluid intake, mL/hr, cups and the race card now show ranges.
