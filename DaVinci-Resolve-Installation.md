# DaVinci Resolve Installation on Linux

## Introduction

This guide will help you install DaVinci Resolve on various Linux distributions. DaVinci Resolve is a professional video editing software developed by Blackmagic Design.

**Important Note:** Recent versions of Fedora (40 and 41) have switched from using the standard `zlib` library to `zlib-ng-compat` libraries. This change can cause compatibility issues when installing DaVinci Resolve, but there are workarounds available.

### What is zlib and why does it matter?

- **zlib** is a software library used for data compression
- **zlib-ng** is a newer, optimized version of zlib
- Some older software (like DaVinci Resolve) may not be compatible with the new library format
- This guide provides solutions to work around these compatibility issues

---

## Things Change: Understanding the Compatibility Issue

Fedora 40 and Fedora 41 have switched from using the `zlib` library to `zlib-ng-compat` libraries. This change affects DaVinci Resolve installation because the software expects the older library format. However, there are workarounds to get it working. Here's what you can do:

---

## Installation Steps by Distribution

### Fedora 40

**Step 1: Install Required Dependencies**

Open your terminal and run the following command. This will install all the necessary compatibility libraries and development tools that DaVinci Resolve needs to function properly.

```bash
sudo dnf install libxcrypt-compat libcurl libcurl-devel apr apr-utils mesa-libGLU
```

**What each package does:**
- `libxcrypt-compat`: Provides compatibility for older password encryption methods
- `libcurl` and `libcurl-devel`: Networking library and development files (needed for online features)
- `apr` and `apr-utils`: Apache Portable Runtime libraries (used by Resolve for system operations)
- `mesa-libGLU`: OpenGL utility library (needed for graphics rendering)

**Step 2: Enter your password when prompted**

The `sudo` command requires administrator privileges. You'll be asked to enter your user password. Note that when you type your password, nothing will appear on screen (this is normal for security reasons).

**Example output:**
```
[sudo] password for yourusername: 
```

Type your password and press Enter.

---

### Fedora 41

**Step 1: Install Required Dependencies**

For Fedora 41, the required packages are slightly different:

```bash
sudo dnf install libxcrypt-compat libcurl libcurl-devel apr fuse-libs
```

**What each package does:**
- `libxcrypt-compat`: Compatibility library for older encryption methods
- `libcurl` and `libcurl-devel`: Networking libraries
- `apr`: Apache Portable Runtime library
- `fuse-libs`: Filesystem in Userspace libraries (needed for mounting and file operations)

**Step 2: Load NVIDIA Kernel Module (if using NVIDIA graphics)**

If you have an NVIDIA graphics card, you need to load the NVIDIA kernel module:

```bash
sudo modprobe nvidia
```

**What this does:**
- `modprobe` is a command that loads kernel modules (drivers) into the Linux kernel
- `nvidia` is the NVIDIA graphics driver module
- This ensures your NVIDIA GPU is properly recognized by the system

**Note:** If you don't have an NVIDIA graphics card, you can skip this step.

---

### CachyOS

**Step 1: Install FUSE Library**

CachyOS already has most dependencies installed. You only need to install the FUSE library:

```bash
sudo pacman -S fuse2
```

**What this does:**
- `pacman` is the package manager for Arch Linux and CachyOS (CachyOS is based on Arch)
- `-S` flag means "synchronize" (install)
- `fuse2` is the Filesystem in Userspace library version 2

**Step 2: Enter your password when prompted**

You'll be asked for your password to confirm the installation.

---

### PikaOS 4

**Step 1: Install FUSE Library**

PikaOS uses the `apt` package manager (like Ubuntu and Debian):

```bash
sudo apt install libfuse2
```

**What this does:**
- `apt` is the Advanced Package Tool, the package manager for Debian-based systems
- `install` tells apt to install the specified package
- `libfuse2` is the FUSE library version 2

**Step 2: Enter your password when prompted**

Type your password when asked.

---

## Downloading DaVinci Resolve

**Step 1: Visit the Official Download Page**

Go to the official Blackmagic Design download page:
https://www.blackmagicdesign.com/event/davinciresolvedownload

**Step 2: Select Your Version**

- Choose between **DaVinci Resolve** (free version) or **DaVinci Resolve Studio** (paid version with additional features)
- Select the Linux version
- Download the installer file (it will have a `.run` extension)

**Step 3: Locate the Downloaded File**

The file will typically be downloaded to your `~/Downloads` folder. The filename will look something like:
- `DaVinci_Resolve_20.0.1_Linux.run` (free version)
- `DaVinci_Resolve_Studio_20.0.1_Linux.run` (Studio version)

---

## Alternative Installation Method

If the standard installation doesn't work, you can bypass package dependency checks using this method:

**Step 1: Navigate to the Download Directory**

Open your terminal and change to the directory where you downloaded the installer:

```bash
cd ~/Downloads
```

**What this does:**
- `cd` means "change directory"
- `~/Downloads` is the path to your Downloads folder (the `~` symbol represents your home directory)

**Step 2: Make the Installer Executable**

Before running the installer, you need to make it executable:

```bash
chmod +x DaVinci_Resolve_Studio_20.0.1_Linux.run
```

**What this does:**
- `chmod` changes file permissions
- `+x` adds execute permission (allows the file to be run as a program)
- Replace the filename with the actual name of your downloaded file

**Step 3: Run the Installer with Package Check Bypass**

Run the installer with the `SKIP_PACKAGE_CHECK` environment variable set:

```bash
SKIP_PACKAGE_CHECK=1 ./DaVinci_Resolve_Studio_20.0.1_Linux.run
```

**What this does:**
- `SKIP_PACKAGE_CHECK=1` sets an environment variable that tells the installer to skip checking for required packages
- `./` means "run the file in the current directory"
- Replace the filename with your actual installer filename

**Important:** This method bypasses dependency checks, so make sure you've installed all the required packages from the sections above first.

---

## Post-Installation Instructions

After successfully installing DaVinci Resolve, you need to optimize compatibility by moving some problematic libraries.

**Step 1: Navigate to the Resolve Libraries Directory**

```bash
cd /opt/resolve/libs
```

**What this does:**
- `/opt/resolve/libs` is where DaVinci Resolve stores its library files
- `/opt` is a standard directory for optional/third-party software

**Step 2: Create a Directory for Disabled Libraries**

```bash
sudo mkdir disabled-libraries
```

**What this does:**
- `mkdir` creates a new directory
- `disabled-libraries` is the name of the folder where we'll store the problematic libraries
- `sudo` is needed because `/opt/resolve` requires administrator privileges

**Step 3: Move Problematic Libraries**

```bash
sudo mv libglib* libgio* libgmodule* disabled-libraries
```

**What this does:**
- `mv` is the move command
- `libglib*` matches all files starting with "libglib" (the `*` is a wildcard)
- `libgio*` matches all files starting with "libgio"
- `libgmodule*` matches all files starting with "libgmodule"
- These libraries are moved to the `disabled-libraries` folder to prevent conflicts
- Resolve will use the system versions of these libraries instead, which are more compatible

**Why this is necessary:**
These libraries (GLib, GIO, GModule) are part of the GNOME/GTK system libraries. The versions bundled with Resolve may conflict with the versions on your system, especially with the zlib-ng changes. Moving them forces Resolve to use your system's compatible versions.

---

## Verification

**Step 1: Launch DaVinci Resolve**

You can launch DaVinci Resolve from:
- Your application menu (look for "DaVinci Resolve")
- Or from the terminal:

```bash
resolve
```

**Step 2: Check for Errors**

If Resolve launches successfully, the installation is complete! If you encounter errors, check:
- That all dependencies are installed
- That the post-installation library moves were completed
- Your system logs for specific error messages

---

## Troubleshooting

### Common Issues

**Issue: "Command not found" when running sudo commands**
- **Solution:** Make sure you're typing the command correctly and that you have sudo privileges

**Issue: "Permission denied" when running the installer**
- **Solution:** Make sure you've made the installer executable with `chmod +x`

**Issue: Resolve won't launch after installation**
- **Solution:** Verify that all post-installation steps were completed, especially moving the libraries

**Issue: Graphics/display problems**
- **Solution:** Make sure you have the latest graphics drivers installed for your GPU (NVIDIA, AMD, or Intel)

---

## Additional Resources

- [Blackmagic Design Support](https://www.blackmagicdesign.com/support)
- [DaVinci Resolve User Manual](https://documents.blackmagicdesign.com/UserManuals/DaVinci-Resolve-Manual.pdf)

---

## Summary

This guide covered:
1. Understanding the zlib-ng compatibility issue
2. Installing dependencies for different Linux distributions
3. Downloading DaVinci Resolve
4. Running the installer (including bypass method)
5. Post-installation optimization steps
6. Verification and troubleshooting

If you encounter any issues not covered here, please check the official Blackmagic Design support forums or create an issue in this repository's issue tracker.

