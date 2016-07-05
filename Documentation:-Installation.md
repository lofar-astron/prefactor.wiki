# Installation and Setup

**prefactor** is based on the [[genericpipeline|http://www.astron.nl/citt/genericpipeline/]].  
It is a collection of parsets for the genericpipeline and the (Python-)scripts, plugins etc. that are needed to run them. It is recommended to become familiar with setting up and running a genericpipeline.

## Software requirements:

* the full "offline" LOFAR software installation version >= 2.16 
* LoSoTo (version >=0.3;  see https://github.com/revoltek/losoto)
* LSMTool (see https://github.com/darafferty/LSMTool)
* Python-PP (see http://www.parallelpython.com/ or https://pypi.python.org/pypi/pp )
* RMextract (see https://github.com/maaijke/RMextract)
* Python matplotlib
* WSClean (for Initial-Subtract, version >=1.11)
* APLpy (for Initial-Subtract)

## Download 

The recommended way to download prefactor is to downloaded it from github with `git clone`:

    git clone https://github.com/lofar-astron/prefactor.git

This allows easy update of the code to include bugfixes or new features.  
It is also possible to download tar-files with the different release-versions from: <https://github.com/lofar-astron/prefactor/releases>

#### Directory Structure
prefactor contains the following sub-directories:
* **bin** scripts that process data, e.g. do the clock- / TEC- fitting, generate plots etc.
* **plugins** scripts for manipulating mapfiles (They may move to the general LOFAR software at some time.)
* **parsets** parsets (mostly BBS) that are used by the pipeline
* **skymodels** skymodels that are used by the pipeline (e.g. for demixing or calibrating the calibrator)
* the main directory contains the different parsets for the genericpipeline, they are explained in more detail on the the page about [[the pipelines|documentation:-pipelines]].

## Set-Up

**Still Missing**


