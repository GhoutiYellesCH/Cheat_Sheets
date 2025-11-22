---
tags:
  - cheat-sheet
  - ssh
  - tcp
  - networking
  - basics
---
# 🔐 SSH Cheat Sheet

## 📌 SSH Basics

- **Protocol:** Secure Shell (SSH)
    
- **Layer:** Application (Layer 7, OSI model)
    
- **Type:** Encrypted remote login & command execution
    
- **Default Port:** TCP/22
    
- **Purpose:** Secure replacement for Telnet, rlogin, rsh, FTP
    

---

## 📑 Key Features

- Encrypted communication (AES, ChaCha20, etc.)
    
- Authentication via password, public/private keys, or certificates
    
- Supports **port forwarding, tunneling, and proxying**
    
- Widely used for **server administration, file transfer (SCP/SFTP), and automation**
    

---

## 🔑 Authentication Methods

- **Password-based** – simple but less secure
    
- **Public key-based** – RSA, Ed25519, ECDSA (preferred)
    
- **Certificate-based** – signed keys for enterprise use
    

**Generate keypair:**

```bash
ssh-keygen -t ed25519 -C "user@host"
```

**Copy public key to server:**

```bash
ssh-copy-id user@host
```

---

## ⚙️ Common SSH Commands

```bash
# Basic login
ssh user@host

# Login with specific port
ssh -p 2222 user@host

# Run a single command remotely
ssh user@host "uptime"

# Use identity file
ssh -i ~/.ssh/id_ed25519 user@host

# Enable agent forwarding
ssh -A user@host
```

---

## 📂 File Transfer

```bash
# Copy file to remote
scp file.txt user@host:/path/

# Copy file from remote
scp user@host:/path/file.txt .

# Sync directories with rsync over SSH
rsync -avz dir/ user@host:/remote/dir/
```

---

## 🌐 Port Forwarding & Tunneling

```bash
# Local port forwarding
ssh -L 8080:localhost:80 user@host

# Remote port forwarding
ssh -R 9090:localhost:22 user@host

# Dynamic port forwarding (SOCKS proxy)
ssh -D 1080 user@host
```

---

## 🛡️ SSH Server (sshd) Config

File: `/etc/ssh/sshd_config`  
Key options:

- `Port 22` → Change default port
    
- `PermitRootLogin no` → Disable root login
    
- `PasswordAuthentication no` → Enforce key-only login
    
- `AllowUsers user1 user2` → Restrict access
    

Restart SSH service after edits:

```bash
sudo systemctl restart ssh
```

---

## 🔍 Useful Linux Commands

```bash
# Check SSH version
ssh -V

# Test connection with verbose
ssh -v user@host

# List known hosts
cat ~/.ssh/known_hosts
```

---

## 🧠 Key Notes

- Use **key-based authentication** for better security.
    
- Always **disable root login** in production.
    
- Use **fail2ban / ufw / iptables** for brute-force protection.
    
- Prefer **Ed25519** keys over RSA for modern security.
    
- SSH also powers **Git, Ansible, Kubernetes access, and tunneling**.
