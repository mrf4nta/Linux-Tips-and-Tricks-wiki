# 💀 Linux kill Guide

Complete beginner-friendly guide to kill on Linux, covering Arch Linux, CachyOS, and other distributions including terminating processes, sending signals, and process management.

---

## 📋 Table of Contents

1. [Understanding kill](#understanding-kill)
2. [kill Basics](#kill-basics)
3. [Sending Signals](#sending-signals)
4. [Process Termination](#process-termination)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding kill

### What is kill?

**kill** sends signals to processes.

**Uses:**
- **Terminate processes**: Stop processes
- **Send signals**: Send various signals
- **Process control**: Control processes
- **Force kill**: Force process termination

**Why it matters:**
- **Process control**: Control running processes
- **Troubleshooting**: Stop stuck processes
- **System management**: Manage system processes

---

## 💀 kill Basics

### Kill Process

**Basic usage:**

```bash
# Kill process by PID
kill 1234

# Sends TERM signal (default)
```

### By Name

**Kill by name:**

```bash
# Kill by name (use pkill)
pkill process-name

# Or killall
killall process-name
```

---

## 📡 Sending Signals

### Common Signals

**Signal types:**

```bash
# TERM (terminate, default)
kill 1234

# KILL (force kill)
kill -9 1234
kill -KILL 1234

# HUP (hangup)
kill -1 1234
kill -HUP 1234

# INT (interrupt)
kill -2 1234
kill -INT 1234
```

### Signal List

**List signals:**

```bash
# List all signals
kill -l

# Shows signal numbers and names
```

---

## 🔄 Process Termination

### Force Kill

**Kill forcefully:**

```bash
# Force kill
kill -9 1234

# -9 = KILL signal (cannot be ignored)
```

### Graceful Termination

**Terminate gracefully:**

```bash
# Try TERM first
kill 1234

# Wait, then force if needed
sleep 2
kill -9 1234
```

---

## 🔧 Troubleshooting

### Permission Denied

**Use sudo:**

```bash
# Kill other user's process
sudo kill 1234

# Or
sudo kill -9 1234
```

---

## 📝 Summary

This guide covered kill usage, signal sending, and process termination for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[pkill Guide](Linux-pkill-Guide)** - Kill by name
- **[killall Guide](Linux-killall-Guide)** - Kill all processes
- **[Process Management](Linux-Process-Management)** - Process management
- **kill Documentation**: `man kill`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

