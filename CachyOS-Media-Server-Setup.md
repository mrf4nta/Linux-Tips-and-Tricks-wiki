# 🎬 CachyOS Media Server Setup Guide

Complete beginner-friendly guide to setting up media servers on CachyOS, including Plex, Jellyfin, and other media server solutions.

---

## 📋 Table of Contents

1. [Understanding Media Servers](#understanding-media-servers)
2. [Jellyfin Setup](#jellyfin-setup)
3. [Plex Setup](#plex-setup)
4. [Other Media Servers](#other-media-servers)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding Media Servers

### What is a Media Server?

**Media server** streams media to devices.

**What it does:**
- **Streams media**: Video, audio, photos
- **Organizes library**: Organizes media collection
- **Remote access**: Access from anywhere
- **Multiple devices**: Stream to multiple devices

**Why use media server:**
- **Centralized**: One location for all media
- **Remote access**: Access from anywhere
- **Multiple devices**: Stream to any device
- **Organization**: Organize media collection

---

## 🎬 Jellyfin Setup

### What is Jellyfin?

**Jellyfin** is open-source media server.

**Key features:**
- **Open source**: Free and open
- **No limits**: No subscription needed
- **Full featured**: Complete media server
- **Self-hosted**: Host on your server

### Installing Jellyfin

**Install Jellyfin:**
```bash
yay -S jellyfin jellyfin-server jellyfin-web
```

**What this does:**
- Installs Jellyfin server
- Installs web interface
- Makes Jellyfin available

**Start Jellyfin:**
```bash
sudo systemctl enable --now jellyfin.service
```

**What this does:**
- Enables Jellyfin at boot
- Starts Jellyfin server
- Makes Jellyfin available

### Configuring Jellyfin

**Access Jellyfin:**
- Open browser
- Go to: `http://localhost:8096`
- Or: `http://server-ip:8096`

**Initial setup:**
1. Create admin account
2. Add media libraries
3. Configure settings
4. Start using Jellyfin

**Add media library:**
1. Go to Dashboard → Libraries
2. Click "Add Media Library"
3. Select content type
4. Add folder path
5. Save

---

## 🎬 Plex Setup

### What is Plex?

**Plex** is popular media server.

**Key features:**
- **Popular**: Widely used
- **Easy setup**: Simple configuration
- **Remote access**: Easy remote access
- **Apps**: Apps for many devices

### Installing Plex

**Install Plex:**
```bash
yay -S plex-media-server
```

**What this does:**
- Installs Plex Media Server
- Makes Plex available

**Start Plex:**
```bash
sudo systemctl enable --now plexmediaserver.service
```

**What this does:**
- Enables Plex at boot
- Starts Plex server
- Makes Plex available

### Configuring Plex

**Access Plex:**
- Open browser
- Go to: `http://localhost:32400/web`
- Or: `http://server-ip:32400/web`

**Initial setup:**
1. Sign in or create account
2. Add media libraries
3. Configure settings
4. Start using Plex

**Add media library:**
1. Go to Settings → Libraries
2. Add Library
3. Select content type
4. Add folder
5. Save

---

## 🎬 Other Media Servers

### Kodi

**Install Kodi:**
```bash
sudo pacman -S kodi
```

**What this does:**
- Installs Kodi media center
- Media center application
- Can be used as server

### Emby

**Install Emby:**
```bash
yay -S emby-server
```

**What this does:**
- Installs Emby server
- Alternative to Plex/Jellyfin
- Media server solution

---

## 🔍 Troubleshooting

### Media Server Not Starting

**Check service status:**
```bash
sudo systemctl status jellyfin
# or
sudo systemctl status plexmediaserver
```

**What this does:**
- Shows service status
- Verifies it's running
- Helps troubleshoot

**Check logs:**
```bash
journalctl -u jellyfin
# or
journalctl -u plexmediaserver
```

**What this does:**
- Shows service logs
- Helps identify issues
- Troubleshooting information

### Media Not Appearing

**Check permissions:**
```bash
ls -la /path/to/media
```

**What this does:**
- Shows file permissions
- Media server needs read access
- Fix permissions if needed

**Fix permissions:**
```bash
sudo chmod -R 755 /path/to/media
```

**What this does:**
- Sets readable permissions
- Allows media server access
- Fixes permission issues

---

## 📚 Additional Resources

- **[CachyOS Network Configuration](CachyOS-Network-Configuration)** - Network setup
- **[CachyOS Security Configuration](CachyOS-Security-Configuration)** - Security settings
- **Jellyfin Documentation**: https://jellyfin.org/docs/
- **Plex Documentation**: https://support.plex.tv/

---

## 📝 Summary

This guide covered:

1. **Understanding media servers** - What they are
2. **Jellyfin setup** - Open-source media server
3. **Plex setup** - Popular media server
4. **Other media servers** - Additional options
5. **Troubleshooting** - Common media server issues

**Key Takeaways:**
- Jellyfin is free and open-source
- Plex is popular and easy to use
- Install from AUR (yay)
- Start services with systemctl
- Configure via web interface
- Check permissions for media files
- Access via browser or apps

---

*This guide is based on the [CachyOS Wiki](https://wiki.cachyos.org/) and expanded with detailed explanations for beginners. For the most up-to-date media server information, always refer to the official documentation.*

