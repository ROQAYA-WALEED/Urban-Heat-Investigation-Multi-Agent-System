# UHI-MAS – Urban Heat Investigation Multi-Agent System

Seven cooperating agents investigate urban heat: hot spots, land-cover links, population exposure,
possible causes, mitigation and validation. **Phases 2–3: synthetic demo + real-data support. No API key needed.**

## Run
```bash
pip install -r requirements.txt
streamlit run app.py
python -m pytest tests     # or: python -m unittest discover -s tests
```

## Architecture
```
Coordinator ──task──▶ Temperature ─▶ LandCover ─▶ Population
     │                                   └──────┬──────┘
     │                                    CauseInvestigation ─▶ Mitigation
     └──────────────────────────────────────▶ Validation (checks everything)
```
- **Real agents:** each is a class with `run(bundle, results) -> AgentResult`. They share no hidden state;
  they read only earlier agents' results and every hand-off is logged on the `MessageBus`.
- **Failure handling:** `safe_run` turns crashes into `failed`; the Coordinator marks dependents `skipped`.
- **Calculations** live in `uhi/analysis.py` (pure NumPy/Pandas). No LLM is used in Phase 2.
- **Honesty rules:** hypotheses use "may contribute", carry numeric evidence and a bootstrap CI, and
  Validation always flags synthetic data and causation caveats.

## Dataset schema
Required: `cell_id, lat, lon, temperature_c`. Optional: `ndvi, built_up_fraction, population`.
Missing optional columns make the dependent agents skip, not crash.

## Folders
`app.py` dashboard · `uhi/data.py` data + synthetic generator · `uhi/analysis.py` maths ·
`uhi/agents/` the 7 agents · `uhi/messages.py` bus · `uhi/report.py` report · `tests/`

## Phase 3: using real data
1. **Quick test:** pick *City file* and open `SYNTHETIC_format_example.csv` (shows the CSV format; it is simulated).
2. **Real city:** run `gee/export_city_data.py Cairo` (needs a free Earth Engine account), download the CSV from
   Google Drive, put it in `data/`. Any file NOT named `SYNTHETIC_*` is treated as real.
3. **Your own file:** choose *Upload your own* (CSV or GeoJSON), map columns, set unit and temperature type.
- Satellite temperature is **land surface temperature**, not air temperature; the dashboard says so.
- The Map tab uses Folium (background tiles need internet; everything else works offline).
- Impossible values (e.g. NDVI > 1, negative population) become missing and are reported by the Validation agent.

## Phase 4: scenarios and optional LLM
- **Scenarios tab:** "what if NDVI rises by 0.1 in hot spots?" Fits temperature ~ NDVI + built-up on the loaded data
  and applies your change. Assumptions are listed on screen and in the report. It is a hypothetical estimate, not a forecast.
- **AI-polished report (optional):** paste a free Groq API key in the sidebar (or set `GROQ_API_KEY`). The LLM only rewrites the
  finished report; a guard flags any number it adds that was not in the original. Without a key everything still works.
  Model names change, so edit the Model box if needed (see console.groq.com/docs/models).
- **Tests:** `python -m pytest tests` (34 tests: analysis, agents, failures, loaders, scenarios, LLM guard, spatial methods, risk, driver model).

## Accuracy upgrade (UrbanLens steps 1-5)
- **Urban mask + rural reference** (`uhi/spatial.py`): hot spots are only searched inside built-up cells
  (built-up share >= 20 %, slider). Urban mean minus rural mean = surface urban heat island (SUHI). In desert
  cities this is often negative by day; the app says so instead of flagging the desert as "hot spots".
- **Getis-Ord Gi\*** finds clusters of hot cells, with a false-discovery-rate cut-off. The old citywide z-score
  is still available in the sidebar for comparison.
- **Spatial block bootstrap**: confidence intervals resample 5x5-cell blocks, not single cells.
- **Heat-risk score 0-100** (`RiskAgent`): geometric mean of heat, population and optional `vulnerability`,
  ranked within the city.
- **Driver model** (`uhi/model.py`, `DriverModelAgent`): gradient boosting vs straight line, scored with
  spatial cross-validation; permutation importance; scenarios can use either model.
- **Export script** (`gee/export_city_data.py`): any city (`--name X --bbox W S E N`), several summers,
  hemisphere-aware months, 5 km rural buffer, plus albedo, night LST, building height, water distance,
  elevation. Project from `EE_PROJECT` (default `urbanlens-517309`).
- New optional columns: `albedo, building_height_m, water_distance_m, elevation_m, lst_night_c, vulnerability`.

## Planting map (first tab)
- Grid map coloured by heat; the best tree-planting cells (top 10 %, adjustable) drawn in green, darker = higher priority.
- Planting priority (`uhi/planting.py`) = weighted ranks of heat, residents and low current greenery, urban cells only.
- Click anywhere on the map to open a report for that place; download it as HTML (print to PDF) or Markdown.
- Download all scored places as CSV. Needs `streamlit-folium` (in requirements).
- Run on Windows with `python -m streamlit run app.py`.

## Plan & route tab (Planning agent)
- **PSO site selection** (`uhi/optimize.py`): budget / cost per site = number of sites. Benefit = expected cooling
  for residents weighted by heat, with 35 % spill-over to neighbouring cells and no double counting.
  Validated against greedy, top planting score and random choice; on a tie the simpler method is credited.
- **ACO route**: closed inspection tour through the chosen sites, compared with nearest-neighbour; straight-line km.
  Download as CSV or GPX.
- **Before/after maps** with the same colour scale, plus hot cells and people in hot cells before/after.
- **City PDF report in English + Arabic** (`uhi/pdf_report.py`, fpdf2 + uharfbuzz). On Windows it uses Arial;
  set `URBANLENS_FONT` to another .ttf if needed.
- The app lists EVERY data file in `data/` and its subfolders (CSV, TSV/TXT, Excel, GeoJSON), real files first.
  If column names are not recognised, a "Column matching" box lets you pick them. Files named `SYNTHETIC_*` are simulated.
- Exports (place report PDF/HTML/Markdown and the city PDF) follow the sidebar "Report language":
  English + Arabic, English, or Arabic.

## Limitations (say these in your presentation)
Correlation is not causation; satellite temperature is surface, not air; cell-level population is an estimate;
scenario effects assume linear, causal relationships; results depend on the chosen city, season and resolution.
