# Bus Delays on Toronto's TTC Network, January–June 2022

**DSA 1080A – Programming for Data Science | Future Data Lab | Group 8 | Project 08: Smart Public Transport and Urban Commutes**

## Project description
A reproducible data investigation of TTC bus delay incidents. We validate and clean the public delay data in Pandas, answer six evidence-based questions, build five Matplotlib charts and give practical recommendations. This is a descriptive analysis – no machine learning – and it describes patterns rather than proven causes.

**Overall objective:** understand when, where and why TTC bus delays are reported and turn it into realistic recommendations.

## Team and contributions
| Member (name / student ID) | Role | Main contributions |
|---|---|---|
| Member (name / student ID) | Role | Main contributions |
|---|---|---|
| Ashley Chepkoech Bartuiyot / 202613852 | Project lead and repository manager | Week 1: created the GitHub repository, folder structure and README. Week 5: final README, reproducibility test (Restart and Run All) and v1.0 tag. |
| Maya Ashok / 202611582 | Data inspection lead | Week 1: loaded the data and proved the row/column count with `df.shape`. Week 2: data dictionary and the reusable validation functions. |
|  Ethan Ledama / 202612112| Cleaning and analysis lead | Week 3: cleaning decisions, cleaning log and processed dataset. Analytical questions Q1 to Q3. |
| Victor Kiprotich / 202612066 | Visualization lead | Week 3: analytical questions Q4 to Q6. Week 4: Matplotlib charts, captions and chart commentary. |
|Andrew Mbogo / 202607666 | Report and presentation lead | Week 4: findings summary. Week 5: final report and presentation slides. |

## Dataset provenance and usage rights
- **Dataset:** TTC Bus Delay Data 2022 (file: `ttc-bus-delay-data-2022.csv`)
- **Publisher:** City of Toronto, Open Data Portal
- **URL:** https://open.toronto.ca/dataset/ttc-bus-delay-data/
- **Licence:** Open Government Licence – Toronto. *Contains information licensed under the Open Government Licence – Toronto.*
- **Download date:** FILL IN
- **Coverage:** 1 January – 30 June 2022; 27,351 rows × 10 columns (27,197 rows × 20 columns after cleaning)
- **Limitations:** six months only; reported incidents only; no ridership, weather or schedule data; some missing, truncated and extreme values (see `docs/cleaning_log.md`).
- **Privacy:** no personal identifiers; no keys or private data in this repository.

## Folder structure
```
.
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/                 original CSV (never edited)
│   └── processed/           cleaned data created by notebook 03
├── notebooks/
│   ├── 01_foundations.ipynb
│   ├── 02_exploration.ipynb
│   ├── 03_cleaning_analysis.ipynb
│   └── 04_visualization.ipynb
├── visuals/                 exported PNG charts (created by notebook 04)
├── docs/
│   ├── data_dictionary.md
│   ├── quality_audit.md
│   ├── cleaning_log.md
│   └── findings_summary.md
├── report/final_report.pdf
└── presentation/final_slides.pptx
```

## Installation
```bash
git clone <repository-url>
cd <repository-folder>
pip install -r requirements.txt
```

## How to run (execution order)
Open the repository folder in VS Code (or run `jupyter notebook` from inside the `notebooks/` folder) and run the notebooks **in this order**, using *Restart Kernel and Run All* each time:
1. `notebooks/01_foundations.ipynb`
2. `notebooks/02_exploration.ipynb`
3. `notebooks/03_cleaning_analysis.ipynb` – creates `data/processed/ttc_bus_delays_2022_clean.csv`
4. `notebooks/04_visualization.ipynb` – creates the PNG charts in `visuals/`

The notebooks use relative paths and work when run from the repository root or from `notebooks/`.

## Key findings
1. Operations – Operator (34.7%) and Mechanical (29.2%) account for about 64% of incidents, but their median delay is only 10–11 minutes.
2. Diversions are just 4.6% of incidents but have a median delay of 64 minutes.
3. Incidents peak in the afternoon (14:00 is the busiest hour with 2,095 incidents); overnight incidents are fewer but last longer (median 21 minutes at 03:00).
4. Route 36 has the most incidents (961); Kipling, Kennedy and Pioneer Village stations are the busiest locations.
5. The median delay is 11 minutes; about 81% of incidents last 20 minutes or less.

**Recommendations:** (1) target the biggest causes for volume and diversions for impact; (2) match response capacity to when and where incidents occur. Full details in `report/final_report.pdf` and `docs/findings_summary.md`.

## Weekly progress
- **Week 1:** proposal, source information, foundations notebook, row/column proof
- **Week 2:** inspection, data dictionary, quality audit, reusable validation functions
- **Week 3:** documented cleaning, processed dataset, six analytical questions
- **Week 4:** five Matplotlib charts, commentary, findings summary
- **Week 5:** report, slides, final README, reproducibility check, release `v1.0`

## AI assistance disclosure
We used an AI assistant (Claude, Anthropic) to help draft code and documentation. All team members reviewed the work and can explain the code and results.
