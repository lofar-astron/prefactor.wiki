# Welcome to the prefactor wiki!

**prefactor** consists of parsets for the [genericpipeline](http://www.astron.nl/citt/genericpipeline) that do the first calibration of LOFAR data. Originally in order to prepare said data for the [Factor](https://github.com/lofar-astron/factor) facet calibration, but also useful if you don't plan to run Factor.

It includes:
  * clock-TEC separation with transfer of clock from the calibrator to the target
  * some flagging and averaging of amplitude solutions
  * diagnostic plots
  * ionospheric RM correction with RMextract
  * documentation in the coockbook and on these wiki pages

The documentation below is work in progress! It will focus on version 2 of prefactor.  
The "old" documentation can be found at: <http://www.lofar.org/operations/doku.php?id=public:user_software:prefactor>

## Documentation
1. [[Installation & Setup|documentation:-installation]]
1. [[Running a prefactor Pipeline|documentation:-usage]]
1. [[The prefactor Pipelines|documentation:-pipelines]]
  1. [[The Calibrator Pipeline|documentation:-calibrator]]
    1. [[Checking the Diagnostic Plots of the Calibrator Pipeline|documentation:-cal-diagnostic-plots]]
  1. [[The Target Pipeline|documentation:-target]]
    1. [[Checking the Diagnostic Plots of the Target Pipeline|documentation:-target-diagnostic-plots]]
  1. [[The Initial-Subtract Pipeline|documentation:-initsubtract]]
1. [[Tutorial: Running prefactor|documentation:-Tutorial]]
1. [[Usage Notes|documentation:-notes]]
1. [[FAQ|documentation: faq]]

## Development

- [[Upcoming Releases|upcoming]]
- [[ToDo List|todo]]
