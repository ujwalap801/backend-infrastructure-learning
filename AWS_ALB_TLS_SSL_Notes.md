# SSL/TLS Handling with AWS Application Load Balancer (ALB)

## Overview

If you're using an AWS Application Load Balancer (ALB), then the ALB often takes over the TLS/SSL responsibilities that Nginx would otherwise handle.

---

# Architecture with ALB

```text
User Browser
      |
   HTTPS (443)
      |
     ALB
      |
    HTTP
      |
   EC2 / ECS / EKS
      |
 Application
```

In this setup:

* TLS certificate is attached to the ALB.
* The TLS handshake happens between the browser and the ALB.
* ALB decrypts the traffic.
* ALB forwards requests to your application.

This is called **TLS termination at the load balancer**.

---

# Where Is the Certificate Stored?

In AWS, certificates are usually managed by:

## AWS Certificate Manager (ACM)

You can request a free certificate for:

```text
api.example.com
www.example.com
*.example.com
```

and attach it to the ALB.

---

# Request Flow

When a user opens:

```text
https://api.example.com
```

## Step 1

Browser connects to ALB.

```text
Browser --> ALB
```

---

## Step 2

ALB presents the certificate.

```text
Certificate:
api.example.com
```

---

## Step 3

TLS handshake completes.

```text
Browser <--- TLS ---> ALB
```

---

## Step 4

ALB forwards request to target group.

```text
ALB --> EC2/ECS/EKS
```

---

# Do We Still Need Nginx?

## Scenario 1: ALB Only

Many applications use:

```text
Internet
    |
   ALB
    |
Application
```

No Nginx required.

Common for:

* Spring Boot
* Node.js
* Python Flask
* Django
* .NET

---

## Scenario 2: ALB + Nginx

Sometimes companies use:

```text
Internet
    |
   ALB
    |
  Nginx
    |
Application
```

Reasons:

* URL rewriting
* Reverse proxy features
* Caching
* Custom routing
* Security rules
* Static file serving

---

# HTTPS Between ALB and Application

There are two common patterns.

---

## Option 1: TLS Ends at ALB

```text
Browser --HTTPS--> ALB --HTTP--> App
```

### Advantages

* Simpler configuration
* Lower CPU usage on backend servers

This is very common in private VPC networks.

---

## Option 2: End-to-End Encryption

```text
Browser --HTTPS--> ALB --HTTPS--> App
```

### Advantages

* Traffic remains encrypted inside the VPC
* Stronger compliance and security posture

Used in regulated environments.

---

# Typical AWS Production Setup

```text
Users
  |
HTTPS
  |
ALB
  |
Target Group
  |
ECS Tasks / EC2 Instances
  |
RDS
```

Certificate location:

```text
AWS Certificate Manager (ACM)
            |
            v
           ALB
```

The application itself usually never sees the certificate.

---

# Example ALB Listener Configuration

## Listener

```text
Port: 443
Protocol: HTTPS
Certificate: *.example.com
```

---

## Rule

```text
IF path = /api/*
THEN forward to API Target Group
```

---

## Target Group

```text
Port: 8080
Protocol: HTTP
```

---

## Request Flow

```text
Browser
   |
 HTTPS
   |
 ALB
   |
 HTTP:8080
   |
 Spring Boot
```

---

# What Happens Inside Spring Boot / Node.js?

Your application often receives:

```http
GET /users
Host: api.example.com
X-Forwarded-Proto: https
```

The `X-Forwarded-Proto` header tells the application:

```text
The original client used HTTPS.
```

This is important for:

* Redirect URLs
* OAuth logins
* Security checks

---

# Interview Question

## Q: How is SSL/TLS handled when using AWS ALB?

### Answer

SSL/TLS termination is typically performed at the Application Load Balancer (ALB). The TLS certificate is stored in AWS Certificate Manager (ACM) and attached to the ALB listener on port 443.

The ALB performs the TLS handshake with clients, decrypts incoming traffic, and forwards requests to backend targets such as:

* EC2 instances
* ECS tasks
* EKS services

Depending on security requirements, traffic from the ALB to backend services can use either HTTP or HTTPS.

---

# Quick Summary

* ALB can handle TLS/SSL instead of Nginx.
* Certificates are usually stored in AWS Certificate Manager (ACM).
* TLS handshake occurs between Browser and ALB.
* ALB decrypts traffic and forwards requests to backend services.
* Backend applications often run on HTTP inside a private VPC.
* For higher security, ALB can forward traffic using HTTPS as well.
* TLS termination at the ALB is the most common AWS architecture.
* Applications receive headers such as `X-Forwarded-Proto` to know the original request used HTTPS.
