# talsimpy

Unreleased
----------
REMOVED:
* `TalsimEngine.ktrcheck()` was removed (#19)

Version 3.1.0
-------------
NEW:
* Timeseries.read_welinfo() is now public and returns the new dataclasses `WelInfo` and `WelInfoEntry`
* Support for Python 3.14 and 3.15
* New property `TalsimEngine.version_tuple` for comparing engine versions

CHANGED:
* `TalsimEngine.launch()` now allows run file paths containing hyphens for Talsim.Engine >= 4.1.32 (engine bug #457 is fixed there)

FIXED:
* `TalsimEngine.simulate()`/`launch()` failed if the Windows environment variable `NoDefaultCurrentDirectoryInExePath` was set; the engine is now launched via its absolute executable path (#13)
* Fixed encoding error when reading ANSI-encoded UVF files (#14)

Version 3.0.0
-------------
CHANGED:
* First stable release of talsimpy
* Updated notebook examples and update of documentation

Version 3.0.0a1
----------------
CHANGED:
* First release under the new name "talsimpy"

Version 2.1.3
-------------
FIXED:
* Fix error handling when trying to open a nonexistant scenario

Version 2.1.2
-------------
FIXED:
* Improved handling of different combinations of engine path and run file, disallow using UNC paths as the location of the engine

Version 2.1.1
-------------
FIXED:
* Fixed `TalsimEngine.simulate()` not using the passed `sim_id` argument as the simulation id (was using the active simulation id as set in the database instead)

Version 2.1.0
-------------
NEW:
* New static method `TalsimEngine.launch()` for launching a simulation using an existing run file
* New static method `TalsimEngine.read_runfile()` for reading a run file
* `TalsimEngine.simulate()` now has an additional optional parameter `name` for specifying the output filenames (only relevant for TalsimScenario instances)

FIXED:
* Fixed `TalsimDataset.file_to_dataframe()` not working for EFL version 1.2 files

REMOVED:
* Removed method `TalsimScenario.copy_simulation()` because it doesn't deal with calibrations and calibration mapping which would need to be copied/adjusted as well
