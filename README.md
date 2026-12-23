# Do wildfires show up in California's homeless counts?

An analysis of HUD homeless counts and CAL FIRE wildfire records for California's 44 Continuums of Care (CoCs), 2007–2024, and a test of whether AI models can estimate the relationship without seeing the counts.

**[Read the interactive report](https://research.danielguo.xyz/)** · [Reproduce the results](REPRODUCE.md) · Working draft

![Map of California's Continuums of Care shaded by 2024 homeless count, with that year's fire perimeters outlined in red](docs/dashboard-map.webp)

> **Correction, December 2026.** Claude results published here before December 7, 2026 came from trials that were not blind. They ran inside this project's folder, and the agent software loaded the project's notes, including earlier results, into the model's context. All three models were rerun on December 7 and every AI result below comes from that rerun. The affected files are kept and listed in [REPRODUCE.md](REPRODUCE.md#superseded-trials).

## Findings

**Fire barely registers in the counts.** Across 712 CoC-years, acres burned and the homeless count are essentially uncorrelated (Pearson r = 0.027). Structures destroyed gives the same answer (r = 0.003, n = 472). In a fixed-effects model, one of eight estimates is significant (p = 0.023), and it depends entirely on Butte County: without Butte, p = 0.94.

**A close average hid a wrong ranking.** Each model received only a region's fire history and estimated its correlation, ten times per prompt. With neutral wording:

| | Mean estimate | Rank agreement with observed (ρ) | ρ with structures destroyed |
|:--|--:|--:|--:|
| Observed | 0.06 | | −0.13 |
| Gemini 3.5 Flash-Lite | 0.04 | 0.02 | 0.68 |
| Claude Sonnet 5.5 | 0.11 | 0.06 | 0.08 |
| Gemini 3.1 Pro (preview) | 0.25 | 0.38 | −0.19 |

Flash-Lite matched the observed average but ranked regions by how destructive their fires were, an ordering the data does not show.

**The best ranking came from memory.** Gemini Pro was the only model whose ranking agreed with the observed one. Asked separately, it could recall much of HUD's count data, and once those recalled counts were held constant its agreement fell from 0.38 to 0.05.

**The leak changed the conclusion.** Inside the project folder, Claude's estimates tracked destruction at ρ ≈ 0.8. The same model and prompt in an empty folder gave 0.19 to 0.32.

## What this does not show

- It does not show that wildfire has no effect on housing loss. Point-in-Time counts miss many displaced people, such as those staying with relatives or in paid hotels.
- It cannot show that any single model estimate is wrong. Each observed correlation rests on at most 17 years, and only 3 of 40 confidence intervals exclude zero.
- The results describe three specific model versions on one day.

## How it works

```mermaid
flowchart LR
    HUD["HUD counts and<br/>CoC boundaries"] --> JOIN["Spatial join:<br/>fire to region and year"]
    FIRE["CAL FIRE perimeters<br/>and damage records"] --> JOIN
    JOIN --> TRUTH["Observed correlations<br/>and fixed effects"]
    JOIN -->|"fire history only"| MODELS["Three AI models,<br/>five prompts, ten trials"]
    TRUTH --> COMPARE["Compare estimates<br/>with observed"]
    MODELS --> COMPARE
    RECALL["Recall test:<br/>region names only"] --> COMPARE
    COMPARE --> SITE["Interactive report"]
```

Each fire's acreage is split between the CoCs it burned in, by area of overlap. The 2021 count is excluded because HUD let CoCs skip the unsheltered count that year and 36 of California's 44 did. The models never receive homeless counts, observed correlations or structure-damage records.

## Data sources

- **Homelessness**: HUD Point-in-Time (PIT), Housing Inventory Count (HIC), and CoC boundary data, via HUD-eGIS Open Data and huduser.gov (fetched in `we.py`).
- **Wildfire**: CAL FIRE FRAP historical fire perimeters, ≥1,000 acres, 2000–present, via ArcGIS FeatureServer (fetched in `fetch_fires.py`).
- **Geographic boundaries**: U.S. Census TIGER/Line CA state outline (fetched in `fetch_ca_outline.py`), used to clip fire perimeters and CoC boundaries to the actual state border.
- **Demographics**: American Community Survey 2019–2023 five-year tract tables, from the Census Bureau's keyless summary files (fetched in `build_coc_covariates.py`).
- **Insurance**: California Department of Insurance new, renewed, and nonrenewed homeowners policies by ZIP code, 2015–2021 (fetched in `build_coc_covariates.py`).

Fire acreage is attributed to CoCs by a spatial join (`join_fires_to_coc.py`): each fire perimeter is intersected against all 44 CoC polygons and its acreage is split proportionally where a fire straddles more than one CoC. This is what makes the correlation "real" — fires *within a CoC's boundary* — rather than a statewide fire-total vs. statewide-homeless comparison.

## Run it

View the report locally. It has to be served over HTTP because the page fetches its data files.

```bash
python3 -m http.server 8000
```

Recompute the main statistics from the checked-in data. No API keys are needed.

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python compute_fire_influence.py
.venv/bin/python compute_structures_damage_influence.py
.venv/bin/python compute_panel_fe.py
git diff --exit-code data/   # no output means the results match
```

<details>
<summary>Full pipeline, from raw downloads</summary>

Collect and join the data:

```bash
.venv/bin/python we.py                    # HUD: CoC boundaries + PIT/HIC/veteran CSVs -> data/
.venv/bin/python fetch_fires.py           # CAL FIRE FRAP: major fire perimeters -> data/ca_fire_perimeters.geojson
.venv/bin/python fetch_ca_outline.py      # Census TIGERweb: CA state border -> data/ca_state_outline.geojson (cached; skipped if already present)
.venv/bin/python clip_fires_to_ca.py      # clips fire perimeters to the CA outline (fires often spill across state lines)
.venv/bin/python simplify_boundaries.py   # simplifies + clips CoC boundaries to the CA outline -> data/ca_coc_boundaries.min.geojson
.venv/bin/python join_fires_to_coc.py     # spatial join: attributes fire acreage to CoC regions -> data/ca_fires_by_coc_year.csv
.venv/bin/python fetch_dins.py            # CAL FIRE DINS: structure-damage inspection points (2013+) -> data/ca_dins_structures.geojson
.venv/bin/python join_dins_to_coc.py      # spatial join: counts destroyed structures per CoC-year -> data/ca_structures_damage_by_coc_year.csv
.venv/bin/python build_coc_covariates.py     # ACS tract demographics + CDI insurance nonrenewals + fire totals per CoC -> data/ca_coc_covariates.csv
```

Observed relationship and its uncertainty:

```bash
.venv/bin/python compute_fire_influence.py       # ground-truth stats: per-CoC + statewide Pearson r/Spearman rho/linear fit -> data/ground_truth_fire_influence.json
.venv/bin/python compute_yearly_fire_influence.py # per-year (not pooled) cross-sectional Pearson r across all CoCs, + leave-one-out outlier check -> data/yearly_fire_influence.json
.venv/bin/python compute_structures_damage_influence.py # robustness check: same Pearson r/rho design, structures-destroyed (2013-2024) instead of acres-burned -> data/ground_truth_structures_influence.json
.venv/bin/python compute_panel_fe.py            # stricter check: two-way (CoC + year) fixed-effects regression, CoC-clustered SEs, acres + structures, lag0/lag1, log/level -> data/panel_fe_influence.json
.venv/bin/python analyze_pit_robustness.py  # benchmark rebuilt 4 ways: drop carried-forward unsheltered CoC-years, sheltered-only, per-CoC detrended, first differences -> data/pit_robustness.json
.venv/bin/python analyze_truth_uncertainty.py  # per-CoC Fisher-z CIs + sensitivity of gap results to noise in the observed r -> data/truth_uncertainty.json
```

AI experiment, December 7 rerun. Collecting new trials needs Claude Code and a `GEMINI_API_KEY`; analyzing the saved ones needs neither. `analyze_v2_rerun.py` takes several minutes.

```bash
.venv/bin/python ai_estimate_claude_cli.py   # Claude trials, run from an empty folder with tools off
.venv/bin/python ai_estimate_gemini.py --model gemini-3.5-flash-lite --condition v2 --clarified --temperature 1.0 --suffix _v2
.venv/bin/python ai_estimate_gemini.py --model gemini-3.1-pro-preview --condition v2 --clarified --temperature 1.0 --suffix _v2pro
.venv/bin/python analyze_v2_rerun.py         # -> data/v2_rerun.json
.venv/bin/python analyze_recall.py           # -> data/recall_test.json
.venv/bin/python build_site_data.py
.venv/bin/python build_site_v2.py            # -> site/data/v2_site.json
```

</details>

## Repository layout

| Path | Contents |
|:--|:--|
| `index.html`, `site/data/` | The report and the data it loads |
| `data/` | Joined datasets, saved model answers with their prompts, and computed results |
| `we.py`, `fetch_*.py`, `join_*.py` | Data collection and spatial joins |
| `compute_*.py` | Observed relationship |
| `ai_estimate_*.py`, `recall_test.py` | Model trials |
| `analyze_*.py`, `verify_ai_statistics.py` | Analysis and checks |

## License

Code is released under the [MIT License](LICENSE). The underlying data from HUD, CAL FIRE, the U.S. Census Bureau, and the California Department of Insurance remains subject to those sources' terms.
