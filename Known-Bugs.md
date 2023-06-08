***
**Current Release (v1.4.2)**

_high severity:_ Renaming/relocating a folder will shear all entries inside (fixed in git)

_medium severity:_ sshync makes a call to /lib/sshyp (not existent on all servers), rather than /usr/lib/sshyp

_medium severity:_ Entry synchronization over IPv6 will stall and eventually fail due to a syntax error (fixed in git)

_medium severity:_ It is possible to create an entry and folder of the same name under certain conditions - this situation is incompatible with "shear" and can lead to buggy behavior (fixed in git)

_medium severity:_ Under WSL, two versions of Powershell are called (system-provided and manually-installed) (fixed in git)

_low severity:_ Attempting to copy a non-existent field (blank line) from an entry is not properly handled (fixed in git)
***
**Source/git (future release v1.5.0)**

_medium severity:_ The Haiku package, as it is built with RMSERVER.py, is incompatible with the new init/tweak menus
***