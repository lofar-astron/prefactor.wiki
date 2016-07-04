# Installation and Setup

**prefactor** is based on the [[genericpipeline|http://www.astron.nl/citt/genericpipeline/]].  
It is a collection of parsets for the genericpipeline to calibrate the calibrator, transfer the instrumental calibration values to the target data, do direction-independent calibration on the target, and do an initial subtraction of a sky model from the target visibilities. It is recommended to become familiar with setting up and running a genericpipeline.

## Download 

The recommended way to download prefactor is to downloaded it from github with `git clone`:

    git clone https://github.com/lofar-astron/prefactor.git

This allows easy update of the code to include bugfixes or new features. It is also possible to download tar-files with the different release-versions from: <https://github.com/lofar-astron/prefactor/releases>

#### Directory Structure
prefactor contains the following sub-directories:
* **bin** scripts that process data, e.g. do the clock- / TEC- fitting, generate plots etc.
* **plugins** scripts for manipulating mapfiles (They may move to the general LOFAR software at some time.)
* **parsets** parsets (mostly BBS) that are used by the pipeline
* **skymodels** skymodels that are used by the pipeline (e.g. for demixing or calibrating the calibrator)
* the main directory contains the different parsets for the genericpipeline, they are explained in more detail on the the page about [[the pipelines|documentation:-pipelines]].

## Set-Up

**Still Missing**


