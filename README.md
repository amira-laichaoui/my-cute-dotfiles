<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=24&duration=3000&pause=1000&color=CBA6F7&center=true&vCenter=true&width=650&lines=%E2%9C%A6+mira%27s+whimsical+terminal+%E2%9C%A6;%F0%9F%8D%A5+purple+stars+%26+pink+spirals+%F0%9F%8D%A5;%E2%8B%86%EF%BD%A1%EF%BE%9F%E2%98%81%EF%B8%8E%EF%BD%A1%E2%8B%86+catppuccin+%2B+starship+%2B+bunny+%E2%8B%86%EF%BD%A1%EF%BE%9F%E2%98%81%EF%B8%8E%EF%BD%A1%E2%8B%86)](https://git.io/typing-svg)

`‧₊˚✧` 🟣✦ `✧˚₊‧` ⚪⋆ `‧₊˚✧` 🩷🍥 `✧˚₊‧` 🟣✦ `✧˚₊‧` ⚪⋆ `‧₊˚✧` 🩷🍥 `✧˚₊‧`

![Purple Stars](https://img.shields.io/badge/%E2%9C%A6_PURPLE_STARS-cba6f7?style=for-the-badge&labelColor=1e1e2e)
![White Sparkles](https://img.shields.io/badge/%E2%9C%A7_WHITE_SPARKLES-f5e0dc?style=for-the-badge&labelColor=1e1e2e)
![Pink Spirals](https://img.shields.io/badge/%F0%9F%8D%A5_PINK_SPIRALS-ff79c6?style=for-the-badge&labelColor=1e1e2e)

> *"There was a phone call for you..."* `⋆｡ﾟ☁︎｡⋆｡ ﾟ☾ ﾟ｡⋆` 🐰☎️

</div>

---

## `🟣✦` 1. Install Packages (Ubuntu & Kali)
```bash
sudo apt update && sudo apt install -y cowsay fortune-mod lolcat fonts-jetbrains-mono fonts-firacode curl
curl -sS [https://starship.rs/install.sh](https://starship.rs/install.sh) | sh -s -- -y
```

`‧₊˚✧` 🩷🍥 `✧˚₊‧` 🟣✦ `✧˚₊‧` ⚪⋆ `‧₊˚✧` 🩷🍥 `✧˚₊‧` 🟣✦ `✧˚₊‧` ⚪⋆ `‧₊˚✧`

## `🩷🍥` 2. Apply Configs

### `⚪⋆` Option A: Ubuntu / Bash
```bash
mkdir -p ~/.config ~/.local/share/org.gnome.Ptyxis/palettes
cp .bashrc ~/.bashrc
cp starship.toml ~/.config/starship.toml
cp catppuccin-mocha.palette ~/.local/share/org.gnome.Ptyxis/palettes/
source ~/.bashrc
```

### `🟣✦` Option B: Kali Linux / Zsh
```bash
cp ~/.zshrc ~/.zshrc.bak
mkdir -p ~/.config
cp starship.toml ~/.config/starship.toml
echo 'eval "$(starship init zsh)"' >> ~/.zshrc
echo '/usr/games/fortune -s | /usr/games/cowsay -f bunny | /usr/games/lolcat' >> ~/.zshrc
source ~/.zshrc
```

`‧₊˚✧` 🟣✦ `✧˚₊‧` ⚪⋆ `‧₊˚✧` 🩷🍥 `✧˚₊‧` 🟣✦ `✧˚₊‧` ⚪⋆ `‧₊˚✧` 🩷🍥 `✧˚₊‧`

## `⚪⋆` 3. Terminal Appearance
- **Ubuntu (Ptyxis):** Open **Preferences**, select **Catppuccin Mocha**, and set font to **JetBrains Mono**.
- **Kali (QTerminal):** Open **File -> Preferences**, set font to **JetBrains Mono**, set background to `#1e1e2e`, and adjust transparency to ~15-20%.

<div align="center">

`‧₊˚✧` 🩷🍥 `✧˚₊‧` 🟣✦ `✧˚₊‧` ⚪⋆ `‧₊˚✧`

**made with 💖 by amira-laichaoui**

</div>
