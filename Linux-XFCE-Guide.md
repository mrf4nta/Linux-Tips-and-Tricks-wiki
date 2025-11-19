# 🪟 Linux XFCE Guide

Complete beginner-friendly guide to XFCE on Linux, covering Arch Linux, CachyOS, and other distributions including installation, configuration, customization, and XFCE-specific features.

---

## 📋 Table of Contents

1. [Understanding XFCE](#understanding-xfce)
2. [Installing XFCE](#installing-xfce)
3. [XFCE Configuration](#xfce-configuration)
4. [XFCE Customization](#xfce-customization)
5. [CachyOS XFCE Settings](#cachyos-xfce-settings)
6. [XFCE Applications](#xfce-applications)
7. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding XFCE

### What is XFCE?

**XFCE** is a lightweight, traditional desktop environment.

**Key features:**
- **Lightweight**: Low resource usage
- **Fast**: Fast and responsive
- **Traditional**: Classic desktop layout
- **Customizable**: Highly customizable

**Why choose XFCE:**
- **Performance**: Fast on older hardware
- **Lightweight**: Low resource usage
- **Familiar**: Traditional desktop
- **Stable**: Reliable and stable

---

## 📦 Installing XFCE

### Install XFCE

**Arch/CachyOS:**

```bash
# Full XFCE
sudo pacman -S xfce4 xfce4-goodies

# Minimal
sudo pacman -S xfce4
```

**Debian/Ubuntu:**

```bash
sudo apt install xfce4
```

**Fedora:**

```bash
sudo dnf install @xfce-desktop
```

### Enable XFCE

**Start XFCE:**

```bash
# Install LightDM
sudo pacman -S lightdm lightdm-gtk-greeter

# Enable LightDM
sudo systemctl enable --now lightdm.service
```

### Starting XFCE

**Select at login:**

1. At login screen
2. Select "XFCE Session"
3. Log in

**Note**: XFCE uses X11 (no Wayland support yet)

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

## 🎯 CachyOS XFCE Settings

### CachyOS Settings Package

**Install with CachyOS settings:**

```bash
sudo pacman -S xfce4 cachyos-xfce-settings
```

**What this does:**
- Installs XFCE
- Installs CachyOS XFCE settings
- Pre-configured for CachyOS
- Better out-of-box experience

**Note**: Check if `cachyos-xfce-settings` package exists.

---

## 📱 XFCE Applications

### XFCE Apps

**Install applications:**

```bash
# Install goodies
sudo pacman -S xfce4-goodies

# Individual apps
sudo pacman -S thunar mousepad ristretto
```

---

## 🔧 Troubleshooting

### XFCE Not Starting

**Check logs:**

```bash
# Check LightDM logs
journalctl -u lightdm

# Check XFCE logs
cat ~/.xsession-errors
```

### Performance Issues

**Disable compositor:**

```bash
# Settings > Window Manager Tweaks > Compositor
# Disable compositor
```

---

## 📝 Summary

This guide covered XFCE for Arch Linux, CachyOS, and other distributions, including installation, configuration, customization, and CachyOS-specific settings.

---

## 🔗 Next Steps

- **[Desktop Environments](Linux-Desktop-Environments)** - Desktop setup
- **[Display Server Configuration](Linux-Display-Server-Configuration)** - X11 vs Wayland
- **[Fonts and Themes](Linux-Fonts-and-Themes)** - Customization
- **ArchWiki XFCE**: https://wiki.archlinux.org/title/Xfce

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. CachyOS-specific XFCE settings are highlighted where applicable.*

