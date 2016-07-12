# The Initial Subtract pipeline

After prefactor has finished, the user is left with a set of pre-processed data with direction-independent calibration applied. To run the facet calibration, an "empty field" model is necessary - and this is the goal of Initial Subtract.

#### Setting up the parameters

This pipeline uses `Initial-Subtract.parset` file. As many as four different groups of parameters are defined. The observation-specific group consists of:

`cal_input_path `- path to a place where all input measurement sets are stored
`cal_input_pattern` - common pattern for the input measurement sets
`direction_indep_parmDBs` - name of the ParmDB subdirectory within each MS
`inspection_directory` - path to the directory where all the diagnostic plots will be saved

The second group contains the imaging parameters and these are the ones that do not need to be adjusted - default values should work well. In the third group, machine-specific variables are set -- the values should work well on machines similar to single CEP3 nodes - and `error_tolerance` can be switched. The last group lists the paths to the executable scripts:

`wsclean_executable`  - path to the wsclean executable
`do_magic_script ` - path to the "main" script that does most of calcualtions
`merge_skymodels_script ` - path to the script that merges several skymodels into one
`make_clean_mask_script` - path to the script that prepares a mask to be used in CLEANing
`fits_to_casa_script  ` - path to the script that converts FITS files to casa image format
`realimag_script` - path to the script that converts gains into their real+imaginary representation
`plot_subtract_images_script` - path to the script that plots the images after point source subtraction
`casapy2bbs` - path to the script that transforms `.model ` images to a format recognisable by the BBS
`makesourcedb` - path to the script that prepares the ParmDB

