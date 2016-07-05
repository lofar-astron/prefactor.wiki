## Calibrator Pipeline - WIP section

The main goal of the calibrator pipeline is to prepare the instrument tables that will be later used to transfer solutions from the calibrator source. Calibrator pipeline produces also a number of diagnostic plots that should be reviewed in order to locate and fix calibration errors, or RFI-contaminated subbands.

### Mapfile creation - createmap_cal

The first step involves creation of a list of files to be processed. Selection is based on the user-defined input parameters _cal_input_path _ and _cal_input_pattern_. Once the mapfile is created, the files included in it should not be deleted or modified, as it might cause pipeline to fail (especially if it is ran step-by-step or resumed from some point).

### Pre-processing of the calibrator data - ndppp_prep_cal

In the second step, NDPPP is invoked to pre-process the data. Pre-flagging, removal of the international stations and averaging is performed. The adjustable parameters that used here are _error_tolerance _, and averaging steps in time (_avg_timestep_ ) and frequency (_avg_freqstep_).
Additionally there are several other paramteres athat could (and sometimes should) be adjusted. _ndppp_prep_cal.control.max_per_node_  and _dppp_prep_cal.control.environment_ should be altered so the computer performing the pipeline run is not going to crash, or get swapped. The choice of the values depends on the hardware and software configuration as well as the load of the system. Default values are known to work reasonably well on CEP3; finding the best ones for other machines is a trial and error method.
_ndppp_prep_cal.argument.flag.baseline_ is used to select baselines that should be flagged out from all of the calibrator data. The default setup features whole one antenna, CS013HBA*, which is usually bad. If any other baseline/antenna is known also to be bad, ot can be placed here.
