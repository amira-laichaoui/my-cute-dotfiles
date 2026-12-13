<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=28&duration=3000&pause=1000&color=CBA6F7&center=true&vCenter=true&width=500&lines=my+cute+dotfiles;%E2%9C%A6+my+cute+dotfiles+%E2%9C%A6)](https://git.io/typing-svg)

```text
        .  *  .        ✦        .  *  .
     *    .-"-.    *       *    .-"-.    *
   .    .'  @  '.    .   .    .'  @  '.    .
       /   ( )   \           /   ( )   \
      ;  (  @  )  ;    ✧    ;  (  @  )  ;
       \   '_'   /           \   '_'   /
   .    '.     .'    .   .    '.     .'    .
     *    `---`    *       *    `---`    *
        '  *  '        ✦        '  *  '
```

*"There was a phone call for you."*

</div>

---

### 1. Install Packages (Ubuntu & Kali)
```bash
sudo apt update && sudo apt install -y cowsay fortune-mod lolcat fonts-jetbrains-mono fonts-firacode curl
curl -sS [https://starship.rs/install.sh](https://starship.rs/install.sh) | sh -s -- -y
```

### 2. Apply Configs

**Ubuntu (Bash)**
```bash
mkdir -p ~/.config ~/.local/share/org.gnome.Ptyxis/palettes
cp .bashrc ~/.bashrc
cp starship.toml ~/.config/starship.toml
cp catppuccin-mocha.palette ~/.local/share/org.gnome.Ptyxis/palettes/
source ~/.bashrc
```

**Kali Linux (Zsh)**
```bash
cp ~/.zshrc ~/.zshrc.bak
mkdir -p ~/.config
cp starship.toml ~/.config/starship.toml
echo 'eval "$(starship init zsh)"' >> ~/.zshrc
echo '/usr/games/fortune -s | /usr/games/cowsay -f bunny | /usr/games/lolcat' >> ~/.zshrc
source ~/.zshrc
```

### 3. Terminal Appearance
- **Ubuntu (Ptyxis):** Open **Preferences**, select **Catppuccin Mocha**, and set font to **JetBrains Mono**.
- **Kali (QTerminal):** Open **File -> Preferences**, set font to **JetBrains Mono**, set background to `#1e1e2e`, and adjust transparency to ~15-20%.

<div align="center">

```text
.  *  ✦  .  *  ✧  .  *  ✦  .  *  ✧  .  *  ✦  .
```

</div>
