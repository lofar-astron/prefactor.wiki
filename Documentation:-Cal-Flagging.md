# Flagging Bad Solutions of the Calibrator

## Bad Amplitude Solutions

Below is one example of a plot with bad amplitude solutions. Here there are spikes at the highest frequencies. Because the amplitudes are filtered with an [Savitzky–Golay filter](https://en.wikipedia.org/wiki/Savitzky%E2%80%93Golay_filter) the strong and narrow spikes that RFI can generate give much broader patterns in the plot.

[[images/blex_amp_allsols.png|width=340px]]

In order to make the identification of the bad subbands easier prefactor writes out the pre-filtered amplitudes from
before the Savitzky–Golay filter is applied into a text file `caldata_transfer_amplitude_array.txt`. () If you just want to figure out the number of a bad subband, then you can plot all solutions with gnuplot into one plot with:

> gnuplot> plot 'caldata_transfer_amplitude_array.txt' using 3:4 

for the X amplitudes and:

> gnuplot> plot 'caldata_transfer_amplitude_array.txt' using 3:5 

for the Y amplitudes. You'll get a plot like the one below on the left. You can use gnuplot to zoom in on the bad subbands, which will give you a plot like the one below on the right.

[[images/blex_gnuplot.png|width=340px]] [[images/blex_gnuplot-zoom.png|width=340px]]

In this case "subbands" 321 and 322 are bad, and because this observation was done in the "standard" way (i.e. with no missing subbands) these should also correspond to the subband numbers in the file-names.

### Notes:
- If you use an older version of prefactor that doesn't copy that file into the inspections directory, then look in the work-directory of the prefactor run. If its also not in there, then you have to re-run a more recent version of prefactor.
- If you do not observe consecutive subbands or if you did not start processing at `SB000`, then the subband-numbers in the text-file are not the same numbers as the names of the measurement-sets. In that case some searching around is needed to find the bad subbands.