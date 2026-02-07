# Airplane Crashes and Fatalities Analysis (1908-2009)

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.x-green?logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.x-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)

<p align="center">
  <img src="crash_locations_wordcloud.png" alt="Word Cloud" width="600"/>
</p>

---

## Author

**Amaali Oussama**

- [LinkedIn](https://www.linkedin.com/in/amaali-oussama-72a27426b/)
- [GitHub](https://github.com/amaalioussama)
- [Kaggle](https://www.kaggle.com/amaalioussama)

---

## About This Project

Aviation has come a long way since the Wright brothers' first flight. This project explores over a century of accident data to understand what patterns exist and how safety has evolved over time.

The dataset contains 5,268 accident records from 1908 to 2009. Through careful analysis and visualization, I've uncovered insights about which operators faced the most incidents, when accidents are most likely to occur, and whether flying has genuinely become safer.

## What I Set Out to Answer

- Which airlines and operators have experienced the most accidents?
- Are there seasonal patterns in aviation accidents?
- How has aviation safety evolved over the decades?
- What can historical data teach us about preventing future incidents?

## Key Findings

| Finding | Details |
|---------|---------|
| Total records analyzed | 5,268 accidents (4,028 after cleaning) |
| Operator with most accidents | Aeroflot (156 incidents) |
| Peak accident period | Late 1980s to mid-1990s |
| Most dangerous month | December |
| Overall survival rate | Approximately 25% |

## Tools Used

- **Python 3.x** for data processing
- **Pandas** for data manipulation and analysis
- **Matplotlib** and **Seaborn** for visualization
- **WordCloud** for geographic text analysis

## Project Structure

```
airplane-crashes-analysis/
|
|-- air_plans_oussama.ipynb          # Main analysis notebook
|-- README.md                         # This file
|-- Airplane_Crashes_and_Fatalities_Since_1908.csv
|-- requirements.txt                  # Python dependencies
|-- LICENSE
|-- crash_locations_wordcloud.png     # Generated visualization
```

## Getting Started

Clone the repository and install dependencies:

```bash
git clone https://github.com/amaali-ossama/airplane-crashes-analysis.git
cd airplane-crashes-analysis
pip install -r requirements.txt
```

Then open the notebook:

```bash
jupyter notebook air_plans_oussama.ipynb
```

## Visualizations Included

**Trend Analysis** - A time series showing accident evolution from 1908 to 2009 with a 5-year moving average to reveal underlying patterns.

**Heatmap** - A two-dimensional view of accidents by decade and month, revealing seasonal patterns across different eras.

**Operator Analysis** - Bar charts comparing accident counts and fatality rates across different operators.

**Word Cloud** - A visual representation of crash locations, highlighting geographic hotspots.

**Severity Classification** - Accidents categorized from "No Fatalities" to "Catastrophic (100+)" to understand the distribution of incident severity.

**Dashboard** - A combined view of six visualizations for quick executive-level insights.

## Main Takeaways

Aviation safety has genuinely improved over time. Despite exponentially more flights today, accident rates have declined since the 1990s. This reflects better technology, improved training, and stricter regulations.

Context matters when interpreting the data. Aeroflot's high accident count seems alarming until you consider they operated more flights than almost any other airline in history.

Seasonal patterns are real. December consistently shows higher accident rates, likely due to challenging weather conditions.

## Future Work

- Integrate weather data to quantify its impact on accidents
- Compare safety records by aircraft manufacturer
- Build a predictive model to identify high-risk conditions
- Create interactive visualizations using Plotly

## License

This project is licensed under the MIT License. See the LICENSE file for details.

---

If you find this project useful, a star on GitHub would be appreciated.

Amaali Oussama | 2026
