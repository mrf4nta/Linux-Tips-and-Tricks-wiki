# 🛣️ Linux route Guide

Complete beginner-friendly guide to route on Linux, covering Arch Linux, CachyOS, and other distributions including routing table management, static routes, and network routing.

---

## 📋 Table of Contents

1. [Understanding route](#understanding-route)
2. [route Basics](#route-basics)
3. [Viewing Routes](#viewing-routes)
4. [Adding Routes](#adding-routes)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding route

### What is route?

**route** manages routing table.

**Uses:**
- **View routes**: Show routing table
- **Add routes**: Add static routes
- **Delete routes**: Remove routes
- **Network routing**: Manage network routing

**Note:** Modern alternative is `ip route`.

---

## 🛣️ route Basics

### View Routes

**Basic usage:**

```bash
# View routing table
route -n

# -n = numeric (no hostname resolution)
```

### Kernel Table

**Kernel routes:**

```bash
# Kernel routing table
route

# Shows routing table
```

---

## 📊 Viewing Routes

### Numeric Output

**No resolution:**

```bash
# Numeric addresses
route -n

# Faster (no DNS lookup)
```

### Specific Interface

**Interface routes:**

```bash
# Routes for interface
route -n | grep eth0

# Shows routes for eth0
```

---

## ➕ Adding Routes

### Add Route

**Add static route:**

```bash
# Add route
sudo route add -net 192.168.2.0/24 gw 192.168.1.1

# Adds route to network
```

### Delete Route

**Remove route:**

```bash
# Delete route
sudo route del -net 192.168.2.0/24

# Removes route
```

---

## 🔧 Troubleshooting

### route Not Found

**Check installation:**

```bash
# Check route
which route

# Usually in net-tools
# Install if missing
sudo pacman -S net-tools
```

---

## 📝 Summary

This guide covered route usage, routing table management, and network routing for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[ip Guide](IP-Network-Interface)** - Modern routing tool
- **[IP Routing](Linux-IP-Routing)** - Routing guide
- **[Networking](Linux-Networking)** - Network setup
- **route Documentation**: `man route`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

