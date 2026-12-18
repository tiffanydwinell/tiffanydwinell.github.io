# Portfolio

---

## Projects

### [Personalized Recipe Rating Prediction Using Bayesian Regression](https://github.com/tiffanydwinell/personalized-recipe-rating-prediction/tree/main)

I developed a Bayesian linear regression model using feature engineering, NLP, and hyperparameter tuning to predict users' future recipe ratings on a scale from 1-5. Using a chronological train/validation/test split, the model outperformed both baselines. I also identified shifts in user engagement and rating distributions that may have limited the model's generalizability to the later test period.

<img src="https://raw.githubusercontent.com/tiffanydwinell/personalized-recipe-rating-prediction/main/figures/val_mse_by_user_history.svg" width="400">
<img src="https://raw.githubusercontent.com/tiffanydwinell/personalized-recipe-rating-prediction/main/figures/cold_start_by_year.svg" width="800">
<img src="https://raw.githubusercontent.com/tiffanydwinell/personalized-recipe-rating-prediction/main/figures/rating_by_user_status.svg" width="800">

---

### [NOAA Buoys Temperature Trend Project (1999-2025)](https://github.com/tiffanydwinell/noaa-buoy-temperature-trends)

In this project, I analyzed sea surface temperature trends and identified a shift in buoy coverage toward warmer locations over time. After controlling for geographic sampling differences and seasonality, the estimated warming rate decreased by 38% (from 0.062°C/year to 0.038°C/year). Additionally, the Caribbean and tropical western Atlantic exhibited a higher warmer rate than California coastal waters, as evidenced by nonoverlapping 95% confidence intervals.

<img src="https://raw.githubusercontent.com/tiffanydwinell/noaa-buoy-temperature-trends/main/figures/changing_buoy_network.svg" width="800">
<img src="https://raw.githubusercontent.com/tiffanydwinell/noaa-buoy-temperature-trends/main/figures/cluster_trends_map.svg" width="500">

---

### [Spectral Analysis of Ocean Currents and Water Temperature at Arroyo Quemada Reef](https://github.com/tiffanydwinell/arroyo-quemada-time-series)

I hypothesized an inverse relationship between current speed and water temperature over periods of 2-8 days, as slower currents could allow water to accumulate heat around the reef. The results partially supported my hypothesis: there was statistically significant coherence within this band, but the observed phase difference was -90°, indicating temperature lagged current speed by approximately 1.01-1.67 days. This suggests more complex mechanisms may be involved, such as cross-shore transport of water masses with different temperatures.

<img src="https://raw.githubusercontent.com/tiffanydwinell/arroyo-quemada-time-series/main/figures/speed_temp_coh_phase_full.svg" width="700">
<img src="https://raw.githubusercontent.com/tiffanydwinell/arroyo-quemada-time-series/main/figures/speed_temp_coh_phase_peaks.svg" width="700">

---

### [SCCOOS Pier Pressure Time Series Analysis (2021)](https://colab.research.google.com/drive/1IOU2oAcNATKU3J9i5EVK3XYG6jAwpJIL?usp=sharing)

In this mini-project, I used least-squares fitting and Fourier analysis to model automated pressure data from the Scripps Pier in 2021. To apply Fourier analysis effectively, I selected a time period within 2021 with fewer anomalous measurement increments and linearly interpolated missing values. As a result, I identified three major tidal constituents in the data, which were confirmed by plotting the spectrum as well.

<img src="images/spectrum.svg?raw=true"/>

---

## Peer-Reviewed Publications
*Published as Tiffany Schell*

Waller, R., Corbett, N., Raine, A., Wagner, N. J., Broussard, A., Edmonds, D., Reardon, S., Jones, C., Itkin-Ofer, M., Schell, T., & Neumann, C. S. (2021). Reduced sensitivity to affiliation and psychopathic traits. *Personality Disorders: Theory, Research, and Treatment*, 12(5), 437–447. https://doi.org/10.1037/per0000423

Wasil, A.R., Gillespie, S., Schell, T., Lorenzo-Luaces, L., & DeRubeis, R. (2021). Estimating the real-world usage of mobile apps for mental health: Development and application of two novel metrics. *World Psychiatry*, 20(1), 137–138. https://doi.org/10.1002/wps.20827



---
<p style="font-size:11px">Page template forked from <a href="https://github.com/evanca/quick-portfolio">evanca</a></p>
<!-- Remove above link if you don't want to attibute -->
