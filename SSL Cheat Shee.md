---
tags:
  - cheat-sheet
  - ssl
  - tls
  - networking
  - basics
---
# 🔒 SSL/TLS Cheat Sheet

## 📌 SSL/TLS Basics

- **Protocol:** Secure Sockets Layer (SSL) / Transport Layer Security (TLS)
    
- **Layer:** Presentation (Layer 6, OSI model) → but often seen at Application Layer
    
- **Purpose:** Encrypts communication between client and server
    
- **Ports:**
    
    - **443** → HTTPS (most common)
        
    - **465** → SMTPS
        
    - **993** → IMAPS
        
    - **995** → POP3S
        

---

## 📑 Key Features

- Provides **Confidentiality** (encryption), **Integrity** (MAC), and **Authentication** (certificates)
    
- Replaces **SSL v2/v3** → use **TLS 1.2/1.3** (modern & secure)
    
- Uses **X.509 certificates** for identity verification
    
- Works on top of TCP (sometimes DTLS over UDP)
    

---

## 🔄 TLS Handshake (Simplified)

1. **ClientHello** → lists supported ciphers, random value
    
2. **ServerHello** → chooses cipher, sends certificate
    
3. **Key Exchange** → negotiate session key (RSA, DH, ECDH, etc.)
    
4. **Finished** → both sides verify keys and start encrypted communication
    

---

## 🔑 Certificate Basics

- **Public Key Infrastructure (PKI)** is used
    
- **Certificates contain:**
    
    - Domain name (CN, SAN)
        
    - Public key
        
    - Issuer (CA)
        
    - Validity period
        
- **Types:**
    
    - DV (Domain Validation)
        
    - OV (Organization Validation)
        
    - EV (Extended Validation)
        
- **Self-signed** → useful for testing, not trusted by browsers
    

---

## 🔐 Cipher Suites

Format:

```
TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
```

- **Key Exchange:** ECDHE (Ephemeral Elliptic Curve Diffie-Hellman)
    
- **Authentication:** RSA
    
- **Encryption:** AES-256 in GCM mode
    
- **Integrity:** SHA-384
    

**Modern recommendation:**

- TLS 1.3 → uses built-in modern suites only
    
- TLS 1.2 → prefer `ECDHE` + `AES-GCM` or `ChaCha20-Poly1305`
    

---

## ⚙️ Useful Commands

### 🔍 OpenSSL

```bash
# Check TLS/SSL version
openssl version

# Test server certificate
openssl s_client -connect example.com:443

# Show certificate details
openssl x509 -in cert.pem -text -noout

# Generate private key
openssl genpkey -algorithm RSA -out key.pem -pkeyopt rsa_keygen_bits:2048

# Generate CSR (Certificate Signing Request)
openssl req -new -key key.pem -out csr.pem
```

### 🖥️ Linux

```bash
# Test HTTPS with curl
curl -vk https://example.com

# Show TLS info with nmap
nmap --script ssl-enum-ciphers -p 443 example.com
```

---

## 🧠 Key Notes

- **TLS 1.3** is the modern standard → faster & more secure.
    
- Avoid old protocols: **SSL v2/v3, TLS 1.0/1.1**.
    
- Certificates must be signed by a **trusted CA** for browsers to accept.
    
- Use **Let’s Encrypt** for free certificates.
    
- Protect against vulnerabilities:
    
    - Disable weak ciphers (RC4, DES, 3DES)
        
    - Disable export ciphers
        
    - Use strong DH params (≥ 2048 bits)
        

---

