# 🔄 Linux tsort Guide

Complete beginner-friendly guide to tsort on Linux, covering Arch Linux, CachyOS, and other distributions including topological sorting, dependency ordering, and graph sorting.

---

## 📋 Table of Contents

1. [Understanding tsort](#understanding-tsort)
2. [tsort Basics](#tsort-basics)
3. [Dependency Sorting](#dependency-sorting)
4. [Graph Ordering](#graph-ordering)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding tsort

### What is tsort?

**tsort** performs topological sort.

**Uses:**
- **Dependency ordering**: Order items by dependencies
- **Graph sorting**: Sort directed acyclic graphs
- **Build ordering**: Determine build order
- **Task scheduling**: Schedule dependent tasks

**Why it matters:**
- **Dependency resolution**: Resolve dependencies
- **Build systems**: Determine build order
- **Task scheduling**: Schedule tasks

---

## 🔄 tsort Basics

### Sort Dependencies

**Basic usage:**

```bash
# Sort dependencies
tsort dependencies.txt

# Input: pairs of items (A B means A depends on B)
```

### Input Format

**Pair format:**

```bash
# Input format: item1 item2
# Means item1 depends on item2
echo -e "A B\nB C\nC D" | tsort

# Output: D C B A (reverse dependency order)
```

---

## 🔗 Dependency Sorting

### Simple Dependencies

**Basic dependencies:**

```bash
# Simple chain
echo -e "task1 task2\ntask2 task3" | tsort

# Output: task3 task2 task1
```

### Multiple Dependencies

**Complex graph:**

```bash
# Multiple dependencies
echo -e "A B\nA C\nB D\nC D" | tsort

# Sorts by dependencies
```

---

## 📊 Graph Ordering

### Directed Graph

**Graph input:**

```bash
# Graph edges
cat graph.txt | tsort

# Sorts nodes by dependencies
```

### Cycle Detection

**Detects cycles:**

```bash
# Circular dependency
echo -e "A B\nB A" | tsort

# Error: cycle detected
```

---

## 🔧 Troubleshooting

### tsort Not Found

**Check installation:**

```bash
# tsort is part of coreutils
# Usually pre-installed

# Check tsort
which tsort
```

---

## 📝 Summary

This guide covered tsort usage, topological sorting, and dependency ordering for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[sort Guide](Linux-sort-Guide)** - General sorting
- **[Graph Algorithms](Linux-Graph-Algorithms)** - Graph processing
- **tsort Documentation**: `man tsort`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

