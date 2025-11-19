# ⌨️ Arch Linux Input Devices Guide

Complete beginner-friendly guide to input devices on Arch Linux, including keyboard configuration, mouse setup, and input device troubleshooting.

---

## 📋 Table of Contents

1. [Keyboard Configuration](#keyboard-configuration)
2. [Mouse Configuration](#mouse-configuration)
3. [Input Device Tools](#input-device-tools)
4. [Troubleshooting](#troubleshooting)

---

## ⌨️ Keyboard Configuration

### Set Keyboard Layout

**Configure layout:**

```bash
# Using localectl
sudo localectl set-keymap us

# List layouts
localectl list-keymaps
```

### X11 Keyboard

**Configure X11:**

```bash
# Edit config
sudo vim /etc/X11/xorg.conf.d/00-keyboard.conf
```

**Example:**

```
Section "InputClass"
    Identifier "keyboard"
    MatchIsKeyboard "yes"
    Option "XkbLayout" "us"
    Option "XkbVariant" "dvorak"
EndSection
```

### Keyboard Shortcuts

**Configure shortcuts:**

```bash
# GNOME
gsettings set org.gnome.settings-daemon.plugins.media-keys custom-keybindings "['/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/']"
```

---

## 🖱️ Mouse Configuration

### Mouse Settings

**Configure mouse:**

```bash
# X11 config
sudo vim /etc/X11/xorg.conf.d/50-mouse.conf
```

**Example:**

```
Section "InputClass"
    Identifier "mouse"
    MatchIsPointer "yes"
    Option "AccelerationProfile" "-1"
    Option "AccelerationScheme" "none"
EndSection
```

### Mouse Sensitivity

**Adjust sensitivity:**

```bash
# Using xinput
xinput list

# Set sensitivity
xinput set-prop "Mouse" "libinput Accel Speed" 0.5
```

---

## 🛠️ Input Device Tools

### xev

**Test input:**

```bash
# Install xev
sudo pacman -S xorg-xev

# Test keyboard
xev -event keyboard

# Test mouse
xev -event mouse
```

### xinput

**Manage input:**

```bash
# List devices
xinput list

# List properties
xinput list-props "Device Name"

# Set property
xinput set-prop "Device Name" "Property" value
```

---

## 🔧 Troubleshooting

### Keyboard Not Working

**Check keyboard:**

```bash
# Check if detected
lsusb | grep -i keyboard

# Check Xorg logs
cat /var/log/Xorg.0.log | grep -i keyboard
```

### Mouse Not Working

**Check mouse:**

```bash
# Check if detected
lsusb | grep -i mouse

# Check Xorg logs
cat /var/log/Xorg.0.log | grep -i mouse
```

---

## 📝 Summary

This guide covered keyboard, mouse configuration, input tools, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Locale and Language](Arch-Linux-Locale-and-Language)** - Locale setup
- **[Arch Linux Touchpad Configuration](Arch-Linux-Touchpad-Configuration)** - Touchpad
- **ArchWiki Input Devices**: https://wiki.archlinux.org/title/Keyboard_input

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

