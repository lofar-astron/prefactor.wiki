# Upcoming releases / ToDo List

### current master branch (changes since last release)

- DPPP is now used for all calibration (BBS is no longer used)
- Losoto is now used for all solution processing (clock-TEC, bandpass, and XY-offsets) and plotting

### Version 3.0

- more efficient use of RMextract [#61](https://github.com/lofar-astron/prefactor/issues/61)
- more flexibility for deep cleaning [#56](https://github.com/lofar-astron/prefactor/issues/56)
- full removal of flagged stations [#15](https://github.com/lofar-astron/prefactor/issues/15)
- better handling of the amplitudes [#35](https://github.com/lofar-astron/prefactor/issues/35) 

### Unscheduled 

- peeling script [#51](https://github.com/lofar-astron/prefactor/issues/51)
- installation / setup script [#55](https://github.com/lofar-astron/prefactor/issues/55) 
- Write script for automatic flagging on the calibrator and the in the pipeline rerunning of the calibrator after this flagging
- Collect phase calibration solutions and fit to these and apply the fits in the target data (Reinout has script).
- better handling of the A-team, (more selective clipping, dumb-smart demixing, or whatever) [#57](https://github.com/lofar-astron/prefactor/issues/57)
