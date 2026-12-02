<p align="center">
  <img src="hydroclimate-banner.jpg" alt="Illustration of rain falling over mountains, with a river winding through farmland to the coast" width="100%">
</p>

<h1 align="center">Rohith Roshan Murali</h1>

<p align="center">
  <strong>Environmental engineer studying rivers, weather and climate risk</strong>
  <br>
  M.Tech, IIT Hyderabad · India · Seeking PhD opportunities
</p>

<p align="center">
  <a href="#hydroshift-us">Current research</a> ·
  <a href="#completed-projects">Projects</a> ·
  <a href="#skills-and-research-interests">Skills</a> ·
  <a href="#about">About</a>
</p>

---

## HydroShift-US

**Can satellite-based estimates of precipitation improve tomorrow’s river-flow forecast?**

<p align="center">
  <img src="hydroshift-us-precipitation.jpg" alt="Two views of the same river valley. Daymet is shown with ground weather stations, and PARDIG-LR is shown with a satellite observing the valley." width="720">
</p>

I’m comparing **Daymet**, a weather-station-based dataset, with **PARDIG-LR**, Google DeepMind’s AI estimates from satellites. I’ll test how well each helps predict river flow when rivers run high and in U.S. watersheds the models haven’t seen before.

**In progress** · Checking data access and coverage before preparing the data for model testing.

<details>
<summary>How I’ll test it</summary>

I’ll try each precipitation source with XGBoost and a regional PyTorch LSTM. For a fair comparison, each pair uses the same watersheds, dates, other inputs and training and testing splits. The models use weather data through one day to predict the next day’s flow. I’ll compare their forecasts with CAMELS-US river measurements. The candidate study period is 1999–2014.

</details>

**Also in progress** · Mapping where extreme heat and heavy rain could affect communities.

## Completed projects

- [**Tamil Nadu Climate Trends**](https://github.com/RohithRoshanMurali/Tamil-Nadu-Climate-Trends) — Mapped district air temperatures and seasonal patterns from 2000 to 2023.
- [**Finding Farmland in Satellite Images**](https://github.com/RohithRoshanMurali/AI-Research-Portfolio/tree/main/DL/Low-Resolution-Agri-Classification) — Compared two models on 6,000 images. The simpler one was almost as accurate.
- [**Next-Day Rainfall Prediction**](https://github.com/RohithRoshanMurali/AI-Research-Portfolio/tree/main/ML/Rainfall_Prediction_Classifier) — Predicted rain with 84% overall accuracy and caught 51% of rainy days in the test data.
- [**Drug Resistance in Wastewater**](https://github.com/RohithRoshanMurali/Wastewater-AMR-Prediction) — Studied 447 samples and tested whether models trained in some cities worked in another.

<details>
<summary>View the Tamil Nadu temperature maps</summary>

<p align="center">
  <a href="https://github.com/RohithRoshanMurali/Tamil-Nadu-Climate-Trends/blob/main/9.jpg"><img src="https://raw.githubusercontent.com/RohithRoshanMurali/Tamil-Nadu-Climate-Trends/main/9.jpg" alt="Side-by-side maps of average summer and winter air temperatures by district in Tamil Nadu, each with its own scale." width="680"></a>
</p>

</details>

## Skills and research interests

- **What I use** — Python, scikit-learn, XGBoost and PyTorch for building and testing models. QGIS, GeoPandas and PostGIS for working with maps and geographic data.
- **What I’m developing now** — A way to test whether river-flow forecasts work in new watersheds, plus an AI research assistant to help check data quality, track experiments and interpret model behavior. Python handles the scientific calculations.
- **What I’d like to explore in a PhD** — Using machine learning with maps and satellite data (GeoAI) to understand climate risk. I’m also interested in physically informed machine learning, where what we know about how water moves guides the model.

## About

My research started in environmental engineering labs at IIT Hyderabad, where I studied water pollution and how plants can help remove contaminants.

<p align="center">
  <a href="mailto:rohithroshanmurali@gmail.com">Email</a> ·
  <a href="https://www.linkedin.com/in/rohithroshan98">LinkedIn</a> ·
  <a href="https://medium.com/@rohithroshanmurali">Medium</a>
</p>
