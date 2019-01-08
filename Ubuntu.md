## Multiple terminals in tabs
[[https://github.com/ig248/ig248.github.io/blob/wiki_files/images/terminal_tabs.png]]

I can't believe it took me so long to notice this! The one thing I missed compared to [Cmder](cmder.net)

See 'Terminal > Edit > Preferences > Shortcuts'!

|Shortcut|Action|
|:---|:---|
|`Shift`+`Ctrl`+`N`| New Terminal in New Window|
|`Shift`+`Ctrl`+`T`| New Terminal in New Tab|
|`Shift`+`Ctrl`+`W`| Close Terminal|
|`Alt`+`3`|Switch to Tab 3|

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