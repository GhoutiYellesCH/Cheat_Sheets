---
tags:
  - cheat-sheet
  - proxy
  - squid
  - networking
  - linux
---
# 🛰️ Squid Proxy Cheat Sheet

## 📌 Squid Basics

- **Software:** Squid (open-source caching & forwarding proxy)  
- **Layer:** Application (OSI Layer 7)  
- **Default Port:** 3128 (can be changed)  
- **Functions:**  
  - Web proxy (HTTP, HTTPS, FTP)  
  - Caching web content  
  - Access control (ACLs)  
  - Logging & monitoring  
  - SSL bumping (TLS interception)  

---

## ⚙️ Service Management

```bash
# Start Squid
systemctl start squid

# Stop Squid
systemctl stop squid

# Restart Squid
systemctl restart squid

# Reload config without restart
systemctl reload squid

# Check status
systemctl status squid
````

---

## 📑 Configuration Files

- **Main config:** `/etc/squid/squid.conf`
    
- **Cache storage:** `/var/spool/squid/`
    
- **Access logs:** `/var/log/squid/access.log`
    
- **Cache logs:** `/var/log/squid/cache.log`
    

---

## 🔑 Common Directives in `squid.conf`

```conf
# Listen on port
http_port 3128

# Define ACL (Access Control List)
acl localnet src 192.168.1.0/24

# Allow traffic from ACL
http_access allow localnet

# Deny all other traffic
http_access deny all

# Set cache directory
cache_dir ufs /var/spool/squid 100 16 256

# Define maximum object size (in MB)
maximum_object_size 50 MB
```

---

## 🔍 Access Control Lists (ACLs)

```conf
# Define by source IP
acl mynet src 10.0.0.0/24

# Define by destination domain
acl allowed_domains dstdomain .example.com

# Define by port
acl Safe_ports port 80 443 21

# Allow or deny based on ACL
http_access allow mynet
http_access deny !Safe_ports
```

---

## 🛠️ Useful Commands

```bash
# Test Squid configuration
squid -k parse

# Reload Squid after config changes
squid -k reconfigure

# Clear cache
squid -z

# Rotate logs
squid -k rotate
```

---

## 📊 Logs & Monitoring

```bash
# Show access logs in real-time
tail -f /var/log/squid/access.log

# Analyze Squid logs
sarg -o /var/www/html/squid-reports /var/log/squid/access.log
```

---

## 🔐 SSL/TLS Interception (SSL Bump)

```conf
# Enable SSL bumping
http_port 3129 ssl-bump cert=/etc/squid/certs/myCA.pem key=/etc/squid/certs/myCA.key

# Define SSL bump rules
acl step1 at_step SslBump1
ssl_bump peek step1
ssl_bump bump all
```

> ⚠️ Requires a generated CA certificate & client trust.

---

## 🧠 Key Notes

- Squid can act as: **forward proxy**, **reverse proxy**, or **transparent proxy**.
    
- ACLs are **checked top to bottom**, first match applies.
    
- Caching improves performance but may require **refresh patterns**.
    
- Be careful with SSL bumping → legal & privacy concerns.
