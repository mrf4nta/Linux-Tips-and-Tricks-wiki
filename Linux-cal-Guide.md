# 📅 Linux cal Guide

Complete beginner-friendly guide to cal on Linux, covering Arch Linux, CachyOS, and other distributions including calendar display, date viewing, and calendar navigation.

---

## 📋 Table of Contents

1. [cal Basics](#cal-basics)
2. [Calendar Display](#calendar-display)
3. [Date Ranges](#date-ranges)
4. [Year View](#year-view)
5. [Troubleshooting](#troubleshooting)

---

## 📅 cal Basics

### Current Month

**Basic usage:**

```bash
# Show current month
cal

# Displays current month calendar
```

### Specific Month

**Month and year:**

```bash
# Specific month
cal 12 2024

# Shows December 2024
```

---

## 📊 Calendar Display

### Three Months

**Three month view:**

```bash
# Three months
cal -3

# Shows previous, current, next month
```

### Monday First

**Week starts Monday:**

```bash
# Monday first
cal -m

# -m = Monday (week starts Monday)
```

---

## 📆 Date Ranges

### Year Calendar

**Full year:**

```bash
# Full year
cal 2024

# Shows entire year
```

### Julian Calendar

**Julian dates:**

```bash
# Julian calendar
cal -j

# -j = Julian (shows day of year)
```

---

## 🗓️ Year View

### All Months

**Year view:**

```bash
# All 12 months
cal -y

# -y = year (shows all months)
```

### Current Year

**This year:**

```bash
# Current year
cal -y

# Shows all months of current year
```

---

## 🔧 Troubleshooting

### cal Not Found

**Check installation:**

```bash
# cal is part of util-linux
# Usually pre-installed

# Check cal
which cal
```

---

## 📝 Summary

This guide covered cal usage, calendar display, and date viewing for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[date Guide](Linux-date-Guide)** - Date and time commands
- **[timedatectl Guide](Linux-timedatectl-Guide)** - Time management
- **cal Documentation**: `man cal`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

