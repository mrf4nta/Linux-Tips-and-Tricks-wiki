# Free & Top System Resource Monitoring for Beginners

## Table of Contents

1. [:pencil: What are free and top?](#pencil-what-are-free-and-top)
2. [:zap: FREE Commands](#zap-free-commands)
   - [Show Memory Usage](#show-memory-usage)
   - [Show Human-Readable Format](#show-human-readable-format)
   - [Show Memory in Megabytes](#show-memory-in-megabytes)
   - [Show Continuous Updates](#show-continuous-updates)
7. [:desktop: TOP Commands](#desktop-top-commands)
   - [Start Top](#start-top)
   - [Top Output Explained](#top-output-explained)
   - [Top Interactive Commands](#top-interactive-commands)
   - [Run Top in Batch Mode](#run-top-in-batch-mode)
   - [Show Specific Number of Processes](#show-specific-number-of-processes)
13. [:bulb: Common Troubleshooting](#bulb-common-troubleshooting)
   - [Check Memory Usage](#check-memory-usage)
   - [Find High CPU Processes](#find-high-cpu-processes)
   - [Find High Memory Processes](#find-high-memory-processes)
   - [Monitor Memory Continuously](#monitor-memory-continuously)
   - [Check System Load](#check-system-load)
19. [:link: Alternative: htop](#link-alternative-htop)
20. [:keyboard: Quick Reference](#keyboard-quick-reference)
   - [Free Commands](#free-commands)
   - [Top Commands](#top-commands)
   - [Top Interactive Keys](#top-interactive-keys)
24. [Summary](#summary)

---


## :pencil: What are free and top?

- `free` shows memory (RAM) usage information
- `top` displays real-time system resource usage (CPU, memory, processes)
- Essential tools for monitoring system performance
- Both are usually pre-installed on Linux systems

**What free can do:**
- Show total, used, and free memory
- Display swap usage
- Show buffer and cache usage
- Help identify memory issues

**What top can do:**
- Display real-time CPU and memory usage
- Show running processes
- Sort processes by resource usage
- Kill processes
- Monitor system load

---

## :zap: FREE Commands

### Show Memory Usage

```bash
free
```

**What this does:**
- Shows memory usage in kilobytes
- Displays total, used, free, shared, buff/cache, and available memory
- Shows swap usage

**Example output:**
```
               total        used        free      shared  buff/cache   available
Mem:            62Gi        11Gi        20Gi       720Mi        31Gi        50Gi
Swap:           62Gi       228Ki        62Gi
```

**What each field means:**
- **total:** Total installed memory
- **used:** Memory currently in use
- **free:** Unused memory
- **shared:** Memory used by tmpfs
- **buff/cache:** Memory used for buffers and cache
- **available:** Memory available for new processes
- **Swap:** Disk space used as virtual memory

---

### Show Human-Readable Format

```bash
free -h
```

**What this does:**
- Shows memory in human-readable units (KB, MB, GB, TB)
- Much easier to read
- Most commonly used free command

**Example output:**
```
               total        used        free      shared  buff/cache   available
Mem:            62Gi        11Gi        20Gi       720Mi        31Gi        50Gi
Swap:           62Gi       228Ki        62Gi
```

---

### Show Memory in Megabytes

```bash
free -m
```

**What this does:**
- Shows memory in megabytes
- Useful for scripting

---

### Show Continuous Updates

```bash
free -h -s 2
```

**What this does:**
- Updates every 2 seconds
- Useful for monitoring memory changes
- Exit with Ctrl+C

---

## :desktop: TOP Commands

### Start Top

```bash
top
```

**What this does:**
- Starts interactive process monitor
- Shows real-time system information
- Updates continuously
- Press `q` to quit

**What you'll see:**
- System uptime and load average
- CPU usage breakdown
- Memory usage
- List of processes sorted by CPU usage

---

### Top Output Explained

**Header (top section):**
```
top - 15:22:50 up  7:49,  4 users,  load average: 2.64, 2.97, 2.03
Tasks: 566 total,   2 running, 563 sleeping,   0 stopped,   1 zombie
%Cpu(s):  4.0 us,  1.6 sy,  0.0 ni, 94.0 id,  0.0 wa,  0.4 hi,  0.0 si,  0.0 st 
MiB Mem :  63842.0 total,  20903.7 free,  11643.7 used,  32729.5 buff/cache     
MiB Swap:  63842.0 total,  63841.8 free,      0.2 used.  52198.4 avail Mem 
```

**What it shows:**
- **Load average:** System load (1min, 5min, 15min)
- **Tasks:** Process counts (total, running, sleeping, stopped, zombie)
- **CPU:** CPU usage breakdown
- `us` - User space
- `sy` - System (kernel)
- `ni` - Nice (low priority)
- `id` - Idle
- `wa` - Wait I/O
- `hi` - Hardware interrupts
- `si` - Software interrupts
- `st` - Steal time (virtualization)

**Process list:**
- **PID:** Process ID
- **USER:** Process owner
- **PR:** Priority
- **NI:** Nice value
- **VIRT:** Virtual memory
- **RES:** Resident memory (physical)
- **SHR:** Shared memory
- **S:** Status (R=Running, S=Sleeping, Z=Zombie)
- **%CPU:** CPU usage percentage
- **%MEM:** Memory usage percentage
- **TIME+:** CPU time used
- **COMMAND:** Command name

---

### Top Interactive Commands

While top is running, press these keys:

- `q` - Quit
- `h` - Help
- `k` - Kill process (enter PID)
- `r` - Renice process (change priority)
- `f` - Fields (choose what to display)
- `o` - Order by (change sort field)
- `P` - Sort by CPU usage
- `M` - Sort by memory usage
- `T` - Sort by time
- `u` - Filter by user
- `1` - Show all CPUs
- `W` - Save configuration

---

### Run Top in Batch Mode

```bash
top -b -n 1
```

**What this does:**
- Runs top once and exits (batch mode)
- Useful for scripting
- `-n 1` means run once

---

### Show Specific Number of Processes

```bash
top -n 20
```

**What this does:**
- Shows top 20 processes
- Useful for quick overview

---

## :bulb: Common Troubleshooting

### Check Memory Usage

```bash
free -h
```

Quick memory overview.

---

### Find High CPU Processes

```bash
top
```

Then press `P` to sort by CPU usage.

---

### Find High Memory Processes

```bash
top
```

Then press `M` to sort by memory usage.

---

### Monitor Memory Continuously

```bash
watch -n 1 free -h
```

Updates every second.

---

### Check System Load

```bash
top
```

Look at load average in header.

**Load average interpretation:**
- For single-core CPU: 1.0 = 100% utilization
- For 4-core CPU: 4.0 = 100% utilization
- Above 1.0 per core = system is overloaded

---

## :link: Alternative: htop

If `htop` is installed:

```bash
htop
```

**What this does:**
- More user-friendly version of top
- Color-coded display
- Easier navigation
- Better visual representation

**Install htop:**
- Fedora: `sudo dnf install htop`
- Arch: `sudo pacman -S htop`
- Debian: `sudo apt install htop`

---

## :keyboard: Quick Reference

### Free Commands
```bash
free                    # Memory usage (KB)
free -h                 # Human-readable
free -m                 # Megabytes
free -h -s 2            # Update every 2 seconds
```

### Top Commands
```bash
top                     # Interactive monitor
top -b -n 1             # Batch mode (one run)
top -u username          # Filter by user
```

### Top Interactive Keys
```
q - Quit
P - Sort by CPU
M - Sort by memory
k - Kill process
h - Help
```

---

## Summary

This guide covered:

1. **Free:**
- Memory usage display
- Human-readable format
- Continuous monitoring

2. **Top:**
- Interactive process monitor
- CPU and memory monitoring
- Process management
- Sorting and filtering

3. **Troubleshooting:**
- Finding resource hogs
- Monitoring system load
- Memory usage checks

**Next Steps:**
- Practice with `free -h` for quick memory checks
- Use `top` to monitor system in real-time
- Install `htop` for better experience
- Combine with `ps` for detailed process information

---

*For process management, see the [PS Process Management Guide](PS-Process-Management). For system services, see the [Systemctl Troubleshooting Guide](Systemctl-Troubleshooting).*

