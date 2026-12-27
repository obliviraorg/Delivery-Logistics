 <div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=270&color=0:0b132b,50:1c2b55,100:fca311&text=Delivery%20Logistics&fontSize=52&fontColor=ffffff&fontAlignY=36&desc=Multi-Partner%20Analysis%20%C2%B7%20Team%20Cortex%20Prime&descSize=20&descAlignY=58&animation=fadeIn" width="100%" alt="banner"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=3200&pause=900&color=FCA311&center=true&vCenter=true&width=860&height=42&lines=26.7%25+of+deliveries+are+delayed;Express+is+late+74%25+of+the+time;Storms+add+4+hours+to+every+trip;Promises%2C+not+partners%2C+decide+performance" alt="typing animation"/>

<img src="https://img.shields.io/badge/Records-25%2C000%20deliveries-14213D?style=flat-square" alt="Records"/> <img src="https://img.shields.io/badge/Partners-9-fca311?style=flat-square" alt="Partners"/> <img src="https://img.shields.io/badge/Regions-5-2a9d8f?style=flat-square" alt="Regions"/> <img src="https://img.shields.io/badge/Weather%20types-6-e63946?style=flat-square" alt="Weather types"/> <img src="https://img.shields.io/badge/Slides-60-5A6785?style=flat-square" alt="Slides"/>

<sub>Exploratory data analysis · Python · Jupyter · Team Cortex Prime</sub>

</div>

> **What really drives delays, failures, cost and customer ratings in Indian last-mile delivery?**

## ✨ At a glance

<div align="center">

| Deliveries | Delayed | Failed | Express late | Storm delay | Revenue on late |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **25,000** | **26.7%** | **5.3%** | **74%** | **+4.1 h** | **₹6.78M** |

</div>

## 🎯 The project

<table>
<tr>
<td width="50%" valign="top">

**❓ Question**

What drives **delays, failures, cost and customer ratings** in Indian last-mile delivery, and do partners, vehicles or regions really differ?

</td>
<td width="50%" valign="top">

**🛠️ Approach**

- Repaired the raw CSV (hours stored as 1970 timestamps, non-unique IDs)
- Engineered time deviation, cost/km, cost/kg and speed
- Univariate → bivariate → multivariate → environmental analysis
- Holm-corrected tests, regression, cross-validated ML, power analysis
- Quantified revenue impact and what-if scenarios

</td>
</tr>
</table>

## 🔑 Key findings

```mermaid
xychart-beta
    title "Delay rate by weather condition (%)"
    x-axis [Clear, Cold, Hot, Foggy, Rainy, Stormy]
    y-axis "Delayed deliveries (%)" 0 --> 50
    bar [17.4, 16.0, 17.1, 30.3, 37.4, 41.4]
```

| # | Finding | Evidence | Why it matters |
|:-:|---|---|---|
| 1 | **Promises, not speed** | Actual transit ≈ 6.2 h in every mode; Express late 74%, Same-Day 32% | Customers pay ₹49–₹98 more for no real speed gain |
| 2 | **Weather drives risk** | Storm +4.1 h, rain +3.0 h, fog +1.7 h; adverse weather = 50% of volume, 69% of delays | Predictable and manageable |
| 3 | **Cost is a price list** | ₹52 + ₹4.99/km + ₹2.95/kg + mode fee (R² = 0.9999) | Switching partner or vehicle won't cut cost |
| 4 | **Partners, vehicles, regions don't matter** | Partner delay p = 0.081; vehicles within ₹1; region p = 0.55 | Skip league tables; EVs carry no penalty |
| 5 | **Ratings follow the promise** | 4.21 on time · 2.40 delayed · 1.31 failed | Preventing delays protects satisfaction |
| 6 | **Delays are predictable** | AUC 0.97 from distance, promised hours and weather (noise features: 0.50) | Act at dispatch |

## 💡 Recommendations

1. Re-set the Express and Same-Day promise (quote Express as “within 10 h”; Same-Day 8 h only up to 100 km).
2. Add weather-aware ETAs and routing (+2 / 3 / 4 h in fog / rain / storm).
3. Credit premiums on breached deliveries (₹429 K sits on late parcels).
4. Manage partners on weather-adjusted SLAs, not raw league tables.
5. Move to EVs and optimise on mode mix and weight, not vehicle type.
6. Fix data capture: numeric hours, unique IDs, real timestamps, delay reasons.
7. What-if: re-labelling promises cuts deliveries later than promise from **21.9 % to 2.9 %**.

## 🧭 How we did it

```mermaid
flowchart LR
    A[📥 Raw CSV<br/>25,000 rows] --> B[🛠️ Repair<br/>decode hours · fix IDs]
    B --> C[🧬 Feature engineering<br/>deviation · cost/km · cost/kg · speed]
    C --> D[📊 Univariate]
    D --> E[🔗 Bivariate]
    E --> F[🧩 Multivariate]
    F --> G[🌦️ Environmental / SLA]
    G --> H[🧪 Holm tests · models · ML · power]
    H --> I[💡 Recommendations]
```

<details>
<summary><b>🧪 Good to know: data notes & limitations</b></summary>

- `delivery_time_hours` and `expected_time_hours` were stored as 1970 timestamps; the nanosecond field holds the hours, and decoded values match the delivery-mode SLAs exactly.
- `delivery_id` is not unique (24,502 distinct values), so a row number is used.
- Data looks synthetic (uniform splits, near-deterministic cost); hours are whole numbers; no timestamps, delay reasons or cost-to-serve, so we measure revenue, not profit.
- Scenario impacts are what-if re-labellings of existing deliveries.

</details>

## 🗂️ What's inside

```text
├── data/           original dataset (25,000 rows)
├── notebooks/      executed analysis notebook
├── report/         PDF project report
├── presentation/   60-slide deck + short pitch
├── figures/        all charts + key metrics
└── requirements.txt
```

## ▶️ Run it

```bash
pip install -r requirements.txt
cd notebooks
jupyter nbconvert --to notebook --execute --inplace delivery_logistics_eda.ipynb
```

## 🛠️ Tech stack

<div align="center">

<img src="https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/pandas-data%20wrangling-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas"/> <img src="https://img.shields.io/badge/NumPy-maths-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"/> <img src="https://img.shields.io/badge/SciPy-statistics-8CAAE6?style=flat-square&logo=scipy&logoColor=white" alt="SciPy"/> <img src="https://img.shields.io/badge/statsmodels-regression-2a9d8f?style=flat-square" alt="statsmodels"/> <img src="https://img.shields.io/badge/scikit--learn-ML%20check-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn"/> <img src="https://img.shields.io/badge/Matplotlib-charts-11557c?style=flat-square" alt="Matplotlib"/> <img src="https://img.shields.io/badge/Seaborn-charts-4c72b0?style=flat-square" alt="Seaborn"/> <img src="https://img.shields.io/badge/Jupyter-notebook-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter"/>

</div>

## 👥 Team Cortex Prime

<div align="center">

| Member | Department | Stage |
|:---:|:---:|---|
| **Adrish Kumar Banerjee** | IT | Introduction & univariate |
| **Nidhi Pasi** | CSE | Bivariate analysis |
| **Agnibesh Maity** | CSE | Multivariate analysis |
| **Aditi Das** | IT | Environmental analysis, rigor & conclusion |

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&height=110&color=0:0b132b,50:1c2b55,100:fca311&section=footer" width="100%" alt="footer"/>
