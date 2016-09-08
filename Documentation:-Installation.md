# Installation and Setup

**prefactor** is based on the [[genericpipeline|http://www.astron.nl/citt/genericpipeline/]].  
It is a collection of parsets for the genericpipeline and the (Python-)scripts, plugins etc. that are needed to run them. It is recommended to become familiar with setting up and running a genericpipeline.

## Software requirements:

* the full "offline" LOFAR software installation version >= 2.17
* LoSoTo (version >=0.3;  see https://github.com/revoltek/losoto)
* LSMTool (see https://github.com/darafferty/LSMTool)
* Python-PP (see http://www.parallelpython.com/ or https://pypi.python.org/pypi/pp )
* RMextract (see https://github.com/maaijke/RMextract)
* Python matplotlib
* WSClean (for Initial-Subtract, version >=1.12 -- see https://sourceforge.net/projects/wsclean/)
* APLpy (for Initial-Subtract)

## Download 

The recommended way to download prefactor is to downloaded it from github with `git clone`:

    git clone https://github.com/lofar-astron/prefactor.git

This allows easy update of the code to include bugfixes or new features.  
It is also possible to download tar-files with the different release-versions from: <https://github.com/lofar-astron/prefactor/releases>

#### Directory Structure
prefactor contains the following sub-directories:
* **bin** scripts for your convenience e.g. a state-file manipulation tool, a tool for the automatic download of IONEX files (if it cannot be done from within the pipeline)
* **plugins** scripts for manipulating mapfiles (They may move to the general LOFAR software at some time.)
* **parsets** parsets (mostly BBS) that are used by the pipeline
* **skymodels** skymodels that are used by the pipeline (e.g. for demixing or calibrating the calibrator)
* **scripts** scripts that the pipeline calls to process data, e.g. do the clock- / TEC- fitting, generate plots etc.
* the main directory contains the different parsets for the genericpipeline, they are explained in more detail on the the page about [[the pipelines|documentation:-pipelines]].

## Set-Up

**prefactor** consists of parsets for the genericpipeline, so most of the set-up is done with installing the LOFAR software. Most of the pathes that are not part of the general LOFAR software are set directly in the pipeline parsets.

To set up the genericpipeline for prefactor you need to customize the configuration file:

1. Copy `$LOFARROOT/share/pipeline/pipeline.cfg` to someplace in your `$HOME` and open it in an editor.
1. It starts with a section `[DEFAULT]`, in there you need to edit three entries:
  1. `runtime_directory`: This is the directory where the pipeline puts logfiles, parsets, the status of successful steps etc. This can be set to a directory in your `$HOME`, but it is recommended to set this to the same
value as the `working_directory`
  1. `working_directory`: This is the directory where the processed data of the intermediate and final steps is put. Set this to a directory on your data disk, e.g. `/data/scratch/<username>/PipelineExample`
  1. `recipe_directories`: This is a list of directories where the pipeline searches for recipes and plugins. There should already be an entry there, but another needs to be added so that the plugin scripts of prefactor are found. You need to add the pre-facet calibration directory to this list (so that the `plugins` directory is a subdirectory of one of the `recipe\_directories`). E.g.:  
`recipe_directories = [%(pythonpath)s/lofarpipe/recipes,/home/<username>/software/prefactor]`
1. There may be empty entries in the `[DEFAULT]` section of the `pipeline.cfg`. This was set during the installation of the LOFAR software and usually is no need to worry.
1. In case you do not run it on a cluster, you need to tell the pipeline to start the processes on the local machine:
  1. Search for the section [cluster], set the entry clusterdesc to:  
     `(lofarroot)s/share/local.clusterdesc`
  1. Add a section [remote] by adding the following lines:  
     `[remote]`   
     `method = local`   
     `max_per_node = <NumCPUCores>`  
     If there is already another section [remote], then remove that.
1. The pipeline framework contains a number of parallel processing schemes for working on multi-node clusters. Ask you local sysadmin for advice.





