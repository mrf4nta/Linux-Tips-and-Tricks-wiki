# 📦 Linux Compression Tools Guide

Complete beginner-friendly guide to compression tools on Linux, covering Arch Linux, CachyOS, and other distributions including tar, zip, 7z, and compression utilities.

---

## 📋 Table of Contents

1. [tar](#tar)
2. [zip/unzip](#zipunzip)
3. [7-Zip](#7-zip)
4. [Other Compression Tools](#other-compression-tools)
5. [Troubleshooting](#troubleshooting)

---

## 📦 tar

### Create Archive

**Create tar:**

```bash
# Create tar
tar -cf archive.tar files/

# Create compressed tar
tar -czf archive.tar.gz files/

# Create bzip2
tar -cjf archive.tar.bz2 files/

# Create xz
tar -cJf archive.tar.xz files/
```

### Extract Archive

**Extract tar:**

```bash
# Extract
tar -xf archive.tar

# Extract to directory
tar -xf archive.tar -C /path/to/directory

# List contents
tar -tf archive.tar
```

---

## 📁 zip/unzip

### Create Zip

**Create zip:**

```bash
# Install zip
sudo pacman -S zip

# Create zip
zip archive.zip files/

# Recursive
zip -r archive.zip directory/
```

### Extract Zip

**Extract zip:**

```bash
# Install unzip
sudo pacman -S unzip

# Extract
unzip archive.zip

# Extract to directory
unzip archive.zip -d /path/to/directory
```

---

## 🗜️ 7-Zip

### Install 7z

**Install 7-Zip:**

```bash
# Arch/CachyOS
sudo pacman -S p7zip

# Debian/Ubuntu
sudo apt install p7zip-full

# Fedora
sudo dnf install p7zip
```

### Use 7z

**Create archive:**

```bash
# Create archive
7z a archive.7z files/

# Extract
7z x archive.7z
```

---

## 🛠️ Other Compression Tools

### gzip

**Use gzip:**

```bash
# Compress
gzip file.txt

# Decompress
gunzip file.txt.gz
```

### bzip2

**Use bzip2:**

```bash
# Compress
bzip2 file.txt

# Decompress
bunzip2 file.txt.bz2
```

---

## 🔧 Troubleshooting

### Archive Errors

**Check archive:**

```bash
# Test archive
tar -tf archive.tar

# Check zip
unzip -t archive.zip
```

---

## 📝 Summary

This guide covered compression tools for Arch Linux, CachyOS, and other distributions, including tar, zip, 7z, and other utilities.

---

## 🔗 Next Steps

- **[Backup and Restore](Linux-Backup-and-Restore)** - Backups
- **[File Managers](Linux-File-Managers)** - File management
- **ArchWiki Compression**: https://wiki.archlinux.org/title/Compression

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

