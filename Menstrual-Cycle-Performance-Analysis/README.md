# Menstrual Cycle Phases, Symptoms and Training Load: An Exploratory Analysis

**Author:** Nuria García · **Date:** December 2026

An exploratory data analysis of how self-reported symptoms and training running load differ across menstrual cycle phases, using two independent datasets.

## Research questions and findings

| Question | Finding |
|---|---|
| How do self-reported symptoms differ across cycle phases? | Cramps are clearly higher during menstruation (1.89 on a 0–5 scale vs. 0.64–0.93). Fatigue, sleep issues and stress change little. |
| Does training running load per minute differ across cycle weeks? | Distance was lower in the menstruation week than in each other week (for 12–13 of 16 players; Friedman p = 0.012). Accelerations showed no clear difference. |
| How are fatigue, sleep issues and stress related across the cycle? | They are positively associated in every phase (r = 0.34–0.56). |

These are associations, not evidence that the menstrual cycle causes any of them. The questions were refined after reviewing what the data could support.

**Injury risk is not analysed:** neither dataset records injuries. The notebook cites published research as context only.

## Limitations

- Observational data and a small training sample (16 players).
- The soccer data use cycle weeks that do not match the mcPHASES phases. They were assigned by counting days, without ovulation testing ([Groff et al., 2024](https://www.jwomenssportsmed.org/index.php/jwsm/article/download/62/54/1080)).
- Significance tests were run only for distance per minute, after seeing the data. Repeated measures are not modelled in the symptom analysis.
- Training content and player position are not controlled.
- No link between the two datasets' participants has been established.

## Data sources

**Raw data files are not included in this repository.**

| File | Description | Access |
|---|---|---|
| `data/hormones_and_selfreport.csv` | Daily hormone and self-report records (42 participants). | [mcPHASES on PhysioNet](https://physionet.org/content/mcphases/). Restricted access: follow PhysioNet's requirements and data use agreement. Redistribution is not permitted. |
| `data/dataset_soccer.xlsx` | Weekly training GPS load and perceived exertion (RPE) for 16 players. | [Mendeley Data](https://data.mendeley.com/datasets/fy95rdj5s4/1), CC BY 4.0. Download the SPSS file and save it as Excel (sheet `Sheet1`); the code skips two description rows below the header. |

## Project structure

```
.
├── conclusions/
│   ├── menstrual_cycle_performance_study.pptx
│   └── menstrual_cycle_study_onepager.pptx
├── wpp.ipynb
├── requirements.txt
├── LICENSE
├── .gitignore
└── README.md
```

## Getting started

```bash
git clone <this-repo-url>
cd <this-repo>
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
python -m notebook wpp.ipynb
```

Place both data files in a local `data/` folder before running the notebook.

## Attribution

Chiara G (2024). *DATASET: Menstrual cycle phase and elite female soccer during training*. Mendeley Data, V1. doi:10.17632/fy95rdj5s4.1. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This project converted the file to Excel and corrects suspected scaling errors in one variable.

## License

The original code and analysis are released under the MIT License (see [`LICENSE`](./LICENSE)). The license grants no rights to either dataset.
