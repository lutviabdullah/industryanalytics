<div align="center">

  <!-- Animated Typing Header -->
  <a href="#-dual-pipeline-architecture">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=23&duration=3000&pause=1000&color=2E6F5E&center=true&vCenter=true&width=820&lines=Customer+Experience+%26+E-Commerce+Performance+Analytics;CSAT%2C+NPS+Cohorts%2C+Revenue+ML+%26+ARIMA+Forecasting;Python+%E2%80%A2+Pandas+%E2%80%A2+Scikit-Learn+%E2%80%A2+Statsmodels+%E2%80%A2+Streamlit" alt="Customer Experience & Performance Analytics" />
  </a>

  <p>
    End-to-end commercial intelligence, customer satisfaction (<b>CSAT / NPS</b>) diagnostics, machine learning revenue modeling, and <b>ARIMA</b> time-series forecasting across two integrated analytics notebooks in <b>Python</b>.
  </p>

  <!-- Tech Stack & KPI Badges -->
  <p>
    <img src="https://img.shields.io/badge/Python-3.13-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/Pandas_%26_NumPy-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas and NumPy" />
    <img src="https://img.shields.io/badge/Scikit--Learn-RF_%7C_GBM_%7C_Ridge-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="Scikit-Learn" />
    <img src="https://img.shields.io/badge/Statsmodels-ARIMA(1%2C0%2C1)-2E6F5E?style=flat-square" alt="Statsmodels ARIMA" />
    <img src="https://img.shields.io/badge/Streamlit-Interactive_KPIs-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />
    <img src="https://img.shields.io/badge/Visuals-8_High--Res_Charts_(300_DPI)-D97742?style=flat-square" alt="Visualizations" />
  </p>

  <!-- Quick Navigation Bar -->
  <p>
    <a href="#-dual-pipeline-architecture">Architecture</a> •
    <a href="#-executive-summary--strategic-insights">Executive Insights</a> •
    <a href="#-module-1-cx-nps--revenue-modeling-cxanalyticsipynb">Module 1: CX & NPS</a> •
    <a href="#-module-2-e-commerce-pl--arima-forecasting-performanceanalyticsipynb">Module 2: Performance & ARIMA</a> •
    <a href="#-generated-visual-gallery">Visual Gallery</a> •
    <a href="#-quick-start">Quick Start</a>
  </p>

</div>

---

## 🔄 Dual-Pipeline Architecture

This repository pairs **customer-level experience & lifetime revenue modeling** (`cx.analytics.ipynb`) with **transaction-level financial P&L, profit classification, and daily revenue forecasting** (`performance.analytics.ipynb`):

```mermaid
flowchart TB
    subgraph NB1 ["📘 Notebook 1: cx.analytics.ipynb (100 Customers • 10 Cities)"]
        A1[("Customer_Data.csv<br/>100 Rows × 6 Cols")] --> B1["Feature Engineering<br/>Revenue_Per_Order • Age_Group"]
        B1 --> C1["CX & Advocacy Engine<br/>CSAT • Promoters • Passives • NPS"]
        B1 --> D1["4-Model Regression Benchmark<br/>Random Forest (R² = 0.43) vs. Ridge / OLS / GBR"]
        C1 & D1 --> E1["5 Exported Charts +<br/>Customer_Data_Cleaned.csv"]
    end

    subgraph NB2 ["📗 Notebook 2: performance.analytics.ipynb (400 Orders • Aug 2025)"]
        A2[("online_dataset.csv<br/>400 Valid Orders • 30 Days")] --> B2["Financial & Unit Economics<br/>Profit_Margin • Price_Per_Unit • Day_of_Week"]
        B2 --> C2["Gradient Boosting Classifier<br/>Target: Profit ≥ Rp 37.5k (AUC = 0.5739)"]
        B2 --> D2["ARIMA(1,0,1) Time-Series<br/>23d Train / 7d Test -> Sep 1–6 Forecast"]
        C2 & D2 --> E2["3 Exported Charts +<br/>Streamlit KPI Cards"]
    end
