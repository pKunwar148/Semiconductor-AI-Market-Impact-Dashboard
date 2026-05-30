# Semiconductor AI Market Impact Dashboard

## Project Overview

This project analyzes how the AI boom impacted major semiconductor stocks by studying stock performance, post-AI returns, volatility, trading volume, and a custom AI Impact Score.

The dashboard was built in **Power BI** using historical semiconductor stock market data. The goal is to identify which semiconductor companies benefited most from AI-driven market momentum, which companies became more volatile, and how selected companies performed compared with the broader semiconductor benchmark.

The project includes two interactive dashboard pages:

1. **Executive Overview** – high-level semiconductor market impact analysis
2. **Company Deep-Dive Analysis** – company-specific drill-through analysis

---

## Dashboard Preview

### Interactive Dashboard Demo

![Dashboard Demo](images/dashboard-demo.gif)

### Executive Overview

![Executive Overview](images/executive-overview.png)

### Company Deep-Dive Analysis

![Company Deep-Dive Analysis](images/company-deep-dive.png)

---

## Problem Statement

The rise of artificial intelligence significantly increased investor attention toward semiconductor companies. However, not all semiconductor companies were impacted in the same way.

This dashboard helps answer:

* Which semiconductor companies were most impacted by the AI boom?
* Which companies delivered stronger post-AI returns?
* Did volatility increase after the AI surge?
* Are high AI-impact companies also generating higher post-AI returns?
* How does a selected company compare with the semiconductor benchmark?

---

## Business Questions Answered

### Executive Overview

1. What was the overall market impact of the AI boom on semiconductor stocks?
2. Which semiconductor companies were impacted the most by AI?
3. Which companies delivered the strongest post-AI returns?
4. Did the AI boom increase stock volatility?
5. Are high AI-impact companies also generating stronger post-AI returns?

### Company Deep-Dive Analysis

1. How did the selected company perform over time?
2. Did the selected company outperform the semiconductor benchmark?
3. Is the selected company’s AI Score above or below the benchmark average?
4. Did the company’s post-AI return improve?
5. Did the company’s volatility increase after the AI boom?

---

## Dashboard Audience

This dashboard is designed for:

* Business analysts
* Data analysts
* Market analysts
* Investment research teams
* Semiconductor strategy teams
* Recruiters evaluating Power BI, DAX, data modeling, and dashboard storytelling skills

---

## Tools and Technologies Used

* **Power BI** – dashboard design and data visualization
* **DAX** – custom measures, KPIs, ranking, benchmark comparison
* **Power Query** – data cleaning and transformation
* **Data Modeling** – calculated columns, measures, slicers, drill-through logic
* **Financial Analytics** – return, volatility, trading volume, stock performance analysis
* **Dashboard Storytelling** – executive layout, navigation, insights, benchmark comparison

---

## Repository Structure

```text
Semiconductor-AI-Market-Impact-Dashboard/
│
├── README.md
├── Semiconductor_AI_Market_Impact_Dashboard.pbix
│
├── data/
│   └── semiconductor_stock_data.csv
│
├── images/
│   ├── executive-overview.png
│   ├── company-deep-dive.png
│   └── dashboard-demo.gif
│
└── docs/
    └── project-notes.md
```

---

## Dataset Overview

The dataset contains historical stock market data for selected semiconductor companies.

Main fields include:

| Column                 | Description                                          |
| ---------------------- | ---------------------------------------------------- |
| `company_name`         | Semiconductor company name                           |
| `stock_name`           | Stock ticker                                         |
| `date`                 | Trading date                                         |
| `open`                 | Opening stock price                                  |
| `high`                 | Highest price during the day                         |
| `low`                  | Lowest price during the day                          |
| `close`                | Closing stock price                                  |
| `volume`               | Number of shares traded                              |
| `Daily Return`         | Daily stock return                                   |
| `AI_Era`               | Pre-AI or Post-AI classification                     |
| `Indexed Close`        | Normalized stock performance index                   |
| `Abs Capital Movement` | Market movement intensity based on volume and return |

The AI era was defined as:

* **Pre-AI:** Before 2023
* **Post-AI:** 2023 onward

---

## Key Metrics and DAX Logic

### Daily Return

Daily return measures the percentage change from the previous closing price.

```DAX
Daily Return =
DIVIDE(
    SemiConductorTable[close] - SemiConductorTable[Previous Close],
    SemiConductorTable[Previous Close]
)
```

---

### Average Return

```DAX
Avg Return =
AVERAGE(SemiConductorTable[Daily Return])
```

---

### Volatility

Volatility is calculated using the standard deviation of daily returns.

```DAX
Volatility =
STDEV.P(SemiConductorTable[Daily Return])
```

---

### Post-AI Average Return

```DAX
Post AI Avg Return =
CALCULATE(
    [Avg Return],
    SemiConductorTable[AI_Era] = "Post_AI"
)
```

---

### Post-AI Volatility

```DAX
Post AI Volatility =
CALCULATE(
    [Volatility],
    SemiConductorTable[AI_Era] = "Post_AI"
)
```

---

### Average Daily Volume

This measure shows average daily trading volume based on the selected filters, including selected company and selected year.

```DAX
KPI Daily Volume =
[Avg Market Daily Volume]
```

```DAX
Avg Market Daily Volume =
AVERAGEX(
    VALUES(SemiConductorTable[date]),
    CALCULATE(SUM(SemiConductorTable[volume]))
)
```

---

## Normalized Stock Performance Index

Raw stock prices are not directly comparable across companies because each company has a different share price, stock split history, and market structure.

To solve this, a normalized performance index was created. Each company starts at a base value of **100**, using its first available closing price.

### Base Close

```DAX
Base Close =
VAR _CurrentStock = SemiConductorTable[stock_name]

VAR _BaseDate =
    MINX(
        FILTER(
            ALL(SemiConductorTable),
            SemiConductorTable[stock_name] = _CurrentStock
        ),
        SemiConductorTable[date]
    )

RETURN
MAXX(
    FILTER(
        ALL(SemiConductorTable),
        SemiConductorTable[stock_name] = _CurrentStock &&
        SemiConductorTable[date] = _BaseDate
    ),
    SemiConductorTable[close]
)
```

### Indexed Close

```DAX
Indexed Close =
DIVIDE(
    SemiConductorTable[close],
    SemiConductorTable[Base Close]
) * 100
```

### Interpretation

| Index Value | Meaning                  |
| ----------: | ------------------------ |
|         100 | Starting/base value      |
|         150 | 50% above starting value |
|         500 | 5x starting value        |
|        1000 | 10x starting value       |

This helps compare company performance based on relative growth instead of raw stock price.

---

## Custom AI Impact Score

A custom AI Impact Score was created to measure how strongly each company was impacted after the AI surge.

The score combines three dimensions:

| Component               | Weight | Purpose                                        |
| ----------------------- | -----: | ---------------------------------------------- |
| Return Change           |    40% | Measures post-AI performance improvement       |
| Volatility Change       |    30% | Measures change in market risk/sensitivity     |
| Capital Movement Change |    30% | Measures investor activity and market movement |

Final score logic:

```DAX
AI Impact Score =
(Return Score * 0.40) +
(Volatility Score * 0.30) +
(Capital Score * 0.30)
```

The score is normalized on a **0–100 scale**, where a higher score indicates stronger AI-driven market impact.

---

## Dashboard Page 1: Executive Overview

The Executive Overview page provides a high-level view of semiconductor market performance after the AI boom.

### KPI Cards

| KPI                | Purpose                                                |
| ------------------ | ------------------------------------------------------ |
| Post-AI Return     | Average return after the AI boom                       |
| Post-AI Volatility | Risk level after the AI boom                           |
| Avg AI Score       | Average AI Impact Score across selected companies      |
| Daily Volume       | Average daily trading volume based on selected filters |
| Top AI Company     | Company with the highest AI Impact Score               |

### Visuals

#### 1. Market Performance Trend

Shows normalized semiconductor stock performance over time using the performance index.

This answers:

> Did selected semiconductor stocks grow significantly after the AI boom?

---

#### 2. AI Score vs Post-AI Return

Scatter plot comparing AI Impact Score with post-AI return.

This answers:

> Are high AI-impact companies also generating stronger returns?

---

#### 3. Top AI-Impacted Companies

Ranks companies by AI Impact Score.

This answers:

> Which companies were most impacted by the AI boom?

---

#### 4. Post-AI Return by Company

Compares post-AI return across companies.

This answers:

> Which semiconductor companies delivered the strongest post-AI returns?

---

#### 5. Volatility Before vs After AI

Compares pre-AI and post-AI volatility.

This answers:

> Did AI-driven growth come with higher risk?

---

## Dashboard Page 2: Company Deep-Dive Analysis

The Company Deep-Dive page uses drill-through functionality to analyze one selected company in detail.

### KPI Cards

| KPI                | Purpose                                   |
| ------------------ | ----------------------------------------- |
| Company            | Selected company name                     |
| AI Score           | Selected company’s AI Impact Score        |
| Post-AI Return     | Selected company’s post-AI average return |
| Post-AI Volatility | Selected company’s post-AI risk level     |
| AI Rank            | Company rank based on AI Impact Score     |

---

### Visuals

#### 1. Company vs Semiconductor Benchmark

Compares the selected company’s normalized performance index against the semiconductor benchmark.

This answers:

> Did the selected company outperform or underperform the broader semiconductor group?

Legend:

* **Selected Company Index** – selected company’s indexed stock performance
* **Benchmark Index** – average indexed performance of all selected semiconductor companies

---

#### 2. Company vs Benchmark Summary

A matrix compares the selected company against the benchmark across key metrics.

| Metric             |                Company |        Benchmark Avg |        Gap |
| ------------------ | ---------------------: | -------------------: | ---------: |
| AI Score           | Selected company score |      Benchmark score | Difference |
| Daily Volume       |         Company volume |     Benchmark volume | Difference |
| Post-AI Return     |         Company return |     Benchmark return | Difference |
| Post-AI Volatility |     Company volatility | Benchmark volatility | Difference |
| AI Rank            |           Company rank |                    - |          - |

---

#### 3. AI Score vs Benchmark Avg

Gauge visual showing whether the selected company’s AI Score is above or below the benchmark average.

---

#### 4. Pre-AI vs Post-AI Return

Compares return before and after the AI boom.

This answers:

> Did the selected company’s return improve after AI?

---

#### 5. Pre-AI vs Post-AI Volatility

Compares risk before and after the AI boom.

This answers:

> Did the selected company become more volatile after AI?

---

## Key Insights

* Semiconductor stock performance increased sharply after the AI boom, especially after 2020.
* NVIDIA shows the highest AI Impact Score among selected companies.
* Higher AI impact generally aligns with stronger post-AI return.
* Several companies experienced higher post-AI volatility, showing that AI-driven growth also came with higher market risk.
* Company-level drill-through helps compare each company against the semiconductor benchmark.

---

## Company Deep-Dive Insights

The Company Deep-Dive page includes short business insights:

* Selected company is benchmarked against the semiconductor group.
* Higher AI Score gap shows stronger AI-driven market impact.
* Positive return gap indicates stronger post-AI performance.
* Similar volatility suggests growth without much additional risk.
* Performance index shows long-term outperformance vs benchmark.

---

## Dashboard Navigation

The dashboard includes:

* Company slicer
* Year slicer
* Executive Overview page
* Company Deep-Dive page
* Drill-through button for selected company analysis
* Back navigation from the deep-dive page

---

## Project Highlights

* Built a two-page interactive Power BI dashboard
* Created custom AI Impact Score using DAX
* Developed normalized stock performance index for fair company comparison
* Added drill-through company-level analysis
* Compared selected companies against a semiconductor benchmark
* Used KPI cards, scatter plots, line charts, bar charts, gauge visuals, and matrix summary
* Designed an executive-style dashboard with filters, navigation, action button, and key insights

---

## Limitations

* The AI Impact Score is a custom analytical metric and should be interpreted as a relative indicator, not a financial recommendation.
* Stock prices are influenced by many factors beyond AI, including macroeconomic conditions, interest rates, earnings, supply chain constraints, and company-specific events.
* The dashboard focuses on historical performance and does not predict future stock returns.
* Daily return and volatility are based on available historical data in the dataset.
* The normalized index helps compare relative performance but does not represent market capitalization or company valuation.

---

## Future Enhancements

* Add market capitalization comparison
* Include P/E ratio and revenue growth data
* Add analyst sentiment or news-based AI exposure scoring
* Compare semiconductor stocks with broader technology indices
* Add dynamic AI-era date selection
* Include company fundamentals for stronger financial analysis
* Add a dedicated risk-return quadrant classification

---

## Conclusion

This Power BI dashboard provides an end-to-end analysis of how the AI boom affected major semiconductor stocks. It combines market performance, return, volatility, trading activity, and a custom AI Impact Score to identify leading AI-driven semiconductor companies.

The dashboard also includes a company-level drill-through page that compares each selected company against the broader semiconductor benchmark. This project demonstrates practical skills in Power BI, DAX, data modeling, financial analytics, benchmark analysis, and dashboard storytelling.

---

## Disclaimer

This project is for educational and portfolio purposes only. It is not intended to provide financial advice, investment recommendations, or stock market predictions.
