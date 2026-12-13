# Purple & Pink Ubuntu Terminal Setup

Custom pastel terminal aesthetic using **Catppuccin Mocha**, **Starship (Pastel Powerline)**, and **rainbow cowsay greetings**.

## Quick Setup (Ubuntu)
1. **Install packages:**
   ```bash
   sudo apt update && sudo apt install -y cowsay fortune-mod lolcat fonts-jetbrains-mono fonts-firacode curl
   curl -sS [https://starship.rs/install.sh](https://starship.rs/install.sh) | sh -s -- -y
   ```
2. **Apply configs:**
   ```bash
   mkdir -p ~/.config ~/.local/share/org.gnome.Ptyxis/palettes
   cp .bashrc ~/.bashrc
   cp starship.toml ~/.config/starship.toml
   cp catppuccin-mocha.palette ~/.local/share/org.gnome.Ptyxis/palettes/
   source ~/.bashrc
   ```
3. **Select Theme:** Open terminal **Preferences**, pick **Catppuccin Mocha**, and set your font to **JetBrains Mono**.
