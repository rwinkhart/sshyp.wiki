***
**Current Release (v1.4.2)**

_high severity:_ Renaming/relocating a folder will shear all entries inside (fixed in git)

_medium severity:_ It is possible to create an entry and folder of the same name under certain conditions - this situation is incompatible with "shear" and can lead to buggy behavior (fixed in git)

_medium severity:_ Under WSL, two versions of Powershell are called (system-provided and manually-installed) (fixed in git)

_low severity:_ Attempting to copy a non-existent field from an entry is not properly handled
***
**Source/git (future release v1.5.0)**

_low severity:_ Attempting to copy a non-existent field from an entry is not properly handled

_low severity:_ The full, non-ported/packaged version of sshyp.py will falsely throw clipboard tool warnings on non-Linux/BSD platforms
***