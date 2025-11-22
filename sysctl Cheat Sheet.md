---
tags:
  - cheat-sheet
  - linux
  - kernel
  - basics
---
# 🛰️ sysctl Cheat Sheet

## 📌 sysctl Basics

- **Command:** `sysctl`  
- **Purpose:** View and modify **kernel parameters** at runtime.  
- **Config File:** `/etc/sysctl.conf` or drop-in files under `/etc/sysctl.d/`.  
- **Scope:** Networking, memory, file system, process limits, security tuning.  

---

## ⚙️ Viewing Parameters

```bash
# Show all kernel parameters
sysctl -a

# Search for a parameter
sysctl -a | grep <keyword>

# Show value of a specific parameter
sysctl <parameter>
````

**Example:**

```bash
sysctl net.ipv4.ip_forward
```

---

## 🛠️ Setting Parameters

```bash
# Set parameter temporarily (lost on reboot)
sysctl -w <parameter>=<value>

# Example: Enable IP forwarding
sysctl -w net.ipv4.ip_forward=1
```

---

## 💾 Persistent Configuration

1. Edit `/etc/sysctl.conf` or add a new file in `/etc/sysctl.d/`
    
    ```
    net.ipv4.ip_forward = 1
    ```
    
2. Reload configuration without reboot:
    
    ```bash
    sysctl -p
    ```
    
3. Load specific config file:
    
    ```bash
    sysctl -p /etc/sysctl.d/custom.conf
    ```
    

---

## 📑 Common sysctl Parameters

### 🔹 Networking

- `net.ipv4.ip_forward` → Enable routing (0 = off, 1 = on)
    
- `net.ipv4.conf.all.rp_filter` → Reverse path filtering (anti-spoofing)
    
- `net.ipv4.tcp_syncookies` → Protect against SYN floods
    
- `net.ipv4.icmp_echo_ignore_all` → Ignore all ICMP echo (ping)
    

### 🔹 File Descriptors & Limits

- `fs.file-max` → Max open file handles system-wide
    
- `fs.inotify.max_user_watches` → Inotify watches per user
    

### 🔹 Memory

- `vm.swappiness` → Swap tendency (0 = avoid, 100 = aggressive)
    
- `vm.overcommit_memory` → Control memory overcommit policy
    

### 🔹 Security

- `kernel.kptr_restrict` → Restrict kernel pointer exposure
    
- `kernel.dmesg_restrict` → Restrict `dmesg` to root only
    
- `net.ipv4.conf.all.accept_redirects` → Disable ICMP redirects for safety
    

---

## 🔍 Useful Commands

```bash
# Backup current sysctl parameters
sysctl -a > sysctl-backup.txt

# Reload sysctl configs after editing
sysctl --system
```

---

## 🧠 Key Notes

- Temporary changes: `sysctl -w` (lost on reboot).
    
- Permanent changes: `/etc/sysctl.conf` or `/etc/sysctl.d/*.conf`.
    
- Safer to add new configs in `/etc/sysctl.d/` instead of editing the main file.
    
- Misconfigurations (e.g., IP forwarding, ICMP) can impact system security.