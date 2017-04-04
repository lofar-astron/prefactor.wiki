# Flagging Bad Solutions of the Calibrator

## Bad Amplitude Solutions

Below is one example of a plot with bad amplitude solutions. Here there are spikes at the highest frequencies. Because the amplitudes are filtered with an [Savitzky–Golay filter](https://en.wikipedia.org/wiki/Savitzky%E2%80%93Golay_filter) the strong and narrow spikes that RFI can generate give much broader patterns in the plot.

[[images/blex_amp_allsols.png|width=340px]]

### Finding the Bad Subbands

In order to make the identification of the bad subbands easier prefactor writes out the pre-filtered amplitudes from
before the Savitzky–Golay filter is applied into a text file `caldata_transfer_amplitude_array.txt`. (See [notes](#notes) if you cannot find it.) If you just want to figure out the number of a bad subband, then you can plot all solutions with gnuplot into one plot with:

    gnuplot> plot 'caldata_transfer_amplitude_array.txt' using 3:4 

for the X amplitudes and:

    gnuplot> plot 'caldata_transfer_amplitude_array.txt' using 3:5 

for the Y amplitudes. You can do the same in Python with, e.g.:

    from astropy.io import ascii
    import matplotlib.pyplot as plt
    data = ascii.read("caldata_transfer_amplitude_array.txt")
    plt.plot(data['col3'], data['col4'], '.')
    plt.show()

You'll get a plot like the one below on the left. You can zoom in on the bad subbands, which will give you a plot like the one below on the right.

[[images/blex_gnuplot.png|width=340px]] [[images/blex_gnuplot-zoom.png|width=340px]]

In this case "subbands" 321 and 322 are bad, and because this observation was done in the "standard" way (i.e. with no missing subbands) these should also correspond to the subband numbers in the file-names. 

**Note:** in order to show only the data that does need to be manually flagged, the data shown this way is already somewhat smoothed. This may mean that you'll have to flag one more subband at both sides than it looks like on the plots.

### Flagging the Bad Subbands

There are two ways to remove the bad subbands from the amplitude solutions.

**The simpler but more compute intensive way** is to remove the bad subbands from the input directory and re-run the complete calibrator pipeline. If you don't want to fiddle around in the pipeline parset, then this is probably the way for you.

**The not so simple way** is to tell the amplitude processing script to ignore the bad subbands. To do this you need to look in the pipeline parset for the line:

    ampl.control.arguments        = [h5gvds,caldata_transfer,4,""]

and add the numbers as a semicolon-sperated list in the double-quotes, e.g.:

    ampl.control.arguments        = [h5gvds,caldata_transfer,4,"321;322"]

Then you can re-run the parts of the pipline from the `ampl` step onwards, e.g. by using the statefile manipulation tool as described in: [Re-running parts of the pipeline](https://github.com/lofar-astron/prefactor/wiki/Documentation%3A-Usage#re-running-parts-of-the-pipeline)

### Notes:
- If you use an older version of prefactor that doesn't copy that file into the inspections directory, then look in the work-directory of the prefactor run. If its also not in there, then you have to re-run a more recent version of prefactor.
- If you do not observe consecutive subbands or if you did not start processing at `SB000`, then the subband-numbers in the text-file are not the same numbers as the names of the measurement-sets. In that case some searching around is needed to find the bad subbands. With the latest versions of prefactor you can do "`using 6:4`" or "`using 6:5`" to have the frequency on the x-axis.
- If you are using the `Pre-Facet-Cal.parset`, then the "not so simple way" of flagging only works of you make a copy of the `Pre-Facet-Calibrator.parset`, add the subbands to be flagged there, and reference this from the "master" parset.
- Yes, the handling of the amplitudes is a bit of a mess. Help improving prefactor by cleaning that up.

## Bad Phase Solutions

The clock-TEC separation seems to be rather stable against a few bad phase solutions. Up to now it hasn't been necessary for me to flag data to get good clock values. Or in other words: when the data was so bad that I got bad clock values, then I trashed the full (calibrator) observation.