---
tags:
  - cheat-sheet
  - proxy
  - networking
---
# 🛰️ Transparent Proxy Cheat Sheet

## 📌 Transparent Proxy Basics

- **Definition:** A proxy server that intercepts client requests without requiring explicit proxy configuration on the client.  
- **Layer:** Application Layer (Layer 7, OSI model)  
- **Type:** Interception proxy (transparent = invisible to client)  
- **Main Use Cases:**  
  - Caching (speed up browsing)  
  - Content filtering (schools, companies, ISPs)  
  - Monitoring traffic  
  - Enforcing policies  

---

## ⚙️ How It Works

1. Client → makes normal HTTP/HTTPS request (no proxy settings).  
2. Gateway/Router → redirects traffic (e.g., via NAT or policy routing).  
3. Proxy → intercepts, optionally modifies/logs, forwards request to destination.  
4. Destination Server → responds as normal.  

- **Client perspective:** No knowledge of proxy.  
- **Server perspective:** Sees requests coming from proxy, not client.  

---

## 📑 Key Features

- **No client configuration required** (hence "transparent").  
- **Can log or filter traffic** without client awareness.  
- **Can cache responses** for performance.  
- **Can perform SSL interception** (MITM with certificate injection).  

---

## 🔑 Common Tools / Software

- **Squid** → Popular caching proxy (supports transparent mode).  
- **Nginx / HAProxy** → Can act as reverse + transparent proxy.  
- **iptables / nftables** → Redirect traffic to proxy port.  

Example (Linux iptables):  
```bash
# Redirect HTTP traffic (port 80) to local proxy port 3128
iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 3128
````

---

## 🧩 Transparent Proxy vs Other Proxies

|Proxy Type|Client Config Needed|Typical Use Case|
|---|---|---|
|**Transparent**|❌ No|Caching, monitoring, filtering|
|**Explicit**|✅ Yes|Controlled access, auth|
|**Reverse**|❌ No (for client)|Load balancing, SSL offloading|

---

## ⚠️ Security Considerations

- **Privacy risk** → Users unaware of interception.
    
- **HTTPS interception** → Requires installing proxy’s CA cert (otherwise errors).
    
- **Vulnerabilities** → Proxy may leak or alter data.
    
- **Bypass possible** → Using VPN, Tor, or custom ports.
    

---

## 🧠 Key Notes

- Works best when integrated at **gateway/router level**.
    
- Often deployed by **corporates, ISPs, schools**.
    
- Transparent ≠ invisible to advanced users (they can detect via packet analysis).
    
- For SSL/TLS, becomes **explicit MITM** unless CA cert is installed.
