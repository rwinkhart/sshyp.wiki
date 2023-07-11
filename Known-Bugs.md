***
**Current Release (v1.4.3)**

_medium severity:_ It is possible to create an entry and folder of the same name under certain conditions - this situation is incompatible with "shear" and can lead to buggy behavior (fixed in main branch)

_medium severity:_ The Termux package has server support enabled despite it not fully working within Termux (fixed in main branch)

_low severity:_ Attempting to copy a non-existent field (blank line) from an entry is not properly handled (fixed in main branch)
***
**Main branch source (future release v1.5.0)**

_medium severity:_ The extensions folder is not provided by the FreeBSD package, causing the extension manager to error out - needs to be addressed in packaging
***