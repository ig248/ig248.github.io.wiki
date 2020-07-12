# Setup
Personal notes on turning iOS into a Python/Data Science environment. TLDR: get Ubuntu.

## iTerm
https://www.iterm2.com/

## Homebrew
https://brew.sh/

## Window manager
https://www.spectacleapp.com/ (no longer maintained)

https://github.com/rxhanson/Rectangle (open source replacement for Spectacle)

### Configure shortcuts for built-in split view
https://apple.stackexchange.com/questions/309708/shortcuts-of-split-view - this does not work well with iTerm and IDEs as they intercept many of the desirable shortcuts.

## IDEs etc.
### Nano syntax highlighting
https://github.com/scopatz/nanorc

## Default shell
Latest MacOS ships with `zsh` as default shell, and completely outdated `bash`. To upgrade bash and/or use it as default, see:
https://itnext.io/upgrading-bash-on-macos-7138bd1066ba

## Coreutils etc
https://www.topbug.net/blog/2013/04/14/install-and-use-gnu-command-line-tools-in-mac-os-x/

### Bash autocomplete
https://github.com/bobthecow/git-flow-completion/wiki/Install-Bash-git-completion

after running `brew install bash-completion`, 
add the following to `~/.bashrc` and `~/.bash_profile`:
```
if [ -f $(brew --prefix)/etc/bash_completion ]; then
  . $(brew --prefix)/etc/bash_completion
fi
```

Autocompletions for new tools like `argo` can be added via e.g.:
```
$ argo completion bash >/usr/local/etc/bash_completion.d/argo
```

## BFG Repo-Cleaner
https://rtyley.github.io/bfg-repo-cleaner/

```
brew cask install java
brew install bfg
```

## Pyenv + Conda
Best way I found to use both `pyenv` and `conda`"

> Make sure to re-start shell after changing `.bashrc`/`.bash_profile`

1. Install `pyenv`

https://github.com/pyenv/pyenv#installation

2. Set up `pyenv` completions
If `pyenv` is installed through brew, completions will need to be added
from a separate git checkout - e.g. `git clone https://github.com/pyenv/pyenv.git ~/.pyenv/checkout`. The completion script
can then be sourced in `.bashrc§` with

```
export PYENV_CHECKOUT="$HOME/.pyenv/checkout"
source $PYENV_CHECKOUT/completions/pyenv.bash
```

3. Set up `conda` as a pyenv environment:

```
$ pyenv install miniconda3-latest
```
Optionally, it can be set to be the default: `$ pyenv global miniconda3-lates`t

Now, you can install the usual conda stuff:

```
$ conda install anaconda
$ conda install keras
```

etc.

## `poetry` and `pipenv` ...
https://python-poetry.org/docs/#installation

https://github.com/pypa/pipenv#installation

Now fight about which one to use...

