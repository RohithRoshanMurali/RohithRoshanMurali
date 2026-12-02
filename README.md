<p align="center">
  <img src="hydroclimate-banner.jpg" alt="Illustration of rain falling over mountains, with a river winding through farmland to the coast" width="100%">
</p>

<h1 align="center">Rohith Roshan Murali</h1>

<p align="center">
  <strong>Environmental engineer studying how climate affects water and communities</strong>
  <br>
  Climate &amp; Water · Climate Risk · Satellite Data &amp; Machine Learning
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/rohithroshan98">LinkedIn</a> ·
  <a href="https://medium.com/@rohithroshanmurali">Medium</a> ·
  <a href="mailto:rohithroshanmurali@gmail.com">Email</a>
  <br>
  <sub>M.Tech in Environmental Engineering, IIT Hyderabad · Based in India · Seeking PhD opportunities</sub>
</p>

---

## Research at a glance

I use weather records, river measurements, maps and satellite images to study how rivers respond to weather and where extreme heat and heavy rain may affect communities. I want to know whether a model trained in one region can make useful predictions in another.

<p align="center">
  <strong>Gather observations</strong> → <strong>Build forecasts and maps</strong> → <strong>Test across places and time</strong>
</p>

For my PhD, I’d like to explore physically informed machine learning. That means using what we know about how water moves and how the climate behaves to guide what a model learns from data.

## 🔬 Ongoing research

### 🌊 HydroShift-US

**Can AI estimates of precipitation from satellites improve next-day river-flow forecasts?**

<p align="center">
  <img src="hydroshift-us-precipitation.jpg" alt="Two views of the same river valley. Daymet is shown with ground weather stations, and PARDIG-LR is shown with a satellite observing the valley." width="720">
  <br>
  <em>Concept illustration of the two precipitation sources HydroShift-US will test for next-day river-flow forecasting.</em>
</p>

In this independent project, I’ll focus on periods when rivers run high and test the forecasts on dates and U.S. watersheds held out from training.

| Precipitation source | How it fits into the study |
|:---|:---|
| **Daymet** | The conventional source of precipitation data used as the benchmark. |
| **PARDIG-LR** | Google DeepMind’s AI-derived satellite precipitation estimates, at roughly 10 km resolution and 15-minute intervals. |

I’ll test each source with two models, XGBoost and a regional LSTM built in PyTorch. For each model, I’ll use the same watersheds, dates, other inputs and training and testing splits. In each historical test, the model uses weather data through one day to predict the following day’s flow. I’ll check the predictions against river-flow measurements from CAMELS-US.

**Where it stands** — The workspace is set up and the research protocol is provisionally complete. I’m checking data access and coverage for a possible 1999–2014 study period. Model evaluation is a later step.

Alongside the study, I’m developing an AI research assistant to help check data quality, track experiments and interpret model behavior. Python code handles the scientific calculations.

### 🌡️ Mapping extreme heat and heavy rain

- **So far** — I’ve checked long-term climate records for trends and matched the data to regional boundaries so I can map it.
- **In progress** — I’m defining what counts as an extreme event and working out how to use those maps to see who or what could be affected.

## ✅ Selected completed work

| Project | What I did |
|:---|:---|
| 🧬 [**Drug Resistance in Wastewater**](https://github.com/RohithRoshanMurali/Wastewater-AMR-Prediction) | Used 447 wastewater samples to predict how many different rare drug-resistance genes each sample contained. I tested the model on one city at a time, using only the other cities’ samples for training. |
| 🌡️ [**Tamil Nadu Climate Trends**](https://github.com/RohithRoshanMurali/Tamil-Nadu-Climate-Trends) | Used NASA air temperature data from 2000–2023 to map how temperatures changed across districts and seasons. |
| 🛰️ [**Finding Farmland in Satellite Images**](https://github.com/RohithRoshanMurali/AI-Research-Portfolio/tree/main/DL/Low-Resolution-Agri-Classification) | Compared two models on a set of 6,000 satellite images. The simpler model was almost as accurate at telling farmland from other land. |
| 🌧️ [**Next-Day Rainfall Prediction**](https://github.com/RohithRoshanMurali/AI-Research-Portfolio/tree/main/ML/Rainfall_Prediction_Classifier) | Built a model to predict whether it would rain the next day. On the test data, it was **84% accurate overall** and caught **51% of rainy days**. |

<p align="center">
  <a href="https://github.com/RohithRoshanMurali/Tamil-Nadu-Climate-Trends/blob/main/9.jpg"><img src="https://raw.githubusercontent.com/RohithRoshanMurali/Tamil-Nadu-Climate-Trends/main/9.jpg" alt="Two maps of Tamil Nadu showing average air temperature by district in summer and winter, each with its own temperature scale" width="680"></a>
  <br>
  <em>From my Tamil Nadu analysis (2000–2023). Compare average summer and winter temperatures across districts. Each map has its own scale.</em>
</p>

## 🧪 Research background

At IIT Hyderabad, I studied how pollutants affect living organisms, how plants can help remove contaminants, and how to monitor microplastics and a chemical called BPA in the Musi River.

## 🧰 Methods and tools

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/GeoPandas-139C5A?style=flat&logo=geopandas&logoColor=white" alt="GeoPandas">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/PostGIS-336791?style=flat&logo=postgresql&logoColor=white" alt="PostGIS">
</p>

- **Building and testing models** — Python, scikit-learn, XGBoost, PyTorch
- **Working with maps and satellite data** — QGIS, GeoPandas, PostgreSQL/PostGIS
- **Studying climate and water** — trend analysis, water-quality modelling
