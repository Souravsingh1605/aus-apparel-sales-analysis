# Australian Apparel Sales Analysis (Q4 2020)

Exploratory data analysis (EDA), statistical summary, and sales dashboard for **AAL (Australian Apparel Ltd.)** covering **Q4 2020** (`2020-10-01` to `2020-12-30`).

## Project Files

- `Sales_analysis_AAL.ipynb` — Jupyter Notebook containing data wrangling, descriptive statistics, and sales & marketing visualizations.
- `AusApparalSales4thQrt2020.csv` — Q4 2020 sales dataset (7,560 records across 7 Australian states).

## Dataset Features

| Column | Description |
| --- | --- |
| `Date` | Date of sale (`2020-10-01` to `2020-12-30`) |
| `Time` | Time of day (`Morning`, `Afternoon`, `Evening`) |
| `State` | Australian state (`VIC`, `NSW`, `SA`, `QLD`, `TAS`, `NT`, `WA`) |
| `Group` | Customer demographic group (`Kids`, `Men`, `Women`, `Seniors`) |
| `Unit` | Number of units sold |
| `Sales` | Total sales revenue |

## Key Findings

- **Total Sales & Units:** `340,302,500` total sales across `136,121` units.
- **Top 3 States:** `VIC` (31.02%), `NSW` (22.03%), `SA` (17.30%).
- **Bottom 3 States:** `TAS` (6.69%), `NT` (6.64%), `WA` (6.51%).
- **Customer Groups:** `Men` generated the highest sales (`85,750,000`, 25.20%) and `Seniors` the lowest (`84,037,500`, 24.69%) — a 2.04% gap.
- **Time of Day:** `Morning` was the peak period (`114,207,500`, 33.56%), followed closely by `Afternoon` (33.50%) and `Evening` (32.94%).
- **Monthly Trend:** Peak month was `2020-12` (`135,330,000`) and lowest month was `2020-11` (`90,682,500`).

## Tech Stack

- **Python 3**
- **Data Manipulation:** `pandas`, `numpy`
- **Visualization:** `matplotlib`, `seaborn`

## Getting Started

1. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
2. Launch Jupyter Notebook and open `Sales_analysis_AAL.ipynb`:
   ```bash
   jupyter notebook Sales_analysis_AAL.ipynb
   ```
