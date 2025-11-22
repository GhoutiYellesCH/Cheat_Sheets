---
tags:
  - cheat-sheet
  - vpn
  - ssl
  - networking
  - security
---
# 🛰️ SSL VPNs Cheat Sheet

## 📌 SSL VPN Basics

- **Protocol:** Secure Sockets Layer (SSL) / TLS  
- **Layer:** Application Layer (OSI Layer 7)  
- **Type:** Encrypted VPN over HTTPS (port 443 by default)  
- **Use Case:** Secure remote access via browser or client software  

---

## ⚙️ Key Features

- Uses **TLS encryption** (successor of SSL).  
- Runs over **TCP 443** (bypasses firewalls easily).  
- Provides **clientless access** (via browser) or **full network access** (via VPN client).  
- Integrates with **multi-factor authentication (MFA)**.
- Often deployed in **corporate remote access** scenarios.  

---

## 🔑 Modes of Operation

### 🔹 Clientless SSL VPN
- Access via web browser.  
- Limited to web-based applications (HTTP/HTTPS, RDP, SSH via web portal).  
- No need to install software.  

### 🔹 Full Tunnel SSL VPN
- Requires VPN client software.  
- Encrypts all traffic between client and VPN gateway.  
- Provides access to entire internal network.  

---

## 📑 SSL VPN vs IPsec VPN

| Feature            | SSL VPN                      | IPsec VPN                  |
|--------------------|-----------------------------|----------------------------|
| **Port**           | TCP 443 (HTTPS)             | UDP 500, UDP 4500, ESP     |
| **Layer**          | Application Layer           | Network Layer              |
| **Firewall Bypass**| Easy (443 open everywhere)  | Sometimes blocked by NAT   |
| **Client Setup**   | Browser/client              | Dedicated client software  |
| **Performance**    | Higher latency (TCP over TCP) | Usually faster             |

---

## 🔐 Security Considerations

- Use **TLS 1.2+** (avoid SSLv3, TLS 1.0/1.1).  
- Enable **certificate validation** (avoid self-signed certs in prod).  
- Use **MFA/2FA** for stronger authentication.  
- Monitor for **SSL VPN exploits** (e.g., Pulse Secure, Fortinet, Citrix vulnerabilities).  
- Restrict access with **least privilege**.  

---

## ⚙️ Useful Commands & Tools

### 🔍 Checking SSL VPN Ports
```bash
# Test if SSL VPN service is up on port 443
nc -vz vpn.example.com 443
````

### 🖥️ OpenVPN (as SSL VPN Example)

```bash
# Start OpenVPN client
openvpn --config myvpn.ovpn

# Test tunnel connectivity
ping 10.8.0.1
```

### 🌐 Browser-based Access

- Just visit: `https://<vpn-gateway>/`
    
- Login with credentials + MFA
    

---

## 🧠 Key Notes

- SSL VPNs are **firewall/NAT friendly**.
    
- Better suited for **mobile & remote workforce**.
    
- Vulnerable if SSL/TLS is outdated or misconfigured.
    
- Always combine with **IDS/IPS monitoring** for VPN sessions.