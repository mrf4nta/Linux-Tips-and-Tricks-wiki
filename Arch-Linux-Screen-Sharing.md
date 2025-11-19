# 📺 Arch Linux Screen Sharing Guide

Complete beginner-friendly guide to screen sharing on Arch Linux, including Wayland screen sharing, X11 screen sharing, and application screen sharing.

---

## 📋 Table of Contents

1. [Wayland Screen Sharing](#wayland-screen-sharing)
2. [X11 Screen Sharing](#x11-screen-sharing)
3. [Application Sharing](#application-sharing)
4. [Troubleshooting](#troubleshooting)

---

## 🎨 Wayland Screen Sharing

### Install PipeWire

**Install PipeWire:**

```bash
# Install PipeWire
sudo pacman -S pipewire pipewire-pulse pipewire-alsa

# Install screen sharing
sudo pacman -S xdg-desktop-portal xdg-desktop-portal-gnome
```

### Configure Wayland

**Enable screen sharing:**

```bash
# Enable services
systemctl --user enable pipewire pipewire-pulse
systemctl --user start pipewire pipewire-pulse
```

---

## 🖼️ X11 Screen Sharing

### Install Tools

**Install sharing tools:**

```bash
# Install VNC
sudo pacman -S tigervnc

# Or use x11vnc
sudo pacman -S x11vnc
```

### X11VNC

**Setup x11vnc:**

```bash
# Start x11vnc
x11vnc -display :0 -auth guess

# With password
x11vnc -display :0 -auth guess -passwd password
```

---

## 📱 Application Sharing

### OBS Studio

**Install OBS:**

```bash
# Install OBS
sudo pacman -S obs-studio

# Stream or record
obs
```

### Zoom/Teams

**Install clients:**

```bash
# Zoom
yay -S zoom

# Teams
yay -S teams
```

---

## 🔧 Troubleshooting

### Screen Sharing Not Working

**Check permissions:**

```bash
# Check PipeWire
systemctl --user status pipewire
```

### Wayland Issues

**Check portal:**

```bash
# Check portal
systemctl --user status xdg-desktop-portal
```

---

## 📝 Summary

This guide covered Wayland, X11, and application screen sharing.

---

## 🔗 Next Steps

- **[Arch Linux Remote Desktop](Arch-Linux-Remote-Desktop)** - Remote access
- **[Arch Linux Audio Configuration](Arch-Linux-Audio-Configuration)** - Audio setup
- **ArchWiki Screen Sharing**: https://wiki.archlinux.org/title/Screen_sharing

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

