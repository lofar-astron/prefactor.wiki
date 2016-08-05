




**Run prefactor pipelines on CEP3** 

Copy the pipeline configuration file pipeline.cfg must be copied from 

     /opt/cep/lofar/current/share/pipeline/pipeline.cfg

Modify the paths for runtime and working directories, and add the necessary recipes in the recipe_directories, to run prefactor for instance:
     
     runtime_directory = my_pipeline_dir
     recipe_directories = [%(pythonpath)s/lofarpipe/recipes, my_prefactor_dir/prefactor-master]
     working_directory = /data/scratch/my_working_dir

Add the section [remote] to the configuration file:
     
     [remote]
     method = local
     max_per_node = 10 (is a reasonable value on CEP3)

Modify the [logging] section to:

     [logging]
     log_file = %(runtime_directory)s/%(job_name)s/logs/%(start_time)s/pipeline.log
     xml_stat_file = %(runtime_directory)s/%(job_name)s/logs/%(start_time)s/statistics.xml
     
Initialize the LOFAR software and the basic packages needed:

    use Lofar
    use Losoto
    use Pythonlibs
    use LSMTool

Run the genericpipeline script:

    genericpipeline.py My_process.parset -d -c pipeline.cfg

**Edit the parsets**

