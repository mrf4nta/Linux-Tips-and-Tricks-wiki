# ✍️ Linux Text Editors Guide

Complete beginner-friendly guide to text editors on Linux, covering Arch Linux, CachyOS, and other distributions including Vim, Neovim, Emacs, VS Code, and text editor configuration.

---

## 📋 Table of Contents

1. [Terminal Editors](#terminal-editors)
2. [GUI Editors](#gui-editors)
3. [Editor Configuration](#editor-configuration)
4. [Troubleshooting](#troubleshooting)

---

## ⌨️ Terminal Editors

### Vim

**Install Vim:**

```bash
# Arch/CachyOS
sudo pacman -S vim

# Launch
vim file.txt
```

### Neovim

**Install Neovim:**

```bash
# Arch/CachyOS
sudo pacman -S neovim

# Launch
nvim file.txt
```

### Emacs

**Install Emacs:**

```bash
# Arch/CachyOS
sudo pacman -S emacs

# Launch
emacs file.txt
```

### nano

**Install nano:**

```bash
# Arch/CachyOS
sudo pacman -S nano

# Launch
nano file.txt
```

---

## 🖥️ GUI Editors

### Visual Studio Code

**Install VS Code:**

```bash
# Arch/CachyOS
yay -S visual-studio-code-bin

# Launch
code
```

### Sublime Text

**Install Sublime:**

```bash
# Arch/CachyOS
yay -S sublime-text-4

# Launch
subl
```

### Atom

**Install Atom:**

```bash
# Arch/CachyOS
yay -S atom

# Launch
atom
```

---

## ⚙️ Editor Configuration

### Vim Configuration

**Configure Vim:**

```bash
# Edit vimrc
vim ~/.vimrc
```

### Neovim Configuration

**Configure Neovim:**

```bash
# Edit config
vim ~/.config/nvim/init.vim
```

---

## 🔧 Troubleshooting

### Editor Not Working

**Check installation:**

```bash
# Check packages
pacman -Q | grep vim

# Reinstall
sudo pacman -S vim
```

---

## 📝 Summary

This guide covered text editors for Arch Linux, CachyOS, and other distributions, including terminal and GUI editors.

---

## 🔗 Next Steps

- **[Development Environment](Linux-Development-Environment)** - Development setup
- **[Terminal Emulators](Linux-Terminal-Emulators)** - Terminal setup
- **ArchWiki Text Editors**: https://wiki.archlinux.org/title/List_of_applications/Text_editors

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

