## Bootstrapping Python
### When you inevitably mess up system python
```
sudo python -m pip uninstall pip && sudo apt install python-pip --reinstall
sudo python3 -m pip uninstall pip && sudo apt install python3-pip --reinstall
```

### Install pyenv
Install the [Prerequisites](https://github.com/pyenv/pyenv/wiki/Common-build-problems#build-failed-error-the-python-zlib-extension-was-not-compiled-missing-the-zlib):
```
sudo apt-get install -y make build-essential libssl-dev zlib1g-dev libbz2-dev \
libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev \
xz-utils tk-dev libffi-dev liblzma-dev python-openssl
```

Use the [Stand-alone installer](https://github.com/pyenv/pyenv-installer):
```
curl https://pyenv.run | bash
```

and add these lines to `.bashrc`:
```
export PATH="~/.pyenv/bin:$PATH"
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
```

### Now install pipenv
Keep system python as default to install pipenv:
```
pyenv global system
sudo pip install pipenv
```

Now `pipenv` should work as expected when you are inside a pyenv-virtualenv environment.

### And poetry
```
curl -sSL https://raw.githubusercontent.com/sdispater/poetry/master/get-poetry.py | python3
```

### Installing python versions with shared libs
```
CONFIGURE_OPTS="--enable-shared OPT=\"-fPIC\"" pyenv install 3.7.4
```

## Git credentials
Use `libsecret`:
```
sudo apt-get install libsecret-1-0 libsecret-1-dev
cd /usr/share/doc/git/contrib/credential/libsecret
sudo make

git config --global credential.helper /usr/share/doc/git/contrib/credential/libsecret/git-credential-libsecret
```

## Multiple terminals in tabs
### Terminator
A better terminal emulator - if you used iTerm on Mac, you'll also like this.
https://gnometerminator.blogspot.com/p/introduction.html

### Built-in terminal
[[https://github.com/ig248/ig248.github.io/blob/wiki_files/images/terminal_tabs.png]]

I can't believe it took me so long to notice this! The one thing I missed compared to [Cmder](cmder.net)

See 'Terminal > Edit > Preferences > Shortcuts'!

|Shortcut|Action|
|:---|:---|
|`Shift`+`Ctrl`+`N`| New Terminal in New Window|
|`Shift`+`Ctrl`+`T`| New Terminal in New Tab|
|`Shift`+`Ctrl`+`W`| Close Terminal|
|`Alt`+`3`|Switch to Tab 3|

Or better still, use `terminator`!

## Custom command-line prompt
Edit `.bashrc` to include visual information about current git branch state: https://gist.github.com/ig248/a25ec291afa27d74ad70f06b5a117e40

It is important to exclude invisible characters, such as colour ANSI codes, from being counted towards prompt length - failure to do so leads to poor line wrapping in the terminal.

In direct assignments to `PS1`, we can use `\[` and `\]`:
```bash
PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\] $(git_prompt)\$ '
```

However, inside a function that uses `echo -e` to return it's value, such as `function git_prompt()` above, this does not work! Instead, we have to explicitly use ASCII codes `\001` and `\002`:
```bash
echo -n -e "\001\e[${ansi}m\002[$branch]""\001\e[0m\002"
```

At this point, after a very long time spent searching for a solution, I don't even care why it works exactly.

## YES to detect all sensors :dancer:
```
sudo "${BASH}" -c "yes 'yes' | sensors-detect"
```


## IDEs etc.
### Nano
syntax highlighting: https://github.com/scopatz/nanorc

## Customized mouse buttons
> Inspired by [this](https://gist.github.com/Cabalbl4/c545469b93db862fb0ec693d6add9502) and [this](https://github.com/Brian-Lam/Logitech-MX-Master-Key-Mapper-Linux/blob/master/.xbindkeysrc)

In this example, we set the vertical scroll wheel on an MX Master mouse to control volume.

First, create a custom button mapping for the specific device(s). This is needed to differentiate
the vertical scrollwheel from other input devices, such as horizontal swipe on the touchpad.

```
$ cd /usr/share/X11/xorg.conf.d
$ sudo nano 50-mxmaster.conf
```

Now, insert the following in the new `.conf` file:
```
Section "InputClass"
        Identifier  "MX Master Mouse"
        MatchProduct "MX Master"
        MatchIsPointer "on"
        Option "ButtonMapping" "1 2 3 4 5 16 17"
EndSection
```
> **NB** the device name appears different depending on whether RF or Bluetooth connection is used. `MatchProduct` matches any name that contains the string. Different patterns can be provided separated by `|`

This maps vertical scoll (default buttons 6/7) to unused buttons 16/17.

Next, create cusom key bindings for `xbindkeys` (install with `sudo apt-get install -y xbindkeys` if missing):
```
# thumb wheel up => volume up
"xdotool key XF86AudioRaiseVolume"
   b:16                                   
                                        
# thumb wheel down => volume down       
"xdotool key XF86AudioLowerVolume"      
   b:17       
```

Finally, restart the session to apply changes.