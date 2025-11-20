# 📦 Linux lz4 Guide

Complete beginner-friendly guide to lz4 on Linux, covering Arch Linux, CachyOS, and other distributions including fast compression, file compression, and high-speed compression.

---

## 📋 Table of Contents

1. [Understanding lz4](#understanding-lz4)
2. [lz4 Installation](#lz4-installation)
3. [lz4 Basics](#lz4-basics)
4. [Compression Options](#compression-options)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding lz4

### What is lz4?

**lz4** is extremely fast compression algorithm.

**Features:**
- **Very fast**: Extremely fast compression
- **Reasonable ratio**: Reasonable compression ratio
- **Real-time**: Suitable for real-time compression
- **Low CPU**: Low CPU usage

**Why it matters:**
- **Speed**: Fastest compression
- **Real-time**: Real-time compression
- **Efficiency**: Low resource usage

---

## 📦 lz4 Installation

### Install lz4

**Arch/CachyOS:**

```bash
# Install lz4
sudo pacman -S lz4
```

**Debian/Ubuntu:**

```bash
sudo apt install lz4
```

**Fedora:**

```bash
sudo dnf install lz4
```

---

## 🔧 lz4 Basics

### Compress File

**Basic usage:**

```bash
# Compress file
lz4 file.txt

# Creates: file.txt.lz4
# Original file is removed
```

### Keep Original

**Preserve original:**

```bash
# Keep original file
lz4 -k file.txt

# -k = keep (keeps original)
```

---

## ⚙️ Compression Options

### Compression Level

**Set level:**

```bash
# Compression level (1-9)
lz4 -9 file.txt

# -9 = maximum compression
# -1 = fastest compression
```

### Decompress

**Extract:**

```bash
# Decompress
lz4 -d file.txt.lz4

# Or
unlz4 file.txt.lz4

# Creates: file.txt
```

---

## 🔧 Troubleshooting

### lz4 Not Found

**Check installation:**

```bash
# Check lz4
which lz4

# Install if missing
sudo pacman -S lz4
```

---

## 📝 Summary

This guide covered lz4 usage, file compression, and decompression for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[gzip Guide](Linux-gzip-Guide)** - gzip compression
- **[zstd Guide](Linux-zstd-Guide)** - zstd compression
- **[Compression Tools](Linux-Compression-Tools)** - Compression overview
- **lz4 Documentation**: `man lz4`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

