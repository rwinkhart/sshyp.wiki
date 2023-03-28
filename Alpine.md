The Alpine Linux package is actively tested on the latest stable release of Alpine Linux.
***
1. Download the *.apk file from the [latest tagged release of sshyp](https://github.com/rwinkhart/sshyp/releases)

2. Run `doas apk add --allow-untrusted <path/to/*.apk/file`

3. sshyp is now installed - run `sshyp tweak` to get started!
***

zsh completions not working? Make sure your ~/.zshrc contains the following:
```
zstyle :compinstall filename "/home/$USER/.zshrc"
autoload -Uz compinit
compinit
```

Creating a package from an APKBUILD? Just use `abuild -r` in the same directory as the APKBUILD.