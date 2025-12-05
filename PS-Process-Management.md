# PS (Process Status) Troubleshooting for Beginners

## Table of Contents

1. [:pencil: What is ps?](#pencil-what-is-ps)
2. [:zap: Basic Commands](#zap-basic-commands)
   - [Getting Help](#getting-help)
   - [Check Version](#check-version)
5. [:mag: Viewing Processes](#mag-viewing-processes)
   - [List All Processes (Standard Format)](#list-all-processes-(standard-format))
   - [List All Processes (Unix Format)](#list-all-processes-(unix-format))
   - [List All Processes (Simple Format)](#list-all-processes-(simple-format))
9. [:desktop: Finding Specific Processes](#desktop-finding-specific-processes)
   - [Find Process by Name](#find-process-by-name)
   - [Find Process by PID](#find-process-by-pid)
   - [Find Processes by User](#find-processes-by-user)
   - [Find Process by Command](#find-process-by-command)
14. [:family: Process Trees](#family-process-trees)
   - [Show Process Tree](#show-process-tree)
   - [Show Process Tree for Specific Process](#show-process-tree-for-specific-process)
17. [:chart_with_upwards_trend: Sorting Processes](#chart_with_upwards_trend-sorting-processes)
   - [Sort by CPU Usage](#sort-by-cpu-usage)
   - [Sort by Memory Usage](#sort-by-memory-usage)
   - [Sort by PID](#sort-by-pid)
   - [Sort by Start Time](#sort-by-start-time)
22. [:wrench: Custom Output Formats](#wrench-custom-output-formats)
   - [Custom Columns](#custom-columns)
   - [Show Full Command Line](#show-full-command-line)
25. [:bulb: Common Troubleshooting Scenarios](#bulb-common-troubleshooting-scenarios)
   - [Scenario 1: High CPU Usage](#scenario-1-high-cpu-usage)
   - [Scenario 2: High Memory Usage](#scenario-2-high-memory-usage)
   - [Scenario 3: Find Process Using Port](#scenario-3-find-process-using-port)
   - [Scenario 4: Process Won't Die](#scenario-4-process-wont-die)
   - [Scenario 5: Find All Processes for a User](#scenario-5-find-all-processes-for-a-user)
   - [Scenario 6: Monitor Process Over Time](#scenario-6-monitor-process-over-time)
   - [Scenario 7: Find Process by Partial Name](#scenario-7-find-process-by-partial-name)
   - [Scenario 8: Process Tree for Troubleshooting](#scenario-8-process-tree-for-troubleshooting)
34. [:keyboard: Quick Reference](#keyboard-quick-reference)
   - [Basic Commands](#basic-commands)
   - [Finding Processes](#finding-processes)
   - [Process Trees](#process-trees)
   - [Sorting](#sorting)
   - [Top Processes](#top-processes)
   - [Custom Output](#custom-output)
41. [:link: Related Commands](#link-related-commands)
   - [pgrep - Find Process by Name](#pgrep-find-process-by-name)
   - [pkill - Kill Process by Name](#pkill-kill-process-by-name)
   - [kill - Kill Process by PID](#kill-kill-process-by-pid)
   - [top / htop - Interactive Process Monitor](#top-htop-interactive-process-monitor)
46. [Summary](#summary)

---


## :pencil: What is ps?

- `ps` (Process Status) displays information about running processes
- Shows what programs are currently running on your system
- Essential for troubleshooting, monitoring, and managing processes
- Part of the `procps-ng` package (usually pre-installed)

**What ps can do:**
- List all running processes
- Show process details (CPU, memory, PID, etc.)
- Find specific processes
- Display process trees (parent-child relationships)
- Sort processes by resource usage
- Filter processes by user, command, etc.

**Process basics:**
- Every running program is a process
- Each process has a unique Process ID (PID)
- Processes have a parent process (PPID)
- Processes use CPU and memory resources

---

## :zap: Basic Commands

### Getting Help

```bash
ps --help
```

Shows available ps options (note: ps has multiple syntax styles).

### Check Version

```bash
ps --version
```

Shows the version of ps (procps-ng).

---

## :mag: Viewing Processes

### List All Processes (Standard Format)

```bash
ps aux
```

**What this does:**
- Shows all processes for all users
- Uses BSD-style syntax (a = all users, u = user format, x = processes without TTY)
- Most commonly used ps command

**Example output:**
```
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.0  0.0  40280 25084 ?        Ss   07:33   0:05 /usr/lib/systemd/systemd --switched-root --system --deserialize=59 rhgb
root           2  0.0  0.0      0     0 ?        S    07:33   0:00 [kthreadd]
root           3  0.0  0.0      0     0 ?        S    07:33   0:00 [pool_workqueue_release]
matt        2024 71.3  1.3 2587856 862828 tty2   S<l+ 07:34 333:08 qs
```

**What each column means:**
- **USER:** User who owns the process
- **PID:** Process ID (unique identifier)
- **%CPU:** CPU usage percentage
- **%MEM:** Memory usage percentage
- **VSZ:** Virtual memory size (KB)
- **RSS:** Resident Set Size - physical memory used (KB)
- **TTY:** Terminal associated with process (? = no terminal)
- **STAT:** Process state (see below)
- **START:** Time process started
- **TIME:** CPU time used
- **COMMAND:** Command that started the process

**Process states (STAT):**
- `R` - Running or runnable
- `S` - Interruptible sleep (waiting for event)
- `D` - Uninterruptible sleep (usually I/O)
- `Z` - Zombie (terminated but not reaped)
- `T` - Stopped (by job control or debugger)
- `I` - Idle kernel thread
- Additional flags:
- `<` - High priority
- `N` - Low priority
- `L` - Pages locked in memory
- `s` - Session leader
- `l` - Multi-threaded
- `+` - Foreground process group

---

### List All Processes (Unix Format)

```bash
ps -ef
```

**What this does:**
- Shows all processes in Unix-style format
- Different column layout than `ps aux`
- Commonly used on some systems

**Example output:**
```
UID          PID    PPID  C STIME TTY          TIME CMD
root           1       0  0 07:33 ?        00:00:05 /usr/lib/systemd/systemd --switched-root --system --deserialize=59 rhgb
root           2       0  0 07:33 ?        00:00:00 [kthreadd]
root           3       2  0 07:33 ?        00:00:00 [pool_workqueue_release]
```

**What each column means:**
- **UID:** User ID
- **PID:** Process ID
- **PPID:** Parent Process ID
- **C:** CPU utilization
- **STIME:** Start time
- **TTY:** Terminal
- **TIME:** CPU time
- **CMD:** Command

---

### List All Processes (Simple Format)

```bash
ps -e
```

**What this does:**
- Shows all processes (every process)
- Minimal output (PID and command)
- Quick overview

**With custom format:**
```bash
ps -e --format=pid,comm,args
```

**Example output:**
```
    PID COMMAND         COMMAND
      1 systemd         /usr/lib/systemd/systemd --switched-root --system --deserialize=59 rhgb
      2 kthreadd        [kthreadd]
      3 pool_workqueue_ [pool_workqueue_release]
```

---

## :desktop: Finding Specific Processes

### Find Process by Name

```bash
ps aux | grep processname
```

**What this does:**
- Searches for processes matching the name
- Uses grep to filter ps output
- Case-sensitive by default

**Example:**
```bash
ps aux | grep sshd
```

**Case-insensitive:**
```bash
ps aux | grep -i processname
```

**Note:** The grep command itself will appear in results. To exclude it:
```bash
ps aux | grep -v grep | grep processname
```

Or use pgrep (see below).

---

### Find Process by PID

```bash
ps -p 1234
```

**What this does:**
- Shows information about process with PID 1234
- Useful when you know the PID

**With custom format:**
```bash
ps -p 1 -o pid,ppid,cmd
```

**Example output:**
```
    PID    PPID CMD
      1       0 /usr/lib/systemd/systemd --switched-root --system --deserialize=59 rhgb
```

---

### Find Processes by User

```bash
ps -u username
```

**What this does:**
- Shows all processes owned by a specific user
- Useful for monitoring user activity

**Example:**
```bash
ps -u matt
```

**Current user:**
```bash
ps -u $(whoami)
```

**Multiple users:**
```bash
ps -u user1,user2
```

---

### Find Process by Command

```bash
ps -C commandname
```

**What this does:**
- Finds processes by command name
- Exact match (not partial)

**Example:**
```bash
ps -C sshd
```

---

## :family: Process Trees

### Show Process Tree

```bash
ps --forest
```

**What this does:**
- Shows processes in a tree format
- Displays parent-child relationships
- Visual representation of process hierarchy

**Example output:**
```
    PID TTY          TIME CMD
 782428 ?        00:00:02 nautilus
 772127 ?        00:00:00 bwrap
 772128 ?        00:00:00  \_ xdg-dbus-proxy
 772115 ?        00:00:00 bwrap
 772131 ?        00:00:00  \_ bwrap
 772132 ?        00:00:05      \_ github-desktop
 772139 ?        00:00:00      |   \_ github-desktop
 772332 ?        00:00:07      |   |   \_ github-desktop
```

**What this shows:**
- Parent processes at the top
- Child processes indented with `\_`
- Process hierarchy relationships

**With more details:**
```bash
ps auxf
```

The `f` flag shows a forest (tree) view with full details.

---

### Show Process Tree for Specific Process

```bash
ps --forest -p 1234
```

**What this does:**
- Shows the process tree starting from PID 1234
- Includes parent and child processes

---

## :chart_with_upwards_trend: Sorting Processes

### Sort by CPU Usage

```bash
ps aux --sort=-%cpu
```

**What this does:**
- Sorts processes by CPU usage (highest first)
- `-` before `%cpu` means descending order
- Useful for finding CPU hogs

**Top CPU users:**
```bash
ps aux --sort=-%cpu | head -10
```

**Example output:**
```
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
matt        2024 71.3  1.3 2587856 862828 tty2   S<l+ 07:34 333:08 qs
matt      768621 18.0  1.8 1480520040 1202296 ?  R<l  14:02  14:14 /usr/share/cursor/cursor --type=zygote
matt      774101  7.9  1.2 1445728428 810780 ?   S<l  14:13   5:22 /opt/microsoft/msedge-dev/msedge
```

---

### Sort by Memory Usage

```bash
ps aux --sort=-%mem
```

**What this does:**
- Sorts processes by memory usage (highest first)
- Useful for finding memory hogs

**Top memory users:**
```bash
ps aux --sort=-%mem | head -10
```

**Example output:**
```
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
matt      768621 18.0  1.8 1480520040 1200936 ?  R<l  14:02  14:14 /usr/share/cursor/cursor --type=zygote
matt        3030  5.8  1.4 1472409936 925732 ?   Sl   07:34  27:15 /proc/self/exe --type=renderer
matt        2024 71.3  1.3 2587856 862828 tty2   S<l+ 07:34 333:08 qs
```

---

### Sort by PID

```bash
ps aux --sort=pid
```

**What this does:**
- Sorts processes by Process ID (lowest first)
- Useful for chronological ordering (PIDs are assigned sequentially)

---

### Sort by Start Time

```bash
ps aux --sort=start
```

**What this does:**
- Sorts processes by start time
- Oldest processes first

---

## :wrench: Custom Output Formats

### Custom Columns

```bash
ps -e --format=pid,user,comm,%cpu,%mem,etime
```

**What this does:**
- Shows only specified columns
- Custom format for specific needs

**Available format specifiers:**
- `pid` - Process ID
- `ppid` - Parent Process ID
- `user` - User name
- `comm` - Command name
- `args` - Full command with arguments
- `%cpu` - CPU usage
- `%mem` - Memory usage
- `rss` - Resident Set Size
- `vsz` - Virtual memory size
- `stat` - Process state
- `etime` - Elapsed time
- `start` - Start time
- `time` - CPU time

**Example:**
```bash
ps -e --format=pid,user,comm,%cpu,%mem
```

---

### Show Full Command Line

```bash
ps auxww
```

**What this does:**
- Shows full command line (no truncation)
- `ww` = unlimited width
- Useful when commands are truncated

---

## :bulb: Common Troubleshooting Scenarios

### Scenario 1: High CPU Usage

**Problem:** System is slow, CPU usage is high.

**Solution:**
1. Find top CPU users:
   ```bash
   ps aux --sort=-%cpu | head -10
   ```

2. Check specific process:
   ```bash
   ps -p 1234 -o pid,%cpu,%mem,cmd
   ```

3. Monitor in real-time:
   ```bash
   watch -n 1 'ps aux --sort=-%cpu | head -10'
   ```

---

### Scenario 2: High Memory Usage

**Problem:** System is running out of memory.

**Solution:**
1. Find top memory users:
   ```bash
   ps aux --sort=-%mem | head -10
   ```

2. Check total memory usage:
   ```bash
   ps aux --sort=-%mem | awk '{sum+=$6} END {print sum/1024 " MB"}'
   ```

3. Find processes using most memory:
   ```bash
   ps aux --sort=-%mem | head -20
   ```

---

### Scenario 3: Find Process Using Port

**Problem:** Port is in use, need to find the process.

**Solution:**
1. Find process using port (combine with ss):
   ```bash
   sudo ss -tlnp | grep :80
   ```

2. Or use lsof:
   ```bash
   sudo lsof -i :80
   ```

3. Then check the process:
   ```bash
   ps -p $(sudo lsof -t -i :80)
   ```

---

### Scenario 4: Process Won't Die

**Problem:** Process is stuck, kill command doesn't work.

**Solution:**
1. Check process state:
   ```bash
   ps -p 1234 -o pid,stat,cmd
   ```

2. Check if it's a zombie:
   ```bash
   ps aux | grep -i zombie
   ```

3. Find parent process:
   ```bash
   ps -p 1234 -o pid,ppid,cmd
   ```

4. Kill parent if needed:
   ```bash
   kill -9 1234
   ```

---

### Scenario 5: Find All Processes for a User

**Problem:** Need to see all processes owned by a user.

**Solution:**
```bash
ps -u username
```

**With details:**
```bash
ps aux -u username
```

**Count processes:**
```bash
ps -u username | wc -l
```

---

### Scenario 6: Monitor Process Over Time

**Problem:** Need to watch a process's resource usage.

**Solution:**
```bash
watch -n 1 'ps -p 1234 -o pid,%cpu,%mem,etime,cmd'
```

Updates every second.

**Or use a loop:**
```bash
while true; do clear; ps -p 1234 -o pid,%cpu,%mem,etime,cmd; sleep 1; done
```

---

### Scenario 7: Find Process by Partial Name

**Problem:** Need to find processes with similar names.

**Solution:**
```bash
ps aux | grep -i partialname
```

**Exclude grep itself:**
```bash
ps aux | grep -v grep | grep -i partialname
```

**Or use pgrep:**
```bash
pgrep -a partialname
```

---

### Scenario 8: Process Tree for Troubleshooting

**Problem:** Need to understand process relationships.

**Solution:**
```bash
ps --forest -u username
```

Shows all processes for user in tree format.

**For specific process:**
```bash
ps --forest -p 1234
```

---

## :keyboard: Quick Reference

### Basic Commands
```bash
ps aux                    # All processes (BSD style)
ps -ef                    # All processes (Unix style)
ps -e                     # All processes (simple)
ps -e --format=pid,comm   # Custom format
```

### Finding Processes
```bash
ps aux | grep name        # Find by name
ps -p 1234                # Find by PID
ps -u username            # Find by user
ps -C commandname         # Find by command
```

### Process Trees
```bash
ps --forest               # Tree view
ps auxf                   # Tree with details
ps --forest -p 1234      # Tree for specific process
```

### Sorting
```bash
ps aux --sort=-%cpu       # Sort by CPU (high to low)
ps aux --sort=-%mem       # Sort by memory (high to low)
ps aux --sort=pid         # Sort by PID
ps aux --sort=start       # Sort by start time
```

### Top Processes
```bash
ps aux --sort=-%cpu | head -10    # Top 10 CPU users
ps aux --sort=-%mem | head -10    # Top 10 memory users
```

### Custom Output
```bash
ps -e --format=pid,user,comm,%cpu,%mem
ps auxww                    # Full command line (no truncation)
```

---

## :link: Related Commands

### pgrep - Find Process by Name

```bash
pgrep processname
```

**What this does:**
- Finds PIDs of processes matching the name
- Returns only PIDs (useful for scripts)

**With process names:**
```bash
pgrep -a processname
```

Shows PID and command.

---

### pkill - Kill Process by Name

```bash
pkill processname
```

**What this does:**
- Kills processes by name
- Sends TERM signal by default

**Force kill:**
```bash
pkill -9 processname
```

---

### kill - Kill Process by PID

```bash
kill 1234
```

**Force kill:**
```bash
kill -9 1234
```

**See kill signals:**
```bash
kill -l
```

---

### top / htop - Interactive Process Monitor

```bash
top
```

**What this does:**
- Interactive real-time process monitor
- Updates continuously
- Can sort, filter, and kill processes

**htop (if installed):**
```bash
htop
```

More user-friendly version of top.

---

## Summary

This guide covered:

1. **Basic Commands:**
- `ps aux` - Most common format
- `ps -ef` - Unix format
- `ps -e` - Simple format

2. **Finding Processes:**
- By name (grep)
- By PID
- By user
- By command

3. **Process Trees:**
- Tree view with `--forest`
- Parent-child relationships

4. **Sorting:**
- By CPU usage
- By memory usage
- By PID or start time

5. **Custom Output:**
- Custom columns
- Full command lines

6. **Troubleshooting Scenarios:**
- High CPU/memory usage
- Finding processes
- Process monitoring
- Process trees

**Next Steps:**
- Practice with `ps aux | grep` to find processes
- Use `top` or `htop` for interactive monitoring
- Combine with `kill` to manage processes
- Learn about process signals and states

---

*For system resource monitoring, see the [Free & Top System Resource Monitoring Guide](Free-Top-Resource-Monitoring). For network connections, see the [SS Network Troubleshooting Guide](SS-Network-Troubleshooting).*

