# Setup
Turning iOS into a Python/Data Science environment.

## iTerm
https://www.iterm2.com/

## Homebrew
https://brew.sh/

## Coreutils etc
https://www.topbug.net/blog/2013/04/14/install-and-use-gnu-command-line-tools-in-mac-os-x/

### Git autocomplete
https://github.com/bobthecow/git-flow-completion/wiki/Install-Bash-git-completion

after running `brew install git && brew install bash-completion`, 
add the following to `~/.bashrc` and `~/.bash_profile`:
```
if [ -f $(brew --prefix)/etc/bash_completion ]; then
  . $(brew --prefix)/etc/bash_completion
fi
```

## BFG Repo-Cleaner
https://rtyley.github.io/bfg-repo-cleaner/

```
brew cask install java
brew instgall bfg
```

## Conda
https://conda.io/docs/user-guide/install/macos.html

## Window manager
https://www.spectacleapp.com/