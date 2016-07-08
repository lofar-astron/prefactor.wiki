Missing here: how to run a pipeline. Some general information, plus possibly an example.**prefactor** contains pipeline parsets for the two tasks needed to prepare the data for facet-calibration:

**Set up the data**

To run the prefactor pipelines, the data of the calibrator and of the target must be collected in two separate directories, containing only MS files.
Starting with a small subset of data maybe useful, in order to check if the process is working properly, before running it on all SBs and all time chunks (for interleaved observations).
The reduction  parameters for the prefactor pipelines are given through parset files which are run using the genericpipeline.

**Edit the parsets**

The parsets available in the prefactor parsets directory (Pre-Facet-Cal.parset, Pre-Facet-Calibrator.py, Pre-Facet-Target.py) need small editing.
Copy them to new files, easy to identify, it will help you when you will run many processes.
 
Some parameters depend on the observation to be process and need to be modified, others are more "machine-dependent", so they are set once for all processes (see next section for a full list of parameters).
Here is the section of the parset which must be modified:

     # parameters you will need to adjust
     ! avg_timestep = 2 # averaging step in time. 
     #Usually this should be set so that the data gets averaged to 4 seconds time resolution.
     ! avg_freqstep = 2 # averaging step in frequency. 
     #Usually this should be set so that the data gets averaged to 4 ch/SB frequency resolution.
     ! cal_input_path = Your/Path/To/Calibrator_ DIR# path to a place where all calibrator measurement sets are stored
     ! cal_input_pattern = L*.MS # common pattern for the calibrator measurement sets
     ! calibrator_skymodel = Your/Path/To/Pre-Facet-Cal/skymodels/Your_Calibrator.skymodel 
     # path to the skymodel for the calibrator
     ! inspection_directory = /Your/Path/To/working_dir/Inspection_dir 
     # path to the directory where all the diagnostic plots will be saved
     ! cal_values_directory = /Your/Path/To/working_dir/Output_dir 
     # path to a directory where the pipeline will store calibration values
     ! flag_baselines = [CS013HBA*] # NDPPP-style pattern for baselines which should be flagged.
     ! reference_station = CS001HBA0 # which station should be taken as a reference one for the phase plots?



- running the pipeline
- re-starting the pipeline
- re-running parts of the pipeline
