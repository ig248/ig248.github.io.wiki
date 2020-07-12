# Setup
Personal notes on turning iOS into a Python/Data Science environment. TLDR: get Ubuntu.

## iTerm
https://www.iterm2.com/

## Homebrew
https://brew.sh/

## Default shell
Latest MacOS ships with `zsh` as default shell, and completely outdated `bash`. To upgrade bash and/or use it as default, see:
https://itnext.io/upgrading-bash-on-macos-7138bd1066ba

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
brew install bfg
```

## Pyenv + Conda
Best way I found to use both `pyenv` and `conda`"

> Make sure to re-start shell after changing `.bashrc`/`.bash_profile`

1. Install `pyenv`
```
brew install pyenv
brew install pyenv-virtualenv
```

2. Add following to `.bashrc`/`.bash_profile`:

```bash
# Pyenv
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
if command -v pyenv 1>/dev/null 2>&1; then
    eval "$(pyenv init -)"
fi
source ~/pyenv_completions.sh . # for auto-completion
```

3. Set up auto-completion (and source from `.bashrc`):

```bash
# ~/pyenv_completions.sh
# defines pyenv completes

_pyenv() {
  COMPREPLY=()
  local word="${COMP_WORDS[COMP_CWORD]}"

  if [ "$COMP_CWORD" -eq 1 ]; then
    COMPREPLY=( $(compgen -W "$(pyenv commands)" -- "$word") )
  else
    local words=("${COMP_WORDS[@]}")
    unset words[0]
    unset words[$COMP_CWORD]
    local completions=$(pyenv completions "${words[@]}")
    COMPREPLY=( $(compgen -W "$completions" -- "$word") )
  fi
}

complete -F _pyenv pyenv
```

4. Set up `conda` as default environment:

```
pyenv install miniconda3-latest
pyenv global miniconda3-latest
```

Now, you can install the usual conda stuff:

```
conda install anaconda
conda install keras
```

etc.

## Window manager
https://www.spectacleapp.com/ (no longer maintained)

https://github.com/rxhanson/Rectangle (open source replacement for Spectacle)

### Configure shortcuts for built-in split view
https://apple.stackexchange.com/questions/309708/shortcuts-of-split-view

## IDEs etc.
### Nano syntax highlighting
https://github.com/scopatz/nanorc