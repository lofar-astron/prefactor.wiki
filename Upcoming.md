# Upcoming releases / ToDo List

**Last updated on: 18.10.2016**

### Version 2.0 

- handling of non-continuous frequency coverage
- correction of ionospheric Faraday rotation with [RMextract](https://github.com/maaijke/RMextract/tree/master/RMextract)
- more diagnostic plots
- applying solutions done with NDPPP
- deep cleaning in initsubtract
- phase solving for the target done in NDPPP [#60](https://github.com/lofar-astron/prefactor/issues/60 )
- A-team prediction done in NDPPP [#57](https://github.com/lofar-astron/prefactor/issues/57)
- baseline dependent averaging in initsubtract [#62](https://github.com/lofar-astron/prefactor/issues/62) 
- automatic generation of TGSS skymodel
- automatic selection of calibrator skymodel

### current master branch

Nothing new yet. Version 2.0 was just released.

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

### Items to be tested:
- Check if clock-TEC separation is done better in LoSoTo than in the scripts.
