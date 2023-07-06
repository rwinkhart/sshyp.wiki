***
**Current Release (v1.4.3)**

_medium severity:_ It is possible to create an entry and folder of the same name under certain conditions - this situation is incompatible with "shear" and can lead to buggy behavior (fixed in main branch)

_low severity:_ Attempting to copy a non-existent field (blank line) from an entry is not properly handled (fixed in main branch)
***
**Main branch source (future release v1.5.0)**

_medium severity:_ The extension manager does not work on Haiku due to it being a single user system - a port-job is needed

_medium severity:_ From a fresh install, some options can be missing if the initial setup is carried out strangely; this will result in errors later
***