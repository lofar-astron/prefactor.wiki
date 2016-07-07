**Prepare the data**

To run the prefactor pipelines, the data of the calibrator and of the target must be collected in two separate directories, containing only MS files.
Starting with a small subset of data maybe useful, in order to check if the process is working properly, before running it on all SBs and all time chunks (for interleaved observations).
The reduction  parameters for the prefactor pipelines are given through parset files which are run using the genericpipeline.

**Edit the parsets**




**How to run prefactor on CEP3** 

In order to run a pipeline on CEP3, the pipeline configuration file pipeline.cfg must be copied from /opt/cep/lofar/current/share/pipeline/pipeline.cfg, it is necessary to specify the correct paths for runtime and working directories, and add the necessary recipes in the recipe_directories, to run prefactor for instance:
     
     runtime_directory = my_pipeline_dir
     recipe_directories = [%(pythonpath)s/lofarpipe/recipes, my_prefactor_dir/prefactor-master]
     working_directory = /data/scratch/my_working_dir

To run the pipeline on a local machine, add the section [remote] to the configuration file:
     
     [remote]
     method = local
     max_per_node = NumCPUCores (10 is a reasonable value on CEP3)
     
In order to run the pipeline, the initialization of the LOFAR software and some basic packages is needed:

    use Lofar
    use Losoto
    use Pythonlibs
    use LSMTool

The parset of the process to be run is then simply indicated running the genericpipeline script:

    genericpipeline.py My_process.parset -d -c pipeline.cfg

** preparation of data
all SB all time chuncs but start with small chunk

** parset to modify 
