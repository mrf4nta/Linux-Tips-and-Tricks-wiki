# 🐚 Linux zsh Guide

Complete beginner-friendly guide to zsh shell on Linux, covering Arch Linux, CachyOS, and other distributions including installation, Oh My Zsh, and shell customization.

---

## 📋 Table of Contents

1. [zsh Installation](#zsh-installation)
2. [zsh Configuration](#zsh-configuration)
3. [Oh My Zsh](#oh-my-zsh)
4. [zsh Plugins](#zsh-plugins)
5. [Troubleshooting](#troubleshooting)

---

## 📦 zsh Installation

### Install zsh

**Arch/CachyOS:**

```bash
# Install zsh
sudo pacman -S zsh

# Install zsh-completions
sudo pacman -S zsh-completions
```

**Debian/Ubuntu:**

```bash
sudo apt install zsh
```

**Fedora:**

```bash
sudo dnf install zsh
```

### Set as Default

**Change shell:**

```bash
# Check current shell
echo $SHELL

# Change to zsh
chsh -s /bin/zsh

# Log out and back in
```

---

## ⚙️ zsh Configuration

### Configuration File

**Edit config:**

```bash
# Create config
vim ~/.zshrc
```

### Basic Settings

**Common settings:**

```bash
# Enable completion
autoload -U compinit
compinit

# History settings
HISTFILE=~/.zsh_history
HISTSIZE=10000
SAVEHIST=10000

# Enable colors
autoload -U colors && colors
```

---

## 🎨 Oh My Zsh

### Install Oh My Zsh

**Installation:**

```bash
# Install Oh My Zsh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

### Oh My Zsh Themes

**Change theme:**

```bash
# Edit .zshrc
vim ~/.zshrc

# Change theme
ZSH_THEME="robbyrussell"
```

---

## 🔌 zsh Plugins

### Enable Plugins

**Add plugins:**

```bash
# Edit .zshrc
plugins=(
  git
  docker
  python
  node
)
```

### Popular Plugins

**Install plugins:**

```bash
# zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions

# zsh-syntax-highlighting
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```

---

## 🔧 Troubleshooting

### zsh Not Working

**Check installation:**

```bash
# Check zsh
which zsh
zsh --version

# Install if missing
sudo pacman -S zsh
```

---

## 📝 Summary

This guide covered zsh installation, configuration, and Oh My Zsh setup for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Shell Configuration](Linux-Shell-Configuration)** - Shell setup
- **[Bash Scripting Guide](Linux-Bash-Scripting-Guide)** - Scripting
- **zsh**: https://www.zsh.org/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

