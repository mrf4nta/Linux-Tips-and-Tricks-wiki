# 💀 Linux killall Guide

Complete beginner-friendly guide to killall on Linux, covering Arch Linux, CachyOS, and other distributions including killing all processes by name, process termination, and batch process management.

---

## 📋 Table of Contents

1. [Understanding killall](#understanding-killall)
2. [killall Basics](#killall-basics)
3. [Killing Processes](#killing-processes)
4. [Signal Options](#signal-options)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding killall

### What is killall?

**killall** kills all processes by name.

**Uses:**
- **Kill all**: Kill all processes with name
- **Process management**: Manage processes
- **Batch termination**: Terminate multiple processes
- **Process cleanup**: Clean up processes

**Why it matters:**
- **Convenience**: Kill all instances
- **Process management**: Manage processes
- **Cleanup**: Clean up processes

---

## 💀 killall Basics

### Kill All Processes

**Basic usage:**

```bash
# Kill all processes by name
killall process-name

# Sends TERM signal (default)
```

### Interactive Mode

**Confirm before kill:**

```bash
# Interactive mode
killall -i process-name

# -i = interactive (asks for confirmation)
```

---

## 🔄 Killing Processes

### Force Kill

**Force termination:**

```bash
# Force kill
killall -9 process-name

# -9 = KILL signal
```

### Wait for Completion

**Wait for processes:**

```bash
# Wait for processes to die
killall -w process-name

# -w = wait (waits for processes to terminate)
```

---

## 📡 Signal Options

### Send Signal

**Specify signal:**

```bash
# Send specific signal
killall -TERM process-name

# -TERM = terminate signal
killall -HUP process-name

# -HUP = hangup signal
```

---

## 🔧 Troubleshooting

### Permission Denied

**Use sudo:**

```bash
# Kill other user's processes
sudo killall process-name

# Or
sudo killall -9 process-name
```

---

## 📝 Summary

This guide covered killall usage, process termination, and batch process management for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[kill Guide](Linux-kill-Guide)** - Kill by PID
- **[pkill Guide](Linux-pkill-Guide)** - Kill by pattern
- **[Process Management](Linux-Process-Management)** - Process management
- **killall Documentation**: `man killall`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

