# Checking Diagnostic Plots of the prefactor Calibrator Pipeline

The diagnostic plots are written to the `inspection_directory` that you set in the calibrator pipeline parset.
I suggest to inspect the plots in the following order.

1. `amp_allsols.png`
1. `dclock_allsols.png` and `dtec_allsols.png`
1. `phase_xx_yy_offset.png`  
   If those are good then checking the following is not really needed, but I usually do it anyhow:
1. `matrix_xx.png` and `matrix_yy.png`
1. `cal_phases_polXX_dirpointing.png` and `cal_phases_polYY_dirpointing.png`

The pipeline generates more diagnostic plots than are mentioned here. Feel free to have a look at them, but inspecting them is usually not needed.

(Note: in Firefox you can view the full sized image by doing: `right-click` + `"View Image"`)

## Examples of Good Calibrator Solutions

#### amp_allsols.png 

Below is an example of a plot with good amplitude solutions. There are no stations that are clear outliers, no spikes (or dips) in frequency, and the bandpass of the high-band antennas is nicely visible.  
Data taken with the Blue-Gene correlator usually has values within an order of magnitude of `0.001`, while data taken with the Cobalt correlator has values within an order of magnitude of `100`.

[[images/p23_amp_allsols.png|width=340px]]

An example of bad amplitude solutions and what to do about them is given in: [[Flagging Bad Solutions|documentation:-cal-flagging]]

#### dclock_allsols.png and dtec_allsols.png

The differential-clock and differential-TEC values are solved for at the same time. So it is useful to also inspect the diagnostic plots together. Below is an example of plots for a good solution. For the core stations both d-clock and d-TEC should be close to zero. (Yes one cannot say which line is from a core and which is from a remote stations, but there should be a cluster of lines around zero in both plots.) Remote stations can have different values, but the d-clock values should be reasonable constant in time while the d-TEC values can change significantly. In the plots below there are three lines that are a bit "wiggly" in d-clock and quite noisy in d-TEC, this is still O.K.  
The d-clock values of the remote stations can go up to `+/-200`ns and d-TEC up to `+/-1`.

[[images/p23_dclock-good.png|width=340px]] [[images/p23_dtec-good.png|width=340px]] 

#### phase_xx_yy_offset.png

The `phase_xx_yy_offset.png` plot shows the median difference of the phase solutions for the X and the Y antennas (referenced to the third station, in this case `CS002HBA0`). This is an artifact of the fact that during station calibration the phases of the X and Y dipoles are not aligned with each other (one would need a polarized calibration source to do that). The resulting phase offsets typically form a line in frequency (`CS013` was flagged in this observations). Sometimes there are spikes at frequencies with bad solutions, if these spikes are in blue (i.e. the green line doesn't include the spike) the this has been detected and flagged by the script. Only when there are spikes or other artifacts in the green line, then one has to intervene.

[[images/p23_phase-XYoffset.png|width=600px]] 

#### matrix_xx.png and matrix_yy.png

These are waterfall plots of the amplitude solutions for the single stations. They give an overview of the RFI situation at the different stations, and can be used to identify which stations are bad if there are bad stations seen in the `amp_allsols.png` plot.  
In the plot below there is nothing special going on. (`CS013` is flagged, the far remote stations `RS210`, `RS301`, and `RS509` have the least amount of flux from the calibrator so it is common that their solutions are more noisy.)

[[images/p23_amp_matrix-XX.png|width=340px]] [[images/p23_amp_matrix-YY.png|width=340px]] 

#### cal_phases_polXX_dirpointing.png and cal_phases_polYY_dirpointing.png

These are waterfall plots of the phase solutions for the single stations. They give an overview of the situation similar to the amplitude waterfall plots.  
In the plot below there are some RFI-plagued frequencies (the noisy horizontal lines), and some sudden phase-offests in `RS407` (which I don't understand). 

[[images/MKSP-BW-cal_phases_polXX_dirpointing.png|width=340px]] [[images/MKSP-BW-cal_phases_polYY_dirpointing.png|width=340px]]