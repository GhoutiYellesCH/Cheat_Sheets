---
tags:
  - cheat-sheet
  - syslog
  - networking
  - basics
---
# 🛰️ Syslog Cheat Sheet

## 📌 Syslog Basics

- **Protocol:** Syslog
    
- **Layer:** Application (Layer 7, OSI model)
    
- **Type:** Logging and message transport
    
- **Default Port:**
    
    - UDP/514 (most common)
        
    - TCP/514 (reliable delivery)
        
    - TCP/6514 with TLS (secure syslog, RFC 5425)
        
- **Usage:** Transport system logs and events from devices (routers, firewalls, servers, applications) to a centralized Syslog server.
    

---

## 📑 Syslog Message Format

1. **PRI (Priority Value)**
    
    - Encoded as: `Facility * 8 + Severity`
        
    - Example: `<34>`
        
2. **HEADER**
    
    - Timestamp (`Mmm dd hh:mm:ss`)
        
    - Hostname or IP
        
3. **MSG (Message Content)**
    
    - Tag (process/service name)
        
    - Message text
        

**Example:**

```text
<34> Oct 11 22:14:15 myhost sshd[12345]: Failed password for user root
```

---

## 🚦 Syslog Facilities

- **0** – kernel messages
    
- **1** – user-level messages
    
- **2** – mail system
    
- **3** – system daemons
    
- **4** – security/auth
    
- **5** – syslog itself
    
- **6** – line printer subsystem
    
- **7** – network news subsystem
    
- **8** – UUCP subsystem
    
- **9** – clock daemon
    
- **10** – security/auth (private)
    
- **11** – FTP daemon
    
- **16–23** – local use (local0 – local7)
    

---

## 🚦 Syslog Severities

- **0 – Emergency**: system unusable
    
- **1 – Alert**: immediate action needed
    
- **2 – Critical**: critical condition
    
- **3 – Error**: error condition
    
- **4 – Warning**: warning condition
    
- **5 – Notice**: normal but significant
    
- **6 – Informational**: informational message
    
- **7 – Debug**: debug-level message
    

---

## ⚙️ Useful Commands

### 🔍 Linux

```bash
# View system log
tail -f /var/log/syslog

# View authentication log
tail -f /var/log/auth.log

# Send test syslog message
logger "Test syslog message from $(hostname)"
```

### 🖥️ Windows

- Windows doesn’t natively use Syslog (it uses Event Viewer), but agents (e.g., Snare, NXLog) can forward events to a Syslog server.
    

---

## 🧠 Key Notes

- Syslog is **not encrypted** by default → use **TLS (port 6514)** for security.
    
- Widely used in **SIEM, monitoring, and forensic analysis**.
    
- Uses **Facility + Severity** for filtering and categorization.
    
- Supported by almost all **network devices and Unix-like systems**.
