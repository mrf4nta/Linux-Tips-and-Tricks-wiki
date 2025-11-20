# 🪟 Arch Linux XFCE Guide

Complete beginner-friendly guide to XFCE on Arch Linux, including installation, configuration, customization, and XFCE-specific features.

---

## 📋 Table of Contents

1. [Installing XFCE](#installing-xfce)
2. [XFCE Configuration](#xfce-configuration)
3. [XFCE Customization](#xfce-customization)
4. [XFCE Applications](#xfce-applications)
5. [Troubleshooting](#troubleshooting)

---

## 📦 Installing XFCE

### Install XFCE

**Install XFCE:**

```bash
# Full XFCE
sudo pacman -S xfce4 xfce4-goodies

# Minimal
sudo pacman -S xfce4
```

### Enable XFCE

**Start XFCE:**

```bash
# Install LightDM
sudo pacman -S lightdm lightdm-gtk-greeter

# Enable and start LightDM (recommended method)
sudo systemctl enable --now lightdm

# Alternative method (for learning):
# sudo systemctl enable lightdm
# sudo systemctl start lightdm
```

---

## ⚙️ XFCE Configuration

### XFCE Settings

**Configure XFCE:**

```bash
# Open Settings
xfce4-settings-manager

# Or from menu
# Settings
```

### Panel Configuration

**Configure panel:**

```bash
# Right-click panel > Panel > Panel Preferences
# Or
xfce4-panel --preferences
```

---

## 🎨 XFCE Customization

### Themes

**Install themes:**

```bash
# Install themes
sudo pacman -S arc-gtk-theme
yay -S materia-gtk-theme
```

### Icons

**Install icons:**

```bash
# Install icon themes
sudo pacman -S papirus-icon-theme
```

---

## 📱 XFCE Applications

### XFCE Apps

**Install applications:**

```bash
# Core apps (included)
# Thunar, Mousepad, etc.

# Additional apps
sudo pacman -S thunar ristretto xfce4-terminal
```

---

## 🔧 Troubleshooting

### Panel Issues

**Reset panel:**

```bash
# Remove panel config
rm -rf ~/.config/xfce4/panel

# Restart panel
xfce4-panel --restart
```

---

## 📝 Summary

This guide covered XFCE installation, configuration, customization, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Desktop Environments](Arch-Linux-Desktop-Environments)** - Desktop environments
- **[Arch Linux Fonts and Themes](Arch-Linux-Fonts-and-Themes)** - Themes
- **ArchWiki XFCE**: https://wiki.archlinux.org/title/Xfce

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

