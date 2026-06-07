# SSL/TLS Complete Guide

## Quick Definition

An SSL/TLS certificate is a digital certificate that:

* Verifies the identity of a website or server.
* Encrypts communication between a client (browser, app) and a server.
* Prevents attackers from reading or modifying data in transit.

When you see HTTPS and the padlock icon in a browser, SSL/TLS certificates are being used.

---

# Why SSL Was Replaced by TLS

## SSL (Secure Sockets Layer)

* Developed by Netscape Communications in the 1990s.
* SSL 2.0 and SSL 3.0 are now considered insecure.
* Deprecated and no longer recommended.

## TLS (Transport Layer Security)

* Successor to SSL.
* More secure and efficient.
* Current versions:

  * TLS 1.2 (widely used)
  * TLS 1.3 (latest and fastest)

Even though people still say "SSL certificate," most certificates today are actually TLS certificates.

---

# Why Do We Need SSL/TLS?

Imagine you log into your bank.

Without SSL/TLS:

```text
You --> Internet --> Bank Server
```

Anyone on the network could potentially see:

* Username
* Password
* Credit card information
* Session cookies
* Private data

With SSL/TLS:

```text
You --> [Encrypted Data] --> Bank Server
```

Attackers only see encrypted data.

---

# The Three Main Security Goals

## 1. Encryption

Encryption converts readable data into unreadable ciphertext.

Example:

Original:

```text
Password123
```

Encrypted:

```text
8fj3k9s0f9j34kjsd
```

Only the server possessing the correct private key can decrypt it.

## 2. Authentication

The certificate proves that:

```text
www.example.com
```

really belongs to the organization claiming ownership.

Without authentication, attackers could create fake websites.

## 3. Integrity

Ensures data wasn't altered during transmission.

Example:

Original transfer:

```text
Amount = $100
```

Attacker changes it to:

```text
Amount = $1000
```

TLS detects such tampering.

---

# How SSL/TLS Works Internally

## Symmetric Encryption

Uses the same key for:

* Encryption
* Decryption

Example:

```text
Secret Key = ABC123
```

Pros:

* Very fast

Cons:

* Key must be shared securely

Algorithms:

* AES
* ChaCha20

## Asymmetric Encryption

Uses two keys:

### Public Key

Anyone can see it.

### Private Key

Only the server owns it.

Example:

```text
Public Key  -> Encrypt
Private Key -> Decrypt
```

Algorithms:

* RSA
* ECC (Elliptic Curve Cryptography)

---

# TLS Handshake Explained

When you open:

```text
https://google.com
```

A TLS handshake occurs.

### Step 1: Client Hello

Browser says:

```text
Hello server
I support TLS 1.3
I support these encryption algorithms
```

### Step 2: Server Hello

Server responds:

```text
I choose TLS 1.3
Here is my certificate
```

### Step 3: Certificate Verification

Browser checks:

* Is certificate expired?
* Is it signed by a trusted Certificate Authority?
* Does the domain match?
* Has it been revoked?

If valid:

```text
Connection trusted
```

Otherwise:

```text
Your connection is not private
```

warning appears.

### Step 4: Key Exchange

Browser and server securely create a shared session key.

### Step 5: Secure Communication

Now all traffic uses fast symmetric encryption.

```text
Browser <----Encrypted----> Server
```

---

# What Is Inside a Certificate?

| Field                 | Description           |
| --------------------- | --------------------- |
| Domain Name           | example.com           |
| Organization          | Company owning domain |
| Public Key            | Used for encryption   |
| Certificate Authority | Issuer                |
| Expiration Date       | Validity period       |
| Digital Signature     | CA verification       |

Example:

```text
CN = example.com
Issuer = Let's Encrypt
Valid Until = 2027
Public Key = ...
```

---

# What Is a Certificate Authority (CA)?

A CA is a trusted organization that issues certificates.

Popular CAs:

* DigiCert
* GlobalSign
* Sectigo
* Let's Encrypt

The CA verifies ownership of the domain before issuing a certificate.

Think of a CA like a passport office that verifies identities.

---

# Types of SSL/TLS Certificates

## 1. Domain Validation (DV)

Validation:

```text
Do you own this domain?
```

Example:

```text
example.com
```

Fast and inexpensive.

Used by:

* Blogs
* Personal websites
* Small business sites

## 2. Organization Validation (OV)

Validation includes:

* Domain ownership
* Business verification

Used by organizations and companies.

## 3. Extended Validation (EV)

Highest validation level.

CA verifies:

* Legal existence
* Ownership
* Operational status

Typically used by:

* Banks
* Financial institutions
* Large enterprises

---

# Single Domain vs Wildcard vs Multi-Domain

## Single Domain

Protects:

```text
example.com
```

Only.

## Wildcard Certificate

Protects:

```text
*.example.com
```

Examples:

```text
mail.example.com
shop.example.com
api.example.com
```

## Multi-Domain Certificate (SAN)

Protects multiple domains:

```text
example.com
example.net
mycompany.org
```

---

# Real Example

When visiting:

```text
https://amazon.com
```

The browser:

1. Requests certificate.
2. Verifies the certificate.
3. Establishes encrypted session.
4. Sends encrypted requests.

This happens in milliseconds.

---

# How Developers Use TLS

## Web Applications

```text
Browser --> HTTPS --> Web Server
```

## APIs

```text
Mobile App --> HTTPS API
```

## Databases

```text
Application --> TLS --> Database
```

## Email Servers

```text
SMTP + TLS
IMAP + TLS
POP3 + TLS
```

---

# TLS 1.3 Improvements

* Faster handshakes
* Stronger encryption
* Fewer insecure algorithms
* Better privacy
* Improved performance

It is currently the recommended version.

---

# Simple Analogy

Think of TLS as sending a letter:

* Certificate = Government-issued ID proving who the recipient is.
* Public Key = A special lock anyone can use.
* Private Key = The only key that can open that lock.
* TLS Handshake = Agreeing on a secret language.
* Encryption = Writing the letter in that secret language.

---

# Summary

* SSL is obsolete.
* TLS is the modern security protocol.
* HTTPS = HTTP + TLS.
* Certificates verify server identity.
* TLS provides Encryption, Authentication, and Integrity.
* Browsers use certificates during the TLS handshake.
* After the handshake, all communication is encrypted.
* Nginx, AWS ALB, Netlify, and Vercel commonly handle TLS termination for applications.
