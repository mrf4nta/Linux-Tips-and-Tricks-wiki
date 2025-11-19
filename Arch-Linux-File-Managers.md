# 📁 Arch Linux File Managers Guide

Complete beginner-friendly guide to file managers on Arch Linux, including Nautilus, Dolphin, Thunar, ranger, and file manager configuration.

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
# Install Nautilus
sudo pacman -S nautilus

# Launch
nautilus
```

### Dolphin (KDE)

**Install Dolphin:**

```bash
# Install Dolphin
sudo pacman -S dolphin

# Launch
dolphin
```

### Thunar (XFCE)

**Install Thunar:**

```bash
# Install Thunar
sudo pacman -S thunar

# Launch
thunar
```

### PCManFM

**Install PCManFM:**

```bash
# Install PCManFM
sudo pacman -S pcmanfm

# Launch
pcmanfm
```

---

## ⌨️ Terminal File Managers

### ranger

**Install ranger:**

```bash
# Install ranger
sudo pacman -S ranger

# Launch
ranger
```

### vifm

**Install vifm:**

```bash
# Install vifm
sudo pacman -S vifm

# Launch
vifm
```

### lf

**Install lf:**

```bash
# Install lf
sudo pacman -S lf

# Launch
lf
```

### nnn

**Install nnn:**

```bash
# Install nnn
sudo pacman -S nnn

# Launch
nnn
```

---

## ⚙️ File Manager Configuration

### Nautilus Configuration

**Configure Nautilus:**

```bash
# Edit preferences
# Edit > Preferences

# Or via dconf
dconf-editor
```

### Dolphin Configuration

**Configure Dolphin:**

```bash
# Settings > Configure Dolphin
```

### ranger Configuration

**Configure ranger:**

```bash
# Create config
mkdir -p ~/.config/ranger
cp /etc/ranger/rc.conf ~/.config/ranger/rc.conf

# Edit config
vim ~/.config/ranger/rc.conf
```

---

## 🔧 Troubleshooting

### File Manager Not Opening

**Check permissions:**

```bash
# Check permissions
ls -la ~/.config/

# Fix permissions
chmod 755 ~/.config/
```

### Mount Issues

**Check mounts:**

```bash
# List mounts
lsblk

# Check fstab
cat /etc/fstab
```

---

## 📝 Summary

This guide covered GUI and terminal file managers, configuration, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Desktop Environments](Arch-Linux-Desktop-Environments)** - Desktop setup
- **[Arch Linux System Configuration](Arch-Linux-System-Configuration)** - System setup
- **ArchWiki File Managers**: https://wiki.archlinux.org/title/List_of_applications/Utilities#File_managers

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

