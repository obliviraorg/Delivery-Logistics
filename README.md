<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=280&color=0:0b132b,50:1c2b55,100:fca311&text=Delivery%20Logistics&fontSize=54&fontColor=ffffff&fontAlignY=36&desc=Multi-Partner%20Analysis%20%7C%20Team%20Cortex%20Prime&descSize=22&descAlignY=58&animation=fadeIn" width="100%" alt="Delivery Logistics"/>

<a href="#-all-project-files"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3200&pause=900&color=FCA311&center=true&vCenter=true&width=820&height=45&lines=26.7%25+of+deliveries+are+delayed;Express+is+late+74%25+of+the+time;Storms+add+4+hours+to+every+trip;Promises%2C+not+partners%2C+decide+performance" alt="typing animation"/></a>

<img src="https://img.shields.io/badge/Python-3.12-14213D?style=for-the-badge&logo=python&logoColor=fca311" alt="Python"/> <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter"/> <img src="https://img.shields.io/badge/pandas-statsmodels_%2B_sklearn-2a9d8f?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas"/> <img src="https://img.shields.io/badge/Slides-60-fca311?style=for-the-badge" alt="Slides"/> <img src="https://img.shields.io/badge/Data-25,000 deliveries-e63946?style=for-the-badge" alt="Data"/>

**What really drives delays, failures, cost and customer ratings in Indian last-mile delivery?**

[![Notebook](https://img.shields.io/badge/Jupyter_Notebook-open-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](notebooks/delivery_logistics_eda.ipynb) [![Report](https://img.shields.io/badge/PDF_Report-read-B30B00?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](report/Delivery_Logistics_Report.pdf) [![Slides](https://img.shields.io/badge/60_Slides-download-D24726?style=for-the-badge&logo=microsoftpowerpoint&logoColor=white)](presentation/Delivery_Logistics_60_Slides.pptx?raw=true) [![Dataset](https://img.shields.io/badge/Dataset_CSV-download-2A9D8F?style=for-the-badge&logo=files&logoColor=white)](data/Delivery_Logistics.csv?raw=true)

</div>

---

## 📑 Contents
[Overview](#-overview) · [All project files](#-all-project-files) · [Key findings](#-key-findings) · [Gallery](#-visual-gallery) · [Methodology](#-methodology) · [Run it](#-run-it-yourself) · [Team](#-team)

---

## 🎯 Overview

Logistics operators need to know **what drives delays, failures, cost and ratings**, and whether delivery partners, vehicles or regions really differ. We analysed **25,000 deliveries** across **9 partners, 5 regions and 6 weather conditions**, repaired the raw file, answered every question in the brief (univariate → bivariate → multivariate → sequential/environmental) and validated each pattern with Holm-corrected tests, regression models, a cross-validated ML model and a power analysis.

| Deliveries | Delayed | Failed | Express late | Storm delay | Revenue on late |
|---|---|---|---|---|---|
| **25,000** | **26.7%** | **5.3%** | **74%** | **+4.1 h** | **₹6.78M** |

## 📂 All project files

> Click any link to open it on GitHub. Use the **Download** links to save a file directly.

| | What | Open on GitHub | Download |
|---|---|---|---|
| 📊 | Dataset (original CSV, unchanged) | [data/Delivery_Logistics.csv](data/Delivery_Logistics.csv) | [⬇️](data/Delivery_Logistics.csv?raw=true) |
| 📓 | Jupyter notebook (executed, with all outputs) | [notebooks/delivery_logistics_eda.ipynb](notebooks/delivery_logistics_eda.ipynb) | [⬇️](notebooks/delivery_logistics_eda.ipynb?raw=true) |
| 📄 | Project report (PDF, 7 pages) | [report/Delivery_Logistics_Report.pdf](report/Delivery_Logistics_Report.pdf) | [⬇️](report/Delivery_Logistics_Report.pdf?raw=true) |
| 🎞️ | Presentation: 60 slides (PowerPoint, animated) | [presentation/Delivery_Logistics_60_Slides.pptx](presentation/Delivery_Logistics_60_Slides.pptx) | [⬇️](presentation/Delivery_Logistics_60_Slides.pptx?raw=true) |
| 🧾 | Presentation: 60 slides (PDF) | [presentation/Delivery_Logistics_60_Slides.pdf](presentation/Delivery_Logistics_60_Slides.pdf) | [⬇️](presentation/Delivery_Logistics_60_Slides.pdf?raw=true) |
| 🎯 | Short pitch: 16 slides (PowerPoint) | [presentation/Delivery_Logistics_Presentation.pptx](presentation/Delivery_Logistics_Presentation.pptx) | [⬇️](presentation/Delivery_Logistics_Presentation.pptx?raw=true) |
| 🧮 | Headline numbers (JSON) | [figures/key_metrics.json](figures/key_metrics.json) | [⬇️](figures/key_metrics.json?raw=true) |
| 📦 | Python requirements | [requirements.txt](requirements.txt) | [⬇️](requirements.txt?raw=true) |

## 🔑 Key findings

```mermaid
xychart-beta
    title "Delay rate by weather condition (%)"
    x-axis [Clear, Cold, Hot, Foggy, Rainy, Stormy]
    y-axis "Delayed deliveries (%)" 0 --> 50
    bar [17.4, 16.0, 17.1, 30.3, 37.4, 41.4]
```

- **26.7 %** of deliveries are delayed and **5.3 %** fail; delayed shipments carry **₹6.78 M (31 %)** of the ₹21.6 M revenue.
- **Premium modes are promised, not delivered:** actual transit is ≈ 6.2 h in every mode, so **Express is late 74 %** and Same-Day 32 % of the time while charging ₹49–₹98 more.
- **Weather is the biggest risk factor:** storms add ≈ 4.1 h, rain ≈ 3.0 h, fog ≈ 1.7 h. Adverse weather is 50 % of volume but **69 % of delays** and 70 % of failures.
- **Cost is a price list (R² = 0.9999):** ≈ ₹52 + ₹4.99/km + ₹2.95/kg + a mode surcharge.
- **Partner, vehicle, region and package type do not matter** (delay p = 0.081 for partners; vehicles differ < ₹1). EVs carry no cost or speed penalty.
- **Ratings track promise kept:** 4.21 stars on time, 2.40 delayed, 1.31 failed.
- **Delays are predictable at dispatch** (AUC 0.97 from distance, promised hours and weather); partner/vehicle/region/package/weight alone score 0.50.

<details>
<summary><b>📌 Recommendations (click to expand)</b></summary>

1. Re-set the Express and Same-Day promise (quote Express as “within 10 h”; Same-Day 8 h only up to 100 km).
2. Add weather-aware ETAs and routing (+2 / 3 / 4 h in fog / rain / storm).
3. Credit premiums on breached deliveries (₹429 K sits on late parcels).
4. Manage partners on weather-adjusted SLAs, not raw league tables.
5. Move to EVs and optimise on mode mix and weight, not vehicle type.
6. Fix data capture: numeric hours, unique IDs, real timestamps, delay reasons.
7. What-if: re-labelling promises cuts deliveries later than promise from **21.9 % to 2.9 %**.

</details>

<details>
<summary><b>🧪 Data-quality notes & limitations (click to expand)</b></summary>

- `delivery_time_hours` and `expected_time_hours` were stored as 1970 timestamps; the nanosecond field holds the hours, and decoded values match the delivery-mode SLAs exactly.
- `delivery_id` is not unique (24,502 distinct values), so a row number is used.
- Data looks synthetic (uniform splits, near-deterministic cost); hours are whole numbers; no timestamps, delay reasons or cost-to-serve, so we measure revenue, not profit.
- Scenario impacts are what-if re-labellings of existing deliveries.

</details>

## 🖼️ Visual gallery

<table>
<tr><td width="50%" align="center"><a href="figures/09_mode_cost_sla.png"><img src="figures/09_mode_cost_sla.png" width="100%" alt="Promised vs actual hours by mode"/></a><br/><sub><b>Promised vs actual hours by mode</b> · <a href="figures/09_mode_cost_sla.png">open full size</a></sub></td><td width="50%" align="center"><a href="figures/08_weather_impact.png"><img src="figures/08_weather_impact.png" width="100%" alt="Weather impact on delay, failure and time"/></a><br/><sub><b>Weather impact on delay, failure and time</b> · <a href="figures/08_weather_impact.png">open full size</a></sub></td></tr>
<tr><td width="50%" align="center"><a href="figures/10_distance_cost_scaling.png"><img src="figures/10_distance_cost_scaling.png" width="100%" alt="Distance vs cost scaling"/></a><br/><sub><b>Distance vs cost scaling</b> · <a href="figures/10_distance_cost_scaling.png">open full size</a></sub></td><td width="50%" align="center"><a href="figures/14_rating_drivers.png"><img src="figures/14_rating_drivers.png" width="100%" alt="What drives customer ratings"/></a><br/><sub><b>What drives customer ratings</b> · <a href="figures/14_rating_drivers.png">open full size</a></sub></td></tr>
<tr><td width="50%" align="center"><a href="figures/12_delay_logit_forest.png"><img src="figures/12_delay_logit_forest.png" width="100%" alt="Joint delay model"/></a><br/><sub><b>Joint delay model</b> · <a href="figures/12_delay_logit_forest.png">open full size</a></sub></td><td width="50%" align="center"><a href="figures/22_business_impact.png"><img src="figures/22_business_impact.png" width="100%" alt="Business impact scenarios"/></a><br/><sub><b>Business impact scenarios</b> · <a href="figures/22_business_impact.png">open full size</a></sub></td></tr>
</table>

## 🧭 Methodology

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

## 🗂️ Repository structure

```text
DeliveryLogisticsInsights_TMP/
├── README.md
├── LICENSE
├── requirements.txt
├── data/Delivery_Logistics.csv
├── notebooks/delivery_logistics_eda.ipynb
├── report/Delivery_Logistics_Report.pdf
├── presentation/
│   ├── Delivery_Logistics_60_Slides.pptx / .pdf
│   └── Delivery_Logistics_Presentation.pptx / .pdf
└── figures/   # every chart + key_metrics.json
```

## ▶️ Run it yourself

```bash
git clone <this-repository-url>
cd DeliveryLogisticsInsights_TMP
pip install -r requirements.txt
cd notebooks
jupyter nbconvert --to notebook --execute --inplace delivery_logistics_eda.ipynb
```

The notebook reads `../data/Delivery_Logistics.csv`, saves every chart to `../figures/` and writes `key_metrics.json`.

## 👥 Team

<div align="center">

**Team Cortex Prime**

</div>

| Member | Department | Stage presented |
|---|---|---|
| **Adrish Kumar Banerjee** | IT | Introduction & univariate |
| **Nidhi Pasi** | CSE | Bivariate analysis |
| **Agnibesh Maity** | CSE | Multivariate analysis |
| **Aditi Das** | IT | Environmental analysis, rigor & conclusion |

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:0b132b,50:1c2b55,100:fca311&section=footer" width="100%" alt="footer"/>

<p align="center"><sub>⭐ Made by Team Cortex Prime</sub></p>
