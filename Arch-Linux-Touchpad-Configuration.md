# 👆 Arch Linux Touchpad Configuration Guide

Complete beginner-friendly guide to configuring touchpads on Arch Linux, including gestures, sensitivity, multi-touch settings, and troubleshooting.

---

## 📋 Table of Contents

1. [Touchpad Detection](#touchpad-detection)
2. [libinput Configuration](#libinput-configuration)
3. [Synaptics Configuration](#synaptics-configuration)
4. [Gestures](#gestures)
5. [Troubleshooting](#troubleshooting)

---

## 🔍 Touchpad Detection

### Identify Touchpad

**Check touchpad:**

```bash
# List input devices
xinput list

# Or
libinput list-devices

# Check if touchpad detected
cat /proc/bus/input/devices | grep -i touchpad
```

---

## ⚙️ libinput Configuration

### Install libinput

**libinput is default:**

```bash
# Usually installed
# Check
pacman -Q libinput
```

### Configure libinput

**Create config:**

```bash
# Create config directory
mkdir -p ~/.config/libinput

# Create config file
vim ~/.config/libinput/local-overrides.quirks
```

**Or use xorg config:**

```bash
sudo vim /etc/X11/xorg.conf.d/30-touchpad.conf
```

**Example config:**

```
Section "InputClass"
    Identifier "touchpad"
    Driver "libinput"
    MatchIsTouchpad "on"
    Option "Tapping" "on"
    Option "TappingDrag" "on"
    Option "NaturalScrolling" "true"
    Option "AccelSpeed" "0.5"
EndSection
```

---

## 🖱️ Synaptics Configuration

### Install Synaptics

**For older touchpads:**

```bash
# Install Synaptics
sudo pacman -S xf86-input-synaptics

# Remove libinput
sudo pacman -R xf86-input-libinput
```

### Configure Synaptics

**Create config:**

```bash
sudo vim /etc/X11/xorg.conf.d/70-synaptics.conf
```

**Example:**

```
Section "InputClass"
    Identifier "touchpad"
    Driver "synaptics"
    MatchIsTouchpad "on"
    Option "TapButton1" "1"
    Option "TapButton2" "2"
    Option "TapButton3" "3"
    Option "VertEdgeScroll" "on"
    Option "HorizEdgeScroll" "on"
EndSection
```

---

## 👆 Gestures

### libinput-gestures

**Install gestures:**

```bash
# Install libinput-gestures
yay -S libinput-gestures

# Add user to input group
sudo gpasswd -a $USER input

# Configure
libinput-gestures-setup autostart
libinput-gestures-setup start
```

**Edit config:**

```bash
vim ~/.config/libinput-gestures.conf
```

**Example gestures:**

```
gesture swipe up 3 xdotool key super
gesture swipe down 3 xdotool key super
gesture swipe left 4 xdotool key alt+Right
gesture swipe right 4 xdotool key alt+Left
```

### fusuma (Alternative)

**Install fusuma:**

```bash
# Install fusuma
yay -S fusuma

# Configure
mkdir -p ~/.config/fusuma
vim ~/.config/fusuma/config.yml
```

---

## 🔧 Troubleshooting

### Touchpad Not Working

**Check drivers:**

```bash
# Check loaded modules
lsmod | grep -i touchpad

# Check Xorg logs
cat /var/log/Xorg.0.log | grep -i touchpad
```

### Disable Touchpad

**Temporarily disable:**

```bash
# Using xinput
xinput disable "Touchpad"

# Enable
xinput enable "Touchpad"
```

### Sensitivity Issues

**Adjust sensitivity:**

```bash
# Using xinput
xinput set-prop "Touchpad" "libinput Accel Speed" 0.5

# Or edit config file
```

---

## 📝 Summary

This guide covered touchpad configuration, libinput, Synaptics, gestures, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Hardware Configuration](Arch-Linux-Hardware-Configuration)** - More hardware
- **[Arch Linux Laptop Configuration](Arch-Linux-Laptop-Configuration)** - Laptop setup
- **ArchWiki Touchpad**: https://wiki.archlinux.org/title/Touchpad_Synaptics

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

