<p align="center">
  <img src="hydroclimate-banner.jpg" alt="Rain over a mountain watershed and a river flowing through farmland to the coast" width="100%">
</p>

<h1 align="center">Rohith Roshan Murali</h1>

<p align="center">
  <strong>Environmental engineer studying rivers, floods and machine learning</strong><br>
  M.Tech, IIT Hyderabad · B.Tech, NIT Tiruchirappalli · Seeking PhD opportunities
</p>

<p align="center">
  <a href="#current-research">FloodShift</a> ·
  <a href="#completed-research">HydroShift-US</a> ·
  <a href="#how-my-methods-changed">Research methods</a> ·
  <a href="#other-projects">Other projects</a> ·
  <a href="mailto:rohithroshanmurali@gmail.com">Email</a>
</p>

**How well does an environmental model work in a place it has never seen?**

In a wastewater study across four Indian cities, my model’s average error in Delhi was nearly three times its error in Chennai. That difference changed how I test models. I now look at which places and events account for the largest errors.

## Current research

### [FloodShift](https://github.com/RohithRoshanMurali/FloodShift)

**Does adding elevation and slope to satellite radar images improve maps of temporary floodwater?**

I’m designing a study using Sentinel-1 radar images taken before and during floods. I plan to compare models using radar alone with models that also use terrain data. I’ll hold entire flood events out of training and give each event equal weight so large floods don’t dominate the results.

I’ll also check how reliable the predicted probabilities are. For example, when a model assigns an 80% chance of flooding, how often does the reference map show floodwater?

[View the study plan](https://github.com/RohithRoshanMurali/FloodShift#planned-comparison) · Workspace ready. Data selection and experiments are pending.

## Completed research

### [HydroShift-US](https://github.com/RohithRoshanMurali/hydroshift_us)

**Did AI-reconstructed rainfall improve next-day streamflow estimates in unseen watersheds?**

I compared Daymet, which estimates rainfall from weather stations, with PARDIG-LR, which uses AI to reconstruct rainfall from satellite and atmospheric data. I developed the models on 27 US catchments and tested them on 24 others using historical records from 1999 to 2014.

**Daymet produced lower average error across all days** for Ridge regression, XGBoost and LSTM. The Daymet LSTM had the lowest mean absolute error at **0.989 mm/day**, measured as runoff depth across the catchment.

[![Mean absolute streamflow error for each model and rainfall source across the 24 test catchments. Daymet had lower error in all three comparisons.](https://raw.githubusercontent.com/RohithRoshanMurali/hydroshift_us/main/docs/assets/hydroshift-all-day-mae.png)](https://github.com/RohithRoshanMurali/hydroshift_us)

**On high-flow days, the evidence was less clear.** I scored 6,709 high-flow days separately out of 135,388 catchment-days. The uncertainty intervals for XGBoost and LSTM included zero, so I couldn’t establish which rainfall source performed better when rivers ran high.

<details>
<summary>How I compared the rainfall sources and checked uncertainty</summary>

I changed only the rainfall source within each model pair. Both versions used the same dates, catchments, 90 days of weather history, mean elevation and slope. I excluded past streamflow from the inputs and saved all predictions before opening the test discharge records.

![Workflow showing matched rainfall inputs and independent testing on 24 catchments](https://raw.githubusercontent.com/RohithRoshanMurali/hydroshift_us/main/docs/assets/hydroshift-workflow.png)

I defined high flow as observed discharge above each catchment’s 95th percentile. The chart shows how much the prediction error changed when I replaced Daymet with PARDIG-LR. Positive differences favour Daymet.

![Paired error differences for XGBoost and LSTM. Both all-day intervals are above zero. Both high-flow intervals cross zero.](https://raw.githubusercontent.com/RohithRoshanMurali/hydroshift_us/main/docs/assets/hydroshift-source-differences.png)

I treated this as a retrospective study. I could align the records by date, but I couldn’t verify whether every input would have been available when a real-time forecast was issued.

</details>

[Explore the methods, code and results](https://github.com/RohithRoshanMurali/hydroshift_us)

## How my methods changed

My rainfall classifier achieved 84% accuracy but detected only 51% of rainy days. That experience led me to score high-flow days separately in HydroShift-US. In FloodShift, I’m taking the same idea further by measuring performance for each flood event.

<details>
<summary>View my research methods poster, 2022–2026</summary>

[![Five lessons from my environmental research, covering missed events, geographic validation, observation times and software testing](research-methods.png)](research-methods.png)

</details>

## Other projects

- [**Antimicrobial resistance in wastewater**](https://github.com/RohithRoshanMurali/Wastewater-AMR-Prediction) · Used 447 samples to predict the number of rare resistance genes. I trained on three cities and tested on the fourth, rotating through all four cities.
- [**Tamil Nadu climate trends**](https://github.com/RohithRoshanMurali/Tamil-Nadu-Climate-Trends) · Mapped district temperatures and seasonal patterns from 2000 to 2023.
- [**Farmland in satellite images**](https://github.com/RohithRoshanMurali/AI-Research-Portfolio/tree/main/DL/Low-Resolution-Agri-Classification) · Compared a CNN and a hybrid Vision Transformer on 6,000 images. The simpler CNN achieved similar test accuracy.
- [**Next-day rainfall prediction**](https://github.com/RohithRoshanMurali/AI-Research-Portfolio/tree/main/ML/Rainfall_Prediction_Classifier) · Examined how often a weather classifier missed rainy days.

<details>
<summary>View the Tamil Nadu temperature maps</summary>

<p align="center">
  <a href="https://github.com/RohithRoshanMurali/Tamil-Nadu-Climate-Trends/blob/main/9.jpg"><img src="https://raw.githubusercontent.com/RohithRoshanMurali/Tamil-Nadu-Climate-Trends/main/9.jpg" alt="Side-by-side maps of average summer and winter air temperatures by district in Tamil Nadu, each with its own scale." width="680"></a>
</p>

</details>

## About me

At IIT Hyderabad, I studied water pollution and how plants remove contaminants. My current work combines environmental engineering, satellite observations and machine learning.

For my PhD, I want to study how knowledge of water movement and storage helps models make more reliable predictions in regions with limited observations.

**Modelling and analysis** · Python, R, SQL, scikit-learn, XGBoost, PyTorch and SHAP  
**Geospatial tools** · QGIS, GeoPandas and PostGIS

<p align="center">
  <a href="mailto:rohithroshanmurali@gmail.com">Email</a> ·
  <a href="https://www.linkedin.com/in/rohithroshan98">LinkedIn</a> ·
  <a href="https://medium.com/@rohithroshanmurali">Medium</a>
</p>
