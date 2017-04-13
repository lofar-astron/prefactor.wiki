# The Initial Subtract pipeline

After prefactor has finished, the user is left with a set of pre-processed data with direction-independent calibration applied. To run the facet calibration, an "empty field" model is necessary - and this is the goal of Initial Subtract.

#### Setting up the parameters

This pipeline uses `Initial-Subtract.parset` file. As many as four different groups of parameters are defined. The observation-specific group consists of:

* `cal_input_path `- path to a place where all input measurement sets are stored
* `cal_input_pattern` - common pattern for the input measurement sets
* `direction_indep_parmDBs` - name of the ParmDB subdirectory within each MS
* `inspection_directory` - path to the directory where all the diagnostic plots will be saved

The second group contains the imaging parameters and these are the ones that do not need to be adjusted - default values should work well. 

In the third group, machine-specific variables are set -- the values should work well on machines similar to single CEP3 nodes.
* `max_imagers_per_node` - number of imager (wsclean) processes to run in parallel on a node
* `max_percent_mem_per_img` - percentage of all main memory that a wsclean process may allocate. This times `max_imagers_per_node` should be less than 100. 
* `max_cpus_per_img` - number of threads per wsclean process. This times `max_imagers_per_node` should be the number of cores on your computer(s), unless you run into memory problems.
* `max_dppp_per_node` - number of parallel dppp processes to use per step per node
* `max_dppp_threads` - number of threads per process for NDPPP. This times `max_dppp_per_node should` be the number of cores on your computer(s), unless you run into memory problems.
* `error_tolerance` - Keep this set to `False` unless you really know what you are doing.

The last group lists the paths to the executable scripts:
* `wsclean_executable`  - path to the wsclean executable
* `do_magic_script ` - path to the "main" script that does most of calcualtions
* `merge_skymodels_script ` - path to the script that merges several skymodels into one
* `make_clean_mask_script` - path to the script that prepares a mask to be used in CLEANing
* `fits_to_casa_script  ` - path to the script that converts FITS files to casa image format
* `realimag_script` - path to the script that converts gains into their real+imaginary representation
* `plot_subtract_images_script` - path to the script that plots the images after point source subtraction
* `casapy2bbs` - path to the script that transforms `.model ` images to a format recognisable by the BBS
* `makesourcedb` - path to the script that prepares the ParmDB

After these parameters are set, the pipeline is ready to go. Similarly to prefactor, initial subtract is a set of specific steps for the `genericpipeline.py`.

# Description of the pipeline steps

#### Note: plugin-steps do not show up in the statefile!

#### Mapfile creation - create_ms_map - plugin-step

The first step involves creation of a mapfile that contains information about location of all the measurement sets that will be used by the initial subtract pipeline. _create_ms_map.control.folder_ and _create_ms_map.control.pattern _ are responsible for the choice of files that will appear in the mapfile.

#### Single-entry mapfile creation - combine_mapfile - plugin-step
The length of the previously created mapfile is equal to the number of files that will be processed. This inputless step transforms it to a single-entry mapfile, which can be handled by following steps.

#### Compute nearly everything, that has to be computed - do_magic

This sublimely named step indeed does the "magic" - calculates frequency groupings, image sizes, averaging values... it is done using a script placed at _do_magic.control.executable_. Imaging parameters (high resolution map cellsize _do_magic.argument.cellsize_highres_deg_, low resolution map cellsize _do_magic.argument.cellsize_lowres_deg_, corresponding field sizes _do_magic.argument.fieldsize_highres_ and _do_magic.argument.fieldsize_lowres_, padding _do_magic.argument.image_padding_, and Y axis stretch _do_magic.argument.y_axis_stretch_) need to be specified. 

#### Transform the do_magic mapfile into a single entry one - do_magic_maps - plugin-step

Another plugin-step, this one transforms the previously created mapfile into a single-entry one.

#### Creation of a mapfile of direction-independent ParmDBs - create_parmdb_map - plugin-step

A list of the instrument tables that contain the direction-independent information is necessary. It is created in this step, and the name suffixes for the ParmDBs are given in _create_parmdb_map.control.add_suffix_to_file_.

#### First high resolution imaging - wsclean_high1

This is the first imaging step. WSClean will be used to deconvolve a high resolution image of the whole field. The WSClean should be pointed to using _wsclean_high1.control.executable_. _wsclean_high1.control.max_per_node_ specifies how many simultaneous instances of WSClean can run at once. _wsclean_high1.argument.mem_ and _wsclean_high1.argument.j_ control the amount of memory and cores that will be attributed to a single instance of the deconvolving script. Upper UV limit is given by _wsclean_high1.argument.maxuv-l_, and the cell size is stored in _wsclean_high1.argument.scale_. This is the first step of this pipeline where error tolerance - _wsclean_high1.control.error_tolerance_ - is present.

#### Hi-res mask creation - mask_high

Masks can be created basing on the cleaned images. This step uses a script placed at _mask_high.control.executable_ to create one. Maximal number of imagers per node _mask_high.control.max_per_node_ and error tolerance should be set.

#### Inspection directory creation - mk_inspect_dir - plugin-step

An inspection directory at _mk_inspect_dir.control.directory_ will be created. What more can I say?

#### Copying the mask images to the desired directory - copy_mask

Mask images will be placed in the inspection directory.

#### Second hi-res imaging - wsclean_high2

It is always nice to use a set of cleanboxes during imaging, and this is what we need the masks for. This step does basically the same opearation as `wsclean_high1`, except for the fact it applies the previously created masks during CLEANing. All the parameters used here are exact analogs of those used in the first imaging step.

#### Create plots of hi-res images and the corresponding masks - plot_im_high

This steps will create a set of plots of the hi-res images and masks used in their creation. It uses a script from _plot_im_high.control.executable_ . Don't forget about the error tolerance.

#### Place the high2 images in the inspection directory - move_high2

All the mask-applied hi-res images will be placed in the inspection directory.

#### Convert the high2 images into casa files - fits_to_image_high

WSClean writes out FITS files, and the input of the skymodel-creating scripts is based on CASA images. This step is needed to convert from the first to the second ones. The script is located in _fits_to_image_high.control.executable_ and error tolerance is applied.

#### Create BBS skymodels - casa_to_bbs_high

High resolution images will now be converted into skymodels that can be used by the BBS. _casa_to_bbs_high.control.executable_ is used for that.

#### Convert hi-res skymodels into sourceDBs - make_sourcedb_high

Skymodels will be now converted into sourceDBs, that NDPPP will use to calibrate the data. This step uses script from _make_sourcedb_high.control.executable_. Error tolerance applies.

#### Expand sourceDBs - expand_sourcedb_high - plugin-step

An inputless step that expands the sourceDBs so that there is one entry for each file.

#### Convert parmDBs to real/imaginary format - parmdbs_to_realimag

All parmDBs are to be converted to the real/imaginary format. This is done by a script from _parmdbs_to_realimag.control.executable_. And error tolerance, of course.

#### NDPPP prediction, corruption and subtraction for the hi-res data - subtract_high

NDPPP will be now called to perform all the steps necessary to exclude the high-res data from the measurement sets. _subtract_high.control.max_per_node_ and _subtract_high.argument.numthreads_ should be set according to the system performance. Also, error tolerance applies.

#### NDPPP correction of the `SUBTRACTED_DATA_HIGH` column - correct_high

Once again NDPPP will be used - this time to apply correction for the subtracted data, and average it before imaging. Same parameters apply.

#### Regroup mapfiles - regroup_map - plugin-step

Inputless step that re-groups mapfile so there is one group per band. 

#### First low-res imaging - wsclean_low1

After the high-res data have been subtracted, the low-res model should be calculated and subtracted. To acquire one, similar procedure as for the high-res ones should be re-created. All the inputs are analogous as for the high-res run.

#### Low-res mask - mask_low

As for the high-res data, the low-res ones need a mask. Now one will be created.

#### Second low-res imaging - wsclean_low2

Imaging with mask applied. Same as for the hi-res set.

#### Plotting of the images and corresponding masks - plot_im_low

Plots of images and corresponding masks will be now created. Just like for the high-res step.

#### Move the created images to the inspection directory - move_low2

All created low-res images will be now placed in the inspection directory, as it was done for the hi-res data.

#### Convert low-res FITS to casa images - fits_to_image_low

Once again, FITS files need to be converted to image format so they can be exported to BBS.

#### Convert CASA images to the BBS skymodel format - casa_to_bbs_low

And now these images are converted to skymodels.

#### Convert skymodels to sourceDBs - make_sourcedb_low

The low-res sourceDBs will now be constructed.

#### Expand the sourceDB mapfile - expand_sourcedb_low -plugin-step

Low-res sourceDBs will be now expanded so that there is one entry per each file.

#### Subtraction of the low-res model - subtract_low

NDPPP will now process the low-res data, predict, corrupt, and subtract them. This is the last step that is just an analog of the high-res ones.

#### Merging hi- and low-res skymodels - merge

The final skymodel is created on a basis of both high- and low-res models. The path to the appropriate script is given as _merge.control.executable_. Error tolerance is used here.

#### Creating a map of all the plots - createmap_plots - plugin-step

This plugin-step will create a mapfile that has the information about all the plots produced. It is a non-modifiable step.

#### Moving of the plots to the input data directory - move_plots

In the last step of this pipeline, all the created plots will end up in the input directory.






























