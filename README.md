# Born Differently — India's Caesarean Divide

> A district-level data story exploring geographical disparities,
> historical trends and the public–private divide in Caesarean
> deliveries across India.

**Domain:** Maternal Health | Public Health | India  
**Author:** Debatreyo Roy  
**Year:** 2026

---

## Overview

Caesarean birth rates vary dramatically across India, with several
districts far exceeding the World Health Organization's (WHO) 10%
reference threshold, raising questions about disparities in
childbirth practices across geographical regions and healthcare
settings.

This data visualization explores the spatial distribution of
Caesarean deliveries across Indian districts using data from the
National Family Health Survey (NFHS-5).

The district-level analysis is complemented by national-level
statistics across multiple NFHS rounds, highlighting the changing
prevalence of Caesarean deliveries and the differences between
public and private healthcare facilities.

---

## Visualization

![Born Differently — India's Caesarean Divide](viz/c_section.jpeg)

---

## Key Findings

### 1. A Pronounced Geographical Divide

Caesarean birth rates are unevenly distributed across India.
While several districts record rates below 10%, others report
rates substantially above this reference threshold.

The highest observed district-level prevalence in the mapped
dataset stands at **82.4%**.

### 2. The Southern Concentration

A prominent geographical concentration of high Caesarean
prevalence emerges across four southern states:

- Telangana
- Andhra Pradesh
- Tamil Nadu
- Kerala

Across districts in these four states, the average district-level
Caesarean birth rate is approximately **40%** — four times the
WHO's 10% reference threshold.

This highlights a distinct regional pattern in India's
Caesarean birth landscape.

### 3. A Growing National Prevalence

National Caesarean birth rates have increased considerably
across successive NFHS rounds.

Based on the figures compiled for this visualization, overall
prevalence increased from **8.5% in NFHS-3** to **27.2% in NFHS-6**, representing more than a threefold increase.

### 4. The Public–Private Divide

Caesarean deliveries are substantially more prevalent in private
healthcare facilities than in public healthcare facilities.

The difference between private and public facility rates
increased from **12.5 percentage points in NFHS-3** to
**37.2 percentage points in NFHS-6**, indicating a widening
disparity across the survey rounds shown.

---

## National-Level Trends

Percentage of births delivered by Caesarean section:

| Survey | Period  | Overall | Private Facilities | Public Facilities |
| ------ | ------- | ------: | -----------------: | ----------------: |
| NFHS-6 | 2023–24 |   27.2% |              54.1% |             16.9% |
| NFHS-5 | 2019–21 |   21.5% |              47.7% |             14.3% |
| NFHS-4 | 2015–16 |   17.2% |              40.9% |             11.9% |
| NFHS-3 | 2005–06 |    8.5% |              27.7% |             15.2% |

### Private–Public Prevalence Gap

| Survey | Difference (Percentage Points) |
| ------ | -----------------------------: |
| NFHS-6 |                           37.2 |
| NFHS-5 |                           33.4 |
| NFHS-4 |                           29.0 |
| NFHS-3 |                           12.5 |

---

## Data Sources

| Dataset                                                                                      | Purpose                                      |
| -------------------------------------------------------------------------------------------- | -------------------------------------------- |
| National Family Health Survey (NFHS-5), 2019–21 by Union Ministry of Health & Family Welfare | District-level Caesarean prevalence          |
| NFHS-3 to NFHS-6 by Union Ministry of Health & Family Welfare                                | National-level historical comparison         |
| India District Administrative Boundary Shapefile by Survey Of India                          | District-level geographical boundaries       |
| World Health Organization (WHO)                                                              | Reference threshold for Caesarean prevalence |

---

## Technology Stack

| Technology       | Application                                  |
| ---------------- | -------------------------------------------- |
| Python           | Data processing and visualization            |
| Pandas           | Data cleaning and exploratory analysis       |
| GeoPandas        | Geospatial processing and choropleth mapping |
| Matplotlib       | Visualization and figure composition         |
| HighlightText    | Custom text formatting and annotations       |
| PyArrow          | Figure-level arrow annotations               |
| Jupyter Notebook | Exploratory analysis and development         |

---

## Author

**Debatreyo Roy**  
Data Analyst | Data Visualization & Storytelling

2026
