# JB Hi-Fi Laptop Market Dashboard

**View the full dashboard:** [Here](https://app.powerbi.com/view?r=eyJrIjoiOWM1YzhiOTYtYjUwMS00ZWY4LThjMTItMGViNjc2OTkxYzcwIiwidCI6Ijc4NGU5YWE4LWI4ZjQtNGFhOS1iMTgzLTE5ODExNjE5YjllZSJ9)

A daily-refreshed market intelligence dashboard that tracks JB Hi-Fi’s laptop catalog across **pricing, specs, ratings, and promotions**.

## Project Motivation

This project was developed as part of the **Business Intelligence & Data Visualization** course in the M.S. in Applied Data Science program at the **University of Chicago**.

The goal was to move beyond static, academic datasets and build a **production-style business intelligence dashboard** that reflects real-world retail dynamics. Rather than relying on pre-cleaned data, the project intentionally used **raw, publicly available e-commerce data** to simulate industry challenges such as messy inputs, evolving schemas, duplicate records, and incomplete product specifications.

The consumer laptop market was chosen to explore:
- Competitive pricing behavior in a fast-moving retail environment  
- How technical specifications translate into price premiums and customer perception  
- The relationship between discounting strategies, brand positioning, and customer ratings  

The end objective was to demonstrate the ability to design and deliver an **end-to-end BI workflow**—from data collection and governance to transformation, modeling, and insight communication—while framing results in a way that mirrors how business stakeholders consume and act on data.

> Core question: **In a daily price war for consumer attention, are we leading, matching, or chasing?**

---

## Key Insights:
- NVIDIA owns gaming GPUs, Intel risks irrelevance in this space\
Across the full range, Intel rules CPUs (51.7%) and leads GPU SKU count (29.8%). But in the gaming segment, it’s NVIDIA’s kingdom (93% GPU share) with Intel almost absent (2%) and CPUs in gaming still skew Intel (83%). With the RTX 50 series (Blackwell + GDDR7) grabbing headlines, past trends suggest a jump in demand for not just gaming rigs but also creator-ready and AI-capable models, potentially boosting NVIDIA’s SKU share and gaming ASPs.

- Apple proves strong branding can defy discount pressure\
With a ~$2.4K median price, minimal discounting (~9%), and strong SKU presence (29.8% of GPUs), Apple maintains top customer ratings without joining the price-cut race. This is the evidence that competing on discounts alone won’t dent a brand that’s ingrained in consumer identity and seen as worth paying full price for.

- Qualcomm’s potential\
Specs are converging on mobility and efficiency as the sweet spot (most common features: 16–32GB RAM, 14-inch displays, 1TB SSDs). Sitting at 15.3% SKU share and a ~$2.1K median price, Qualcomm’s Snapdragon X Elite/Plus now delivers x86-level performance, 15–20 hours of battery life and widening app compatibility. If consumers continue prioritizing portability over raw benchmark scores, ARM-powered laptops could win a bigger slice of the premium market.


---

## Key Features 

### 1) Pricing Landscape
- SKU count + median price across categories: **Standard / Lightweight / Performance / Gaming**
- Brand pricing trends, SKU concentration, top/bottom priced products
- Market spread benchmarking for pricing strategy

<img width="1423" height="800" alt="JB Hifi_Pricing" src="https://github.com/user-attachments/assets/5d29e8e5-0ea1-4df2-84f9-f98e5df40111" />

### 2) Spec Dominance
- Distribution of **RAM / SSD / CPU / GPU** choices and how they correlate with price + presence
- Useful for understanding which configurations dominate shelf space

<img width="1978" height="1125" alt="JB Hifi_Specs" src="https://github.com/user-attachments/assets/7f7b74ed-f05d-4823-bd45-28c7d86d3638" />

### 3) Rating Momentum
- Brand-level comparison of **median price vs rating vs market presence**
- Tracks rating shifts and model popularity over time

<img width="1958" height="1125" alt="JB Hifi_Rating" src="https://github.com/user-attachments/assets/3bc91706-d7d0-407c-9303-29f70b3a039b" />

### 4) On-Sale Insights
- Discount depth (avg/max %) and product-level deals
- Brand aggressiveness on markdowns + price-vs-rating “value” view

<img width="1958" height="1125" alt="JB Hifi_Sale" src="https://github.com/user-attachments/assets/28a3586f-05d5-4e71-ab0e-4df47e4f2aac" />

---

## Data Pipeline

### 1) Data Collection (Python + Selenium)
- Scrapes laptop listings daily: **price, rating, tags, product info**
- Visits product pages to fetch/parse **technical specifications** (structured data where available)
- Stores daily snapshots with basic **governance**:
  - deduplication checks
  - schema validation
  - row count sanity checks
  - automatic backups/versioning

### 2) Data Cleaning (Python)
- Standardizes pricing and text fields
- Buckets specs (RAM/SSD tiers, screen size groups, CPU/GPU families)
- Flags lifecycle/availability signals where detectable

### 3) BI Integration (Power BI)
- Power Query: additional shaping, grouping, type enforcement
- Power BI: relationships + measures for segmentation and comparisons

**Outputs used in Power BI**
- `results_tagged.csv` — pricing, tags, brand, lifecycle flags  
- `results_specs_cleaned_all.csv` — full technical specifications  

---

## Tech Stack
- **Python** (Selenium, parsing, cleaning)
- **Power BI** (data model + interactive dashboard)
- **Power Query** (transformations)
- **CSV-based pipeline** (exported clean datasets for BI)

---

## How to Use
1. Open the **live dashboard link** above  
2. Use filters to slice by:
   - category (Standard/Lightweight/Performance/Gaming)
   - brand
   - CPU/GPU families
   - RAM/SSD tiers
3. Drill into pricing + promotions to identify who’s discounting and where value exists.

---

## Notes / Assumptions
- This project is based on publicly available product listing data from JB Hi-Fi.
- Availability and catalog composition can change daily; the dashboard reflects the latest refresh.

--- 
