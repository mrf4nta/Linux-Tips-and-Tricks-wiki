# 💬 Linux Discord Guide

Complete beginner-friendly guide to Discord on Linux, covering Arch Linux, CachyOS, and other distributions including installation, configuration, and troubleshooting.

---

## 📋 Table of Contents

1. [Discord Installation](#discord-installation)
2. [Discord Configuration](#discord-configuration)
3. [Audio/Video Setup](#audiovideo-setup)
4. [Screen Sharing](#screen-sharing)
5. [Troubleshooting](#troubleshooting)

---

## 📦 Discord Installation

### Install Discord

**Arch/CachyOS:**

```bash
# Install Discord
sudo pacman -S discord

# Or from AUR (latest)
yay -S discord
```

**Debian/Ubuntu:**

```bash
# Download from discord.com
# Or use snap
sudo snap install discord
```

**Fedora:**

```bash
# Download from discord.com
# Or use flatpak
flatpak install com.discordapp.Discord
```

### Launch Discord

**Start Discord:**

```bash
# Launch Discord
discord

# Or from application menu
```

---

## ⚙️ Discord Configuration

### Account Setup

**First launch:**

1. **Login** or **Register**
2. **Verify email** (if required)
3. **Complete** setup

### Discord Settings

**Configure Discord:**

1. **User Settings** (gear icon)
2. **Appearance** - Theme, font size
3. **Voice & Video** - Audio/video settings
4. **Keybinds** - Custom shortcuts

---

## 🎤 Audio/Video Setup

### Audio Settings

**Configure audio:**

1. **Settings** → **Voice & Video**
2. **Input Device**: Select microphone
3. **Output Device**: Select speakers/headphones
4. **Test** audio

### Video Settings

**Configure video:**

1. **Settings** → **Voice & Video**
2. **Camera**: Select webcam
3. **Test** video

---

## 📺 Screen Sharing

### Share Screen

**On X11:**

```bash
# Usually works automatically
# Click "Share Screen" in call
```

**On Wayland:**

```bash
# May need xdg-desktop-portal
sudo pacman -S xdg-desktop-portal xdg-desktop-portal-gnome
```

---

## 🔧 Troubleshooting

### Audio Not Working

**Check PulseAudio:**

```bash
# Restart PulseAudio
pulseaudio -k
pulseaudio --start

# Check devices
pactl list sources
pactl list sinks
```

### Screen Share Not Working

**Wayland issues:**

```bash
# Install portal
sudo pacman -S xdg-desktop-portal-wlr  # For Sway
# Or
sudo pacman -S xdg-desktop-portal-gnome  # For GNOME
```

---

## 📝 Summary

This guide covered Discord installation, configuration, and troubleshooting for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Audio Configuration](Linux-Audio-Configuration)** - Audio setup
- **[Screen Sharing](Linux-Screen-Sharing)** - Screen sharing
- **Discord**: https://discord.com/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

