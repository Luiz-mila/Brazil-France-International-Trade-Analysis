# 🌍 Brazil-France International Trade Analysis

![Python](https://img.shields.io/badge/Python-3.8+-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-green)
![Status](https://img.shields.io/badge/Status-Complete-success)

## 🎯 Project Overview

**Business Challenge:** Understanding bilateral trade dynamics between Brazil and France to identify strategic opportunities, sector strengths, and vulnerability to external shocks.

**Solution:** Comprehensive analysis of US$ 23.5 billion in Brazil-France exports (2016-2020), examining product concentration, geographic distribution, and year-over-year trends including pandemic impact.

**Key Deliverables:** Export evolution tracking, product concentration analysis, city-level performance rankings, and pre/post-pandemic comparisons.

---

## 📈 Key Findings

### 💰 Trade Performance (2016-2020)
- **Total Export Value:** US$ 23.5 billion
- **Peak Year:** 2018 (US$ 5.24 billion)
- **Pandemic Impact (2020):** -24.0% decline vs 2019
- **Top Product Category:** Food Industry Residues (24.0% of exports)
- **Leading Exporter (2020):** Duque de Caxias - RJ (US$ 279.4M)

### 📦 Export Concentration
- **Top 10 Products:** 78.0% of total exports (high concentration)
- **Top 3 Products:** US$ 10.9 billion (46.5% of total)
- **Export Profile:** Commodities (food residues, ores) + High-tech (aerospace, machinery)

### 🏙️ Geographic Distribution (2020)
- **Port Cities Dominate:** Duque de Caxias (RJ) leads with US$ 279.4M
- **Agricultural Hub:** Luís Eduardo Magalhães (BA) #2 with US$ 265.3M
- **Industrial Strength:** São Paulo state with 2 cities in top 10
- **Regional Diversity:** Top 10 cities span 7 different states

### 📉 2020 Pandemic Impact
- **Average City Decline:** -28.7% (top 10 cities)
- **Hardest Hit:** Parauapebas (PA) -63.3%, São José dos Campos (SP) -52.0%
- **Resilient Performers:** Duque de Caxias +5.2%, Luís Eduardo Magalhães +17.7%
- **Sector Vulnerability:** Aerospace and mining sectors heavily impacted

---

## 📊 Data Visualizations

### Export Evolution Over Time
![Export Evolution](images/exports_evolution.png)

*Five-year trend showing steady growth 2016-2019 followed by sharp 2020 pandemic-driven decline. Peak performance in 2018 (US$ 5.24B) represents 32% above 2020 levels.*

---

### Top Exported Products
![Top Products](images/top_products.png)

*Food industry residues lead at US$ 5.64B (24%), followed by ores at US$ 3.40B (14.5%). Top 10 products represent 78% of total exports, indicating high concentration risk.*

---

### Geographic Distribution (2020)
![Top Cities](images/top_cities_2020.png)

*Duque de Caxias (RJ) dominates 2020 exports with US$ 279.4M, driven by machinery and mineral fuels. Top 10 cities account for US$ 1.50B (38% of 2020 exports).*

---

### Year-over-Year City Performance
![City Comparison](images/cities_comparison_2019_2020.png)

*2020 pandemic impact evident: 8 of 10 leading cities experienced decline. Only Duque de Caxias (+5.2%) and Luís Eduardo Magalhães (+17.7%) grew, both benefiting from essential goods exports.*

---

## 🗂️ Project Structure
```
Brazil-France-International-Trade-Analysis/
├── data/
│   └── brazil-france-exports.csv    # Trade data (not tracked in Git)
├── notebooks/
│   └── brazil-france-export-analysis.ipynb
├── images/                          # Generated visualizations
│   ├── exports_evolution.png
│   ├── top_products.png
│   ├── top_cities_2020.png
│   └── cities_comparison_2019_2020.png
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 💡 Business Recommendations

### Risk Mitigation (High Priority)
⚠️ **Reduce concentration dependency** - Top 10 products = 78% of exports  
⚠️ **Geographic diversification** - Top city = 7% of 2020 exports (moderate concentration)  
⚠️ **Pandemic resilience planning** - 8/10 cities declined in 2020  
⚠️ **Commodity price hedging** - 38.5% of exports are raw materials (ores + food residues)  

### Growth Opportunities
✅ **Study resilient sectors** - Food residues grew despite pandemic (essential goods)  
✅ **Support recovering sectors** - Aerospace down 52% presents rebound opportunity  
✅ **Expand agricultural exports** - Luís Eduardo Magalhães +17.7% shows potential  
✅ **Strengthen port infrastructure** - Port cities weathered crisis better  

### Strategic Positioning
✅ **Capitalize on EU Green Deal** - Food waste valorization aligns with circular economy  
✅ **Aerospace recovery planning** - Pre-pandemic sector strength (US$ 1.25B)  
✅ **Value chain upgrades** - Move from raw materials to processed goods  
✅ **Crisis preparedness** - Build buffer capacity in essential goods sectors  

---

## 🛠️ Technical Stack

### Data Analysis
- **Pandas** - Data manipulation and time series analysis
- **NumPy** - Numerical operations and calculations
- **Jupyter** - Interactive analysis environment

### Visualization
- **Matplotlib** - Core plotting and customization
- **Seaborn** - Statistical graphics and color palettes

### Methodology
- Time series analysis (5-year trend identification)
- Year-over-year comparative analysis (2019 vs 2020)
- Geographic clustering (city-level performance)
- Product concentration analysis (HS2 classification)
- Crisis impact assessment (pandemic effects)

---

## 🚀 How to Run

### Prerequisites
```bash
Python 3.8+
Jupyter Notebook
```

### Installation

1. **Clone repository**
```bash
git clone https://github.com/Luiz-mila/Brazil-France-International-Trade-Analysis.git
cd Brazil-France-International-Trade-Analysis
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
```

3. **Add data file**
Place `brazil-france-exports.csv` in `data/` folder

4. **Run analysis**
```bash
jupyter notebook notebooks/brazil-france-export-analysis.ipynb
```

5. **View results**
All visualizations automatically saved to `images/` folder

---

## 📚 Data Schema

### Export Dataset
| Column | Description |
|--------|-------------|
| Year | Export year (2016-2020) |
| City | Brazilian city of origin |
| SH2 Description | Harmonized System product classification (2-digit level) |
| US$ FOB | Export value in US dollars (Free On Board) |

**Coverage:** Complete Brazil-France bilateral exports  
**Period:** 2016-2020 (includes pre and post-pandemic data)  
**Source:** Brazilian trade statistics  
**Total Records:** 50,000+ individual export transactions  

---

## 📊 Key Statistics Summary

### Export Performance
```
Year    | Export Value      | YoY Change
--------|-------------------|------------
2016    | US$ 4.62 billion  | Baseline
2017    | US$ 4.45 billion  | -3.6%
2018    | US$ 5.24 billion  | +17.8% ⭐ Peak
2019    | US$ 5.22 billion  | -0.4%
2020    | US$ 3.97 billion  | -24.0% ⚠️ Pandemic
--------|-------------------|------------
Total   | US$ 23.5 billion  | 5-year period
```

### Top 5 Product Categories (All-Time)
```
1. Food Industry Residues    → US$ 5.64B (24.0%)
2. Ores, Slag & Ash          → US$ 3.40B (14.5%)
3. Machinery & Reactors      → US$ 1.89B (8.0%)
4. Wood Pulp                 → US$ 1.86B (7.9%)
5. Aircraft & Spacecraft     → US$ 1.25B (5.3%)
                        Total → 59.7% of exports
```

### Top 5 Cities (2020)
```
1. Duque de Caxias - RJ      → US$ 279.4M (+5.2% vs 2019) ✅
2. Luís Eduardo Magalhães - BA → US$ 265.3M (+17.7%) ✅
3. Ponta Grossa - PR         → US$ 187.8M (-24.0%)
4. São José dos Campos - SP  → US$ 172.9M (-52.0%) ⚠️
5. Rio de Janeiro - RJ       → US$ 122.5M (-44.6%)
```

---

## 🎓 Skills Demonstrated

### Business Analysis
✅ International trade pattern identification  
✅ Export concentration risk assessment  
✅ Crisis impact analysis (COVID-19)  
✅ Geographic competitiveness evaluation  
✅ Sector vulnerability mapping  

### Data Science
✅ Time series analysis (multi-year trends)  
✅ Year-over-year comparative analytics  
✅ Multi-dimensional aggregation (product × city × time)  
✅ Statistical summary generation  

### Data Visualization
✅ Color-coded performance indicators  
✅ Horizontal bar charts for rankings  
✅ Side-by-side comparisons (2019 vs 2020)  
✅ Gradient visualizations for temporal data  

### Strategic Thinking
✅ Pandemic resilience assessment  
✅ Portfolio concentration analysis  
✅ Risk identification and mitigation strategies  
✅ Data-driven policy recommendations  

---

## 🌍 Business Context

### Why This Matters

**For Policymakers:**
- Identify vulnerable sectors requiring support
- Allocate infrastructure investment based on export performance
- Develop crisis response frameworks for future shocks

**For Exporters:**
- Benchmark performance against regional competitors
- Identify growth opportunities in resilient sectors
- Understand market dynamics and demand patterns

**For Investors:**
- Assess sector risk exposure (commodity vs manufactured goods)
- Evaluate geographic diversification of export base
- Track recovery trajectories post-crisis

**For Analysts:**
- Understand Brazil's competitive position in European markets
- Quantify pandemic impact on trade flows
- Study relationship between product type and crisis resilience

---

## 💡 Key Insights

### What Went Right (2016-2019)
✅ Consistent growth trajectory (+13% CAGR 2016-2018)  
✅ Diversified product portfolio (78 product categories)  
✅ Strong presence in high-value sectors (aerospace, machinery)  
✅ Nationwide participation (multiple states represented)  

### 2020 Crisis Impact
⚠️ 24% overall decline in exports  
⚠️ Aerospace sector heavily impacted (-52% in São José dos Campos)  
⚠️ Mining sector vulnerable (-63% in Parauapebas)  
✅ Essential goods remained resilient (food products, agricultural)  
✅ Two cities achieved growth despite pandemic  

### Strategic Vulnerabilities Identified
🔴 High product concentration (top 3 = 47% of exports)  
🔴 Commodity dependency (39% raw materials)  
🔴 External shock sensitivity (pandemic impact severe)  
🟡 Moderate geographic concentration (manageable risk)  
🟢 Sector diversity provides some resilience  

---

## 👤 Author

**Luiz Milaré**  
Luiz Milaré
Business Intelligence & Data Analyst

Data professional focused on transforming complex datasets into strategic insights. Experienced in revenue analysis, performance metrics, and behavioral pattern detection.

📧 Email: luizmilare958@gmail.com

💼 LinkedIn: www.linkedin.com/in/luiz-milar%C3%A9-a5869519a/

🐙 GitHub: https://github.com/Luiz-mila 

---

## 📄 License

This project is for educational and portfolio purposes.

---

## 🙏 Acknowledgments

Analysis methodology inspired by international trade economics research and export competitiveness frameworks. Dataset sourced from Brazilian official trade statistics.

---

## 📌 Project Highlights

- ✅ **Real-world impact analysis** - Quantified COVID-19 pandemic effects on bilateral trade
- ✅ **Multi-dimensional insights** - Product, geographic, and temporal analysis
- ✅ **Actionable recommendations** - Specific strategies for risk mitigation and growth
- ✅ **Professional visualizations** - Publication-ready charts with business context
- ✅ **Complete documentation** - Reproducible analysis with clear methodology