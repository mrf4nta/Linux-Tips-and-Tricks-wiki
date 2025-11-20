# 📦 Linux zstd Guide

Complete beginner-friendly guide to zstd on Linux, covering Arch Linux, CachyOS, and other distributions including file compression, decompression, and fast compression.

---

## 📋 Table of Contents

1. [Understanding zstd](#understanding-zstd)
2. [zstd Installation](#zstd-installation)
3. [zstd Basics](#zstd-basics)
4. [Compression Options](#compression-options)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding zstd

### What is zstd?

**zstd** (Zstandard) is fast compression algorithm.

**Features:**
- **Fast**: Very fast compression/decompression
- **Good ratio**: Good compression ratio
- **Modern**: Modern compression format
- **Versatile**: Multiple compression levels

**Why it matters:**
- **Speed**: Fast compression
- **Efficiency**: Good compression ratio
- **Modern format**: Modern compression

---

## 📦 zstd Installation

### Install zstd

**Arch/CachyOS:**

```bash
# Install zstd
sudo pacman -S zstd
```

**Debian/Ubuntu:**

```bash
sudo apt install zstd
```

**Fedora:**

```bash
sudo dnf install zstd
```

---

## 🔧 zstd Basics

### Compress File

**Basic usage:**

```bash
# Compress file
zstd file.txt

# Creates: file.txt.zst
# Original file is removed
```

### Keep Original

**Preserve original:**

```bash
# Keep original file
zstd -k file.txt

# -k = keep (keeps original)
```

---

## ⚙️ Compression Options

### Compression Level

**Set level:**

```bash
# Compression level (1-19)
zstd -19 file.txt

# -19 = maximum compression
# -1 = fastest compression
```

### Decompress

**Extract:**

```bash
# Decompress
unzstd file.txt.zst

# Or
zstd -d file.txt.zst

# Creates: file.txt
```

---

## 🔧 Troubleshooting

### zstd Not Found

**Check installation:**

```bash
# Check zstd
which zstd

# Install if missing
sudo pacman -S zstd
```

---

## 📝 Summary

This guide covered zstd usage, file compression, and decompression for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[gzip Guide](Linux-gzip-Guide)** - gzip compression
- **[xz Guide](Linux-xz-Guide)** - xz compression
- **[Compression Tools](Linux-Compression-Tools)** - Compression overview
- **zstd Documentation**: `man zstd`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

