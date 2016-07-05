## Calibrator Pipeline - WIP section

The main goal of the calibrator pipeline is to prepare the instrument tables that will be later used to transfer solutions from the calibrator source. Calibrator pipeline produces also a number of diagnostic plots that should be reviewed in order to locate and fix calibration errors, or RFI-contaminated subbands.

### Mapfile creation - createmap_cal

The first step involves creation of a list of files to be processed. Selection is based on the user-defined input parameters _cal_input_path_ and _cal_input_pattern_. Once the mapfile is created, the files included in it should not be deleted or modified, as it might cause pipeline to fail (especially if it is ran step-by-step or resumed from some point).

### Pre-processing of the calibrator data - ndppp_prep_cal

In the second step, NDPPP is invoked to pre-process the data. Pre-flagging, removal of the international stations and averaging is performed. The adjustable parameters that used here are _error_tolerance _, and averaging steps in time (_avg_timestep_ ) and frequency (_avg_freqstep_).
Additionally there are several other paramteres athat could (and sometimes should) be adjusted. 

_ndppp_prep_cal.control.max_per_node_  and _dppp_prep_cal.control.environment_ are used to specify hom many instances of NDPPP should be ran at once and how many threads can be used. They should be altered so the computer performing the pipeline run is not going to crash, or get swapped. The choice of the values depends on the hardware and software configuration as well as the load of the system. Default values are known to work reasonably well on CEP3; finding the best ones for other machines is a trial and error method.

_ndppp_prep_cal.argument.flag.baseline_ is used to select baselines that should be flagged out from all of the calibrator data. The default setup features whole one antenna, CS013HBA*, which is usually bad. If any other baseline/antenna is also recognised to be bad, it can be placed here.

### Calibration of the calibrator data - calib_cal

BBS is used to calibrate each of the pre-processed files for the calibrator. A skymodel should be specified as _calibrator_skymodel_. Other adjustable parameters include the maximal number of the bbs instances to be ran at once (_calib_cal.control.max_per_node _), and _error_tolerance_. By default, a standard parset attached to the prefactor package will be used - path to which is stored under _calib_cal_parset_. This parset performs SOLVE and CORRECT steps on the DATA column, solves for XX and YY gains and takes into account the differential Faraday Rotation. The output instrument tables are stored within the measurement sets. 

### Collating the instrument tables - h5_imp_map

In this step a "master" instrument table is created. There are no adjustable parameters here.

### LoSoTo import of the master instrument table - h5imp_cal

As the solutions will be manipulated using LoSoTo, it is necessary to import the master instrument table to LoSoTo format. This step involves using one of the scripts that come with prefactor installation, losotoImporter.py. Its location is store under _losoto_importer_ parameter.

### Clock-TEC fitting - fitclock

In this step LoSoTo is used to fit and disentangle clock and TEC influence. The script that performs the fitting is referred to as _fitclock_script_. Its output consists of four files (they can be found in the working directory of the pipeline), all being *npy arrays: 
`fitted_data_dclock_caldata_transfer_1st.npy`
`fitted_data_dclock_caldata_transfer_1st.sm.npy`
`fitted_data_dTEC_caldata_transfer_1st.npy`
`fitted_data_dTEC_caldata_transfer_1st.sm.npy`
The _dTEC_ files contain the TEC information, and the _dclock_ files contain the clock information. _sm_ stand for smoothed. 

### Amplitude filtering - ampl

LoSoTo is used once again to transform the master instrument table into single values for XX and YY correlations for each subband, that will be used for calibration. Only the path to the script, _fitamps_script_, should be altered. Here two types of output are produced: *npy arrays `freqs_for_amplitude_array.npy` and `caldata_transfer_amplitude_array.npy`, and diagnostic plots `*_ampmat.pdf`, `*_ampmat_smooth.pdf`, `*_profileXX.pdf`, and `*_profileYY.pdf`, These pdf files should be inspected to ensure that no bad data is taken into account while transferring solutions to target.

### Diagnostic plots - plots

The data stored in the *npy files can be plotted; this step produces plots for clock and TEC for all stations vs. time (`dclock_allsols.png`  and `dtec_allsols.png`) and for amplitude for each station vs. subband. This plots also should be inspected. 

### Determination of the phase offset between XX and YY - phase

Last but not least, phase offsets between two polarisations have to be fitted this is once again done using LoSoTo. A script _fit_XYoffset_script_ will take care of it. It produces two *npy arrays, `freqs_for_phase_array.npy` and `caldata_transfer_phase_array.npy`. The second one should be inspected, and its content is put in `phase_xx_yy_offset.png`. This plot should be carefully expected.

After inspection, additional flagging should be applied, if necessary, and the calibration pipeline should be restarted. If there was no need to reprocess the data, the *npy files can be used by target pipeline.