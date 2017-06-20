### Set up the data

To run the prefactor pipelines, the input data for the pipelines has to be available. All input measurement-sets for one pipeline run need to be in the same directory. As all calibrator data of an observation should be processed together that means that all measurement-sets of the calibrator observations need to be in one directory. If you want to process the target data in different jobs, then you can put them in different directories or you can use
the `*_input_pattern` parameter so select part of the data from one directory.

The spymodels for the direction-independent calibration can be anywhere. 

### Edit the pipeline parsets

The pipeline parsets available in the prefactor directory (`Pre-Facet-Cal.parset`, `Pre-Facet-Calibrator.py`, `Pre-Facet-Target.py`, `Initial-Subtract.parset`) are templates of genericpipeline parsets, that need some small editing before they can be run. To avoid confusion you should make a copy of the parset that you want to run and give it a descriptive name.

Some parameters depend on the observation to be processed and need to be modified for each new observation, others are more "machine-dependent" so they are the same for different observations that are processed on the same machine(s). See [["The prefactor Pipelines"|documentation:-pipelines]] for an overview of the pipeline parsets, and their respective pages for a more in depth description.

#### Here is the set of parsets which must be modified:

     # parameters you will need to adjust
     ! avg_timestep = 2 # averaging step in time. 
     #Usually this should be set so that the data gets averaged to 4 seconds time resolution.
     ! avg_freqstep = 2 # averaging step in frequency. 
     #Usually this should be set so that the data gets averaged to 4 ch/SB frequency resolution.
     ! cal_input_path = Your/Path/To/Calibrator_ DIR# path to a place where all calibrator measurement sets are stored
     ! cal_input_pattern = L*.MS # common pattern for the calibrator measurement sets
     ! calibrator_skymodel = Your/Path/To/Pre-Facet-Cal/skymodels/Your_Calibrator.skymodel 
     # path to the skymodel for the calibrator
     ! inspection_directory = /Your/Path/To/working_disk/Inspection_dir 
     # path to the directory where all the diagnostic plots will be saved
     ! cal_values_directory = /Your/Path/To/working_disk/Output_dir 
     # path to a directory where the pipeline will store calibration values
     ! flag_baselines = [CS013HBA*] # NDPPP-style pattern for baselines which should be flagged.
     ! reference_station = CS001HBA0 # which station should be taken as a reference one for the phase plots?

_Setting flag_baselines = [CS013HBA*] is needed in old data where a technical issue was present in that antenna._
_New data should not have any problem, but it is always wise checking._
_The reference_station should be a station that actually took place in the observation, and didn't_
_do anything strange. It is worth checking the plots and possibly change the reference station._


#### Machine-dependent parameters you need to figure out once for all your processes:
     # number of processes to use per step per node
     ! num_proc_per_node        = 10
     # number of processes to use per step per node for tasks with high i/o (dppp or cp) or memory (eg calibration)
     ! num_proc_per_node_limit  = 4
     # number of threads per process for NDPPP
     ! max_dppp_threads         =  8
For the `Initial-Subtract` parsets you also have:

     ! max_imagers_per_node      =  2
     ! max_percent_mem_per_img   =  45
     ! max_cpus_per_img          =  20

**Notes:**
- The `num_proc_per_node` parameter is the number of processes of "small" programs (with little memory usage and which are not multi-threaded) that are run in parallel on one node.
- The `num_proc_per_node_limit` parameter is the number of processes of "big" programs (with large memory usage and/or multi-threaded programs) that are run in parallel on one node.
- In addition to setting how many NDPPP processes (NDPPP is a "big" program) are run in parallel, you can set how many threads each NDPPP process may use with the `max_dppp_threads` parameter.
- So both: `num_proc_per_node` and (`num_proc_per_node_limit` * `max_dppp_threads`) should be equal or smaller than the number of cores that you have on your processing computers.
- Similar (`max_imagers_per_node` * `max_percent_mem_per_img`) should be less that 100% and (`max_imagers_per_node` * `max_cpus_per_img`) should be equal or smaller than the number of cores.
- If you pipeline runs out of memory, then you can also lower these parameters to make the pipeline use less memory.
- Most of the actual processing is now done in NDPPP, so the parameters that control its behaviour are the actual important ones. 

#### Pathes to the scripts used by prefactor

_The actual paths to your prefactor directory must be specified!_

#### All the other parameters in the script may be left unchanged!

_See the tutorial section for detailed parameters to be used to run prefactor on cep3 and in the Initial_subtract parset._  
(To be done... I'm not using cep3, so I don't know what to put there. (AH))

### Running the pipeline

Once you have the data and the parsets ready, you can run the pipeline using the genericpipeline script, e.g.:

    genericpipeline.py -d -c pipeline.cfg My_prefactor_calibrator.parset

(The `-d` option is recommended: it does make the log-files extremely large (many megabytes), but without it often the important information why a pipeline run fails is not included.)

While the pipeline runs, in the specified `runtime_directory` (see previous section) new files are generated in a directory named after the parset name (e.g if you are running `My_prefactor_calibrator.parset` a dir `My_prefactor_calibrator` will appear in your `runtime_directory`). 

    > ls My_prefactor_calibrator/
    logs  mapfiles parsets statefile

The logs dir contains all the logs of the pipeline runs, identified by the date and time of execution, e.g.:

    > ls My_prefactor_calibrator/logs/2016-06-30T15:07:21/pipeline.log
    
These contain all the output from the processes the pipeline called and diagnostic information about the pipeline. So they are useful to follow the status of the process and possibly identify reasons why a process crashed.

While running the pipeline writes a `statefile` in the `runtime_directory`, with all the step which were successfully executed. If the pipeline stops for whatever reason, you can re-run the same command and it will skip all the steps that are already done and only work on those which are still missing.

The intermediate data files of the pipeline are written in the working_directory specified in the pipeline.cfg.

### Stopping and re-starting the Pipeline

You can stop a pipeline run anytime by terminating the genericpipeline process. (Typically by pressing <CRTL-C> in the terminal where you started it.) Sometimes some of the processes that the pipeline started don't get properly terminated, so if the genericpipeline process doesn't terminate you should look for its child processes and terminate them too. (If you stop and re-start pipelines a number of time then you should also check occasionally if there are orphaned children that are eating up resources on you computer.)

As mentioned earlier, you can re-start the pipeline by running the same command with which you started it.

### Pipeline crashes

It can happen that the pipeline stops with a message like this:
     
     ERROR   genericpipeline: LOFAR Pipeline finished unsuccesfully.
     WARNING genericpipeline: recipe genericpipeline completed with errors

You need to read the log of that run to identify the reason why it stopped, e.g.:

    > less My_prefactor_calibrator/logs/2016-06-30T15:07:21/pipeline.log

It is usually best to first check at the end of the file for what ended the pipeline and then search from the beginning of the file for error or diagnostic messages that tell you what exactly went wrong. Some of the more common errors are mentioned in the [[FAQ|documentation:-faq]] section. It is also possible to just re-start the pipeline and wait for it to crash again. (This is also recommended if you ran the pipeline without [debug output](https://github.com/lofar-astron/prefactor/wiki/Documentation%3A-Usage#running-the-pipeline) switched on.) That way the new parset will not contain information about the steps that did not fail and thus will be much smaller. (Though in rare cases the root cause of the problem is in one of the earlier steps that did not fail, so don't throw away the original log-file.)

If you identify the problem and it does not affect the products that have been already produced, you can launch the pipeline again, after correcting the issue causing the process to stop.

### Getting help with errors

If you cannot find the problem of a pipeline crash, then make sure that you ran the pipeline with debug-output on (`-d` option, re-run the pipeline if necessary!), put the log-file somewhere where it is accessible for the supporters, and open a ticket on the [github pages](https://github.com/lofar-astron/prefactor/issues).  
Do **not** send the logfile to one of the authors without being explicitly asked to!

### Re-running parts of the pipeline

You can fully re-run a pipeline by deleting the runtime- and working-directories and re-start the pipeline.

To re-run parts of the pipeline that were (allegedly) already executed successfully, you need to modify the `statefile` of the pipeline. To do this there is a `statefile_manipulation.py` script as part of prefactor:

    python prefactor/bin/statefile_manipulation.py My_Workdir/My_calibrator_job/statefile

If you then run the pipeline again, it will start at the step that you removed with the statefile manipulation tool.