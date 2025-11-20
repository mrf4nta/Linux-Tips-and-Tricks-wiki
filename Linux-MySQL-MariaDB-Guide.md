# 🐬 Linux MySQL/MariaDB Guide

Complete beginner-friendly guide to MySQL and MariaDB on Linux, covering Arch Linux, CachyOS, and other distributions including installation, configuration, and database management.

---

## 📋 Table of Contents

1. [MySQL/MariaDB Installation](#mysqlmariadb-installation)
2. [Initial Configuration](#initial-configuration)
3. [Database Management](#database-management)
4. [Troubleshooting](#troubleshooting)

---

## 📦 MySQL/MariaDB Installation

### Install MariaDB

**Arch/CachyOS:**

```bash
# Install MariaDB
sudo pacman -S mariadb

# Initialize database
sudo mariadb-install-db --user=mysql --basedir=/usr --datadir=/var/lib/mysql

# Enable service
sudo systemctl enable --now mariadb
```

**Debian/Ubuntu:**

```bash
sudo apt install mariadb-server
```

**Fedora:**

```bash
sudo dnf install mariadb-server
```

### Secure Installation

**Secure MariaDB:**

```bash
# Run security script
sudo mysql_secure_installation

# Follow prompts
```

---

## ⚙️ Initial Configuration

### Connect to Database

**Connect:**

```bash
# Connect as root
sudo mysql

# Or
mysql -u root -p
```

### Create User

**Create database user:**

```sql
-- Create user
CREATE USER 'myuser'@'localhost' IDENTIFIED BY 'mypassword';

-- Grant privileges
GRANT ALL PRIVILEGES ON mydb.* TO 'myuser'@'localhost';
FLUSH PRIVILEGES;
```

---

## 💾 Database Management

### Create Database

**Database operations:**

```sql
-- Create database
CREATE DATABASE mydb;

-- Use database
USE mydb;

-- Create table
CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(100));

-- Insert data
INSERT INTO users VALUES (1, 'John');

-- Query
SELECT * FROM users;
```

---

## 🔧 Troubleshooting

### MySQL Not Starting

**Check service:**

```bash
# Check status
systemctl status mariadb

# Check logs
journalctl -u mariadb

# Check data directory
ls -la /var/lib/mysql
```

---

## 📝 Summary

This guide covered MySQL/MariaDB installation, configuration, and database management for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Database Servers](Linux-Database-Servers)** - Database setup
- **[Development Environment](Linux-Development-Environment)** - Development
- **MariaDB**: https://mariadb.org/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

