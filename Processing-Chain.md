![DYCO processing chain](https://github.com/holukas/dyco/blob/main/images/dyco_processing_chain.png)  
> **Figure 1**: The 4 Phases of the DYCO processing chain. DYCO uses eddy covariance raw data files as input and produces lag-compensated raw data files as output.  
  
The processing chain comprises 4 Phases.  

# Phase 1

**First normalization to daily default _reference_ lag**

**Phase 1** removes the daily default *reference* lag from *reference* and *target* variables. This is achieved by first calculating the time lag between the turbulent fluctuations of the vertical wind and the turbulent measurements of the *reference* variable (e.g. atmospheric CO<sub>2</sub>) by covariance maximization. The time window for this lag search is iteratively narrowed down (default 3 iterations). Detected time lags are analyzed and daily default *reference* lags are calculated from a selection of high-quality covariance peaks found around the respective date. The *reference* variable and *target* variables are then  compensated for found daily default *reference* lags and saved to new files.

> **Daily default time lags** are calculated from a selection of high-quality covariance peaks during lag search:
> * First, lag times found for a specific day are pooled with lags found for the day before and the day after.
> * Second, the median of the pooled data is calculated.
> * This is done for each day in the dataset, yielding one default time lag for each day.
> * In essence, the daily default time lag for a specific day is the median of found high-quality lags around that day and thus indicates where the "true" lag between the two variables (reference variable and lagged variable) can be found.

![Results from Phase 1](https://github.com/holukas/dyco/blob/main/images/fig_PHASE-1_ITERATION-3_TIMESERIES-PLOT_segment_lag_times_iteration.png)
> **Figure 2**: Found time lags after Phase 1, iteration 3. Analysis of time lags using high-resolution (20Hz) data from the resarch site [Davos in Switzerland](https://www.swissfluxnet.ethz.ch/index.php/sites/ch-dav-davos/site-info-ch-dav/).  
**Red data points** represent the time lag that was found between the turbulent wind (measured by a sonic anemometer) and the CO2 signal (measured by a gas analyzer) recorded at the station. Most time lags were found close to -300, which means that the CO2 signal arrived approx. 300 records later at the gas analyzer than the corresponding wind signal arrived at the sonic anemometer. During other times the lag search yielded noisy results different from -300. These problematic time periods mostly correspond to data measured during nighttime, when the lag search can be challenging due to low turbulence and low CO2 exchange rates. In this example it is relatively safe to say that the "true" lag between the wind and CO2 is close to -300 most of the time.  
However, after 28 Oct most lags are found closer to -400, indicating a systematic shift in the data. This occurs when the time synchronization of the two instruments (sonic anemometer and gas analyzer) did not work.  
**Yellow bars** show the daily default time lag, calculated as the median of found high-quality lags around the respective day (+/- one day).  
**Blue arrows** show how DYCO corrects the daily default time lags for each 30-minute data file.   
The **green bar** shows the daily default lag after Phase 1, iteration 3. Since all files in this example were normalized to zero lag, the new daily default lag is represented by a straight line.

# Phase 2

**Second normalization to daily default time lag (refinement of Phase 1 results)**

**Phase 2** comprises the exact same processing steps as Phase 1, with the  difference that instead of the original input files the normalized files produced during Phase 1 are used. In essence, Phase 2 refines *reference* results from Phase 1. Since the *reference* time series data were already compensated for daily default *reference* lags during the previous phase, Phase 2 can apply a much narrower time window during *reference* lag search. Settings used in Phase 2 are based on results from Phase 1.

![Results after Phase 2, iteration 3](https://github.com/holukas/dyco/blob/main/images/fig_PHASE-2_ITERATION-3_TIMESERIES-PLOT_segment_lag_times_iteration.png)

> **Figure 3**: Found time lags after Phase 2, iteration 3.  
As a result of Phase 1, the daily default time lags (yellow bars) were already close to the target lag (0). This means that the lag compensation during Phase 1 worked well. Note that the systematic shift in lag times, observed for the time period after 28 Oct (see Fig. 2), was already successfully removed during Phase 1: all daily default time lags (yellow) are close to zero. Nevertheless, during Phase 2 daily default time lags are moved even closer to the target lag 0, but only small corrections are necessary (indicated by small blue arrows).

# Phase 3

**Correction for instantaneous time lags**

**Phase 3** detects the final instantaneous lags between the turbulent wind and the *reference* variable. Due to the compensation for daily default time lags in preceding Phases, instantaneous lags for each time period are now found close to zero. Therefore, a narrow window of +/- 100 records can be applied for the final lag search. Lags found within the acceptance limit of +/- 50 records are selected as the final instantaneous *reference* lag for the respective time period. For time periods with lags outside the acceptance limits, the final instantaneous *reference* lag is set to zero. Final instantaneous *reference* time lags are then applied to the *target* variables and lag-compensated files are produced.

![Results after Phase 3](https://github.com/holukas/dyco/blob/main/images/fig_PHASE-3_FINAL_TIME_LAGS_FOR_REFERENCE_VAR.png)

>**Figure 4**: Found instantaneous time lags after Phase 3.  
**Yellow data points** show found time lags for half-hourly data in a narrow lag search window of +/- 100 records.  
The **black solid line** (zero line) corresponds to the daily default time lag after Phase 2, where all files were normalized to a target lag of 0.
**Dashed lines** show lag acceptance limits: time lags found between the upper and lower lag acceptance limit are accepted as final instantaneous lag.  
**Black data points** show the final time lag for the respective half-hourly time period.  
**Green data points** show time periods where the time lag was set to the daily default time lag because the instantaneous lag search yielded a time lag that was outside the acceptance limits (dashed lines).  
_This means that if a time lag is found within the acceptance limits, it is accepted as the final instantaneous lag (black data points circled yellow). If the time lag is found outside the acceptance limits (empty yellow data points), the respective lag is set to the daily default lag (black data points circled green). The empty yellow data points are therefore ignored._

# Phase 4

**Output overview plots**

Central results of the analysis are collected in a `SUMMARY` folder, e.g. Figures 2-4. In addition, a summary plot for covariances is produced (see Fig. 5).

![Covariance evolution from Phase 1 to Phase 3](https://github.com/holukas/dyco/blob/main/images/fig_summary_covariance_evolution.png)

> **Figure 5**: Covariance evolution for half-hourly data from Phase 1 to Phase 3.  
In this example, negative values represent an uptake of CO2 from the atmosphere to the biosphere (carbon sink), while positive values mean an emission of CO2 from the biosphere to the atmosphere (carbon source).  
The **upper panel** shows that half-hourly covariances (raw CO2 fluxes) after Phase 3 are less noisy (less outliers) than covariances from Phases 1 and 2.  
The **lower panel** shows cumulative covariances for the different Phases. In this example, the cumulative covariances correspond to the raw ecosystem flux of CO2 (the CO2 exchange between the biosphere and the atmosphere).  
**How to interpret this plot**: The Phase 3 cumulative covariance in the lower panel (green) is less negative than the cumulative covariances from Phases 1 and 2, i.e. the cumulative carbon uptake was lower. This indicates that (1) noisy covariances can lead to an overestimation of the cumulative carbon flux and therefore the ecosystem carbon budget, and (2) the carbon uptake is potentially overestimated without lag normalization.
