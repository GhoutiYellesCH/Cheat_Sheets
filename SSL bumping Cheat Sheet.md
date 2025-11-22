---
tags:
  - cheat-sheet
  - squid
  - ssl
  - proxy
  - networking
---
# 🛰️ SSL Bumping Cheat Sheet

## 📌 SSL Bumping Basics

- **What it is:** Intercepting, decrypting, inspecting, and re-encrypting SSL/TLS traffic by a proxy (e.g., Squid).  
- **Use Case:** Content filtering, logging, DLP (data loss prevention), malware scanning.  
- **Layer:** Application Layer (OSI L7).  
- **Tools:** Squid, HAProxy, Bluecoat, Zscaler.  

---

## ⚙️ SSL Bump Workflow

1. **Client → Proxy**: Client initiates TLS handshake.  
2. **Proxy (Peek/Splice)**: Proxy decides to decrypt or tunnel.  
3. **Proxy (Bump)**: If chosen, proxy forges a certificate signed by its own CA.  
4. **Proxy → Server**: Proxy establishes real TLS session with destination.  
5. **Proxy → Client**: Re-encrypts and forwards traffic.  

---

## 📑 Key Squid Directives

```conf
# Enable SSL bump port
http_port 3129 ssl-bump \
    cert=/etc/squid/certs/myCA.pem \
    key=/etc/squid/certs/myCA.key \
    generate-host-certificates=on dynamic_cert_mem_cache_size=4MB

# SSL bump steps
acl step1 at_step SslBump1
ssl_bump peek step1
ssl_bump bump all
````

---

## 🔍 SSL Bump Actions

- **peek** → Inspect TLS handshake without breaking connection.
    
- **splice** → Allow encrypted traffic to pass untouched.
    
- **bump** → Fully decrypt & re-encrypt traffic.
    
- **terminate** → Drop connection.
    

---

## 🔐 Certificate Setup

```bash
# Generate a private key
openssl genrsa -out myCA.key 2048

# Create CA certificate
openssl req -new -x509 -days 3650 -key myCA.key -out myCA.pem -subj "/CN=MySquidCA"

# Install CA on clients (so they trust the proxy)
```

- Place generated cert & key in `/etc/squid/certs/`.
    
- Clients must trust this **CA** for SSL bump to work silently.
    

---

## 🛠️ Useful Commands

```bash
# Test Squid SSL configuration
squid -k parse

# Reload configuration
squid -k reconfigure

# Monitor SSL handshake in logs
tail -f /var/log/squid/cache.log
```

---

## ⚠️ Risks & Legal Considerations

- Breaks **end-to-end encryption** → introduces MITM risks.
    
- **Privacy concerns**: May expose sensitive data (passwords, banking).
    
- **Legality**: Only deploy in controlled environments (enterprise, lab).
    
- Some apps (e.g., certificate pinning in mobile banking) may fail.
    

---

## 🧠 Key Notes

- Works best in **enterprise** or **controlled lab setups**.
    
- Combine with **ACLs** to selectively bump/splice traffic (e.g., bump HTTPs, splice banking sites).
    
- Requires **client CA trust** for seamless operation.
    
- Monitor carefully to avoid breaking TLS apps.
    