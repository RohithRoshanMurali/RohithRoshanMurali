<p align="center">
  <img src="hydroclimate-banner.jpg" alt="Rain falling over mountains and a river flowing through farmland to the coast" width="100%">
</p>

<h1 align="center">Rohith Roshan Murali</h1>

<p align="center">
  <strong>Environmental Engineer interested in AI, Earth Observation and Climate</strong>
  <br>
  IIT Hyderabad · NIT Tiruchirappalli · Seeking PhD opportunities
</p>

<p align="center">
  <a href="mailto:rohithroshanmurali@gmail.com">Email</a> ·
  <a href="https://www.linkedin.com/in/rohithroshan98">LinkedIn</a> ·
  <a href="https://medium.com/@rohithroshanmurali">Medium</a> ·
  <a href="https://rohithroshanmurali.github.io)">WebPage</a>
</p>

---

## A little about me

I've always been curious about how different environmental processes influence one another. How does a change in rainfall affect a river? How does land use influence flooding? And why do similar environmental changes lead to different outcomes across regions?

My background in civil and environmental engineering helped me understand some of these processes. What drew me towards AI was the possibility of exploring these relationships at much larger scales using satellite observations and historical environmental data.

Over time, I became increasingly interested in looking beyond prediction. What fascinates me most is the possibility of asking **what if?**

What if a region had received less rainfall? What if a forest had been replaced by a city? How differently would the environment have responded?

I'd like to spend my research career exploring these questions and developing AI models that help us understand the potential consequences of our environmental decisions before we make them.

## What I'm working on

### [FloodShift](https://github.com/RohithRoshanMurali/FloodShift)

**Does knowing the shape of the land help us map floods more accurately?**

Satellite images help us identify flooded areas. But water also moves according to the elevation and slope of the land.

I'm exploring whether giving an AI model this additional information helps it identify flooded areas during events it has never seen before.

I'm also interested in how much we should trust its predictions.

[Follow the project](https://github.com/RohithRoshanMurali/FloodShift)

## My recent research

### [HydroShift-US](https://github.com/RohithRoshanMurali/hydroshift_us)

**Does rainfall estimated using AI help us predict how much water will flow through a river?**

<p align="center">
  <img src="hydroshift-us-precipitation.jpg" alt="Two approaches to estimating rainfall using weather stations and satellite observations" width="720">
</p>

I compared two ways of estimating rainfall. One relied on weather stations, while the other used AI, satellite observations and atmospheric data.

Using 16 years of historical records, I trained models on 27 US watersheds and tested them on 24 others.

**What did I find?**

The conventional rainfall estimates gave more accurate river-flow predictions overall.

But when rivers ran high, the results were less clear. I couldn't confidently say which rainfall source worked better.

This made me more interested in understanding when and where these models struggle, especially during extreme events.

<details>
<summary>See how the models performed</summary>

<p align="center">
  <img src="https://raw.githubusercontent.com/RohithRoshanMurali/hydroshift_us/main/docs/assets/hydroshift-all-day-mae.png" alt="Comparison of river flow prediction errors using different rainfall sources and models" width="720">
</p>

I tested Ridge regression, XGBoost and LSTM models using Daymet and PARDIG-LR rainfall estimates.

The comparison covered 135,388 daily observations across 24 watersheds, including 6,709 high-flow days.

This was a retrospective study using historical data. Real-time forecasting remains untested.

</details>

[Explore the research and findings](https://github.com/RohithRoshanMurali/hydroshift_us)

## How my approach has changed

One of my earlier rainfall models achieved 84% accuracy.

It sounded promising until I realised it had missed almost half the rainy days.

Since then, I have paid more attention to what an average score might hide.

In my wastewater study, I looked at individual cities. In HydroShift-US, I looked at individual watersheds and days when rivers ran high. In FloodShift, I plan to look at individual flood events.

Each project has changed how I approach the next one.

<details>
<summary>See how my research methods evolved</summary>

<p align="center">
  <img src="research-methods.png" alt="How I refined my research methods by learning from earlier projects" width="720">
</p>

</details>

## Other things I've worked on

- [**Drug resistance in wastewater**](https://github.com/RohithRoshanMurali/Wastewater-AMR-Prediction) · Studied 447 wastewater samples across four Indian cities to understand how prediction accuracy varies between cities.

- [**Climate trends in Tamil Nadu**](https://github.com/RohithRoshanMurali/Tamil-Nadu-Climate-Trends) · Mapped how temperatures varied across districts and seasons between 2000 and 2023.

- [**Finding farmland in satellite images**](https://github.com/RohithRoshanMurali/AI-Research-Portfolio/tree/main/DL/Low-Resolution-Agri-Classification) · Compared two AI models using 6,000 images. The simpler model performed almost as well.

- [**Predicting rainfall**](https://github.com/RohithRoshanMurali/AI-Research-Portfolio/tree/main/ML/Rainfall_Prediction_Classifier) · Explored how well weather observations help predict rain the following day.

## What I'd like to explore next

I'm interested in combining what we know about the physical environment with what AI learns from data.

How would a river respond if rainfall patterns changed? What would happen if farmland became urban land? How reliably could we answer these questions in places where measurements are scarce?

These are some of the questions I'd like to explore during my PhD.

## Tools I work with

**Programming** · Python, R, SQL

**Machine learning** · Scikit-learn, XGBoost, PyTorch

**Maps and satellite data** · QGIS, GeoPandas, PostGIS

---

<p align="center">
  <strong>Interested in research collaborations and PhD opportunities.</strong>
  <br><br>
   <a href="mailto:rohithroshanmurali@gmail.com">Email</a> ·
  <a href="https://www.linkedin.com/in/rohithroshan98">LinkedIn</a> ·
  <a href="https://medium.com/@rohithroshanmurali">Medium</a> ·
  <a href="https://rohithroshanmurali.github.io)">WebPage</a>
</p>
