There are two main methods of installing sshyp on Arch Linux.
***
**Recommended:**
The first and easiest method is via the AUR. Search for "sshyp" using your favorite AUR helper or run:
```
git clone https://aur.archlinux.org/sshyp.git
cd sshyp
makepkg -si
```
***
The second method is to download the *.pkg.tar.xz file from the [latest tagged release of sshyp](https://github.com/rwinkhart/sshyp/releases) and run:

`sudo pacman -U <path/to/*.pkg.tar.zst/file>`
***
After using one of the methods above, sshyp is now installed - run `sshyp tweak` to get started!