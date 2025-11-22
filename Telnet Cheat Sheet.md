---
tags:
  - cheat-sheet
  - networking
  - telnet
  - basics
---

# 🖥️ Telnet Cheat Sheet

## 🎯 Overview

- **Telnet (TELecommunication NETwork)** → remote terminal protocol.  
- Uses **TCP port 23** by default.  
- Provides **command-line access** to remote systems.  
- **Unencrypted** → insecure for modern use.  
- Replaced in most environments by **SSH (Secure Shell)**.  

---

## 🏷️ Key Properties

- **Protocol**: TCP  
- **Default Port**: 23  
- **RFC**: 854  
- **Authentication**: Plaintext username/password  
- **Encryption**: ❌ None  
- **Main Use Cases**:  
  - Legacy systems  
  - Testing ports/services  
  - Network equipment (older routers/switches)  

---

## 🔐 Security Notes

❌ Sends credentials in plaintext  
❌ Vulnerable to sniffing & MITM attacks  
❌ No integrity or confidentiality  
✅ Only safe in **isolated labs / trusted networks**  

👉 Always prefer **SSH** for remote access.  

---

## 🔍 Wireshark Filters (Telnet)

- `telnet` → Show Telnet traffic  
- `tcp.port == 23` → Default Telnet traffic  
- `tcp contains "login"` → Look for login attempts  
- `tcp contains "password"` → Look for password fields  

---

## 🛠️ Linux / macOS Commands

```bash
# Install telnet client (Debian/Ubuntu)
sudo apt install telnet

# Connect to a host
telnet 192.168.1.10 23

# Connect to check other service ports
telnet google.com 80

# Example: Test web server
GET / HTTP/1.1
Host: google.com
````

---

## 🛠️ Windows Commands

```powershell
# Enable Telnet client (if not installed)
dism /online /Enable-Feature /FeatureName:TelnetClient

# Connect to a host
telnet 192.168.1.10 23

# Test SMTP mail server
telnet mail.example.com 25
```

---

## 📡 Common Telnet Uses

- Remote login to legacy systems
    
- Testing TCP ports (HTTP, SMTP, POP3, etc.)
    
- Debugging network services manually
    
- Configuring older network devices
    

---

## ⌨️ Telnet Client Shortcuts

- `Ctrl + ]` → Enter Telnet command mode
    
- `quit` → Exit session
    
- `status` → Show connection status
    
- `open host port` → Connect to a new server
    

---

## ⚡ When to Use Telnet

✅ Quick & dirty **port/service testing**  
✅ Access to **legacy systems** where SSH isn’t available  
❌ Never use for sensitive data  
❌ Don’t use over the internet

---

## 🧰 Pro Tips

- Use **Telnet** as a **troubleshooting tool**, not as a main remote access method.
    
- To check if a port is open:
    
    ```bash
    telnet <host> <port>
    ```
    
    Example: `telnet smtp.gmail.com 25`
    
- Replace Telnet with **SSH (port 22)** whenever possible.
    
