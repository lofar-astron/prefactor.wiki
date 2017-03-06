# Welcome to the prefactor wiki!

**prefactor** consists of parsets for the [genericpipeline](http://www.astron.nl/citt/genericpipeline) that do the first calibration of LOFAR data. Originally in order to prepare said data for the [Factor](https://github.com/lofar-astron/factor) facet calibration, but also useful if you don't plan to run Factor.

It includes:
  * applying Ionospheric RM corrections with [RMextract](https://github.com/maaijke/RMextract)
  * clock-TEC separation with transfer of clock from the calibrator to the target
  * some flagging and averaging of amplitude solutions
  * grouping of subbands by actual frequency
  * speed and disk usage improvements by optimized usage of NDPPP
  * (optional) wide-band cleaning in Initial-Subtract 
  * diagnostic plots
  * documentation in the cookbook and on these wiki pages

The documentation below is work in progress! It focuses on version 2 of prefactor, which is the latest release.

**Feel free to help by adding to the documentation!**

## Documentation
1. [[Installation & Setup|documentation:-installation]]
1. [[Running a prefactor Pipeline|documentation:-usage]]
1. [[The prefactor Pipelines|documentation:-pipelines]]
  1. [[The Calibrator Pipeline|documentation:-calibrator]]
    1. [[Checking the Diagnostic Plots of the Calibrator Pipeline|documentation:-cal-diagnostic-plots]]
    1. [[Flagging Bad Solutions|documentation:-cal-flagging]]
  1. [[The Target Pipeline|documentation:-target]]
  1. [[The Initial-Subtract Pipeline|documentation:-initsubtract]]
1. [[Helper Scripts|documentation:-helpers]]
1. [[Tutorial: Running prefactor|documentation:-Tutorial]]
1. [[Usage Notes|documentation:-notes]]
1. [[FAQ|documentation: faq]]

## Development

- [[Upcoming Releases|upcoming]]
