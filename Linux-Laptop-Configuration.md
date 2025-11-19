# 💻 Linux Laptop Configuration Guide

Complete beginner-friendly guide to configuring Linux on laptops, covering Arch Linux, CachyOS, and other distributions including battery optimization, power management, touchpad, function keys, and laptop-specific settings.

---

## 📋 Table of Contents

1. [Understanding Laptop Configuration](#understanding-laptop-configuration)
2. [Battery Optimization](#battery-optimization)
3. [Power Management](#power-management)
4. [Function Keys](#function-keys)
5. [Touchpad Configuration](#touchpad-configuration)
6. [Thermal Management](#thermal-management)
7. [Laptop-Specific Hardware](#laptop-specific-hardware)
8. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding Laptop Configuration

### Laptop-Specific Needs

**Laptops have unique requirements:**
- **Battery life**: Maximize battery runtime
- **Power management**: Balance performance and power
- **Touchpad**: Configure touchpad settings
- **Function keys**: Media keys, brightness, etc.
- **Thermal management**: Prevent overheating

**Why configure:**
- **Battery life**: Extend usage time
- **Performance**: Balance performance and battery
- **Comfort**: Better user experience
- **Hardware**: Enable laptop-specific features

---

## 🔋 Battery Optimization

### Check Battery Status

**Check battery:**

```bash
# Using upower
upower -i /org/freedesktop/UPower/devices/battery_BAT0

# Simple battery level
cat /sys/class/power_supply/BAT0/capacity
```

### TLP Power Management

**Install TLP:**

```bash
# Arch/CachyOS
sudo pacman -S tlp tlp-rdw

# Debian/Ubuntu
sudo apt install tlp tlp-rdw

# Fedora
sudo dnf install tlp tlp-rdw
```

**Enable TLP:**

```bash
sudo systemctl enable --now tlp.service
```

**What TLP does:**
- Automatically optimizes power settings
- CPU frequency scaling
- GPU power management
- Wi-Fi/Bluetooth power
- USB autosuspend

### TLP Configuration

**Configure TLP:**

```bash
# Edit config
sudo vim /etc/tlp.conf
```

**Common settings:**

```
# CPU scaling
CPU_SCALING_GOVERNOR_ON_AC=performance
CPU_SCALING_GOVERNOR_ON_BAT=powersave

# GPU power
RADEON_POWER_PROFILE_ON_AC=high
RADEON_POWER_PROFILE_ON_BAT=low

# Wi-Fi power
WIFI_PWR_ON_AC=off
WIFI_PWR_ON_BAT=on
```

---

## ⚡ Power Management

### Power Profiles

**Install power-profiles-daemon:**

```bash
# Arch/CachyOS
sudo pacman -S power-profiles-daemon

# Debian/Ubuntu
sudo apt install power-profiles-daemon

# Fedora
sudo dnf install power-profiles-daemon
```

**Use profiles:**

```bash
# Set profile
powerprofilesctl set balanced
powerprofilesctl set performance
powerprofilesctl set power-saver
```

### CPU Frequency Scaling

**Install cpupower:**

```bash
# Arch/CachyOS
sudo pacman -S cpupower

# Set governor
sudo cpupower frequency-set -g powersave  # For battery
sudo cpupower frequency-set -g performance  # For AC
```

---

## ⌨️ Function Keys

### Function Key Configuration

**Check function keys:**

```bash
# Check function keys
xev | grep -A 2 --line-buffered '^KeyRelease' | sed -n '/keycode /p'
```

### Backlight Control

**Control brightness:**

```bash
# Install light
sudo pacman -S light

# Increase brightness
light -A 10

# Decrease brightness
light -U 10

# Set brightness
light -S 50  # 50% brightness
```

**Or use xbacklight:**

```bash
# Install xbacklight
sudo pacman -S xorg-xbacklight

# Increase
xbacklight -inc 10

# Decrease
xbacklight -dec 10
```

### Volume Keys

**Volume control usually works automatically** with desktop environments.

**Manual control:**

```bash
# Using pactl
pactl set-sink-volume @DEFAULT_SINK@ +10%
pactl set-sink-volume @DEFAULT_SINK@ -10%
pactl set-sink-mute @DEFAULT_SINK@ toggle
```

---

## 🖱️ Touchpad Configuration

**See [Touchpad Configuration](Linux-Touchpad-Configuration)** for detailed guide.

**Quick setup:**

```bash
# Check touchpad
xinput list | grep -i touchpad

# Configure
xinput set-prop "Touchpad Name" "libinput Tapping Enabled" 1
```

---

## 🌡️ Thermal Management

### Install thermald

**Install thermald:**

```bash
# Arch/CachyOS
sudo pacman -S thermald

# Debian/Ubuntu
sudo apt install thermald

# Fedora
sudo dnf install thermald
```

**Enable:**

```bash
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

## 💻 Laptop-Specific Hardware

### Webcam

**Check webcam:**

```bash
# List video devices
ls -l /dev/video*

# Test
ffmpeg -f v4l2 -i /dev/video0 -frames:v 1 test.jpg
```

### Keyboard Backlight

**Control keyboard backlight:**

```bash
# Check if available
ls /sys/class/leds/

# Set brightness
echo 50 | sudo tee /sys/class/leds/input*::kbd_backlight/brightness
```

---

## 🔧 Troubleshooting

### Battery Not Detected

**Check battery:**

```bash
# Check if detected
ls /sys/class/power_supply/

# Check kernel messages
dmesg | grep -i battery
```

### Function Keys Not Working

**Check drivers:**

```bash
# Check loaded modules
lsmod | grep -i acpi

# Check ACPI events
acpi_listen
```

---

## 📝 Summary

This guide covered laptop configuration for Arch Linux, CachyOS, and other distributions, including battery optimization, power management, function keys, and laptop-specific hardware.

---

## 🔗 Next Steps

- **[Power Management](Linux-Power-Management)** - Power management
- **[Touchpad Configuration](Linux-Touchpad-Configuration)** - Touchpad setup
- **[Hardware Detection](Linux-Hardware-Detection)** - Hardware setup
- **ArchWiki Laptop**: https://wiki.archlinux.org/title/Laptop

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

