---
tags:
  - cheat-sheet
  - networking
  - tftp
  - basics
---

# 📂 TFTP Cheat Sheet

## 🎯 Overview

- **TFTP (Trivial File Transfer Protocol)** → simple file transfer protocol.  
- Runs over **UDP port 69**.  
- Used for **bootstrapping**, **firmware upgrades**, **network devices** (routers, switches, VoIP phones).  
- Lightweight alternative to FTP, but **no authentication or encryption** → insecure on open networks.  

---

## 🏷️ Key Properties

- **Protocol**: UDP (port 69)  
- **RFC**: 1350  
- **Block Size**: Default 512 bytes (can be negotiated with RFC 2348 → up to 65464 bytes)  
- **Timeout**: 5 seconds (default, retransmission on timeout)  
- **Modes**:  
  - **netascii** → text (ASCII with newline conversion)  
  - **octet** → binary (raw 8-bit bytes, most common)  
  - **mail** → obsolete  

---

## 📦 TFTP Message Types (Opcodes)

| Opcode | Meaning            |
|--------|--------------------|
| 1      | Read Request (RRQ) |
| 2      | Write Request (WRQ)|
| 3      | Data               |
| 4      | Acknowledgment (ACK)|
| 5      | Error              |
| 6      | Option Acknowledgment (OACK) |

---

## 🔐 Security Notes

❌ No authentication  
❌ No directory listing  
❌ No encryption  
✅ Only file **read/write** by predefined paths  

👉 Always restrict TFTP to **trusted LAN segments**.  

---

## 🔍 Wireshark Filters (TFTP)

- `tftp` → Show all TFTP packets  
- `udp.port == 69` → Capture TFTP traffic  
- `tftp.opcode == 1` → Read requests  
- `tftp.opcode == 2` → Write requests  
- `tftp.opcode == 3` → Data packets  
- `tftp.opcode == 5` → Errors  

---

## 🛠️ Linux Commands

```bash
# Install TFTP client (Debian/Ubuntu)
sudo apt install tftp-hpa

# Connect to TFTP server
tftp 192.168.1.10

# Get a file
tftp> get firmware.bin

# Put a file
tftp> put config.txt

# Exit
tftp> quit
```

## 🖥️ Example TFTP Server (Linux)

```bash
# Install TFTP server 
sudo apt install tftpd-hpa  
# Config file: /etc/default/tftpd-hpa 
TFTP_DIRECTORY="/var/lib/tftpboot" 
TFTP_ADDRESS="0.0.0.0:69" 
TFTP_OPTIONS="--secure"  
# Restart service 
sudo systemctl restart tftpd-hpa
```

---

## ⚡ When to Use TFTP

✅ Booting diskless workstations (PXE boot)  
✅ Firmware upgrades for switches/routers/IoT devices  
✅ Lightweight file transfer in embedded systems  
❌ Not for secure or large-scale file sharing

---

## 🧰 Pro Tips

- Use **octet mode** for binary files (firmware, configs).
    
- Combine with **DHCP + PXE** for network boot setups.
    
- Use **firewall rules** to restrict access to UDP/69.
    
- Prefer **SCP, SFTP, or HTTPS** for secure environments.
