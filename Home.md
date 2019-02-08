# Welcome to the prefactor wiki!

**prefactor** consists of parsets for the [genericpipeline](http://www.astron.nl/citt/genericpipeline) that do the first calibration of LOFAR data. Originally in order to prepare said data for the [Factor](https://github.com/lofar-astron/factor) facet calibration, but also useful if you don't plan to run Factor.

It includes:
  * applying Ionospheric RM corrections with [RMextract](https://github.com/maaijke/RMextract)
  * clock-TEC separation with transfer of clock from the calibrator to the target
  * some flagging and averaging of amplitude solutions
  * grouping of subbands by actual frequency
  * speed and disk usage improvements by optimized usage of DPPP
  * diagnostic plots
  * documentation available at http://www.astron.nl/citt/prefactor and on these wiki pages

**Feel free to help by adding to the documentation!**

## Documentation
1. [[Installation & Setup|documentation:-installation]]
1. [[Running a prefactor Pipeline|documentation:-usage]]
1. [[Helper Scripts|documentation:-helpers]]
1. [[Usage Notes|documentation:-notes]]
1. [[FAQ|documentation: faq]]