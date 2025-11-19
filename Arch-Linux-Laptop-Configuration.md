# 💻 Arch Linux Laptop Configuration Guide

Complete beginner-friendly guide to configuring Arch Linux on laptops, including battery optimization, power management, touchpad, function keys, and laptop-specific settings.

---

## 📋 Table of Contents

1. [Power Management](#power-management)
2. [Function Keys](#function-keys)
3. [Laptop Mode Tools](#laptop-mode-tools)
4. [Battery Monitoring](#battery-monitoring)
5. [Thermal Management](#thermal-management)

---

## 🔋 Power Management

### TLP

**Install TLP:**

```bash
# Install TLP
sudo pacman -S tlp tlp-rdw

# Enable
sudo systemctl enable tlp
sudo systemctl start tlp
```

### Power Profiles

**Use power profiles:**

```bash
# Install power-profiles-daemon
sudo pacman -S power-profiles-daemon

# Set profile
powerprofilesctl set balanced
powerprofilesctl set performance
powerprofilesctl set power-saver
```

---

## ⌨️ Function Keys

### Function Key Configuration

**Configure function keys:**

```bash
# Check function keys
xev | grep -A 2 --line-buffered '^KeyRelease' | sed -n '/keycode /p'

# Map keys
xmodmap -e "keycode 232 = XF86MonBrightnessDown"
```

### Backlight Control

**Control backlight:**

```bash
# Install light
sudo pacman -S light

# Increase brightness
light -A 10

# Decrease
light -U 10
```

---

## 🛠️ Laptop Mode Tools

### Install LMT

**Install tools:**

```bash
# Install laptop-mode-tools
sudo pacman -S laptop-mode-tools

# Enable
sudo systemctl enable laptop-mode
sudo systemctl start laptop-mode
```

---

## 📊 Battery Monitoring

### Battery Tools

**Monitor battery:**

```bash
# Install tools
sudo pacman -S acpi upower

# Check battery
acpi -V
upower -i /org/freedesktop/UPower/devices/battery_BAT0
```

---

## 🌡️ Thermal Management

### Thermal Configuration

**Configure thermal:**

```bash
# Install thermald
sudo pacman -S thermald

# Enable
sudo systemctl enable thermald
sudo systemctl start thermald
```

### Temperature Monitoring

**Monitor temperature:**

```bash
# Install sensors
sudo pacman -S lm_sensors

# Detect sensors
sudo sensors-detect

# View sensors
sensors
```

---

## 📝 Summary

This guide covered laptop power management, function keys, battery monitoring, and thermal management.

---

## 🔗 Next Steps

- **[Arch Linux Power Management](Arch-Linux-Power-Management)** - Power management
- **[Arch Linux Touchpad Configuration](Arch-Linux-Touchpad-Configuration)** - Touchpad setup
- **ArchWiki Laptop**: https://wiki.archlinux.org/title/Laptop

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

