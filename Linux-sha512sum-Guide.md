# 🔐 Linux sha512sum Guide

Complete beginner-friendly guide to sha512sum on Linux, covering Arch Linux, CachyOS, and other distributions including SHA512 checksums, file integrity verification, and secure hashing.

---

## 📋 Table of Contents

1. [Understanding sha512sum](#understanding-sha512sum)
2. [sha512sum Basics](#sha512sum-basics)
3. [Generating Checksums](#generating-checksums)
4. [Verifying Checksums](#verifying-checksums)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding sha512sum

### What is sha512sum?

**sha512sum** computes SHA512 checksums.

**Uses:**
- **File integrity**: Verify file integrity
- **Secure hashing**: Generate secure hashes
- **Verification**: Verify file authenticity
- **Data validation**: Validate data

**Why it matters:**
- **Security**: Strongest common hash
- **File verification**: Verify file integrity
- **Data integrity**: Ensure data integrity

---

## 🔐 sha512sum Basics

### Generate Checksum

**Basic usage:**

```bash
# Generate SHA512
sha512sum file.txt

# Output: hash  file.txt
```

### Multiple Files

**Check several:**

```bash
# Multiple files
sha512sum file1.txt file2.txt file3.txt

# Checksum for each
```

---

## 📝 Generating Checksums

### Save to File

**Save checksums:**

```bash
# Save to file
sha512sum file.txt > checksums.sha512

# Or all files
sha512sum *.txt > checksums.sha512
```

### Check Mode

**Verify checksums:**

```bash
# Check format
sha512sum -c checksums.sha512

# -c = check (verifies checksums)
```

---

## ✅ Verifying Checksums

### Verify File

**Check integrity:**

```bash
# Verify file
sha512sum -c checksums.sha512

# Reports OK or FAILED
```

---

## 🔧 Troubleshooting

### sha512sum Not Found

**Check installation:**

```bash
# Check sha512sum
which sha512sum

# Usually in coreutils
# Install if missing
sudo pacman -S coreutils
```

---

## 📝 Summary

This guide covered sha512sum usage, checksum generation, and file verification for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[md5sum Guide](Linux-md5sum-Guide)** - MD5 checksums
- **[sha256sum Guide](Linux-sha256sum-Guide)** - SHA256 checksums
- **sha512sum Documentation**: `man sha512sum`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

