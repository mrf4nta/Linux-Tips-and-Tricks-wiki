# 🔧 Arch Linux System Recovery Guide

Complete beginner-friendly guide to system recovery on Arch Linux, including chroot, boot repair, and recovery procedures.

---

## 📋 Table of Contents

1. [Chroot into System](#chroot-into-system)
2. [Boot Repair](#boot-repair)
3. [Recovery Procedures](#recovery-procedures)
4. [Data Recovery](#data-recovery)

---

## 🔄 Chroot into System

### Boot from Live USB

**Boot Arch ISO:**

1. Boot from Arch Linux ISO
2. Mount partitions
3. Chroot into system

### Mount Partitions

**Mount system:**

```bash
# Mount root
mount /dev/sda2 /mnt

# Mount EFI (if UEFI)
mount /dev/sda1 /mnt/boot/efi

# Mount other partitions
mount /dev/sda3 /mnt/home
```

### Chroot

**Enter chroot:**

```bash
# Chroot
arch-chroot /mnt

# Now in installed system
```

---

## 🔨 Boot Repair

### Reinstall Bootloader

**GRUB:**

```bash
# Chroot first
arch-chroot /mnt

# Reinstall GRUB
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB

# Regenerate config
grub-mkconfig -o /boot/grub/grub.cfg
```

### Rebuild Initramfs

**Rebuild:**

```bash
# Chroot
arch-chroot /mnt

# Rebuild
mkinitcpio -P
```

---

## 🛠️ Recovery Procedures

### Fix Broken Packages

**Fix packages:**

```bash
# Chroot
arch-chroot /mnt

# Update
pacman -Syu

# Fix broken packages
pacman -S package-name --overwrite "*"
```

### Restore from Backup

**Restore:**

```bash
# Mount backup
mount /dev/backup /mnt/backup

# Restore files
rsync -av /mnt/backup/home/ /mnt/home/
```

---

## 💾 Data Recovery

### Testdisk

**Install testdisk:**

```bash
# Install
sudo pacman -S testdisk

# Run
sudo testdisk
```

### PhotoRec

**Recover files:**

```bash
# Install
sudo pacman -S testdisk

# Run
sudo photorec
```

---

## 📝 Summary

This guide covered chroot, boot repair, recovery, and data recovery.

---

## 🔗 Next Steps

- **[Arch Linux Backup and Restore](Arch-Linux-Backup-and-Restore)** - Backups
- **[Arch Linux Installation Guide](Arch-Linux-Installation-Guide)** - Installation
- **ArchWiki Recovery**: https://wiki.archlinux.org/title/Installation_guide#Chroot

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

