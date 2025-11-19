# 🖥️ Arch Linux Remote Desktop Guide

Complete beginner-friendly guide to remote desktop on Arch Linux, including VNC, RDP, SSH X11 forwarding, and remote access setup.

---

## 📋 Table of Contents

1. [VNC Setup](#vnc-setup)
2. [RDP Setup](#rdp-setup)
3. [SSH X11 Forwarding](#ssh-x11-forwarding)
4. [NoMachine](#nomachine)
5. [Troubleshooting](#troubleshooting)

---

## 🖼️ VNC Setup

### Install VNC

**Install VNC server:**

```bash
# TigerVNC
sudo pacman -S tigervnc

# Or TightVNC
sudo pacman -S tightvnc
```

### Configure VNC

**Setup VNC:**

```bash
# Create VNC password
vncpasswd

# Start VNC server
vncserver :1

# Stop
vncserver -kill :1
```

### VNC Client

**Connect:**

```bash
# Install client
sudo pacman -S tigervnc

# Connect
vncviewer server:5901
```

---

## 🖥️ RDP Setup

### Install RDP

**Install xrdp:**

```bash
# Install xrdp
yay -S xrdp

# Enable service
sudo systemctl enable xrdp
sudo systemctl start xrdp
```

### Connect to RDP

**From Windows:**

```
mstsc
# Enter server IP
```

---

## 🔐 SSH X11 Forwarding

### Enable X11 Forwarding

**Configure SSH:**

```bash
# Edit SSH config
sudo vim /etc/ssh/sshd_config
```

**Enable:**

```
X11Forwarding yes
X11DisplayOffset 10
```

**Restart:**

```bash
sudo systemctl restart sshd
```

### Use X11 Forwarding

**Connect:**

```bash
# Connect with X11 forwarding
ssh -X user@server

# Run GUI app
firefox
```

---

## 💻 NoMachine

### Install NoMachine

**Install NoMachine:**

```bash
# Install from AUR
yay -S nomachine

# Or download from nomachine.com
```

### Configure NoMachine

**Setup:**

```bash
# NoMachine config
sudo /usr/NX/bin/nxserver --restart
```

---

## 🔧 Troubleshooting

### VNC Not Working

**Check firewall:**

```bash
# Allow VNC port
sudo ufw allow 5901/tcp
```

### X11 Forwarding Issues

**Check X11:**

```bash
# Check X11
echo $DISPLAY

# Test
xeyes
```

---

## 📝 Summary

This guide covered VNC, RDP, SSH X11 forwarding, and NoMachine remote desktop setup.

---

## 🔗 Next Steps

- **[Arch Linux Networking](Arch-Linux-Networking)** - Network setup
- **[Arch Linux Security Configuration](Arch-Linux-Security-Configuration)** - Security
- **ArchWiki VNC**: https://wiki.archlinux.org/title/TigerVNC

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

