Missing here: how to run a pipeline. Some general information, plus possibly an example.**prefactor** contains pipeline parsets for the two tasks needed to prepare the data for facet-calibration:

**Set up the data**

To run the prefactor pipelines, the data of the calibrator and of the target must be collected in two separate directories, containing only MS files.
Starting with a small subset of data maybe useful, in order to check if the process is working properly, before running it on all SBs and all time chunks (for interleaved observations).
The reduction  parameters for the prefactor pipelines are given through parset files which are run using the genericpipeline.

**Edit the parsets**

The parsets available 


- running the pipeline
- re-starting the pipeline
- re-running parts of the pipeline
