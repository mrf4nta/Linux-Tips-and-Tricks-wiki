# 🔌 Linux mkfifo Guide

Complete beginner-friendly guide to mkfifo on Linux, covering Arch Linux, CachyOS, and other distributions including named pipe creation, FIFO creation, and inter-process communication.

---

## 📋 Table of Contents

1. [Understanding mkfifo](#understanding-mkfifo)
2. [mkfifo Basics](#mkfifo-basics)
3. [Creating FIFOs](#creating-fifos)
4. [Using FIFOs](#using-fifos)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding mkfifo

### What is mkfifo?

**mkfifo** creates named pipes (FIFOs).

**Uses:**
- **Named pipes**: Create FIFO special files
- **IPC**: Inter-process communication
- **Process communication**: Communication between processes
- **Data streaming**: Stream data between processes

**Why it matters:**
- **IPC**: Enable process communication
- **Data flow**: Stream data between processes
- **Synchronization**: Synchronize processes

---

## 🔌 mkfifo Basics

### Create FIFO

**Basic usage:**

```bash
# Create named pipe
mkfifo mypipe

# Creates FIFO named "mypipe"
```

### With Permissions

**Set permissions:**

```bash
# With permissions
mkfifo -m 666 mypipe

# -m = mode (666 permissions)
```

---

## 📦 Creating FIFOs

### Simple FIFO

**Basic FIFO:**

```bash
# Create FIFO
mkfifo mypipe

# Creates named pipe
```

### Multiple FIFOs

**Multiple pipes:**

```bash
# Multiple FIFOs
mkfifo pipe1 pipe2 pipe3

# Creates multiple named pipes
```

---

## 💬 Using FIFOs

### Write to FIFO

**Send data:**

```bash
# Write to FIFO
echo "Hello" > mypipe

# Sends data to pipe
```

### Read from FIFO

**Receive data:**

```bash
# Read from FIFO
cat < mypipe

# Receives data from pipe
```

---

## 🔧 Troubleshooting

### mkfifo Not Found

**Check installation:**

```bash
# mkfifo is part of coreutils
# Usually pre-installed

# Check mkfifo
which mkfifo
```

---

## 📝 Summary

This guide covered mkfifo usage, named pipe creation, and inter-process communication for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[mknod Guide](Linux-mknod-Guide)** - Device node creation
- **[Process Management](Linux-Process-Management)** - Process management
- **[Bash Scripting Guide](Linux-Bash-Scripting-Guide)** - Scripting basics
- **mkfifo Documentation**: `man mkfifo`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

