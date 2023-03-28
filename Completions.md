zsh completions not working? Make sure your ~/.zshrc contains the following:
```
autoload -Uz compinit && compinit
```
***
Bash completions not working? Install your distribution's 'bash-completion' package or source the completion script manually.

For most environments, this would mean adding the following to your ~/.bashrc:
```
source /usr/share/bash-completion/completions/sshyp
```
Note that this directory is different on FreeBSD and Haiku.

FreeBSD:
```
source /usr/local/share/bash-completion/completions/sshyp
```
Haiku:
```
source /system/data/bash-completion/completions/sshyp
```