# Changelog

Tutte le modifiche rilevanti a questo progetto saranno documentate in questo file.

Il formato è basato su [Keep a Changelog](https://keepachangelog.com/it/1.0.0/)
e questo progetto segue il versionamento semantico.

## [Unreleased]

### Added
### Changed
### Fixed

## [v3.0.1] - 16/12/2026

### Added
- Ego state: uncertainty estimates for position and heading, including XY covariance and correlation.
- HTC: optional raw tracker pose output, visible lighthouse count and configurable lighthouse publication interval.
- HTC: configurable tracker-to-vehicle transformation.
- HTC: session logs, light diagnostics and synchronization of libsurvive configuration files with backup.
- HTC: configurable context restart after tracking loss, startup light watchdog and critical error reporting for unrecoverable tracking failures.
- Common walker: ISO 8601 timestamp conversion and support for updating signals from timestamp strings.
### Changed
- Updated nine plugins to use `mads_plugin` v2.6-P9 for the MADS 3 migration.
- Adjusted default Release build configuration to avoid incompatible MSVC runtimes.
- Ego state: increased HTC position measurement standard deviation from 0.01 m to 0.2 m.
- Driver: disabled bypass by default and updated speed-control configuration.
- HTC: removed mandatory static-library lookup for libsurvive and its dependencies.
- Common walker: renamed `common_walker.h` to `common_walker.hpp`; signal interpolation now preserves stored samples by default unless `overwrite=true`.
### Fixed
- Driver: restored torque or speed control mode after reconnection.
- Driver: removed repeated current-limit commands during torque control.
- Ego state: prevented repeated use of the same HTC sample and corrected synchronization when no new HTC data is available.
- Ego state: added warnings for HTC messages missing required pose fields.
- HTC: suppressed stale poses and poses with frozen light data, with LOST/RECOVERED diagnostics and configurable recovery.

## [v3.0.0] - 29/09/2026
### Added
 - New htc plugin
 - Standard version runs without cryptography while there still be the possibility to change.
### Changed
 - Update of the driver plugin due to changing of the driver firmware
 
### Fixed
 - Correction for the unwrapping of the htc angle

---

## [v2.1.1] - 26/08/2026
### Changed
 - Simplified version of ego_state without submodules
 - new MADS version 2.4.2
### Added
 - Description of useful command for mads
 - Toml for mads up in launch folder

---

## [v2.1.0] - 02/07/2026 
### Added
 - Visualization with rerunner and mads director

---

## [v2.0.0] - 30/06/2026 
### Added
 - Echo on driver
 - Current limit on driver
 - Torque slope limit on driver
### Changed
 - State machine cleaner
 - Driver current read just that regarding the torque applied on the wheel
### Fixed
 - Driver parsing 
 - Driver bouncing of leds
 - Time detection in FSM

---

## [v1.4.0] - 12/06/2026 
### Added
 - Python script test files for test speed limitation and speed computing
 - Python script test files for path following
 - Python script test files for driver communication
 - Python script test files for pose accuracy
 - Python script test files for applying impedance parameter behaviour 
 - Launch files 
 - Load Cell plugin scaling from ini for each load cell

### Fixed
 - Service file for installation
 - Driver parsing
 - Force calibration plugin saving

---

## [v1.3.0] - 28/05/2026 
### Added
- Python script test files for check impedance control mode 
- Python script test files for check path following mode
- imu_calibration plugin added
- FSM publish a reason in case of uncommon change of modality

### Changed
- ego_state integrates into sensor fusion also absolute pose data when available

### Fixed
- improved the unhook detection 


---

## [v1.2.0] - 07/05/2026 

### Added
- Watchdog plugin added
- A variable is added to CMakeList for configuring fetchContent SHALLOW
- Agents with Cryptography
- Python script files for finding the Inertia and Dumping parameters of the walker 

---

## [v1.1.0] - 15/04/2026

### Added
- Plugin supported: loadcells, driver, portenta, imu, forces_calibration, ego_state, harness_detachment, FSM
- Dependency required on the README
- Service automatically installed

---

## [v1.0.1] - 15/04/2026

### Added
- Plugin supported: loadcells, driver

### Fixed
- Variable of Tag set correctly 

---

## [v1.0.0] - 15/04/2026

### Added
- First stable verion
- Plugin supported: loadcells