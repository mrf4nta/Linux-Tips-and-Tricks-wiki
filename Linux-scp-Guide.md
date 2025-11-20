# 📁 Linux scp Guide

Complete beginner-friendly guide to scp on Linux, covering Arch Linux, CachyOS, and other distributions including secure file copying, remote file transfer, and SSH-based file operations.

---

## 📋 Table of Contents

1. [scp Basics](#scp-basics)
2. [Copying Files](#copying-files)
3. [Copying Directories](#copying-directories)
4. [Advanced Usage](#advanced-usage)
5. [Troubleshooting](#troubleshooting)

---

## 📁 scp Basics

### Copy File to Server

**Basic usage:**

```bash
# Copy file to server
scp file.txt user@server:/path/to/destination

# Copies file to remote server
```

### Copy File from Server

**Download file:**

```bash
# Copy file from server
scp user@server:/path/to/file.txt .

# Downloads file to current directory
```

---

## 📤 Copying Files

### With Custom Port

**Non-standard port:**

```bash
# Custom SSH port
scp -P 2222 file.txt user@server:/path/

# -P = port (capital P for scp)
```

### Preserve Permissions

**Keep permissions:**

```bash
# Preserve permissions
scp -p file.txt user@server:/path/

# -p = preserve (keeps permissions and timestamps)
```

---

## 📂 Copying Directories

### Recursive Copy

**Copy directory:**

```bash
# Copy directory recursively
scp -r directory/ user@server:/path/

# -r = recursive (copies directory)
```

### Verbose Mode

**Show progress:**

```bash
# Verbose output
scp -v file.txt user@server:/path/

# -v = verbose (shows progress)
```

---

## 🚀 Advanced Usage

### Compression

**Compress during transfer:**

```bash
# Compress during transfer
scp -C file.txt user@server:/path/

# -C = compression (faster on slow connections)
```

### Identity File

**Use specific key:**

```bash
# Use specific SSH key
scp -i ~/.ssh/id_ed25519 file.txt user@server:/path/

# -i = identity (SSH key file)
```

---

## 🔧 Troubleshooting

### Permission Denied

**Check SSH access:**

```bash
# Test SSH connection first
ssh user@server

# Ensure SSH works before using scp
```

### Connection Timeout

**Check network:**

```bash
# Test connectivity
ping server

# Verify server is reachable
```

---

## 📝 Summary

This guide covered scp usage, secure file copying, and remote file transfer for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[rsync Guide](Linux-rsync-Guide)** - Advanced file synchronization
- **[SSH Configuration](Linux-SSH-Configuration)** - SSH setup
- **[ssh-keygen Guide](Linux-ssh-keygen-Guide)** - SSH keys
- **scp Documentation**: `man scp`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

