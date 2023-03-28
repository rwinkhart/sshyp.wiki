**Missing feature:** For security and technical reasons, the Haiku version of sshyp cannot be used as a server (it only functions as a client).

Please note that sshyp for Haiku is targeting release R1 Beta 4 (64-bit). Previous releases have significant show-stopping bugs, while stability on the nightly releases cannot be guaranteed.
***
1. Download the *.hpkg file from the [latest tagged release of sshyp](https://github.com/rwinkhart/sshyp/releases)

2. Open the downloaded file and click "Install sshyp" in the top right of the window

   **or**

   Run `pkgman install <path/to/*.hpkg/file>`

3. sshyp is now installed - run `sshyp tweak` to get started!
***

zsh completions not working? Make sure your ~/.zshrc contains the following:
```
zstyle :compinstall filename "/home/$USER/.zshrc"
autoload -Uz compinit
compinit
```