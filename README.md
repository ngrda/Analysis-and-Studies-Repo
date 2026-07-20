# The Impact of the Menstrual Cycle on Female Athletic Performance and Injury Risk

**Author:** Nuria García · **Date:** June 2026

A data analysis project investigating how the phases of the menstrual cycle relate to athletic performance and injury risk in female athletes, combining a longitudinal hormone/self-report dataset with real match GPS telemetry from a soccer cohort.

## Research questions

1. **At which phases of the menstrual cycle is the athlete most prone to injury?** Analyzing the specific risk of ligamentous vs. muscular injuries.
2. **When do female athletes reach their peak athletic performance?** Identifying the hormonal windows that favor strength and endurance.
3. **When does athletic performance hit its lowest point?** Evaluating the impact of premenstrual symptoms and accumulated fatigue.

## Data sources

**The raw data files are NOT included in this repository** and must be obtained independently before running the notebook.

| File (not included) | Description | How to obtain |
|---|---|---|
| `data/hormones_and_selfreport.csv` | Daily hormone (LH, estrogen, progesterone) and self-reported symptom/well-being logs. | From the **mcPHASES** dataset on [PhysioNet](https://physionet.org/content/mcphases/). This is a **restricted-access, HIPAA-deidentified health dataset**: you must create a PhysioNet account, complete required training, and sign the PhysioNet Restricted Health Data Use Agreement before downloading. Redistribution of the raw file is prohibited under that license, which is why it isn't included here. |
| `data/datset_soccer.xlsx` | Match GPS telemetry (distance, high-speed running, accelerations/decelerations, RPE) for the athlete cohort. | Internal/private dataset — not publicly redistributable. Contact the author for access terms. |

Once you have obtained both files under their respective terms, place them inside a local `data/` folder (already excluded via `.gitignore`) to run the notebook.

## Project structure

```
.
├── project_english.ipynb                   # Full analysis notebook (EDA, correlations, visualizations, conclusions)
├── data/
│   ├── hormones_and_selfreport.csv
│   └── datset_soccer.xlsx
|── conclusions/
  ├── menstrual_cycle_performance_study.pptx   # Full 12-slide deck presenting the study
  ├── menstrual_cycle_study_onepager.pptx      # One-page executive summary
├── requirements.txt
└── README.md
```

## Notebook contents

1. **Introduction & Context** — background on the menstrual cycle and its understudied role in female athletic performance.
2. **Research Questions** — the three questions above.
3. **Data Loading & Initial Inspection** — shape, dtypes, missing-value diagnostics on the raw mcPHASES data.
4. **Exploratory Data Analysis** — descriptive stats per phase, an educational guide to the four cycle phases, phase-stratified Pearson correlation matrices, and population dispersion analysis.
5. **Data Visualization & Visual Storytelling** — endocrine synchronization vs. injury risk, subjective symptom dynamics, a global feature-interaction heatmap.
6. **On-Field Physical Performance Integration** — cleaning and merging the soccer GPS telemetry to validate the self-report findings against real match data.
7. **Final Conclusions & Strategic Recommendations** — direct answers to the three research questions plus tactical recommendations for sports science staff.

## Getting started

```bash
# 1. Clone the repo and enter it
git clone <this-repo-url>
cd <this-repo>

# 2. (Recommended) create a virtual environment
python3 -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch the notebook
jupyter notebook project_english.ipynb
```

The notebook reads its inputs from `data/hormones_and_selfreport.csv` and `data/datset_soccer.xlsx` — keep both files inside a `data/` folder alongside the notebook, or the read cells in section 3 and 6 will raise a `FileNotFoundError`.

## Deliverables

- **`menstrual_cycle_performance_study.pptx`** — the full study deck, walking through the research questions, methodology, findings, and recommendations.
- **`menstrual_cycle_study_onepager.pptx`** — a single-slide summary of the key findings, designed for a quick executive read.

## License

The code and analysis in this repository (notebook, slides) are released under the MIT License — see [`LICENSE`](./LICENSE).

This license covers **only the original code and content authored in this repository**. It does **not** grant any rights to the underlying datasets. The `mcPHASES` dataset remains subject to the PhysioNet Restricted Health Data License and its Data Use Agreement (see [Data sources](#data-sources)); the soccer telemetry data remains private and is not covered by this license.
