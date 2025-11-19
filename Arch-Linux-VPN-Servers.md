# 🔐 Arch Linux VPN Servers Guide

Complete beginner-friendly guide to VPN servers on Arch Linux, including OpenVPN, WireGuard, and VPN server configuration.

---

## 📋 Table of Contents

1. [OpenVPN Setup](#openvpn-setup)
2. [WireGuard Setup](#wireguard-setup)
3. [VPN Configuration](#vpn-configuration)
4. [Troubleshooting](#troubleshooting)

---

## 🔒 OpenVPN Setup

### Install OpenVPN

**Install OpenVPN:**

```bash
# Install OpenVPN
sudo pacman -S openvpn easyrsa

# Enable service
sudo systemctl enable openvpn-server@server
sudo systemctl start openvpn-server@server
```

### Configure OpenVPN

**Edit config:**

```bash
# Edit config
sudo vim /etc/openvpn/server/server.conf
```

---

## 🛡️ WireGuard Setup

### Install WireGuard

**Install WireGuard:**

```bash
# Install WireGuard
sudo pacman -S wireguard-tools

# Enable service
sudo systemctl enable wg-quick@wg0
sudo systemctl start wg-quick@wg0
```

### Configure WireGuard

**Create config:**

```bash
# Create config
sudo vim /etc/wireguard/wg0.conf
```

**Example:**

```
[Interface]
PrivateKey = YOUR_PRIVATE_KEY
Address = 10.0.0.1/24
ListenPort = 51820

[Peer]
PublicKey = PEER_PUBLIC_KEY
AllowedIPs = 10.0.0.2/32
```

---

## ⚙️ VPN Configuration

### Generate Keys

**WireGuard keys:**

```bash
# Generate keys
wg genkey | tee privatekey | wg pubkey > publickey
```

---

## 🔧 Troubleshooting

### VPN Not Connecting

**Check status:**

```bash
# Check WireGuard
sudo wg show

# Check OpenVPN
sudo systemctl status openvpn-server@server
```

---

## 📝 Summary

This guide covered OpenVPN, WireGuard, VPN configuration, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Networking](Arch-Linux-Networking)** - Network setup
- **[Arch Linux Security Configuration](Arch-Linux-Security-Configuration)** - Security
- **ArchWiki VPN**: https://wiki.archlinux.org/title/WireGuard

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

