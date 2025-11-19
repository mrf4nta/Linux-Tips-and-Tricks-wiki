# 📁 Linux File Managers Guide

Complete beginner-friendly guide to file managers on Linux, covering Arch Linux, CachyOS, and other distributions including Nautilus, Dolphin, Thunar, ranger, and file manager configuration.

---

## 📋 Table of Contents

1. [GUI File Managers](#gui-file-managers)
2. [Terminal File Managers](#terminal-file-managers)
3. [File Manager Configuration](#file-manager-configuration)
4. [Troubleshooting](#troubleshooting)

---

## 🖥️ GUI File Managers

### Nautilus (GNOME)

**Install Nautilus:**

```bash
# Arch/CachyOS
sudo pacman -S nautilus

# Launch
nautilus
```

### Dolphin (KDE)

**Install Dolphin:**

```bash
# Arch/CachyOS
sudo pacman -S dolphin

# Launch
dolphin
```

### Thunar (XFCE)

**Install Thunar:**

```bash
# Arch/CachyOS
sudo pacman -S thunar

# Launch
thunar
```

### PCManFM

**Install PCManFM:**

```bash
# Arch/CachyOS
sudo pacman -S pcmanfm

# Launch
pcmanfm
```

---

## ⌨️ Terminal File Managers

### ranger

**Install ranger:**

```bash
# Arch/CachyOS
sudo pacman -S ranger

# Launch
ranger
```

### nnn

**Install nnn:**

```bash
# Arch/CachyOS
sudo pacman -S nnn

# Launch
nnn
```

### vifm

**Install vifm:**

```bash
# Arch/CachyOS
sudo pacman -S vifm

# Launch
vifm
```

---

## ⚙️ File Manager Configuration

### Nautilus

**Configure:**

```bash
# Edit preferences
# Edit > Preferences

# Or use gsettings
gsettings set org.gnome.nautilus.preferences default-folder-viewer 'list-view'
```

### Dolphin

**Configure:**

```bash
# Edit preferences
# Settings > Configure Dolphin
```

---

## 🔧 Troubleshooting

### File Manager Not Working

**Check installation:**

```bash
# Check packages
pacman -Q | grep nautilus

# Reinstall
sudo pacman -S nautilus
```

---

## 📝 Summary

This guide covered file managers for Arch Linux, CachyOS, and other distributions, including GUI and terminal file managers.

---

## 🔗 Next Steps

- **[Desktop Environments](Linux-Desktop-Environments)** - Desktop setup
- **[Text Editors](Linux-Text-Editors)** - Text editors
- **ArchWiki File Managers**: https://wiki.archlinux.org/title/List_of_applications/Utilities#File_managers

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

