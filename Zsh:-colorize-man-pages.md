After we got so many bright colors in zsh let's check our man pages.

If You didn't add "colored-man-pages" to list of plugins in ~/.zshrc You will see first variant, if added than second. But how this works and is there a way to get third?

| <img src="https://raw.githubusercontent.com/scelve/pictures/master/zsh/colorize_man_pages/colored-man-pages-off.png" width="800">   | <img src="https://raw.githubusercontent.com/scelve/pictures/master/zsh/colorize_man_pages/colored-man-pages.png" width="800"> | <img src="https://raw.githubusercontent.com/scelve/pictures/master/zsh/colorize_man_pages/colored-man-pages-custom.png" width="800"> |
|----------|:-------------:|------:|

Let's talk a little about how plugins work located inside oh-my-zsh.

There is 2 directories in $ZSH:

    plugins - for all things which came while You install oh-my-zsh
    custom/plugins - you should use this when want override anything from default setup

So to setup our own color scheme we can start by copy default plugin to our directory:

```bash
cd ~/.oh-my-zsh/custom/plugins/
cp -r ../../plugins/colored-man-pages .
```

And update it a little:

```bash
if [[ "$OSTYPE" = solaris* ]]
then
    if [[ ! -x "$HOME/bin/nroff" ]]
    then
        mkdir -p "$HOME/bin"
        cat > "$HOME/bin/nroff" <<EOF
#!/bin/sh
if [ -n "\$_NROFF_U" -a "\$1,\$2,\$3" = "-u0,-Tlp,-man" ]; then
    shift
    exec /usr/bin/nroff -u\$_NROFF_U "\$@"
fi
#-- Some other invocation of nroff
exec /usr/bin/nroff "\$@"
EOF
        chmod +x "$HOME/bin/nroff"
    fi
fi

man() {
    env \
        LESS_TERMCAP_mb=$(printf '\e[01;31m') \ # enter blinking mode - red
        LESS_TERMCAP_md=$(printf '\e[01;35m') \ # enter double-bright mode - bold, magenta
        LESS_TERMCAP_me=$(printf '\e[0m') \     # turn off all appearance modes (mb, md, so, us)
        LESS_TERMCAP_se=$(printf '\e[0m') \     # leave standout mode
        LESS_TERMCAP_so=$(printf '\e[01;33m') \ # enter standout mode - yellow
        LESS_TERMCAP_ue=$(printf '\e[0m') \     # leave underline mode
        LESS_TERMCAP_us=$(printf '\e[04;36m') \ # enter underline mode - cyan
        PAGER="${commands[less]:-$PAGER}" \
        _NROFF_U=1 \
        PATH="$HOME/bin:$PATH" \
            man "$@"
}
```

### ANSI color sequences

The color sequences are composed of sequences of numbers separated by semicolons.

The most common codes are:

| Code | Note |
|---|---|
| 0  | to restore default color         |
| 1  | for brighter colors	        |
| 4  | for underlined text              |
| 5  | for flashing text                |
| 30 | for black foreground	        |
| 31 | for red foreground	        |
| 32 | for green foreground	        |
| 33 | for yellow (or brown) foreground |
| 34 | for blue foreground	        |
| 35 | for purple foreground	        |
| 36 | for cyan foreground	        |
| 37 | for white (or gray) foreground   |
| 40 | for black background             |
| 41 | for red background               |
| 42 | for green background             |
| 43 | for yellow (or brown) background |
| 44 | for blue background              |
| 45 | for purple background            |
| 46 | for cyan background              |
| 47 | for white (or gray) background   |

To see how it will look in terminal run:

```bash
#!/bin/sh
echo -e "\033[00;30m 00;30m \033[00m \033[02;30m 02;30m \033[00m"
echo -e "\033[00;31m 00;31m \033[00m \033[02;31m 02;31m \033[00m"
echo -e "\033[00;32m 00;32m \033[00m \033[02;32m 02;32m \033[00m"
echo -e "\033[00;33m 00;33m \033[00m \033[02;33m 02;33m \033[00m"
echo -e "\033[00;34m 00;34m \033[00m \033[02;34m 02;34m \033[00m"
echo -e "\033[00;35m 00;35m \033[00m \033[02;35m 02;35m \033[00m"
echo -e "\033[00;36m 00;36m \033[00m \033[02;36m 02;36m \033[00m"
echo -e "\033[00;37m 00;37m \033[00m \033[02;37m 02;37m \033[00m"
echo -e "\033[01;30m 01;30m \033[00m \033[01;40m 01;40m \033[00m"
echo -e "\033[01;31m 01;31m \033[00m \033[01;41m 01;41m \033[00m"
echo -e "\033[01;32m 01;32m \033[00m \033[01;42m 01;42m \033[00m"
echo -e "\033[01;33m 01;33m \033[00m \033[01;43m 01;43m \033[00m"
echo -e "\033[01;34m 01;34m \033[00m \033[01;44m 01;44m \033[00m"
echo -e "\033[01;35m 01;35m \033[00m \033[01;45m 01;45m \033[00m"
echo -e "\033[01;36m 01;36m \033[00m \033[01;46m 01;46m \033[00m"
echo -e "\033[01;37m 01;37m \033[00m \033[01;47m 01;47m \033[00m"
```

<img src="https://raw.githubusercontent.com/scelve/pictures/master/zsh/colorize_man_pages/colors.png" width="800">