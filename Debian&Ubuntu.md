The Debian/Ubuntu package is actively tested on Ubuntu 22.04 LTS. 

Sync support requires OpenSSH >= 8.7, meaning **vanilla Debian is not fully supported** until the release of Debian 12. Once Ubuntu 24.04 LTS is released, the minimum supported OpenSSH version will move to 9.0.
***
1. Download the *.deb file from the [latest tagged release of sshyp](https://github.com/rwinkhart/sshyp/releases)

   ^ do not download the version ending in *_termux.deb by mistake!

2. Run `sudo dpkg -i <path/to/*.deb>; sudo apt install -f`

3. sshyp is now installed - run `sshyp tweak` to get started!