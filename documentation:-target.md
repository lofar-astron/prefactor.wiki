# Processing the Target Data

## General

Once the [calibrator pipeline](https://github.com/lofar-astron/prefactor/wiki/Documentation:-Pipelines) has finished and the calibration results are good, then target processing can be started. The target pipeline is organised in virtually the same manner as the calibrator one. 

Because the target data tends to be larger than the calibrator data it might be useful to process the data in
several, separate pipeline runs. For interleaved data, each observation must be processed separately. For non-interleaved data one has to take care that all subbands that are to be concatenated in the same file(s) are processed in the same run. In both cases care has to be taken that the lowest-frequency MS in each run is the start of a group that should be concatenated. E.g. if in an interleaved observation in one scan "SB000" is missing, then process this together with another scan in which "SB000" is there.

The pipeline does:

1. add the RM correction from RMextract to the h5parm from the calibrator pipeline
1. pre-process the input MSs and apply the values from the h5parms
1. predict and flag the A-team contamination
1. sort the MSs by time and frequency into groups that are to be concatenated
1. concatenate the groups in frequency
1. kick out MSs with too little unflagged data
1. do phase-only calibration on the given skymodel
1. create some diagnostic plots

In order to apply the RM corrections it needs access to information about the ionospheric electron content. See [Download IONEX-files](#download-ionex-files) below. 

## Download IONEX-files

In order to apply the RM corrections it needs access to so-called **IONEX-files** with data about the ionospheric electron content. On machines that allow this you can set up the pipeline to download the files from
within the pipeline, but it is recommended to download the **IONEX-files** before running the pipeline.

To download the **IONEX-files** prefactor provides the `download_IONEX.py` script in the `bin` directory. If this is called with the same parameters as given in the pipeline parset it will automatically download the **IONEX-files** to the path where the pipeline will find it. Using the variable-names from the pipeline parset, the correct call is:
```
bin/download_IONEX.py --server {ionex_server} --prefix {ionex_prefix} --destination {ionex_path} {target_input_path}/{target_input_pattern}
```
(Well on machines that don't allow dowload from the compute nodes the `ionex_server` should be set to the actual value when calling `download_IONEX.py` and to `None` in the parset.)  
**Note:** `ionex_server` and `ionex_prefix` must be matching values defined by the organization that provides the **IONEX-files**.  
