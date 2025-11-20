# 🔄 Linux nohup Guide

Complete beginner-friendly guide to nohup on Linux, covering Arch Linux, CachyOS, and other distributions including running processes in background, preventing hangup, and long-running tasks.

---

## 📋 Table of Contents

1. [nohup Basics](#nohup-basics)
2. [Running Commands](#running-commands)
3. [Output Redirection](#output-redirection)
4. [Background Processes](#background-processes)
5. [Troubleshooting](#troubleshooting)

---

## 🔄 nohup Basics

### Run Command

**Basic usage:**

```bash
# Run command with nohup
nohup command &

# Continues running after logout
```

### Output File

**Default output:**

```bash
# Output goes to nohup.out
nohup command &

# Creates nohup.out file
```

---

## 🚀 Running Commands

### Long Running

**Persistent process:**

```bash
# Long running command
nohup ./long-script.sh &

# Continues after terminal closes
```

### Custom Output

**Redirect output:**

```bash
# Custom output file
nohup command > output.log 2>&1 &

# Redirects to output.log
```

---

## 📤 Output Redirection

### Standard Output

**Redirect stdout:**

```bash
# Redirect output
nohup command > output.log &

# Saves output to file
```

### Error Output

**Include errors:**

```bash
# Include errors
nohup command > output.log 2>&1 &

# 2>&1 redirects stderr to stdout
```

---

## 🔙 Background Processes

### Background Execution

**Run in background:**

```bash
# Background with nohup
nohup command &

# & runs in background
# nohup prevents hangup
```

### Check Process

**Verify running:**

```bash
# Check process
ps aux | grep command

# Verify process is running
```

---

## 🔧 Troubleshooting

### nohup Not Found

**Check installation:**

```bash
# nohup is part of coreutils
# Usually pre-installed

# Check nohup
which nohup
```

---

## 📝 Summary

This guide covered nohup usage, background processes, and long-running tasks for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[jobs Guide](Linux-jobs-Guide)** - Job control
- **[bg Guide](Linux-bg-Guide)** - Background jobs
- **[Process Management](Linux-Process-Management)** - Process management
- **nohup Documentation**: `man nohup`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*
