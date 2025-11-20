# ▶️ Linux fg Guide

Complete beginner-friendly guide to fg on Linux, covering Arch Linux, CachyOS, and other distributions including bringing jobs to foreground, job control, and process management.

---

## 📋 Table of Contents

1. [Understanding fg](#understanding-fg)
2. [fg Basics](#fg-basics)
3. [Bringing Jobs Forward](#bringing-jobs-forward)
4. [Job Control](#job-control)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding fg

### What is fg?

**fg** (foreground) brings jobs to foreground.

**Uses:**
- **Foreground job**: Bring job to foreground
- **Job control**: Control background jobs
- **Process management**: Manage processes
- **Interactive jobs**: Work with interactive jobs

**Why it matters:**
- **Job control**: Control background jobs
- **Interactive use**: Use interactive programs
- **Process management**: Manage processes

---

## ▶️ fg Basics

### Bring Job Forward

**Basic usage:**

```bash
# Bring job to foreground
fg

# Brings most recent job
```

### Specific Job

**Job number:**

```bash
# Bring specific job
fg %1

# Or
fg 1

# %1 = job number 1
```

---

## 🔄 Bringing Jobs Forward

### From Background

**Background to foreground:**

```bash
# List jobs
jobs

# Bring to foreground
fg %1
```

### Resume Stopped

**Resume stopped:**

```bash
# Resume stopped job
fg %1

# Continues job in foreground
```

---

## 🔧 Job Control

### Job Numbers

**Reference jobs:**

```bash
# Job numbers
fg %1    # Job 1
fg %2    # Job 2
fg %+    # Most recent
fg %-    # Previous job
```

---

## 🔧 Troubleshooting

### No Such Job

**Check jobs:**

```bash
# List jobs first
jobs

# Verify job number exists
```

---

## 📝 Summary

This guide covered fg usage, job control, and foreground process management for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[bg Guide](Linux-bg-Guide)** - Background jobs
- **[jobs Guide](Linux-jobs-Guide)** - List jobs
- **[Process Management](Linux-Process-Management)** - Process management
- **fg Documentation**: `man fg`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

