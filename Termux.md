The Termux package is minimally tested. Attempts to maintain compatibility are made and it should be fully functional on the latest versions of Termux+Termux:API (F-Droid versions), but newer features are more likely to be broken than on other platforms.

ZSH completions do not work by default on Termux - this is fixed in the upcoming release, v1.4.2.
***
1. Install the Termux application from [F-Droid](https://f-droid.org/en/packages/com.termux/)

2. Install the Termux API from [F-Droid](https://f-droid.org/en/packages/com.termux.api/) (for clipboard support)

3. From within Termux, run `curl -L <github/link/to/latest/*_termux.deb> -o sshyp.deb`

   ^ copy the required download link from the [latest tagged release of sshyp](https://github.com/rwinkhart/sshyp/releases)

4. From within Termux, run `dpkg -i sshyp.deb; pkg install -f`

5. sshyp is now installed - run `sshyp tweak` to get started!