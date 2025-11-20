# 🔄 Linux nohup Guide

Complete beginner-friendly guide to nohup on Linux, covering Arch Linux, CachyOS, and other distributions including running detached processes, preventing hangup, and long-running jobs.

---

## 📋 Table of Contents

1. [Understanding nohup](#understanding-nohup)
2. [nohup Basics](#nohup-basics)
3. [Running Detached](#running-detached)
4. [Output Redirection](#output-redirection)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding nohup

### What is nohup?

**nohup** (no hangup) runs commands immune to hangups.

**Uses:**
- **Detached processes**: Run detached from terminal
- **Long-running jobs**: Run long processes
- **Prevent hangup**: Survive terminal closure
- **Background jobs**: Run in background

**Why it matters:**
- **Long processes**: Run long jobs
- **Terminal independence**: Survive logout
- **Background tasks**: Run background tasks

---

## 🔄 nohup Basics

### Run Command

**Basic usage:**

```bash
# Run with nohup
nohup command &

# Runs in background, survives logout
```

### Output File

**Default output:**

```bash
# Output goes to nohup.out
nohup command &

# Check output
cat nohup.out
```

---

## 🔀 Running Detached

### Custom Output

**Redirect output:**

```bash
# Custom output file
nohup command > output.log 2>&1 &

# Redirects stdout and stderr
```

### Background Execution

**Run in background:**

```bash
# Background with nohup
nohup long-running-script.sh &

# Continues after logout
```

---

## 📄 Output Redirection

### Separate Streams

**Split streams:**

```bash
# Separate stdout and stderr
nohup command > output.log 2> error.log &

# Different files
```

### Append Mode

**Append output:**

```bash
# Append to file
nohup command >> output.log 2>&1 &

# Appends instead of overwrites
```

---

## 🔧 Troubleshooting

### Process Still Running

**Check process:**

```bash
# Check if running
ps aux | grep command

# Or
pgrep command
```

---

## 📝 Summary

This guide covered nohup usage, detached processes, and long-running jobs for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[bg Guide](Linux-bg-Guide)** - Background jobs
- **[disown Guide](Linux-disown-Guide)** - Disown jobs
- **[Process Management](Linux-Process-Management)** - Process management
- **nohup Documentation**: `man nohup`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

