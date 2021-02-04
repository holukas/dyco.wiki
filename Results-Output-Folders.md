Output folders that are created during processing.

## Processing Chain

More info can be found [here](https://github.com/holukas/dyco/wiki/Processing-Chain).

![DYCO processing chain](https://github.com/holukas/dyco/blob/main/images/dyco_processing_chain.png)  
> **Figure 1**: The 4 Phases of the DYCO processing chain.  

## Folders Generated During Processing

**0-0_log** *Contains log file*  

**1-0__input_files__overview** *Phase 1: Overview of input files*  
**1-1__input_files__covariances** *Phase 1: Covariances found during lag search, for each input file*  
**1-2__input_files__covariances_plots** *Phase 1: Plots of 1-1 covariance files*  
**1-3__input_files__time_lags_overview** *Phase 1: Overview of time lags found in 1-1 across all files*  
**1-4__input_files__time_lags_overview_histograms** *Phase 1: Histogram plots of 1-3*  
**1-5__input_files__time_lags_overview_timeseries** *Phase 1: Time series plots of 1-3*  
**1-6__input_files__normalization_lookup_table** *Phase 1: Look-up table for daily default time lags for each day, based on 1-3*  
**1-7__input_files__normalized** *Phase 1: Normalized files*  

**2-0__normalized_files__overview** *Phase 2: Overview of normalized files from Phase 1*  
**2-1__normalized_files__covariances** *Phase 2: Covariances found during lag search, for each normalized file*  
**2-2__normalized_files__covariances_plots** *Phase 2: Plots of 2-1 covariance files*  
**2-3__normalized_files__time_lags_overview** *Phase 2: Overview of time lags found in 2-1 across all files*  
**2-4__normalized_files__time_lags_overview_histograms** *Phase 2: Histogram plots of 2-3*  
**2-5__normalized_files__time_lags_overview_timeseries** *Phase 2: Time series plots of 2-3*  
**2-6__normalized_files__normalization_lookup_table** *Phase 2: Look-up table for daily default time lags for each day, based on 2-3*  
**2-7__normalized_files__normalized** *Phase 2: Normalized files (refined)*  

**3-0__refined_normalized_files__overview** *Phase 3: Overview of normalized files (refined) from Phase 2*  
**3-1__refined_normalized_files__covariances** *Phase 3: Covariances found during lag search, for each normalized file (refined)*  
**3-2__refined_normalized_files__covariances_plots** *Phase 3: Plots of 3-1 covariance files*  
**3-3__refined_normalized_files__time_lags_overview** *Phase 3: Overview of time lags found in 3-1 across all files*  
**3-4__refined_normalized_files__time_lags_overview_histograms** *Phase 3: Histogram plots of 3-3*  
**3-5__refined_normalized_files__time_lags_overview_timeseries** *Phase 3: Time series plots of 3-3*  
**3-6__refined_normalized_files__final_time_lags_lookup_table** *Phase 3: Look-up table for daily default time lags for each day, based on 3-3*  
**3-7__refined_normalized_files__normalized** *Phase 3: Final lag-compensated files*  

**SUMMARY** *Phase 4: Additional plots*  
