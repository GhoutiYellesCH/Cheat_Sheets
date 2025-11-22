---

tags:

- cheat-sheet
    
- ssl
    
- tls
    
- proxy
    
- security
    
- inspection
    
---
# 🛰️ SSL Inspection Cheat Sheet

## 📌 SSL Inspection Basics

- **Type:** Security technique to decrypt, inspect, and re-encrypt SSL/TLS traffic.
    
- **Purpose:** Detect malware, enforce policies, monitor encrypted communications.
    
- **Where Used:** Proxies, firewalls, SWGs, IDS/IPS, DLP systems.
    
- **Other Names:** SSL Bumping, HTTPS Interception, TLS Inspection.
    

---

## ⚙️ Core Components

- **Forward Proxy / Secure Web Gateway (SWG)**
    
    - Intercepts outbound HTTPS traffic.
        
    - Used in enterprises for user monitoring and filtering.
        
- **Reverse Proxy / Load Balancer**
    
    - Intercepts inbound HTTPS traffic to servers.
        
    - Used for WAF, IDS, or DDoS protection.
        
- **Root CA Certificate**
    
    - Deployed to endpoints so proxy can generate trusted certs.
        
    - Without it → users see certificate errors.
        
- **Policy Engine**
    
    - Defines which traffic is decrypted (or bypassed).
        
    - Example: Banking/healthcare sites often exempted.
        

---

## 🔑 Key Features

- **Decryption & Inspection** → Analyze TLS payloads for threats.
    
- **Re-encryption** → Sends secured traffic to final destination.
    
- **Selective Bypass** → Exempt sensitive categories (privacy compliance).
    
- **Threat Protection** → Detects malware hidden in HTTPS.
    
- **Data Loss Prevention (DLP)** → Inspects encrypted exfiltration attempts.
    
- **Compliance** → Enforces acceptable use policies.
    

---

## 📑 Typical Workflow

1. Client requests HTTPS connection.
    
2. Proxy presents a forged certificate signed by its trusted CA.
    
3. Proxy decrypts traffic → inspects payload.
    
4. Proxy re-encrypts traffic with real server’s certificate.
    
5. Destination server receives clean TLS session.
    

---

## 🛠️ Useful Config Examples

### Squid SSL Bump (simplified)

```conf
http_port 3128 ssl-bump cert=/etc/squid/ssl_cert/myCA.pem key=/etc/squid/ssl_cert/myCA.key
acl step1 at_step SslBump1
ssl_bump peek step1
ssl_bump bump all
sslcrtd_program /usr/lib/squid/ssl_crtd -s /var/lib/ssl_db -M 4MB
```

### OpenSSL (manual check)

```bash
# Check TLS handshake
openssl s_client -connect example.com:443
```

---

## 🔍 Admin Portal Tips

- **Policy Control** → Define bypass categories (financial, health).
    
- **Certificate Management** → Distribute enterprise CA to all endpoints.
    
- **Logging & SIEM** → Send decrypted logs to SIEM for analysis.
    
- **Integration** → Combine with DLP, IDS/IPS, CASB.
    
- **Performance Tuning** → Enable hardware acceleration for TLS.
    

---

## ⚠️ Common Issues

- **Certificate Errors** → If CA not trusted by endpoints.
    
- **Certificate Pinning** → Apps (e.g., banking, WhatsApp) may break.
    
- **Privacy Concerns** → Decrypting personal/sensitive traffic may violate compliance.
    
- **Performance Impact** → TLS decryption/re-encryption is CPU-intensive.
    
- **Legal Restrictions** → Some regions restrict full SSL inspection.
    

---

## 🧠 Key Notes

- SSL Inspection = **Man-in-the-Middle (MITM) with permission**.
    
- Critical for visibility: Over **80% of web traffic is HTTPS**.
    
- Must balance **security vs privacy vs performance**.
    
- Best practice → **selective inspection** (not full decryption).
    
- Requires **robust PKI** and **clear user communication** in enterprise settings.
    