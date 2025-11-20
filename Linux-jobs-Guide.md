# 💼 Linux jobs Guide

Complete beginner-friendly guide to jobs on Linux, covering Arch Linux, CachyOS, and other distributions including job control, background processes, and process management.

---

## 📋 Table of Contents

1. [Understanding jobs](#understanding-jobs)
2. [jobs Basics](#jobs-basics)
3. [Job Control](#job-control)
4. [Background Jobs](#background-jobs)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding jobs

### What is jobs?

**jobs** lists active jobs in current shell.

**Uses:**
- **List jobs**: Show background jobs
- **Job control**: Manage background processes
- **Process management**: Control processes
- **Shell jobs**: Manage shell jobs

**Why it matters:**
- **Job management**: Manage background jobs
- **Process control**: Control processes
- **Shell operations**: Manage shell jobs

---

## 💼 jobs Basics

### List Jobs

**Basic usage:**

```bash
# List jobs
jobs

# Shows job list with numbers
```

### Job Numbers

**Job format:**

```bash
# Output format:
# [1]  + running    command
# [2]  - stopped    command
```

---

## 🔧 Job Control

### Bring to Foreground

**Foreground job:**

```bash
# Bring job to foreground
fg %1

# Or
fg 1

# %1 = job number 1
```

### Send to Background

**Background job:**

```bash
# Send to background
bg %1

# Or
bg 1

# Resumes stopped job in background
```

---

## 🔄 Background Jobs

### Start Background Job

**Run in background:**

```bash
# Start in background
command &

# Job runs in background
```

### Check Status

**Job status:**

```bash
# Check jobs
jobs -l

# -l = long format (shows PIDs)
```

---

## 🔧 Troubleshooting

### No Jobs

**Check jobs:**

```bash
# Verify jobs exist
jobs

# If empty, no background jobs
```

---

## 📝 Summary

This guide covered jobs usage, job control, and background process management for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[fg Guide](Linux-fg-Guide)** - Foreground jobs
- **[bg Guide](Linux-bg-Guide)** - Background jobs
- **[Process Management](Linux-Process-Management)** - Process management
- **jobs Documentation**: `man jobs`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

