![DYCO processing chain](https://github.com/holukas/dyco/blob/main/images/fig_processing_chain.jpg)  
> **Figure 1**: The 4 Phases of the DYCO processing chain.  
  
The processing chain comprises 4 Phases.  

# Phase 1

During Phase 1, the time lag between a reference variable (e.g. wind) and the lagged variable (e.g. atmospheric CO2) is calculated. The time window for this lag search is iteratively narrowed down (default 3 iterations). Detected time lags are analyzed and the default time lag for each day is calculated. Variables of interest are then compensated for found daily default lags. 

**Daily default time lags** are calculated from a selection of high-quality covariance peaks during lag search:
* First, lag times found for a specific day are pooled with lags found for the day before and the day after.
* Second, the median of the pooled data is calculated.
* This is done for each day in the dataset, yielding one default time lag for each day.
* In essence, the daily default time lag for a specific day is the median of found high-quality lags around that day.

![Results from Phase 1](https://github.com/holukas/dyco/blob/main/images/fig_PHASE-1_ITERATION-3_TIMESERIES-PLOT_segment_lag_times_iteration.png)
> **Figure 2**: Analysis of time lags using high-resolution (20Hz) data from the resarch site [Davos in Switzerland](https://www.swissfluxnet.ethz.ch/index.php/sites/ch-dav-davos/site-info-ch-dav/).  
**Red data points** represent the time lag that was found between the turbulent wind (measured by a sonic anemometer) and the CO2 signal (measured by a gas analyzer) recorded at the station. Most time lags were found close to -300, which means that the CO2 signal arrived approx. 300 records later at the gas analyzer than the corresponding wind signal arrived at the sonic anemometer. During other times the lag search yielded noisy results different from -300. These problematic time periods mostly correspond to data measured during nighttime, when the lag search can be challenging due to low turbulence and low CO2 exchange rates. In this example it is relatively safe to say that the "true" lag between the wind and CO2 is close to -300 most of the time.  
However, after 28 Oct most lags are found closer to -400, indicating a systematic shift in the data. This occurs when the time synchronization of the two instruments (sonic anemometer and gas analyzer) did not work.  
**Blue arrows** show how DYCO corrects the daily default time lags for each 30-minute data file.   
The **green bar** shows the daily default lag after Phase 1, iteration 3. Since all files in this example were normalized to zero lag, the new daily default lag is represented by a straight line.

# Phase 2

_description coming soon_

![Results after Phase 2, iteration 3](https://github.com/holukas/dyco/blob/main/images/fig_PHASE-2_ITERATION-3_TIMESERIES-PLOT_segment_lag_times_iteration.png)

# Phase 3

_description coming soon_

![Results after Phase 3](https://github.com/holukas/dyco/blob/main/images/fig_PHASE-3_FINAL_TIME_LAGS_FOR_REFERENCE_VAR.png)

# Phase 4

_description coming soon_
