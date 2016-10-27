__Zsh__ - a very powerful advanced shell significantly increases your efficiency as its exploration. It is a constructor,
 the possibility of which can expand and modify to fit your needs with 
the help of plug-ins. There are even specialized frameworks for these 
purposes: Prezto or Oh My Zsh. We'll use one of them as well as see some
 interesting possibilities with examples.

## Setup
We will use zsh in combination with iTerm2, as well as setup zsh completions using homebrew

```bash
brew update
brew tap caskroom/homebrew-cask
brew install brew-cask
brew cask install iterm2

brew install zsh zsh-completions
echo "/usr/local/bin/zsh" | sudo tee -a /etc/shells
chsh -s /usr/local/bin/zsh
```

Now let's customize our zsh using framework Oh My Zsh.

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"
```

For iTerm2 You need to download Solarized Dark

```bash
git clone https://github.com/CyberLight/agnoster.zsh-theme
```

Import Solarized Dark.itermcolors from previously downloaded archive.
iTerm2 menu -> Preferences -> Profiles -> Colors -> Color Presets -> Import

<img src="https://raw.githubusercontent.com/scelve/pictures/master/zsh/in_the_pursuit_of_efficiency/iterm_profiles_colors.png" width="600">

After import it should appear in list of presets:

<img src="https://raw.githubusercontent.com/scelve/pictures/master/zsh/in_the_pursuit_of_efficiency/iterm_profiles_colors_presets.png" width="200">

Also You need to install additional fonts like described here: https://github.com/CyberLight/agnoster.zsh-theme

```bash
git clone https://github.com/powerline/fonts.git
cd fonts
# next adresses could change. If so please check https://github.com/CyberLight/agnoster.zsh-theme
mkdir -p others

fonts=('https://gist.github.com/qrush/1595572/raw/6c453ddc959b93895ffbf4fd904e2ba60256c904/Inconsolata-dz-Powerline.otf' \
       'https://gist.github.com/qrush/1595572/raw/6c453ddc959b93895ffbf4fd904e2ba60256c904/Menlo-Powerline.otf' \
       'https://gist.github.com/qrush/1595572/raw/6c453ddc959b93895ffbf4fd904e2ba60256c904/mensch-Powerline.otf' \
       'https://github.com/powerline/powerline/raw/develop/font/PowerlineSymbols.otf' \
)

for i in $fonts; do
  wget $i -P others/
done
./install.sh
```

iTerm2 menu -> Preferences -> Profiles -> Text -> Change Font (for Regular font and for Non-ASCII)

<img src="https://raw.githubusercontent.com/scelve/pictures/master/zsh/in_the_pursuit_of_efficiency/iterm_profiles_text.png" width="600">

Now we need to turn on this theme and needed plugins in ~/.zshrc

```bash
ZSH_THEME="agnoster"
plugins=(git colored-man-pages colorize virtualenv pip python brew osx zsh-syntax-highlighting)
```

In result You should get something like this:

<img src="https://raw.githubusercontent.com/scelve/pictures/master/zsh/in_the_pursuit_of_efficiency/iterm_zsh_agnoster.png" width="600">