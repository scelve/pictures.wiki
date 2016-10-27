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

Import Solarized Dark.itermcolors from previously downloaded archive:

<img src="https://raw.githubusercontent.com/scelve/pictures/master/zsh/in_the_pursuit_of_efficiency/iterm_profiles_colors.png" width="600">

After import it should appear in list of presets:

<img src="https://raw.githubusercontent.com/scelve/pictures/master/zsh/in_the_pursuit_of_efficiency/iterm_profiles_colors_presets.png" width="200">

