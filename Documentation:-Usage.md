Missing here: how to run a pipeline. Some general information, plus possibly an example.**prefactor** contains pipeline parsets for the two tasks needed to prepare the data for facet-calibration:

**Set up the data**

To run the prefactor pipelines, the data of the calibrator and of the target must be collected in two separate directories, containing only MS files.
Starting with a small subset of data maybe useful, in order to check if the process is working properly, before running it on all SBs and all time chunks (for interleaved observations).
The reduction  parameters for the prefactor pipelines are given through parset files which are run using the genericpipeline.

**Edit the parsets**

The parsets available in the prefactor parsets directory (Pre-Facet-Cal.parset, Pre-Facet-Calibrator.py, Pre-Facet-Target.py) need small editing.
Copy them to new files, easy to identify, it will help you when you will run many processes.
 
Some parameters depend on the observation to be process and need to be modified, others are more "machine-dependent", so they are set once for all processes (see next section for a full list of parameters).

**Here is the set of parsets which must be modified**:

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

Setting flag_baselines = [CS013HBA*] is needed in old data where a technical issue was present in that antenna.
New data should not have any problem, but it is always wise checking.
The reference_station should be a station that actually took place in the observation, and didn't
do anything strange.It is worth checking the plots and possibly change the reference station.

The following are the **machine-dependent parameters you need to modify just once for all your processes**:

     # number of processes to use per step per node
     ! num_proc_per_node        = 10
     # number of processes to use per step per node for tasks with high i/o (dppp or cp) or memory (eg calibration)
     ! num_proc_per_node_limit  = 4
     # number of threads per process for NDPPP
     ! max_dppp_threads         =  8

Furthermore, **the actual paths to your prefactor directory must be specified**.

All the other parameters in the script may be left unchanged!

See the tutorial section for detailed parameters to be used to run prefactor on cep3 and in the Initial_subtract parset.

**Running the pipeline**

Once you have the data and the parsets ready, you can run the pipeline using the genericpipeline script, e.g.:

     genericpipeline.py My_prefactor_calibrator.parset -d -c pipeline.cfg
 
You can choose to either run the Pre-Facet-Cal.parset, which run both the calibrator and the target pipelines, or run separately the Pre-Facet-Calibrator.parset and the Pre-Facet-Target.parset, one after the other.

While the pipeline runs, in the specified "runtime_directory" (see previous section) new files are generated in a directory named after the parset name (e.g if you are running pippo.parset a dir pippo will appear in your runtime_directory). 

     ls pippo/
     logs  mapfiles	parsets  statefile

The logs dir contains all the logs of the pipeline runs, identified by the date and time of execution, e.g.:

    ls pippo/logs/2016-06-30T15:07:21/pipeline.log
    
These are useful to follow the status of the process and possibly identify reasons why a process crashed.

While running the pipeline writes a statefile, with all the step which are executed. You need to remove this file if you want to re-run the pipeline from scratch.

The results of the pipeline are written in the working_directory specified in the pipeline.cfg.



**Re-starting the pipeline**

It can happen that the pipeline stops with a message like this:
     
     ERROR   genericpipeline: LOFAR Pipeline finished unsuccesfully.
     WARNING genericpipeline: recipe genericpipeline completed with errors

You need to read the log of that run to identify the reason why it stopped.
If you identify the problem and it does not affect the product that have been already produced, you can launch the pipeline again, after correcting the issue causing the process to stop.

If not, you may want to re-start the process from scratch. 
To do so, you need to remove the statefile in the runtime_directory (e.g. runtime_directory/pippo/statefile), if you don't the pipeline will consider already executed all the step listed in that file and this will cause that  the issue you possibly identified and correct for, will be still there.
If the results already saved in the working_directory are affected by your changes, you need to remove all of them before running the pipeline again.


- re-running parts of the pipeline
