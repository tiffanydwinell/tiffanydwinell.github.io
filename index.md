# Portfolio

---

## Projects
### [Spectral Analysis of Ocean Currents and Water Temperature at Arroyo Quemada Reef](https://github.com/tiffanydwinell/arroyo-quemada-time-series)

I hypothesized an inverse relationship between current speed and water temperature over periods of 2-8 days, as slower currents could allow water to accumulate heat around the reef. The results partially supported my hypothesis: there was statistically significant coherence within this band, but the observed phase difference was -90°, indicating temperature lagged current speed by approximately 1.01-1.67 days. This suggests more complex mechanisms may be involved, such as cross-shore transport of water masses with different temperatures.

[Click for notebook](https://colab.research.google.com/drive/1byzj6OoLtUqMGQyDeg-iDXHsl5tQh5-t?usp=sharing)

<img src="https://raw.githubusercontent.com/tiffanydwinell/arroyo-quemada-time-series/main/figures/speed_temp_coh_phase_full.svg" width="700">
<img src="https://raw.githubusercontent.com/tiffanydwinell/arroyo-quemada-time-series/main/figures/speed_temp_coh_phase_peaks.svg" width="700">

### [NOAA Buoys Temperature Trend Project (1999-2025)](https://colab.research.google.com/drive/1W8xehiSRHrlF6nvNKGjg3Aytl6Ex2pMR?usp=sharing)

In this project, I identified a significant ocean warming trend (+0.049°C/year) after using regression to control for geographical and seasonal variation. However, the geographic distribution of buoys was an important confounding factor, where buoys shifted toward warmer locations over time. When restricting the analysis to buoys observed consistently over time, the estimated warming trend decreased by 38%.

<img src="images/buoy_clusters.svg?raw=true"/>
<img src="images/linreg_1.svg?raw=true"/>

### [SCCOOS Pier Pressure Time Series Analysis (2021)](https://colab.research.google.com/drive/1IOU2oAcNATKU3J9i5EVK3XYG6jAwpJIL?usp=sharing)

In this mini-project, I used least-squares fitting and Fourier analysis to model automated pressure data from the Scripps Pier in 2021. To apply Fourier analysis effectively, I selected a time period within 2021 with fewer anomalous measurement increments and linearly interpolated missing values. As a result, I identified three major tidal constituents in the data, which were confirmed by plotting the spectrum as well.

<img src="images/spectrum.svg?raw=true"/>

---




---
<p style="font-size:11px">Page template forked from <a href="https://github.com/evanca/quick-portfolio">evanca</a></p>
<!-- Remove above link if you don't want to attibute -->
