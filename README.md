# Global Country Comparison: Economy, Trade & Demographics (Tableau)

![Tableau](https://img.shields.io/badge/Tableau-Public%20%26%20Desktop-E97627.svg)
![Interactive Story](https://img.shields.io/badge/Dashboards-3%20%2B%20Story-blue.svg)

**Live Interactive Dashboard:** [View on Tableau Public](https://public.tableau.com/views/Mini_Project_17928596175180/Map-GDPperCapita?:language=en-US&:display_count=n&:origin=viz_share_link)  
**Video Walkthrough:** [Watch Demo on Google Drive](https://drive.google.com/file/d/11xLWUSxmblUR-XuBVQcHj-YBDbkRWNIC/view?usp=sharing)

**Interactive Case Study:** [View on Portfolio Website](https://mahmoud-abdelhafez1.github.io/mahmoud-portfolio/projects/tableau-country-comparison.html)

---

## 1. Project Overview
An interactive **Tableau** visual analytics project comparing **229–237 countries and territories** across global wealth (`$55.64T` GDP), population (`6.45B`), life expectancy (`67.9 years`), international trade (`$8.82T` exports / `$8.82T` imports), energy balance, external debt, and macroeconomic stress.

## 2. Business Problem
Global development analysts and policy researchers need a unified interactive view to compare income tiers, demographic pressures, trade surpluses/deficits, energy self-sufficiency, and inflation/unemployment risks across countries without manually cross-referencing spreadsheets.

## 3. Project Objectives
1. Classify countries into `Income Tier` (`Low`, `Middle`, `High Income`) and `Economic Zone` (`Normal Zone`, `High Inflation`, `High Unemployment`, `High Stress`).
2. Compute trade balance, external debt-to-GDP ratio, internet penetration rate, natural population growth, and electricity consumption per capita.
3. Build three coordinated dashboards and a **Global Development Story** for executive storytelling.

## 4. Dataset Description
- **Source File:** `data/Country Data Comparison(Tableau).csv`
- **Packaged Workbook:** `Global_Country_Comparison.twbx` (contains embedded `.hyper` extract)
- **Key Metrics:** `GDP`, `GDP - per capita`, `Population`, `Life expectancy at birth`, `Infant mortality rate`, `Total fertility rate`, `Exports`, `Imports`, `Debt - external`, `Electricity - production/consumption`, `Internet users`, `Unemployment rate`, `Inflation rate`.

## 5. Tools & Technologies
- **Tableau Desktop / Tableau Public** (Calculated Fields, Parameters, Set/Filter Actions, Story Points)

## 6. Data Cleaning & Preparation
- Created calculated fields for `Income_Tier`, `Economic Zone` (4-quadrant inflation/unemployment matrix), `Trade Balance` (`Exports - Imports`), `External Debt to GDP Ratio`, `Internet Penetration Rate (%)`, `Natural Population Growth Rate`, and `Electricity per Capita (kWh)`.

## 7. Analysis Process
Organized into **3 Dashboards + 1 Story**:
1. **Global Overview:** Choropleth GDP per capita map, `Rich vs Life Expectancy` scatter plot, `Top 20 Economies by GDP` treemap, and `Most Populous Countries` bar chart.
2. **Trade, Economy & Energy:** `Trade Balance` (Top 15 economies), `Electricity Production vs Consumption`, `Electricity Use per Person`, `External Debt vs GDP`, and `Inflation vs Unemployment` quadrant scatter.
3. **People & Country Detail:** `Income Tier Profile` heatmap, `Infant Mortality by Income Tier` median distribution, `Natural Growth Rate`, dynamic parameter ranking (`Select Metric`), and country-level summary table.

## 8. Key Findings
- **Wealth & Longevity Gap:** High-income countries average **`77.5` years** life expectancy vs. **`56.5` years** in low-income countries (a `21`-year gap), with infant mortality median dropping from **`69.3`** to **`5.9`** per 1,000 live births.
- **Global Economy Concentration:** The **United States (`$11.75T`)** and **China (`$7.26T`)** lead global GDP, while Germany (`+$176.6B`) and Japan (`+$137.0B`) lead trade surpluses vs. the US trade deficit (`-$681.0B`).
- **Energy & Debt:** **Iceland (`25,922 kWh`)** and **Norway (`23,383 kWh`)** lead per-capita electricity use; several major economies exceed `100%` external debt-to-GDP.

## 9. Business Recommendations
- Target digital infrastructure and healthcare investments toward high-growth, lower-income regions where internet penetration (`0.1%–1.7%`) and infant survival lag behind global medians.
- Monitor countries in the `High Stress` quadrant (`>10%` inflation and `>10%` unemployment) for macroeconomic risk exposure.

## 10. Dashboard Preview

### Global Overview
![Global Overview](images/01_global_overview.png)

### Trade, Economy & Energy
![Trade, Economy & Energy](images/02_trade_economy_energy.jpeg)

### People & Country Detail
![People & Country Detail](images/03_people_country_detail.png)

### Global Development Story
![Global Development Story](images/04_global_development_story.png)

## 11. Project Structure
```text
tableau-global-country-analysis/
├── data/
│   └── Country Data Comparison(Tableau).csv
├── docs/
│   └── Tableau_Project_Documentation.pdf
├── images/
│   ├── 01_global_overview.png
│   ├── 02_trade_economy_energy.jpeg
│   ├── 03_people_country_detail.png
│   └── 04_global_development_story.png
├── Global_Country_Comparison.twbx
├── .gitignore
└── README.md
```

## 12. How to Run the Project
- **Online:** Open the [Tableau Public Interactive Dashboard](https://public.tableau.com/views/Mini_Project_17928596175180/Map-GDPperCapita?:language=en-US&:display_count=n&:origin=viz_share_link) directly in your browser.
- **Locally:** Download `Global_Country_Comparison.twbx` and open it in **Tableau Desktop** or **Tableau Public**.

## 13. Data Sources & Acknowledgments
- Country Data Comparison global socioeconomic dataset (DEPI Data Analytics training).
