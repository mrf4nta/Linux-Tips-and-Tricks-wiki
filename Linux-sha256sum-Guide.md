# 🔐 Linux sha256sum Guide

Complete beginner-friendly guide to sha256sum on Linux, covering Arch Linux, CachyOS, and other distributions including SHA256 checksums, file integrity verification, and secure hashing.

---

## 📋 Table of Contents

1. [Understanding sha256sum](#understanding-sha256sum)
2. [sha256sum Basics](#sha256sum-basics)
3. [Generating Checksums](#generating-checksums)
4. [Verifying Checksums](#verifying-checksums)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding sha256sum

### What is sha256sum?

**sha256sum** computes SHA256 checksums.

**Uses:**
- **File integrity**: Verify file integrity
- **Secure hashing**: Generate secure hashes
- **Verification**: Verify file authenticity
- **Data validation**: Validate data

**Why it matters:**
- **Security**: More secure than MD5
- **File verification**: Verify file integrity
- **Data integrity**: Ensure data integrity

---

## 🔐 sha256sum Basics

### Generate Checksum

**Basic usage:**

```bash
# Generate SHA256
sha256sum file.txt

# Output: hash  file.txt
```

### Multiple Files

**Check several:**

```bash
# Multiple files
sha256sum file1.txt file2.txt file3.txt

# Checksum for each
```

---

## 📝 Generating Checksums

### Save to File

**Save checksums:**

```bash
# Save to file
sha256sum file.txt > checksums.sha256

# Or all files
sha256sum *.txt > checksums.sha256
```

### Check Mode

**Verify checksums:**

```bash
# Check format
sha256sum -c checksums.sha256

# -c = check (verifies checksums)
```

---

## ✅ Verifying Checksums

### Verify File

**Check integrity:**

```bash
# Verify file
sha256sum -c checksums.sha256

# Reports OK or FAILED
```

### Quiet Mode

**Quiet output:**

```bash
# Quiet mode (only failures)
sha256sum -c --quiet checksums.sha256

# Only shows failures
```

---

## 🔧 Troubleshooting

### sha256sum Not Found

**Check installation:**

```bash
# Check sha256sum
which sha256sum

# Usually in coreutils
# Install if missing
sudo pacman -S coreutils
```

---

## 📝 Summary

This guide covered sha256sum usage, checksum generation, and file verification for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[md5sum Guide](Linux-md5sum-Guide)** - MD5 checksums
- **[sha512sum Guide](Linux-sha512sum-Guide)** - SHA512 checksums
- **sha256sum Documentation**: `man sha256sum`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

