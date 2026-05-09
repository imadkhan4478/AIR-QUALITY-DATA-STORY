# The Air We Breathe: Air Quality & Public Health

A Scrollytelling Analysis of Air Quality Index (AQI) and its real-world impact on public health outcomes.

[![Live Demo](https://img.shields.io/badge/Live_Demo-View_Project-blue?style=for-the-badge)](https://imadkhan4478.github.io/AIR-QUALITY-DATA-STORY/)

## 📖 Overview
This project is a narrative web visualization exploring the relationship between air quality and public health outcomes across 5,811 environmental observations. The central finding — that the Air Quality Index (AQI) bears a near-zero correlation (r = -0.014) with hospital admissions — forms the narrative spine of a scrollytelling experience. It combines author-driven exposition with reader-driven interactive exploration.

### 👥 Team Members
- **Imad Khan** (Registration No. 2023451)
- **Mussab Altaf** (Registration No. 2023476)
- **Course**: DS-351 Data Visualization

## 📊 Dataset
**Air Quality Health Impact Dataset**
- **Records**: 5,811 environmental observations
- **Features**: 15 features covering pollutants, meteorological conditions, and health outcomes.
- **Key Predictors**: AQI, PM10, PM2.5, NO2, SO2, O3.
- **Key Outcomes**: Hospital Admissions, Respiratory Cases, Cardiovascular Cases, Health Impact Score.
- *Note: The dataset is clean with zero missing values across all fields.*

## 🔍 Key Findings

1. **The AQI Paradox**: Hospital admissions, respiratory cases, and cardiovascular cases are virtually invariant across AQI severity tiers. The Pearson correlation between AQI and hospital admissions is r = -0.014. AQI alone is insufficient as a health predictor.
2. **PM2.5 as Primary Signal**: Fine particulate matter exhibits the strongest pollutant-outcome associations (r = +0.025 for respiratory cases). It consistently leads all other pollutants in both outcome dimensions.
3. **Weather as Compound Risk Factor**: Hot, low-wind conditions amplify health burden (highest mean Health Impact Score of 95.00). High wind speed consistently attenuates risk across all temperature tiers by dispersing ground-level pollutants.

## 🚀 Interactive Experience (Scrollytelling)
The visualization is structured using a classic three-act narrative arc:
- **Act I - Setup**: Establishes the scale of the problem, introduces the dataset, and shows the uniform distribution of AQI tiers.
- **Act II - Confrontation**: Reveals the paradox where higher AQI does not necessarily mean higher hospital admissions. Showcases pollutant correlations and compound weather effects.
- **Act III - Resolution**: Concludes the narrative and opens up a reader-driven explorer tool to filter by AQI tiers and observe metrics interactively.

### Interactive Features
- **AQI Category Filter**: Allows readers to isolate any AQI severity tier and observe health metric changes in real time.
- **Chapter Navigation Dots**: Fixed right-side dots for direct jump-to-section access.
- **Tooltip Hover States**: Progressive disclosure of exact data values on chart elements.
- **Scroll Progress Bar**: Ambient feedback reinforcing linear narrative progression.

## 🎨 Visual Design & Aesthetics
- **Dark Theme Rationale**: A deep navy background reduces luminance contrast, directing the eye to data-encoded elements and creating an atmospheric, nocturnal connotation appropriate for air quality reporting.
- **Color Palette**: Saffron Gold (primary highlights), Seafoam Teal (Good AQI/secondary accents), and Coral Red (Hazardous/negative).
- **Typography System**: 
  - *Cormorant Garamond* (Serif) for section headlines to signal elegance and authority.
  - *Lato* (Sans-serif) for body text to maintain high legibility and humanist proportions.
  - *JetBrains Mono* (Monospace) for numerical data, values, and statistical labels.

## 🛠️ Technologies Used
- **Data Analysis**: Python (pandas, NumPy)
- **Exploratory Data Analysis (EDA)**: Matplotlib, Seaborn
- **Interactive Web Visualization**: HTML, CSS, JavaScript, D3.js (v7)

## 📚 References
- Bostock, M., Ogievetsky, V., & Heer, J. (2011). *D3: Data-Driven Documents.*
- Segel, E., & Heer, J. (2010). *Narrative visualization: Telling stories with data.*
- World Health Organization. (2021). *WHO Global Air Quality Guidelines.*
- The Pudding Visual Essays.
- NYT The Upshot / Visual Journalism.

---
*Submitted for DS-351 Data Visualization | May 10, 2026*
