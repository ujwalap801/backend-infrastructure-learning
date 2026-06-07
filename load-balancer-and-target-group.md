# Understanding Load Balancers and Target Groups

## What is a Load Balancer?

A **Load Balancer** is a service that sits between users and application servers and distributes incoming requests across one or more backend servers.

Its primary purpose is to:

- Distribute traffic efficiently
- Prevent a single server from becoming overloaded
- Improve application availability
- Increase scalability
- Route requests to healthy servers

### Definition

A Load Balancer is a traffic management service that receives incoming client requests and forwards them to one or more backend servers based on configured routing rules and health checks.

---

## Why Do We Need a Load Balancer?

Imagine an application running on a single server.

```text
Users
  │
  ▼
Server 1
```

If thousands of users access the application simultaneously:

- CPU usage increases
- Memory usage increases
- Response times become slower
- The application may become unavailable

To handle more traffic, multiple application servers can be deployed.

```text
Server 1
Server 2
Server 3
```

A mechanism is needed to distribute traffic among them.

This is where a Load Balancer is used.

```text
Users
   │
   ▼
Load Balancer
   │
 ┌─┼─┐
 ▼ ▼ ▼
S1 S2 S3
```

The Load Balancer decides which server should handle each request.

---

## Real-World Example

Consider an e-commerce application.

Instead of running a single application server:

```text
Users
  │
  ▼
Single Server
```

multiple servers are deployed.

```text
Users
   │
   ▼
Load Balancer
   │
 ┌─┼─┐
 ▼ ▼ ▼
App1 App2 App3
```

Requests are distributed across all servers, ensuring the application remains responsive.

---

# What is an AWS Application Load Balancer (ALB)?

AWS provides a managed load-balancing service called:

```text
Application Load Balancer (ALB)
```

ALB operates at the HTTP/HTTPS layer and can:

- Route traffic based on URL paths
- Route traffic based on domain names
- Perform health checks
- Distribute traffic across multiple targets
- Handle HTTPS/SSL certificates

---

## Example ALB Routing Rules

### Frontend Rule

```text
Host: example.com
Path: /*
```

Forward to:

```text
frontend-target-group
```

### Backend Rule

```text
Host: example.com
Path: /api/*
```

Forward to:

```text
backend-target-group
```

---

### Request Flow

User visits:

```text
https://example.com
```

Flow:

```text
Browser
   │
   ▼
ALB
   │
   ▼
Frontend
```

User accesses:

```text
https://example.com/api/users
```

Flow:

```text
Browser
   │
   ▼
ALB
   │
   ▼
Backend
```

---

# What is a Target Group?

A **Target Group** is a logical collection of backend resources that receive traffic from a Load Balancer.

Targets can be:

- EC2 instances
- ECS containers
- Fargate tasks
- IP addresses
- Lambda functions

### Definition

A Target Group is a collection of registered application targets that receive traffic forwarded by a Load Balancer.

---

## Why Are Target Groups Needed?

A Load Balancer only knows how to receive traffic.

It needs a list of destinations where traffic should be sent.

That list is called a Target Group.

```text
Load Balancer
      │
      ▼
Target Group
      │
 ┌────┼────┐
 ▼    ▼    ▼
App1 App2 App3
```

---

# Example Target Group

Consider a backend application running on three containers.

```text
Container A
Container B
Container C
```

These containers are registered in a Target Group.

```text
backend-target-group

 ├── Container A
 ├── Container B
 └── Container C
```

The Load Balancer forwards requests to this Target Group.

---

# Load Balancer and Target Group Relationship

```text
Users
   │
   ▼
Application Load Balancer
   │
   ▼
Backend Target Group
   │
 ┌─┼─┐
 ▼ ▼ ▼
App1 App2 App3
```

The Load Balancer:

- Receives traffic
- Evaluates routing rules
- Selects a Target Group

The Target Group:

- Contains application targets
- Receives traffic from the Load Balancer
- Performs health monitoring

---

# Example: Backend Application on Port 3000

Suppose a Node.js application runs on:

```javascript
app.listen(3000);
```

Target Group Configuration:

```text
Protocol: HTTP
Port: 3000
```

Registered Target:

```text
10.0.10.212:3000
```

Request Flow:

```text
Browser
   │
   ▼
ALB
   │
   ▼
Backend Target Group
   │
   ▼
10.0.10.212:3000
   │
   ▼
Node.js Application
```

---

# Health Checks

Target Groups continuously verify whether targets are healthy.

Example:

```text
Backend-1 ✓
Backend-2 ✓
Backend-3 ✗
```

The unhealthy target is automatically removed from traffic routing.

```text
ALB
 │
 ├── Backend-1 ✓
 ├── Backend-2 ✓
 └── Backend-3 ✗ (Ignored)
```

This improves application reliability and availability.

---

# Load Balancing Example

Assume three healthy backend servers:

```text
Backend-1
Backend-2
Backend-3
```

Incoming requests:

```text
Request 1
Request 2
Request 3
Request 4
Request 5
```

Traffic distribution:

```text
Request 1 → Backend-1
Request 2 → Backend-2
Request 3 → Backend-3
Request 4 → Backend-1
Request 5 → Backend-2
```

This process ensures that no single server handles all traffic.

---

# Understanding the Relationship Using a Real AWS Example

Suppose an Application Load Balancer contains the following rule:

```text
Host: example.com
Path: /api/*
```

Forward traffic to:

```text
backend-api-target-group
```

Here:

```text
backend-api-target-group
```

is a Target Group.

Inside the Target Group:

```text
10.0.10.212:3000
```

is registered as a healthy target.

When a user accesses:

```text
https://example.com/api/login
```

the request flow becomes:

```text
Browser
   │
   ▼
Application Load Balancer
   │
   ▼
Rule Match: /api/*
   │
   ▼
backend-api-target-group (Target Group)
   │
   ▼
10.0.10.212:3000
   │
   ▼
Node.js Application
```

The application processes the request and returns a response back through the same path.

---

# Summary

## Load Balancer

A Load Balancer:

- Receives incoming traffic
- Evaluates routing rules
- Distributes requests
- Improves scalability
- Improves availability
- Supports SSL/TLS termination

```text
Users
   │
   ▼
Load Balancer
   │
 ┌─┼─┐
 ▼ ▼ ▼
Servers
```

---

## Target Group

A Target Group:

- Contains backend application targets
- Receives traffic from the Load Balancer
- Performs health checks
- Enables traffic distribution across multiple servers

```text
Load Balancer
      │
      ▼
Target Group
      │
 ┌────┼────┐
 ▼    ▼    ▼
App1 App2 App3
```

In AWS, the Application Load Balancer (ALB) determines where traffic should go, while Target Groups define which application instances should receive that traffic.
