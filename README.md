# 👋 Hey, I’m Rohith Roshan

I started in environmental engineering labs.  
Now I build machine learning and geospatial models for climate and environmental systems.

🎓 M.Tech in Environmental Engineering — IIT Hyderabad  
🌍 Environmental Data Science | Climate Risk | GeoAI | Machine Learning for Earth Systems  
🇮🇳 Based in India

---

## 🌱 What I Work On

I work at the intersection of environmental systems, machine learning, climate data, and geospatial analysis.

My focus is moving beyond simply building predictive models toward understanding how environmental signals vary across space, generalize across regions, and translate into risk.

Right now, I work on:

- 🌡️ Climate extremes and hydro-climatic variability
- 🗺️ Spatial modelling, Earth observation, and hazard mapping
- 🧠 Interpretable and uncertainty-aware machine learning
- 🌊 Environmental prediction across water, climate, and ecological systems
- 🛰️ Deep learning for satellite and geospatial data
- 🔬 Data-driven modelling of complex environmental systems

---

## 🔎 Current Research Themes

### 🌡️ Climate Extremes and Risk

I am interested in how climate extremes evolve across space and time, and how environmental observations can be translated into evidence about hazard, exposure, impact, and risk.

Current directions include:

- 🔥 Heatwave and extreme-temperature analysis
- 🌧️ Extreme rainfall and climate-event characterization
- 📈 Mann–Kendall trend diagnostics
- 🗺️ Spatial hazard mapping
- 🎯 Threshold-based extreme-event detection
- ⚠️ Climate-impact and risk modelling
- 🧩 Hazard–exposure integration

My longer-term goal is to move from:

**Extreme detection → Hazard mapping → Exposure → Impact → Risk prediction**

---

### 🌊 Hydro-Climatic Regime Discovery

I am currently developing a multivariate framework for identifying recurring hydro-climatic states before attempting drought prediction.

The working system combines variables such as:

- 🌧️ Precipitation
- 💧 Groundwater
- 🌊 Discharge
- 🌡️ Soil temperature at multiple depths
- 🌱 Soil and subsurface environmental variables

The modelling workflow includes:

- PCA and dimensionality reduction
- K-Means clustering
- Hierarchical clustering
- Regime characterization
- Regression and tree ensembles
- Neural-network-based prediction
- Multi-metric evaluation

The research question is whether recurring hydro-climatic regimes can provide useful predictive structure beyond any single climate variable.

---

### 🗺️ Spatial Environmental Systems

Environmental processes are spatial, so the modelling framework needs to respect that structure.

I work with:

- 🧩 Raster and vector data integration
- 📍 Spatial joins and geospatial feature engineering
- 🔥 Hotspot and spatial-pattern analysis
- 🗄️ PostgreSQL / PostGIS workflows
- 📐 Spatial aggregation and scale effects
- 🛰️ Earth observation data
- 🌍 Regional environmental mapping

---

### 🤖 Machine Learning for Environmental Data

My work focuses on evaluation rigor, interpretability, and generalization rather than headline accuracy alone.

Methods I currently use include:

- 🌲 Random Forest
- 🌳 HistGradientBoosting
- ⚡ XGBoost
- 📉 Logistic and linear models
- 🧪 Structured cross-validation
- 🌍 Leave-One-Region-Out validation
- 🧠 Neural networks
- 🔎 SHAP-based interpretation
- 📊 PCA and unsupervised learning
- 🛰️ CNN and CNN–Transformer architectures

---

## 🚀 Selected Projects

### 🧬 Wastewater Antimicrobial Resistance Prediction

Built a machine-learning framework to predict **sample-level rare antimicrobial resistance gene richness** from wastewater resistome profiles.

Dataset:

- 447 wastewater samples
- 3,354 antimicrobial resistance genes
- Chennai, Delhi, Kolkata, and Mumbai
- 86.7% sparse feature matrix
- 1,019 non-rare ARG predictors

Approach:

- Built a leakage-safe modelling pipeline
- Compared Ridge, Random Forest, and HistGradientBoosting
- Used 4-fold Leave-One-City-Out validation
- Applied log-transformed target modelling
- Performed out-of-fold SHAP interpretation
- Annotated predictive ARGs by resistance mechanism

Performance:

- **R² = 0.564 ± 0.077**
- **Spearman ρ = 0.757 ± 0.115**

The project showed that environmental ARG profiles contain geographically transferable predictive information, while error structure still varies across cities.

Focus: **generalization, leakage prevention, environmental heterogeneity, and interpretable ML.**

---

### 🛰️ CNN–Transformer Hybrid for Satellite-Based Land Classification

Developed a PyTorch image-classification pipeline to distinguish agricultural and non-agricultural land from satellite imagery.

Dataset:

- 6,000 RGB satellite images
- 4,800 training images
- 1,200 validation images
- 64 × 64 image inputs

Architecture:

- Three-block CNN feature extractor
- 64 spatial tokens derived from CNN feature maps
- Transformer encoder with 4 layers and 4 attention heads
- CNN baseline compared against a CNN–Transformer hybrid

Results:

- CNN validation accuracy: **99.7%**
- CNN–Transformer hybrid: **99.8%**
- CNN errors: **4 / 1,200**
- Hybrid errors: **3 / 1,200**

The additional Transformer capacity improved only one prediction, showing that the simpler CNN was sufficient for this relatively separable binary classification task.

Focus: **representation learning, architecture comparison, and model parsimony.**

---

### 🌆 Long-Term Urban Heat and Climate Analysis, Tamil Nadu

Analyzed district-level air-temperature patterns across Tamil Nadu from 2000–2023 using NASA POWER climate data.

Methods:

- 38 district centroids
- Monthly and annual T2M aggregation
- Urban–rural group comparison
- Mann–Kendall trend testing
- Welch’s t-test
- Seasonal mapping
- Hot-month frequency analysis

Key findings:

- 7 districts showed statistically significant increasing annual temperature trends
- Urban and rural temperature differences varied strongly by season
- Spatial temperature patterns were heterogeneous across Tamil Nadu
- Hot-month frequency was higher in parts of the south and delta region

The analysis uses centroid-based air temperature and does **not** treat the urban–rural difference as a satellite-derived UHI intensity estimate.

Focus: **spatiotemporal climate analysis, statistical inference, and geospatial interpretation.**

---

### 🌧️ Next-Day Rainfall Prediction

Built a reproducible supervised-learning pipeline for next-day rainfall prediction using Australian weather observations.

Workflow:

- Complete-case filtering
- Three Melbourne-area weather stations
- 7,557 final modelling observations
- Feature engineering for seasonality
- Numeric and categorical preprocessing using `ColumnTransformer`
- Stratified train/test split
- Random Forest with 5-fold GridSearchCV
- Final evaluation on an isolated 20% test set

Results:

- Best cross-validated accuracy: **0.85**
- Held-out test accuracy: **0.84**
- Recall for rain events: **0.51**

The model classified no-rain conditions well but missed 175 of 358 rain events, highlighting why class-specific metrics matter more than accuracy alone.

Focus: **reproducible ML pipelines, model selection, class imbalance, and honest evaluation.**

---

### 🌊 Hydro-Climatic Regime Discovery and Drought Prediction

Current research project exploring whether recurring multivariate hydro-climatic states can improve drought prediction.

Implemented foundation:

- Environmental data ingestion from Parquet workflows
- Standardization of correlated variables
- PCA and explained-variance analysis
- K-Means clustering
- WCSS and silhouette evaluation
- Hierarchical linkage analysis

Under development:

- Regime characterization
- Drought-response modelling
- Regression and tree ensembles
- Neural networks
- Held-out evaluation and interpretation

Focus: **multivariate environmental state discovery before supervised prediction.**

---

### 🌡️ Climate Extremes, Hazard Mapping and Impact Modelling

Current research direction focused on translating long-term climate observations into spatially explicit evidence about hazard and climate-driven risk.

Implemented foundation:

- Long-term climate-data analysis
- Mann–Kendall trend diagnostics
- Time-series checks
- GIS workflows integrating climate rasters with administrative boundaries

Research direction:

**Extreme-event detection → Hazard mapping → Exposure → Impact → Risk**

Planned work includes:

- Event-threshold design
- Extreme-event characterization
- Hazard–exposure integration
- ML-based impact and risk prediction
- Uncertainty-aware and interpretable modelling

Focus: **spatiotemporal climate-risk modelling and environmental decision support.**

---

### 🌿 Ecotoxicology and Phytoremediation — Master’s Research

Before moving deeper into data science, I worked in experimental environmental systems at IIT Hyderabad.

My research included:

- 🧪 Zebrafish embryo toxicity experiments on Bisphenol A
- 🌱 Phytoremediation using *Heliconia psittacorum*
- 💧 Water and wastewater contaminant studies
- 🧬 Environmental microbiology workflows
- 🔬 ATR-FTIR and GC-MS/MS analysis
- 🌊 Microplastic and BPA monitoring in the Musi River

This work built my foundation in experimental design, environmental mechanisms, field sampling, uncertainty, and scientific interpretation.

---

## 🧰 Tech Stack

### 🐍 Programming

- Python
- R
- SQL

### 🤖 Machine Learning

- scikit-learn
- XGBoost
- Statsmodels
- SHAP
- PCA
- K-Means
- Hierarchical clustering

### 🧠 Deep Learning

- PyTorch
- TensorFlow
- Keras
- CNNs
- Transformers
- CNN–Transformer hybrids
- MLPs
- RNN / LSTM fundamentals

### 🗺️ Geospatial and Earth Observation

- QGIS
- GeoPandas
- Raster workflows
- PostgreSQL
- PostGIS
- Satellite imagery
- Spatial mapping and analysis

### 🌊 Environmental Modelling

- QUAL2K / QUAL2Kw
- Climate time-series analysis
- Mann–Kendall trend testing
- Hydro-climatic analysis
- Water-quality modelling
- Environmental risk analysis

---

## 📈 Where I’m Heading

My research direction is evolving from:

**Environmental Engineering**  
↓  
**Environmental Data Science**  
↓  
**Machine Learning and Deep Learning**  
↓  
**GeoAI and Climate Systems**  
↓  
**Environmental Intelligence and Climate-Risk Modelling**

I am particularly interested in building **multimodal and spatiotemporal environmental models** that combine:

- Climate and weather observations
- Earth observation
- Hydrological data
- Environmental monitoring
- Geospatial information
- Machine learning and deep learning

with an emphasis on:

- Prediction under uncertainty
- Spatial generalization
- Interpretability
- Physically meaningful representations
- Transferability across regions
- Decision support

---

## 🔭 Future Research Directions

### Climate Risk & Resilience

- Heatwave prediction
- Extreme rainfall and flood risk
- Compound climate extremes
- Climate-impact modelling
- Climate-risk intelligence systems

### Earth Observation & GeoAI

- Land-cover and land-change monitoring
- Environmental change detection
- Agricultural monitoring
- Coastal and ecosystem analysis
- Transferable geospatial models

### Environmental Intelligence

- River water-quality prediction
- Agricultural vulnerability modelling
- Environmental AMR
- Ecosystem monitoring
- Integrated environmental-risk assessment

### AI for Environmental Systems

- Multimodal environmental models
- Environmental decision-support systems
- Environmental digital twins
- Research-assistant systems for environmental science

---

## 🎯 Long-Term Goal

Build scientifically grounded environmental intelligence systems that translate complex Earth-system observations into actionable understanding of climate and environmental risk.

---

## 🤝 Let’s Connect

💼 LinkedIn: [linkedin.com/in/rohithroshan98](https://www.linkedin.com/in/rohithroshan98)  
✍️ Medium: [medium.com/@rohithroshanmurali](https://medium.com/@rohithroshanmurali)  
📧 Email: rohithroshanmurali@gmail.com

---

🌍 **Environmental systems are complex. My goal is to build models that respect that complexity rather than hide it behind accuracy scores.**
