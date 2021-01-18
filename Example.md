In this example, we install DYCO from pip and then use it in a small example script to find the time lag between two signals. We then remove the found time lag also from three other signals.

If you want to follow along with this example and run it on your computer, you can download the example data and example script [here](https://github.com/holukas/dyco/tree/main/example).

# Installation

You can install `DYCO` using pip. The most current version at the time of writing is `DYCO v1.0.6`.  
`pip install dyco`

Alternatively, you can download the source code and create a Python conda environment to run the code in. The respective `environment.yml` is provided.  
Or, after downloading the source code, use the `requirements.txt` file to install all needed depencies via pip.

# Example Data

This example uses 20Hz raw data of turbulent wind and the greenhouse gases CO2 (carbon dioxide), N2O (nitrous oxide) and CH4 (methane). Data were measured in 2016 at the research station Davos in Switzerland ([more info](https://www.swissfluxnet.ethz.ch/index.php/sites/ch-dav-davos/site-info-ch-dav/))

We will use 10 raw data files with data from 24 Oct 2016, recorded between 11:00 and 15:30. Each of these files contains 30 minutes of raw data:   
`20161024100000.csv  20161024110000.csv  20161024120000.csv  20161024130000.csv  20161024140000.csv`  
`20161024103000.csv  20161024113000.csv  20161024123000.csv  20161024133000.csv  20161024143000.csv`

Note that in practice, considerably more than 10 files would be used with `DYCO`. Normally the script should be run on a dataset that consists of at least several days of data, but for the purpose of this example 10 files are sufficient. For the research site Davos, `DYCO` is used on multi-year datasets.

Each of these files contains more data than the variables we are interested in.

Data in the files look like this (20161024110000.csv):
* Header with variable names in 1st row
* Timestamp in 1st column
* Data starting in 2nd column

In this example, the imporant variables are: 
* wind (`w_ms-1_rot_turb`)
* CO2 (`co2_ppb_qcl_turb`)
* N2O (`n2o_ppb_qcl`)
* CH4 (`ch4_ppb_qcl`)

# Goal

The goal is to prepare the N2O and CH4 data in the raw data files for an easier and more accurate calculation of the respective ecosystem fluxes.

First we want to remove the time lag between the wind variable and the CO2 variable. Then, we will use this information to remove the time shift also from the other signals (N2O, CH4). Finding the lag between wind and CO2 is relatively easy because the CO2 exchange at the site is strong. In contrast, finding the lag between wind and N2O or CH4 is challenging due to low N2O and CH4 exchange.

# Running The Code

[Example settings](https://github.com/holukas/dyco/blob/main/example/example.py)

* Recommended usage is to import the DYCO package in your project via `import dyco`.
* At the moment it is also necessary to include the import `from pathlib import Path`.
* The script is started with `dyco.run(**args)`, please see the example file for more info.

## Parameters

At the moment (v1.0.6) the `dyco.run(**args)` method takes 19 parameters and is therefore not optimized for command line input. In the following, we will look at all parameter in the context of this example.

* `var_reference='w_ms-1_rot_turb'`: str  
Reference variable. 'w_ms-1_rot_turb` is the column name of the turbulent wind in the data file.  
This is the unlagged signal that is recorded at the given timestamp. Lags are determined in relation to this signal. 

* `var_lagged='co2_ppb_qcl_turb'`: str  
Lagged variable. 'co2_ppb_qcl_turb' is the column name of the turbulent CO2 measurements in the data file.  
This is the lagged signal. The time lag of this signal is determined in relation to the reference signal `var_reference`.

* `var_target=['co2_ppb_qcl_turb', 'n2o_ppb_qcl', 'ch4_ppb_qcl']`: list of str  
Target columns. Column names of the variables the lag that was found between `var_reference` and `var_lagged` should be applied to.  

* `indir=Path('L:/Dropbox/luhk_work/programming/DYCO_Dynamic_Lag_Compensation/example/input_data')`: Path
Source folder that contains the data files.  
At the moment (v1.0.6) it is necessary to provide the full path like given in the example.

* `outdir=Path('L:/Dropbox/luhk_work/programming/DYCO_Dynamic_Lag_Compensation/example/output')`: Path  
Output folder for results.  
At the moment (v1.0.6) it is necessary to provide the full path like given in the example. No extra subfolder is created, results are directly output to this folder.

* `fnm_pattern='2016*.csv'`: str, accepts regex  
Filename pattern for raw data file search.  
Example files are named e.g. `20161024100000.csv`, whereby the filename contains date and time info (year, month, day, hours, minutes, seconds). Here, all files are csv files that start with 2016.

* `fnm_date_format='%Y%m%d%H%M%S'`: str  
Filename date format as datetime format strings. Is used to parse the date and time info from the filename of found files. Only files found with `fnm_pattern` will be parsed. At the momen (v1.0.6) the filename must contain datetime information.
With the data file named '20161015123000.csv' the corresponding setting is: fnm_date_format='%Y%m%d%H%M%S'  
For format codes see e.g. [here](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes).

* `dat_recs_timestamp_format='%Y-%m-%d %H:%M:%S.%f'`: str  
Timestamp format for each row record in the data files, will be created if False.  
The timestamp for each row in the example files looks like this e.g. `2016-10-24 10:00:00.024999` and contains year, month, day, hours, minutes, seconds and also microseconds. 

* `dat_recs_nominal_timeres=0.05`: float
Nominal (expected) time resolution of data records in the files, given as one record every x seconds.  
The example files were recorded at 20Hz, which corresponds to one measurement every 0.05 seconds.

* `files_how_many=False`: int or False  
Defines how many of the found files should be used. False means no limit and all files that were found are used.  
Useful if the script is tested on a small subset of the dataset.  
In this example, we want to use all 10 files and therefore use `False`.

* `file_generation_res='30T'`: 
One file generated every 30 minutes

* `file_duration='30T'`: str (pandas DateOffset)  
Duration of one data file.  
Each example file contains 30 minutes of data, therefore we set the parameter to `30T`.  
For pandas DateOffset options see [here](https://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html#offset-aliases).   
Other examples: '10T': each file contains data recorded over 10 minutes; '1T' one minute; '60S' = 60 seconds; '600S' 600 seconds; etc...

* `lgs_winsize=100`: int  
Initial size of the time window in which the lag is searched given as number of records. Used in Phase 1 only, since Phase 2 uses results from Phase 1, and Phase 3 uses results from Phase 2.    
In this example data files were recorded at 20Hz, which means that one record was recorded every 0.05s. Therefore, a window size of +/- `100` records corresponds to a lag search time window of +/- 5 seconds. Generally, it is better to set this parameter to a relatively high number, e.g. `1000`, because the time window is automatically narrowed down after this initial time window.

* `lgs_num_iter=3`: int  
Number of lag search iterations in Phase 1 and 2 (Phase 3 is only 1 iteration).  
Before each iteration, the time window for the lag search is narrowed down, taking into account results from the previous iteration. Exception is the first iteration for which the time window as given in `lgs_winsize` is used. Generally, it is advisable to keep the number of iterations as low as possible. During iteration 1 (i1), the time lag is searched in a time window with the size as defined in `lgs_winsize`. Then, the lag window is narrowed down using results from i1. This adjusted time window is then used in i2 to again search lag times for the same data. Likewise, i3 uses an adjusted search window based on results from i2.  
In this example three iterations were found to produce good results for this dataset.

* `lgs_hist_remove_fringe_bins=True`: bool  
Remove fringe bins in histogram of found lag times.  
During the lag search iterations, the time window in which the lag is searched is continuously narrowed down and gets smaller and smaller. To narrow down the time window, the histogram of found lag times is checked for the peak distribution. However, in case of low signal-to-noise ratios the lag search yields less clear results and found lag times tend to accumulate in the fringe bins of the histogram, i.e. in the very first and last bins. This accumulation sometimes creates non-desirable peak bins in the histogram. Therefore, the first and last bin of the histogram can be removed before the lag search time window is narrowed down. If `True`, the first and last bins of the histogram are removed before the time window for lag search is adjusted.

* `lgs_hist_perc_thres=0.9`: float between 0.1 and 1  
Cumulative percentage threshold in histogram of found lag times.  
The time window for lag search during each iteration (i) is narrowed down based on the histogram of all found lag times from the previous iteration (i-1). Is set to 1 if > 1 or set to 0.1 if < 0.1.  
During each iteration and after lag times were determined for all files and segments, a histogram of found lag times is created to identify the histogram bin in which most lag times (most counts) were found (peak bin). To narrow down the time window for lag search during the next iteration (i+1), the bins around the peak bin are included until a certain percentage of the total values is reached over the expanded bin range, centered on the peak bin.  
Example: `0.9`: include all bins to each site of the peak bin until 90% of the total found lag times (counts) are included. The time window for the lag search during the next iteration (i+1) is determined by checking the left side (start) of the first included bin and the right side (end) of the last included bin.

* `lgs_segment_dur='30T'`: str (pandas DateOffset)  
Segment duration for lag determination. If it is the same as `file_duration`, the lag time for the complete file is calculated from all file data. If it is shorter than `file_duration`, then the file data is split into segments and the lag time is calculated for each segment separately.  
In this example, we choose '30T'` to calculate lag times for 30-minute segments.  
Other examples:
  - `'10T'`: calculates lag times for 10-minute segments.  
  - With the settings `file_duration='30T'` and `lgs_segments_dur='10T'` the 30-minute data file is split into three 10-minute segments and the lag time is determined in each of the segments, yielding three lag times.
  
For pandas DateOffset options see [here](https://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html#offset-aliases).

* `target_lag=0`: int  
The target lag given in records to which lag times of all files are normalized. A negative number means that `var_lagged` lags x records behind `var_reference`. The raw data files will be processed and new raw data files, where `var_target` variables were shifted to `target_lag`, are produced.
Example: `0`: Time lags between `var_reference` and `var_target` will be (close to) zero after processing.  

* `del_previous_results=True`: bool  
If `True`, delete all previous results in `indir`. If `False`, search for previously calculated results and continue.
