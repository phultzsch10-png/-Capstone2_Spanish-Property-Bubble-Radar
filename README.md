# Spain Property Bubble Radar
## Capstone 2 — Data Science Career Track | Springboard
**Author:** Paul Hultzsch | **Mentor:** Gaurav Laddha

---

## Project Overview

A Multi-Indicator Bubble Radar classifying 61 districts across Madrid, Barcelona, Valencia, and Málaga as **Bubble** or **Safe Haven** using four analytical pillars: Price Index, Sales Volume, Euribor, and Housing Effort (P60/P70/P80 income tiers).

The project includes a geopolitical shock simulation grounded in the Iran War (Feb 2026), tracing transmission from oil price shock → ECB policy reversal → differential district-level impact.

---

## Repository Structure

```
capstone2/
├── data/                              ← Raw source files
│   ├── raw_euribor.csv                  FRED EUR12MD156N quarterly
│   ├── raw_sales_madrid.csv             MITMA monthly Madrid sales
│   ├── raw_mortgages.csv                AHE monthly mortgage data
│   ├── madrid_2016_2026_final_quarterly.csv   Madrid quarterly master
│   ├── madrid_augmented_exuberance_data.csv   Madrid district prices
│   ├── Datos_de_la_serie_0504020100010.csv    MITMA district transactions
│   └── BCN_trimestral_20XX.xlsx/xls     Gencat quarterly district data (2013–2024)
│
├── outputs/                           ← Pre-built datasets (run NB01 to regenerate)
│   ├── four_city_master.csv             160 rows — 4 cities × 40 quarters
│   ├── master_61_districts_extended.csv 2,490 rows — full analytical master
│   ├── ml_master_long.csv               14,058 rows — ML-ready long format
│   ├── simulation_all_scenarios.csv     2,196 rows — 4 scenarios × 61 districts
│   └── price_forecast_2026.csv          244 rows — model nowcast 2026Q1-Q4
│
├── 01_data_wrangling.ipynb            Data sourcing, cleaning, encoding, ML dataset
├── 02_eda.ipynb                       7 exploratory visualisations
├── 03_modelling.ipynb                 3 models + nowcast/forecast
├── 04_simulation.ipynb                Iran War + 3 alternative scenarios
├── 05_dashboard.ipynb                 3 dashboard panels (D1/D2/D3)
├── requirements.txt
└── README.md
```

---

## Setup & Running

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Add BCN source files to data/
Download from Gencat (Departament d'Habitatge):
- `BCN_trimestral_2013.xls` through `BCN_trimestral_2024.xlsx`
- URL: https://habitatge.gencat.cat → Compravendes d'habitatges → Barcelona

### 3. Run notebooks in order
```
01_data_wrangling.ipynb   ← Generates outputs/ CSVs (or use pre-built)
02_eda.ipynb              ← Requires outputs/ CSVs
03_modelling.ipynb        ← Requires ml_master_long.csv
04_simulation.ipynb       ← Requires simulation_all_scenarios.csv
05_dashboard.ipynb        ← Requires all outputs/ CSVs
```

> **Note:** Notebooks 02–05 can be run directly using the pre-built CSVs in `outputs/`. Notebook 01 documents the full pipeline but some cells require the original MITMA XLS source file (not included due to size).

---

## Key Findings

| District | City | Exuberance (2025Q4) | P60 Effort | Verdict |
|----------|------|---------------------|------------|---------|
| 06. Tetuán | Madrid | 2.49 | 83.0% | 🔴 Severe Bubble |
| 04. Salamanca | Madrid | 1.95 | 93.9% | 🔴 Severe Bubble |
| Centro | Málaga | 1.82 | 77.9% | 🔴 Severe Bubble |
| **19. Vicálvaro** | **Madrid** | **-0.40** | **33.6%** | **✅ Stable** |
| **20. San Blas** | **Madrid** | **-0.37** | **32.2%** | **✅ Stable** |

### Iran War Simulation (peak stress 2026Q4, Euribor 4.5%)
- **38/61 districts** reach Severe Bubble (vs 20 at baseline)
- **Premium districts appreciate** +6% (flight to quality)
- **Affordable districts fall** -12% (demand destruction)
- **Safe Haven districts hold** — Vicálvaro and San Blas remain Stable throughout

---

## Data Sources

| Source | Geography | Type |
|--------|-----------|------|
| MITMA Tasaciones Municipales | 4 cities | ✅ Official |
| Gencat / Registradors quarterly | 10 BCN districts | ✅ Official |
| Registradores augmented (MAD) | 21 MAD districts | ✅ Official |
| INE Encuesta Estructura Salarial | Regional | ✅ Official |
| FRED EUR12MD156N | National | ✅ Official |
| Vectorized normalization (MAL/VAL) | 30 districts | ⚠️ Modeled |

**Note on modeled data:** Official district-level transaction data for Málaga and Valencia does not exist publicly. Confirmed by Colegio de Registradores (April 2026): district disaggregation requires a formal *convenio de colaboración* — as exists for Barcelona via Gencat — which no Andalusian or Valencian institution has yet commissioned.

---

## Methodology

The **Exuberance Score** is based on the Martinez-García (Dallas Fed) BSADF framework:

```
Exuberance Score = rolling_4Q_avg(Price_Norm / Sales_Norm)
Displacement Score = Effort_P60 - 35%
```

**Bubble Classification:**
- Severe Bubble: Exuberance > 1.4 AND Displacement > 30pp
- Elevated Risk: Exuberance > 1.2 AND Displacement > 15pp
- Moderate Risk: Exuberance > 1.0 AND Displacement > 0
- Price Stretched: Displacement > 0 only
- Stable: All others
