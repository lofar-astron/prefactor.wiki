# Calibrator Pipeline 

**This is work in progress!!!**

## General

The main goal of the calibrator pipeline is to prepare the instrument tables that will be later used to transfer solutions from the calibrator source. Calibrator pipeline produces also a number of diagnostic plots that should be reviewed in order to locate and fix calibration errors, or RFI-contaminated subbands. 

For each observation you should process **all** the calibrator data at once together, because the Clock/TEC separation and flagging of bad amplitudes work better with the full bandwidth. For interleaved observations it is recommended to process all calibrator scans together because that makes it more likely that the final gain values (median in time) are not affected by bad data and it gives a good overview of the data quality and ionospheric situation in the diagnostic plots. 

The pipeline does:

1. pre-process the input MSs
1. calibrate the pre-processed data with BBS (against an existing skymodel)
1. collect all calibration values in a LoSoTo file
1. do clock/TEC separation on the phases
1. flag and filter the amplitudes
1. determine the phase difference of the X- and Y-dipoles
1. generate diagnostic plots

## Setting up the parameters

Before calibration can be started, it is necessary to alter some parameters in the parset. This pipeline uses `Pre-Facet-Calibrator.parset`; inside one can find two sections of user-modifiable parameters. The first group are observation-specific ones; most of them will have to be modified each time a new dataset is being processed. These parameters include:

* `avg_timestep ` - averaging step in time. Usually this should be set so that the data gets averaged to 4 seconds time resolution.
* `avg_freqstep ` - averaging step in frequency. Usually this should be set so that the data gets averaged to 4 ch/SB frequency resolution.
* `cal_input_path` - path to a place where all calibrator measurement sets are stored
* `cal_input_pattern` - common pattern for the calibrator measurement sets
* `calibrator_path_skymodel`  - **Either** the path to the skymodel file for the calibrator **or** the path to the directory where the skymodel files are. In the latter case the pipeline will (try to) pick the right skymodel.
* `inspection_directory` - path to the directory where all the diagnostic plots will be saved
* `cal_values_directory` - path to a directory where the pipeline will store calibration values
* `flag_baselines` - NDPPP-style pattern for baselines which should be flagged.
* `reference_station` - which station should be taken as a reference one for the phase plots?

The second group of parameters is generally machine-dependent and theoretically does not need to be revised if another observation is to be processed. These are paths to the scripts that come as a part of the github package, maximum allowed simultaneous instances of Therefore, it is useful to alter these parameters only once and keep such parset as a template. The complete list is:

* `calib_cal_parset` - path to the calibcal parset, that comes with prefactor
* `find_skymodel_cal_auto` - path to the script that (tries to) automatically selects the calibrator skymodel
* `losoto_importer`  - path to the losoto importer script, that comes with prefactor
* `fitclock_script` - path to the clock/TEC fitting script, that comes with prefactor
* `fitamps_script`  - path to the amplitude fitting script, that comes with prefactor
* `plotsols_script `- path to the npy viewing script, that comes with prefactor
* `fit_XYoffset_script` - path to the phase offset fitting script, that comes with prefactor
* `plotphases_script` - path to the phase plotting script, that comes with prefactor
* `losoto_executable` - path to the LoSoTo program on your computer(s)
* `num_proc_per_node `- number of processes to use per step per node, e.g. the number of cores on your computer(s)
* `num_proc_per_node_limit` - number of processes to use per step per node for tasks with high i/o (dppp or cp) or memory (e.g. calibration). The optimal value for this depends on your disk-speed.
* `max_dppp_threads` - number of threads per process for NDPPP. This times `num_proc_per_node_limit` should be the number of cores on your computer(s), unless you run into memory problems.
* `error_tolerance` - Keep this set to `False` unless you really know what you are doing.

After setting all these parameters, the pipeline is ready to work.

## Description of the pipeline steps

**Note: plugin-steps do not show up in the statefile!**

#### Mapfile creation - createmap_cal - plugin-step

The first step involves creation of a list of files to be processed. Selection is based on the user-defined input parameters _cal_input_path_ and _cal_input_pattern_. Once the mapfile is created, the files included in it should not be deleted or modified, as it might cause pipeline to fail (especially if it is ran step-by-step or resumed from some point).

#### Pre-processing of the calibrator data - ndppp_prep_cal

In the second step, NDPPP is invoked to pre-process the data. Pre-flagging, removal of the international stations and averaging is performed. There are several other parameters that could (and sometimes should) be adjusted; this should be done by modifying proper corresponding parameters in the variables section.

Averaging steps in time (_ndppp_prep_cal.argument.avg.timestep_ ) and frequency (_ndppp_prep_cal.argument.avg.freqstep_) are probably the main ones. In general it is expected that data after prefactor will be averaged to 4 seconds time resolution and 4ch/subband frequency resolution.

_ndppp_prep_cal.control.max_per_node_  and _dppp_prep_cal.control.environment_ are used to specify how many instances of NDPPP should be ran at once and how many threads can be used. They should be altered (in the variables section) so the computer performing the pipeline run is not going to crash, or get swapped. The choice of the values depends on the hardware and software configuration as well as the load of the system. Default values are known to work reasonably well on CEP3; finding the best ones for other machines is a trial and error method.

_ndppp_prep_cal.argument.flag.baseline_ is used to select baselines that should be flagged out from all of the calibrator data. The default setup features whole one antenna, CS013HBA*, which is usually bad. If any other baseline/antenna is also recognised to be bad, it can be altered in the variables section.

Finally, _ndppp_prep_cal.control.error_tolerance_ determines whether failure causes pipeline to stop.

#### Calibration of the calibrator data - calib_cal

BBS is used to calibrate each of the pre-processed files for the calibrator. A skymodel should be specified as _calibrator_skymodel_. Other adjustable parameters include the maximal number of the bbs instances to be ran at once (_calib_cal.control.max_per_node_ ), and _calib_cal.control.error_tolerance_. By default, a standard parset attached to the prefactor package will be used - path to which is stored under _calib_cal_parset_. This parset performs SOLVE and CORRECT steps on the DATA column, solves for XX and YY gains and takes into account the differential Faraday Rotation. The output instrument tables are stored within the measurement sets. 

#### Collating the instrument tables - h5_imp_map - plugin-step

In this step a "master" instrument table is created. There are no adjustable parameters here.

#### LoSoTo import of the master instrument table - h5imp_cal

As the solutions will be manipulated using LoSoTo, it is necessary to import the master instrument table to LoSoTo format. This step involves using one of the scripts that come with prefactor installation, losotoImporter.py. Its location is stored under _losoto_importer_ parameter. Error tolerance is also included.

#### Inspection directory creation - mk_inspect_dir - plugin-step

An inspection directory is the one where all the plots are placed. If it is not present, the pipeline will automatically create it. Path to this directory is stored as _inspection_directory_.

#### Copying of the LoSoTo file - copy_h5imp_cal

The LoSoTo file created by h5imp_cal is copied to the inspection directory. Later it can be opened and reviewed. This step uses the path to _inspection_directory_.

#### Clock-TEC fitting - fitclock

In this step LoSoTo is used to fit and disentangle clock and TEC influence. The script that performs the fitting is referred to as _fitclock_script_. Its output consists of four files (they can be found in the working directory of the pipeline), all being *npy arrays: 
`fitted_data_dclock_caldata_transfer_1st.npy`
`fitted_data_dclock_caldata_transfer_1st.sm.npy`
`fitted_data_dTEC_caldata_transfer_1st.npy`
`fitted_data_dTEC_caldata_transfer_1st.sm.npy`
The _dTEC_ files contain the TEC information, and the _dclock_ files contain the clock information. _sm_ stand for smoothed. 

#### Amplitude filtering - ampl

LoSoTo is used once again to transform the master instrument table into single values for XX and YY correlations for each subband, that will be used for calibration. Only the path to the script, _fitamps_script_, should be altered. Here two types of output are produced: npy arrays `freqs_for_amplitude_array.npy` and `caldata_transfer_amplitude_array.npy`, and diagnostic plots `*_ampmat.pdf`, `*_ampmat_smooth.pdf`, `*_profileXX.pdf`, and `*_profileYY.pdf`, These pdf files should be inspected to ensure that no bad data is taken into account while transferring solutions to target.

#### Diagnostic plots - plots

The data stored in the *npy files can be plotted; this step produces plots for clock and TEC for all stations vs. time (`dclock_allsols.png`  and `dtec_allsols.png`) and for amplitude for each station vs. subband. This plots also should be inspected. 

#### Determination of the phase offset between XX and YY - phase

Last but not least, phase offsets between two polarisations have to be fitted this is once again done using LoSoTo. A script _fit_XYoffset_script_ will take care of it. It produces two *npy arrays, `freqs_for_phase_array.npy` and `caldata_transfer_phase_array.npy`.

#### Plot the phase solutions from the phase-only calibration of the target - plot_cal_phases

From now on only diagnostic material will be created/copied. In this step the phase solutions are plotted. They will be made with respect to the reference antenna (_plot_cal_phases.argument.LoSoTo.Steps.plot.Reference_), previously set in the variables section. Results will be placed in the _inspection_directory_

#### Generate a mapfile for all the inspection png files - createmap_cal_pngs - plugin-step

To simplify the copying process, a mapfile pointing to each and every png diagnotic plot will be created.

#### Copy all the inspection png files to the inspection directory - copy_cal_pngs

All the png files are now copied to the _inspection_directory_.

#### Generate a mapfile for all the inspection pdf files - createmap_cal_pdfs - plugin-step

Same as for the pngs, but this time for pdfs.

#### Copy all the inspection pdf files to the inspection directory - copy_cal_pdfs

Again, same as for pngs, but for pdfs.

#### Create a directory for the npy files - mk_cal_values_dir - plugin-step

All created npy files should be placed on one directory. This step puts them in the directory specified as _mk_cal_values_dir.control.directory_.

#### Generate a mapfile for all the npy files - createmap_cal_npys - plugin-step

Once a directory for npys is ready, they can be copied there. A mapfile is created to store the information where to find them.

#### Copy all the npy files to the npy files directory - copy_cal_npys

All the npy files are no copied to _cal_values_directory_. After it is done, the directory should contain 8 npy files:

* `caldata_transfer_amplitude_array.npy`
* `caldata_transfer_phase_array.npy`
* `fitted_data_dclock_caldata_transfer_1st.npy`
* `fitted_data_dclock_caldata_transfer_1st.sm.npy`
* `fitted_data_dTEC_caldata_transfer_1st.npy`
* `fitted_data_dTEC_caldata_transfer_1st.sm.npy`
* `freqs_for_amplitude_array.npy`
* `freqs_for_phase_array.npy`

After inspection, additional flagging should be applied, if necessary, and the calibration pipeline should be restarted. If there was no need to reprocess the data, the *npy files can be used by target pipeline.