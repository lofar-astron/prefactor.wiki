# Checking the prefactor Diagnostic Plots

The diagnostic plots are written to the `inspection_directory` that you set in the calibrator pipeline parset.
I suggest to inspect the plots in the following order.

(Note: in Firefox you can view the full sized image by doing: `right-click` + `"View Image"`)

## Examples of Good Solutions

#### amp_allsols.png 

Below is an example of a plot with good amplitude solutions. There are no stations that are clear outliers, no spikes (or dips) in frequency, and the bandpass of the high-band antennas is nicely visible.  
Data taken with the Blue-Gene correlator usually has values within an order of magnitude of 0.001, while data taken with the Cobalt correlator has values within an order of magnitude of 100.

[[images/p23_amp_allsols.png|width=340px]]

#### dclock_allsols.png and dtec_allsols.png

The differential-clock and differential-TEC values are solved for at the same time. So it is useful to also inspect the diagnostic plots together. Below is an example of plots for a good solution. For the core stations both d-clock and d-TEC should be close to zero. (Yes one cannot say which line is from a core and which is from a remote stations, but there should be a cluster of lines around zero in both plots.) Remote stations can have different values, but the d-clock values should be reasonable constant in time while the d-TEC values can change significantly. 

[[images/p23_dclock-good.png|width=340px]] [[images/p23_dtec-good.png|width=340px]] 
