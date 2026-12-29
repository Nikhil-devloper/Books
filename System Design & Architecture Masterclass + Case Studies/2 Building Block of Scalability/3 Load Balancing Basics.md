# Load Balancing Basics

## 1. What is Load Balancing?

Load balancing is the process of distributing incoming traffic across multiple servers.

A **Load Balancer** sits between users and backend servers and decides which server should handle each request.

### Why do we need it?

Imagine we have 10 backend servers. When a user visits our website, which server should handle the request?

Instead of asking users to choose a server, we use a Load Balancer.

It provides a **single entry point** for all incoming requests.

## 2. How Load Balancing Works

```text
              Users
                |
                v
          Load Balancer
                |
       +--------+--------+
       |        |        |
       v        v        v
    Server 1 Server 2 Server 3
```

1. User sends a request to the website.
2. DNS resolves the domain to the Load Balancer's IP.
3. Load Balancer receives the request.
4. It selects a healthy backend server.
5. The selected server processes the request.
6. Response goes back through the Load Balancer to the user.

Users don't need to know which backend server handled their request.

## 3. Problems Solved by Load Balancing

### A. Traffic Distribution

- Distributes incoming requests across multiple servers.
- Prevents a single server from getting overloaded.
- Improves overall system performance.

### B. Health Checks

Load Balancers regularly check whether backend servers are healthy.

Example:

- Server 1: Healthy
- Server 2: Unhealthy
- Server 3: Healthy

If Server 2 fails health checks, the Load Balancer stops sending traffic to it.

When Server 2 becomes healthy again, traffic can resume automatically.

This improves **High Availability**.

### C. Zero-Downtime Deployment

Load Balancers help implement Blue-Green Deployment.

Example:

```text
Blue Environment (Version 1.0)
          |
     Load Balancer
          |
     User Traffic
```

During deployment:

1. Existing servers run Version 1.0 (Blue).
2. New servers run Version 2.0 (Green).
3. Test the Green environment.
4. Switch traffic from Blue to Green.
5. If something goes wrong, switch back to Blue.

This helps deploy new versions without downtime.

## 4. Types of Load Balancers

### Layer 4 Load Balancer (Transport Layer)

Works at the TCP/UDP level.

It uses:
- Source IP address
- Destination IP address
- Port numbers

It does not inspect HTTP URLs or request content.

**Example:**

A request comes to port 443. The Load Balancer forwards the connection to an available backend server.

**Advantages:**
- Very fast.
- Low processing overhead.

### Layer 7 Load Balancer (Application Layer)

Works at the HTTP/HTTPS level.

It can inspect:
- HTTP headers
- URLs
- Cookies
- Request content

It can route requests based on application-level information.

**Example:**

```text
/api/users   ---> API Servers
/images      ---> Image Servers
/admin       ---> Admin Servers
```

**Advantages:**
- Intelligent routing.
- Supports path-based and host-based routing.
- Can route traffic based on cookies and headers.

## 5. Session Affinity (Sticky Sessions)

Sometimes a user needs to be connected to the same backend server for multiple requests.

This is called **Session Affinity** or **Sticky Sessions**.

Example:

```text
User
  |
  v
Load Balancer
  |
  v
Server 1
```

The Load Balancer uses a cookie to remember the selected server.

Future requests from that user are routed to Server 1.

**Disadvantages:**
- Can create uneven traffic distribution.
- If the server crashes, the user's session may be lost.
- Reduces flexibility when scaling servers.

**Best Practice:** Prefer stateless applications where possible. Store session data in shared storage such as Redis instead of individual servers.

## 6. Advanced Load Balancer Features

| Feature | Purpose |
|---|---|
| SSL Termination | Handles HTTPS encryption and decryption. |
| Response Compression | Compresses responses to reduce bandwidth usage. |
| Rate Limiting | Limits the number of requests from clients. |
| Web Application Firewall (WAF) | Helps protect against attacks like SQL Injection and XSS. |
| Health Checks | Detects unhealthy backend servers. |

## 7. Load Balancer High Availability

A Load Balancer can itself become a Single Point of Failure (SPOF).

If the only Load Balancer crashes, users cannot reach healthy backend servers.

To prevent this, we use multiple Load Balancers.

### Active-Passive

```text
       Users
         |
         v
    Load Balancer 1 (Active)
         |
    Backend Servers

    Load Balancer 2 (Passive)
       (Standby)
```

- Active Load Balancer handles traffic.
- Passive Load Balancer stays ready.
- If the active one fails, the passive one takes over.

### Active-Active

```text
          Users
            |
       Entry Point
         /     \
        v       v
       LB1     LB2
        |       |
        +---+---+
            |
       Backend Servers
```

- Multiple Load Balancers handle traffic simultaneously.
- Traffic is distributed across them.
- Provides better availability and capacity.

## 8. Popular Load Balancing Solutions

| Tool | Usage |
|---|---|
| Nginx | Reverse proxy and software load balancing. |
| HAProxy | High-performance software load balancing. |
| AWS Application Load Balancer (ALB) | Layer 7 load balancing. |
| AWS Network Load Balancer (NLB) | Layer 4 load balancing. |
| Google Cloud Load Balancing | Managed cloud load balancing. |
| Azure Load Balancer | Cloud-based Layer 4 load balancing. |

## 9. Important Interview Points

1. **What is Load Balancing?** Distributing incoming traffic across multiple backend servers.
2. **Why do we need it?** To improve availability, performance and scalability.
3. **What happens if a server crashes?** Health checks detect the failure and traffic is routed to healthy servers.
4. **Layer 4 vs Layer 7?** Layer 4 uses IP and port information; Layer 7 understands HTTP requests.
5. **What are Sticky Sessions?** Keeping a user connected to the same backend server.
6. **What is a Single Point of Failure?** A component whose failure can bring down the entire system.
7. **How do we avoid Load Balancer failure?** Use multiple Load Balancers with Active-Active or Active-Passive configurations.

## 10. Key Takeaways

- Load Balancer distributes traffic across multiple servers.
- It acts as a single entry point for users.
- Health checks help detect unhealthy servers.
- Layer 4 works at the transport layer.
- Layer 7 works at the application layer.
- Sticky Sessions maintain user-to-server affinity.
- Multiple Load Balancers improve availability.
- Load Balancing is an important part of horizontally scaled systems.

---

**Next Topic:** Load Balancing Algorithms (Round Robin, Weighted Round Robin, Least Connections and Consistent Hashing).