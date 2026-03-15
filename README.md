# 🇮🇳 UIDAI Data Hackathon 2026: Unlocking Societal Trends in Aadhaar Enrolment and Updates

**Authors:** Meghali Mukherjee, Arkaprabha Chakraborty  
**Event:** UIDAI Data Hackathon 2026  

## 📌 Project Overview
Aadhaar functions as a foundational digital identity infrastructure in India. Beyond basic identification, enrolment and update activity data reflects broader societal patterns, including migration, life-cycle transitions, and systemic demand on authentication infrastructure. 

This project analyzes aggregated Aadhaar enrolment, demographic update, and biometric activity data provided by UIDAI. By utilizing temporal aggregation and comparative visualization, we aim to uncover meaningful trends across time, age groups, and regions to provide actionable insights for policy planning and system improvement.

## 📊 Dataset
The analysis relies on the official UIDAI Hackathon dataset, provided as chunked Excel (`.xlsx`) files. 

* **Enrolment Data:** `api_data_aadhar_enrolment_*.xlsx`
* **Demographic Data:** `api_data_aadhar_demographic_*.xlsx`
* **Biometric Data:** `api_data_aadhar_biometric_*.xlsx`

*(Note: Due to file size and hackathon data policies, the raw datasets are not included in this repository. You must place the local `.xlsx` files in the root directory to reproduce the analysis).*

## 🛠️ Tech Stack & Prerequisites
The analysis is written entirely in **R** and formatted as an **R Markdown (.Rmd)** document. 

To run the code, you will need to install the following R packages:
```R
install.packages(c("readxl", "ggplot2", "dplyr", "forcats", "knitr", "scales", "tidyr", "data.table", "lubridate"))
```

## ⚙️ Methodology & Data Pipeline
1.  **Data Ingestion:** Merging multiple chunky Excel files into master tables using `data.table::rbindlist`.
2.  **Data Cleaning:** * Standardizing state names and filtering for valid Indian States/UTs.
    * Building a robust date-parsing function to handle heterogeneous string representations and Excel serial dates.
3.  **Feature Engineering:** Creating temporal variables (e.g., Year-Month) and derived indicators (e.g., Adult Enrolment Share).
4.  **Exploratory Data Analysis:** Generating indexed comparisons to evaluate relative growth trends between fresh enrolments and demographic updates without scale distortion.

## 💡 Key Findings
* **Persistent Adult Enrolment:** High adult participation in Aadhaar enrolment indicates delayed access and migration-linked demand, even post-rollout.
* **Regional Disparities:** State-level aggregation reveals structural differences in access, awareness, and reliance on Aadhaar for service delivery.
* **Identity Maintenance:** Demographic update volumes highlight Aadhaar's role as a "living" identity system that responds to population mobility.
* **System Load:** Sustained biometric activity emphasizes ongoing reliance on authentication infrastructure, extending well beyond initial enrolment.

## 🚧 Limitations & Future Scope
* **Aggregated Data:** The analysis relies on population-level administrative data and does not capture individual-level behavior or causal drivers.
* **Future Integrations:** Future iterations of this project could integrate population denominators, welfare scheme usage data, or district-level socio-economic indicators to deepen policy relevance.

## 🚀 How to Run
1. Clone this repository.
2. Place the UIDAI dataset Excel files into the same directory as the `.Rmd` file.
3. Open the project in RStudio.
4. Click **Knit to Word** (or run `rmarkdown::render()`) to execute the code and generate the final report.
