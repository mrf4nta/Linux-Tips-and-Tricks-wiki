# 💎 Arch Linux KDE Plasma Guide

Complete beginner-friendly guide to KDE Plasma on Arch Linux, including installation, configuration, customization, and KDE-specific features.

---

## 📋 Table of Contents

1. [Installing KDE Plasma](#installing-kde-plasma)
2. [KDE Configuration](#kde-configuration)
3. [KDE Customization](#kde-customization)
4. [KDE Applications](#kde-applications)
5. [Troubleshooting](#troubleshooting)

---

## 📦 Installing KDE Plasma

### Install KDE

**Install Plasma:**

```bash
# Full KDE
sudo pacman -S plasma kde-applications

# Minimal
sudo pacman -S plasma-meta
```

### Enable KDE

**Start KDE:**

```bash
# Install SDDM
sudo pacman -S sddm

# Enable and start SDDM (recommended method)
sudo systemctl enable --now sddm

# Alternative method (for learning):
# sudo systemctl enable sddm
# sudo systemctl start sddm
```

---

## ⚙️ KDE Configuration

### System Settings

**Configure KDE:**

```bash
# Open Settings
systemsettings5

# Or from menu
# System Settings
```

### Plasma Configuration

**Configure Plasma:**

```bash
# Edit config
vim ~/.config/plasma-org.kde.plasma.desktop-appletsrc
```

---

## 🎨 KDE Customization

### Themes

**Install themes:**

```bash
# Install themes
yay -S sweet-kde-theme-git
yay -S materia-kde
```

### Icons

**Install icons:**

```bash
# Install icon themes
sudo pacman -S papirus-icon-theme
yay -S tela-icon-theme
```

### Widgets

**Install widgets:**

```bash
# Browse widgets
# Right-click desktop > Add Widgets
# Get more: https://store.kde.org/
```

---

## 📱 KDE Applications

### KDE Apps

**Install applications:**

```bash
# Core apps (included)
# Dolphin, Konsole, Kate, etc.

# Additional apps
sudo pacman -S kate konsole dolphin ark
```

---

## 🔧 Troubleshooting

### Plasma Crashes

**Restart Plasma:**

```bash
# Restart Plasma
killall plasmashell
kstart plasmashell
```

### Performance Issues

**Optimize:**

```bash
# Disable effects
# System Settings > Desktop Effects
# Disable animations
```

---

## 📝 Summary

This guide covered KDE Plasma installation, configuration, customization, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Desktop Environments](Arch-Linux-Desktop-Environments)** - Desktop environments
- **[Arch Linux Fonts and Themes](Arch-Linux-Fonts-and-Themes)** - Themes
- **ArchWiki KDE**: https://wiki.archlinux.org/title/KDE

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

