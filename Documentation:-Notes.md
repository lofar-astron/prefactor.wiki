## Usage Notes

  * Don't edit the original parset files directly. Make a copy with a descriptive name (e.g. `Pre-Facet-Cal-calibrator-3c295.parset`) and edit that copy. 
    * The pipeline framework will use the file-name of the pipeline parset as job-name if the latter is not explicitly given.
    * That way there is no need to change the `runtime_directory` and `working_director`' entries in the `pipeline.cfg` for different pipeline runs. The pipeline framework will generate sub-directories with the job-name in there. 
  * calibrator and target data have to match:
    * observed with the same selection of stations (**If calibrator and target observations have the same number of stations but different stations, then the pipeline will not fail but produce wrong results.**)
    * observed close enough in time that calibration values can be transferred
    * If you have observations of different sources taken close together in time ("at the same night") with the same instrument setup, then it might be a good idea to process the calibrator observations from all of them together. (Or even not have a dedicated calibrator observation for each target.)
  * For each observation you should process **all** the calibrator data at once together. 
    * Clock/TEC separation and flagging of bad amplitudes work better with the full bandwidth.
    * If you process all calibrator scans of an interleaved observation together then you can get a good overview of the data quality and ionospheric situation from the diagnostic plots.
    * Calibrator and target data are typically processed separately.
  * The target data can be processed one time-/frequency- block at a time.
    * E.g. if you have limited disk space. (The processed data is a lot smaller than the input data.)
    * You do need to process all data that should be concatenated into one file in one go. (Otherwise the pipeline will fail, or you'll get two output files with overlapping frequency coverage.)
    * If you have an interleaved observation, then I would process (a few) whole target scans together.
  * Yes, updating the LOFAR software can be annoying. But it is worth it! Trust me. ;-)
  * Get someone to write a better documentation for the genericpipeline.
  * Don't forget to update the recipe_directories entry in the pipeline.cfg to include the pre-factor plugins, for example: `recipe_directories = [%(pythonpath)s/lofarpipe/recipes,/home/rvweeren/software/prefactor]`
