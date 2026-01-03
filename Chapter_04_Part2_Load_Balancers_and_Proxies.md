# Chapter 4: Core Architecture Principles
## Part 2: Load Balancers and Proxies

### Introduction to Load Balancing

```
┌────────────────────────────────────────────────────────────────┐
│              WHY LOAD BALANCING MATTERS                         │
└────────────────────────────────────────────────────────────────┘

PROBLEM: Single Server Limitations

    1000 Users
        ↓
    Single Server
    ├─ CPU: 100% (overloaded!)
    ├─ Memory: 95%
    ├─ Response time: 5 seconds
    └─ If server crashes → Everything down!

SOLUTION: Multiple Servers + Load Balancer

    1000 Users
        ↓
    Load Balancer
    ├─→ Server 1 (250 users) ✅
    ├─→ Server 2 (250 users) ✅
    ├─→ Server 3 (250 users) ✅
    └─→ Server 4 (250 users) ✅
    
    Each server:
    ├─ CPU: 25%
    ├─ Memory: 30%
    ├─ Response time: 200ms
    └─ If one fails → Others continue!

REAL-WORLD ANALOGY:

Single Cashier at Supermarket:
├─ 50 people in line
├─ 2 hour wait time
├─ Cashier gets tired
└─ Cashier takes break → Store closed!

Multiple Cashiers with Manager (Load Balancer):
├─ Manager directs customers to available cashiers
├─ 5 cashiers, 10 people per line
├─ 15 minute wait time
├─ One cashier breaks → Others continue
└─ Store stays open!

BENEFITS:
✓ Better performance
✓ Higher availability
✓ Scalability
✓ Fault tolerance
✓ Better resource utilization
```

### What is a Load Balancer?

```
┌────────────────────────────────────────────────────────────────┐
│              LOAD BALANCER EXPLAINED                            │
└────────────────────────────────────────────────────────────────┘

LOAD BALANCER = Traffic distributor for your servers

CORE FUNCTION:
Receives incoming requests and distributes them across
multiple backend servers based on various algorithms.

BASIC ARCHITECTURE:

        Internet
           ↓
    ┌──────────────┐
    │     Load     │
    │   Balancer   │
    │              │
    │ ┌──────────┐ │
    │ │Algorithm:│ │
    │ │Round Robin│ │
    │ │Health    │ │
    │ │Check     │ │
    │ └──────────┘ │
    └──────────────┘
         ↓  ↓  ↓
    ╔════╧══╧══╧════╗
    ║ Backend Servers║
    ╚════╤══╤══╤════╝
         ↓  ↓  ↓
    ┌────┐┌────┐┌────┐
    │Srv1││Srv2││Srv3│
    │ ✓  ││ ✓  ││ ✓  │
    └────┘└────┘└────┘

KEY RESPONSIBILITIES:

1. DISTRIBUTE TRAFFIC
   Send requests to different servers

2. HEALTH CHECKING
   Monitor server health, remove unhealthy servers

3. SSL TERMINATION
   Handle HTTPS encryption/decryption

4. SESSION PERSISTENCE (if needed)
   Route same user to same server

5. REQUEST ROUTING
   Route based on URL, headers, etc.

TYPES OF LOAD BALANCERS:

┌─────────────────────────────────────────┐
│ Layer 4 (Network Load Balancer)        │
│ ├─ Works at TCP/UDP level             │
│ ├─ IP + Port based routing            │
│ ├─ Very fast (millions requests/sec)   │
│ └─ Can't see HTTP content              │
├─────────────────────────────────────────┤
│ Layer 7 (Application Load Balancer)    │
│ ├─ Works at HTTP/HTTPS level          │
│ ├─ URL based routing                   │
│ ├─ Header inspection                   │
│ ├─ Content-based routing               │
│ └─ Slower but more features            │
└─────────────────────────────────────────┘
```

### Load Balancing Algorithms

```
┌────────────────────────────────────────────────────────────────┐
│           LOAD BALANCING ALGORITHMS                             │
└────────────────────────────────────────────────────────────────┘

1. ROUND ROBIN (Most Common)

Distribute requests in sequential order

Request 1 → Server A
Request 2 → Server B
Request 3 → Server C
Request 4 → Server A (back to start)
Request 5 → Server B
...

PROS:
✓ Simple
✓ Even distribution
✓ Predictable

CONS:
✗ Doesn't consider server load
✗ Doesn't consider server capacity
✗ All servers assumed equal

BEST FOR:
├─ Homogeneous servers (same specs)
├─ Similar request processing times
└─ Stateless applications

2. WEIGHTED ROUND ROBIN

Distribute based on server capacity

Server A (weight: 3)
Server B (weight: 2)
Server C (weight: 1)

Request 1 → Server A
Request 2 → Server A
Request 3 → Server A
Request 4 → Server B
Request 5 → Server B
Request 6 → Server C
Request 7 → Server A (repeat)

BEST FOR:
├─ Servers with different capacities
├─ Newer/more powerful servers get more traffic
└─ Gradual rollout of new servers

EXAMPLE:
Server A: 8 cores, 32 GB RAM (weight: 4)
Server B: 4 cores, 16 GB RAM (weight: 2)
Server C: 4 cores, 16 GB RAM (weight: 2)
Server D: 2 cores, 8 GB RAM  (weight: 1)

3. LEAST CONNECTIONS

Send to server with fewest active connections

Current state:
Server A: 10 connections
Server B: 5 connections
Server C: 15 connections

New request → Server B (least connections)

BEST FOR:
├─ Variable request processing times
├─ Long-lived connections
└─ WebSocket applications

4. LEAST RESPONSE TIME

Send to server with lowest response time

Server A: avg 50ms
Server B: avg 200ms (slow!)
Server C: avg 60ms

New request → Server A (fastest)

BEST FOR:
├─ Varying server performance
├─ Geographically distributed servers
└─ Performance-critical applications

5. IP HASH (Session Persistence)

Hash client IP address to determine server

Client IP: 192.168.1.100
Hash: 192.168.1.100 → 42
42 % 3 (servers) = 0
→ Always routes to Server A

Same IP always → Same server

BEST FOR:
├─ Stateful applications
├─ Session persistence needed
└─ Caching benefits from same server

6. RANDOM

Randomly select a server

Simple and effective for most use cases

BEST FOR:
├─ Simple deployments
├─ Homogeneous servers
└─ Stateless apps

7. LEAST BANDWIDTH

Send to server using least bandwidth

Server A: 10 Mbps
Server B: 50 Mbps
Server C: 5 Mbps

New request → Server C

BEST FOR:
├─ Video streaming
├─ File downloads
└─ Media-heavy applications
```

### Load Balancer Health Checks

```
┌────────────────────────────────────────────────────────────────┐
│              HEALTH CHECK MECHANISMS                            │
└────────────────────────────────────────────────────────────────┘

PURPOSE:
Detect unhealthy servers and stop sending traffic to them

HEALTH CHECK FLOW:

Load Balancer                 Servers
      │                    ┌────────┐
      ├──[Health Check]──→ │Server A│
      │←───[200 OK]─────── │  ✓     │
      │                    └────────┘
      │                    ┌────────┐
      ├──[Health Check]──→ │Server B│
      │←───[500 Error]──── │  ✗     │ (Unhealthy!)
      │                    └────────┘
      │                    ┌────────┐
      ├──[Health Check]──→ │Server C│
      │←───[200 OK]─────── │  ✓     │
      │                    └────────┘
      
Traffic sent only to: Server A, Server C

HEALTH CHECK TYPES:

1. HTTP/HTTPS HEALTH CHECK
   GET /health HTTP/1.1
   Host: server1.example.com
   
   Expected: 200 OK
   
   Server implementation:
   app.get('/health', (req, res) => {
       // Check database connection
       if (canConnectToDatabase()) {
           res.status(200).json({ status: 'healthy' });
       } else {
           res.status(503).json({ status: 'unhealthy' });
       }
   });

2. TCP HEALTH CHECK
   Try to establish TCP connection
   If succeeds → Healthy
   If fails → Unhealthy
   
   Faster but less detailed

3. PING HEALTH CHECK
   Send ICMP ping
   If responds → Healthy
   
   Most basic check

HEALTH CHECK PARAMETERS:

Interval: 30 seconds
├─ How often to check
└─ Common: 10-60 seconds

Timeout: 5 seconds
├─ How long to wait for response
└─ If exceeds → Mark unhealthy

Unhealthy threshold: 3
├─ Failed checks before marking unhealthy
└─ Prevents false positives

Healthy threshold: 2
├─ Successful checks before marking healthy
└─ Server must prove it's recovered

EXAMPLE: AWS ALB Health Check

Target: /health
Protocol: HTTP
Port: 80
Interval: 30 seconds
Timeout: 5 seconds
Healthy threshold: 2
Unhealthy threshold: 3

Timeline:
00:00 - Health check → 200 OK (1/2 healthy)
00:30 - Health check → 200 OK (2/2 healthy) ✓ HEALTHY
01:00 - Health check → 500 Error (1/3 unhealthy)
01:30 - Health check → 500 Error (2/3 unhealthy)
02:00 - Health check → Timeout (3/3 unhealthy) ✗ UNHEALTHY
02:30 - Traffic stops routing to this server
03:00 - Health check → 200 OK (1/2 healthy)
03:30 - Health check → 200 OK (2/2 healthy) ✓ HEALTHY
04:00 - Traffic resumes to this server

ADVANCED HEALTH CHECKS:

Deep Health Check:
app.get('/health', async (req, res) => {
    try {
        // Check database
        await db.query('SELECT 1');
        
        // Check Redis
        await redis.ping();
        
        // Check external API
        await fetch('https://api.service.com/ping');
        
        // Check disk space
        const diskSpace = await checkDiskSpace();
        if (diskSpace < 10) {
            throw new Error('Low disk space');
        }
        
        res.status(200).json({
            status: 'healthy',
            timestamp: new Date().toISOString(),
            checks: {
                database: 'ok',
                redis: 'ok',
                externalApi: 'ok',
                diskSpace: 'ok'
            }
        });
        
    } catch (error) {
        console.error('Health check failed:', error);
        res.status(503).json({
            status: 'unhealthy',
            error: error.message
        });
    }
});

Shallow Health Check (Faster):
app.get('/health/shallow', (req, res) => {
    // Just check if server is responsive
    res.status(200).send('OK');
});

BEST PRACTICES:
✓ Use dedicated /health endpoint
✓ Don't require authentication
✓ Check critical dependencies
✓ Return quickly (< 1 second)
✓ Log health check failures
✓ Use appropriate thresholds
```

## Understanding Proxies

### What is a Proxy?

```
┌────────────────────────────────────────────────────────────────┐
│                  PROXY EXPLAINED                                │
└────────────────────────────────────────────────────────────────┘

PROXY = Intermediary between client and server

Acts as middleman, intercepting and forwarding requests

TYPES:
├─ Forward Proxy (Client-side)
└─ Reverse Proxy (Server-side)

BASIC CONCEPT:

WITHOUT PROXY:
Client ──────────→ Server
       (Direct)

WITH PROXY:
Client ───→ Proxy ───→ Server
       (Indirect)

REAL-WORLD ANALOGY:

Forward Proxy = Your Agent
├─ You hire agent to buy things for you
├─ Agent goes to stores on your behalf
├─ Stores see agent, not you
└─ Protects your identity

Reverse Proxy = Store's Receptionist
├─ You go to store
├─ Receptionist directs you to right department
├─ You don't know internal layout
└─ Protects store's internal structure

WHY USE PROXIES?

Benefits:
├─ Security (hide internal servers)
├─ Caching (faster responses)
├─ SSL termination (handle encryption)
├─ Compression (reduce bandwidth)
├─ Authentication (centralized auth)
├─ Logging (centralized logging)
└─ Load balancing (distribute traffic)
```

### Forward Proxy

```
┌────────────────────────────────────────────────────────────────┐
│                 FORWARD PROXY                                   │
└────────────────────────────────────────────────────────────────┘

FORWARD PROXY = Sits in front of CLIENTS

Acts on behalf of clients when requesting resources

ARCHITECTURE:

┌─────────────────┐          ┌──────────┐
│ Company Network │          │ Internet │
│                 │          │          │
│  ┌──────────┐   │          │ ┌──────┐ │
│  │ Client A │───┼─┐        │ │Google│ │
│  └──────────┘   │ │        │ └──────┘ │
│                 │ ↓        │          │
│  ┌──────────┐   │ ┌─────┐  │ ┌──────┐ │
│  │ Client B │───┼→│Proxy│──┼→│AWS   │ │
│  └──────────┘   │ └─────┘  │ └──────┘ │
│                 │ ↑        │          │
│  ┌──────────┐   │ │        │ ┌──────┐ │
│  │ Client C │───┼─┘        │ │GitHub│ │
│  └──────────┘   │          │ └──────┘ │
└─────────────────┘          └──────────┘

All clients → Forward Proxy → Internet

FROM SERVER'S PERSPECTIVE:
Requests appear to come from proxy, not individual clients

USE CASES:

1. CONTENT FILTERING
   Block access to certain websites
   
   Example: Company blocks social media
   Client → Proxy (checks if allowed) → Internet
   
   if (url.includes('facebook.com')) {
       return '403 Forbidden';
   }

2. ANONYMITY
   Hide client's real IP address
   
   Client IP: 192.168.1.100
   Proxy IP: 203.0.113.50
   
   Server sees: 203.0.113.50 (proxy)
   Server doesn't see: 192.168.1.100 (client)

3. BYPASS RESTRICTIONS
   Access geo-blocked content
   
   Client in Country A
   → Proxy in Country B
   → Service (thinks request from Country B)

4. CACHING
   Store frequently accessed content
   
   Request 1: Client A → Proxy → Internet → Response
   (Proxy caches response)
   
   Request 2: Client B → Proxy → Returns cached response
   (No internet request needed!)

5. LOGGING/MONITORING
   Track all outgoing requests
   
   Proxy logs:
   ├─ Who accessed what
   ├─ When
   ├─ How much data transferred
   └─ For security/compliance

FORWARD PROXY EXAMPLE (Squid Proxy):

# squid.conf
http_port 3128

# Allow internal network
acl localnet src 192.168.1.0/24
http_access allow localnet

# Block social media
acl social_media dstdomain .facebook.com .twitter.com
http_access deny social_media

# Cache settings
cache_dir ufs /var/spool/squid 10000 16 256

Client configuration:
export HTTP_PROXY=http://proxy.company.com:3128
export HTTPS_PROXY=http://proxy.company.com:3128

Now all HTTP requests go through proxy!

FORWARD PROXY WITH NODE.JS:

const express = require('express');
const axios = require('axios');
const app = express();

app.get('/proxy', async (req, res) => {
    const targetUrl = req.query.url;
    
    // Blocklist
    const blockedDomains = ['facebook.com', 'twitter.com'];
    if (blockedDomains.some(domain => targetUrl.includes(domain))) {
        return res.status(403).send('Blocked by company policy');
    }
    
    try {
        // Forward request to target
        const response = await axios.get(targetUrl);
        
        // Log
        console.log(`${req.ip} accessed ${targetUrl}`);
        
        // Return response
        res.send(response.data);
        
    } catch (error) {
        res.status(500).send('Proxy error');
    }
});

app.listen(3128);

Usage:
GET http://proxy.company.com:3128/proxy?url=https://google.com

CHARACTERISTICS:
✓ Client knows it's using a proxy
✓ Client configures proxy settings
✓ Proxy acts on behalf of client
✓ Server sees proxy IP, not client IP
✓ Used for outbound traffic control
```

### Reverse Proxy

```
┌────────────────────────────────────────────────────────────────┐
│                  REVERSE PROXY                                  │
└────────────────────────────────────────────────────────────────┘

REVERSE PROXY = Sits in front of SERVERS

Acts on behalf of servers when receiving requests

ARCHITECTURE:

┌──────────┐       ┌────────────────────────┐
│ Internet │       │   Your Infrastructure  │
│          │       │                        │
│ ┌──────┐ │       │    ┌──────────────┐    │
│ │Client│ │       │    │Reverse Proxy │    │
│ │  A   │─┼───────┼───→│    (Nginx)   │    │
│ └──────┘ │       │    └──────────────┘    │
│          │       │      ↓   ↓   ↓         │
│ ┌──────┐ │       │   ┌───┐┌───┐┌───┐      │
│ │Client│ │       │   │Sv1││Sv2││Sv3│      │
│ │  B   │─┼───────┼───→└───┘└───┘└───┘      │
│ └──────┘ │       │   (Hidden from client) │
└──────────┘       └────────────────────────┘

Clients → Reverse Proxy → Backend Servers

FROM CLIENT'S PERSPECTIVE:
Proxy appears to be the actual server
Client doesn't know about backend servers

USE CASES:

1. LOAD BALANCING
   Distribute traffic across multiple servers
   
   Client → Reverse Proxy
            ├→ Server 1 (30%)
            ├→ Server 2 (40%)
            └→ Server 3 (30%)

2. SSL TERMINATION
   Handle HTTPS at proxy, HTTP to backends
   
   Client ──[HTTPS]──→ Reverse Proxy ──[HTTP]──→ Servers
   
   Benefits:
   ├─ Only proxy needs SSL certificate
   ├─ Backends don't handle encryption
   └─ Better performance

3. CACHING
   Cache responses from backend
   
   Request 1: Client → Proxy → Server → Response
                       (Cache response)
   
   Request 2: Client → Proxy → Returns cached
                       (Server not hit!)

4. COMPRESSION
   Compress responses before sending to client
   
   Server: 1 MB response
   Proxy: Compresses to 100 KB
   Client: Receives 100 KB (90% savings!)

5. SECURITY
   Hide backend server details
   
   Client sees: proxy.example.com
   Can't see: backend1.internal, backend2.internal
   
   DDoS attacks hit proxy, not backends

6. CENTRALIZED AUTHENTICATION
   Auth at proxy level
   
   Request → Proxy (verify JWT) → Backend
   
   Backends don't need auth logic

7. URL REWRITING
   Route to different backends by path
   
   /api/users → Users Service
   /api/orders → Orders Service
   /api/products → Products Service

NGINX REVERSE PROXY EXAMPLE:

# /etc/nginx/nginx.conf

http {
    upstream backend {
        # Backend servers
        server 10.0.1.10:3000 weight=3;
        server 10.0.1.11:3000 weight=2;
        server 10.0.1.12:3000 weight=1;
    }
    
    server {
        listen 80;
        server_name api.example.com;
        
        # Redirect HTTP to HTTPS
        return 301 https://$server_name$request_uri;
    }
    
    server {
        listen 443 ssl;
        server_name api.example.com;
        
        # SSL certificates
        ssl_certificate /etc/ssl/certs/example.com.crt;
        ssl_certificate_key /etc/ssl/private/example.com.key;
        
        # Logging
        access_log /var/log/nginx/access.log;
        error_log /var/log/nginx/error.log;
        
        # Compression
        gzip on;
        gzip_types text/plain application/json;
        
        # Proxy settings
        location / {
            proxy_pass http://backend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            
            # Timeouts
            proxy_connect_timeout 60s;
            proxy_send_timeout 60s;
            proxy_read_timeout 60s;
        }
        
        # API routes
        location /api/users {
            proxy_pass http://users-service:3001;
        }
        
        location /api/orders {
            proxy_pass http://orders-service:3002;
        }
        
        # Static files (caching)
        location /static/ {
            proxy_pass http://backend;
            proxy_cache my_cache;
            proxy_cache_valid 200 1h;
            expires 1h;
        }
        
        # Health check endpoint
        location /health {
            access_log off;
            return 200 "healthy\n";
        }
    }
}

NODE.JS REVERSE PROXY EXAMPLE:

const express = require('express');
const httpProxy = require('http-proxy');
const app = express();

const proxy = httpProxy.createProxyServer();

// Backend servers
const backends = [
    'http://localhost:3001',
    'http://localhost:3002',
    'http://localhost:3003'
];

let currentBackend = 0;

// Round-robin load balancing
function getNextBackend() {
    const backend = backends[currentBackend];
    currentBackend = (currentBackend + 1) % backends.length;
    return backend;
}

// Logging middleware
app.use((req, res, next) => {
    console.log(`${new Date().toISOString()} ${req.method} ${req.url}`);
    next();
});

// Health check
app.get('/health', (req, res) => {
    res.send('Proxy healthy');
});

// Proxy all other requests
app.use((req, res) => {
    const target = getNextBackend();
    console.log(`Proxying to ${target}`);
    
    proxy.web(req, res, { target }, (error) => {
        console.error('Proxy error:', error);
        res.status(502).send('Bad Gateway');
    });
});

// Handle proxy errors
proxy.on('error', (err, req, res) => {
    console.error('Proxy error:', err);
    res.status(502).send('Bad Gateway');
});

app.listen(80, () => {
    console.log('Reverse proxy running on port 80');
});

ADVANCED REVERSE PROXY (with Caching):

const express = require('express');
const httpProxy = require('http-proxy');
const NodeCache = require('node-cache');
const app = express();

const proxy = httpProxy.createProxyServer();
const cache = new NodeCache({ stdTTL: 300 }); // 5 minutes

const backends = ['http://localhost:3001', 'http://localhost:3002'];
let currentBackend = 0;

app.use((req, res) => {
    const cacheKey = req.url;
    
    // Check cache for GET requests
    if (req.method === 'GET') {
        const cached = cache.get(cacheKey);
        if (cached) {
            console.log(`Cache HIT: ${cacheKey}`);
            return res.send(cached);
        }
    }
    
    // Select backend
    const target = backends[currentBackend];
    currentBackend = (currentBackend + 1) % backends.length;
    
    // Intercept response to cache it
    const originalWrite = res.write;
    const originalEnd = res.end;
    const chunks = [];
    
    res.write = function(chunk) {
        chunks.push(chunk);
        originalWrite.apply(res, arguments);
    };
    
    res.end = function(chunk) {
        if (chunk) chunks.push(chunk);
        
        // Cache successful GET responses
        if (req.method === 'GET' && res.statusCode === 200) {
            const body = Buffer.concat(chunks).toString('utf8');
            cache.set(cacheKey, body);
            console.log(`Cached: ${cacheKey}`);
        }
        
        originalEnd.apply(res, arguments);
    };
    
    proxy.web(req, res, { target });
});

app.listen(80);

CHARACTERISTICS:
✓ Client doesn't know it's using a proxy
✓ Transparent to client
✓ Proxy acts on behalf of servers
✓ Client sees proxy IP/domain
✓ Used for inbound traffic management
```

### Forward Proxy vs Reverse Proxy Comparison

```
┌────────────────────────────────────────────────────────────────┐
│         FORWARD vs REVERSE PROXY                                │
└────────────────────────────────────────────────────────────────┘

FORWARD PROXY                  REVERSE PROXY
═════════════                  ══════════════

Protects CLIENTS               Protects SERVERS

Client knows proxy exists      Client doesn't know proxy exists

Client configures proxy        Transparent to client

Acts on behalf of client       Acts on behalf of server

Outbound traffic control       Inbound traffic control

Server sees proxy IP           Client sees proxy IP

Example: Company firewall      Example: Load balancer

VISUAL COMPARISON:

FORWARD PROXY:
┌────────┐      ┌───────┐      ┌────────┐
│ Client │─────→│Forward│─────→│Internet│
│(knows) │      │ Proxy │      │Servers │
└────────┘      └───────┘      └────────┘
    ↑                               ↓
    └─────── Controls access ───────┘

REVERSE PROXY:
┌────────┐      ┌────────┐      ┌──────────┐
│Internet│─────→│Reverse │─────→│ Backend  │
│Clients │      │ Proxy  │      │ Servers  │
└────────┘      └────────┘      └──────────┘
                    ↑                 ↓
                    └── Distributes ──┘

POSITIONING:

Forward: [Client] ←→ [Proxy] ←→ [Many Servers]
         One or few clients    Many destinations

Reverse: [Many Clients] ←→ [Proxy] ←→ [Your Servers]
         Many clients         Your infrastructure

USE CASE COMPARISON:

FORWARD PROXY:
├─ Employee internet access control
├─ School/library web filtering
├─ VPN services
├─ Corporate network security
└─ Scraping/crawling with IP rotation

REVERSE PROXY:
├─ Website load balancing
├─ API gateway
├─ CDN (Content Delivery Network)
├─ Web application firewall
└─ Microservices gateway

EXAMPLE SCENARIO:

Company XYZ has:
├─ Employees (need to access internet)
└─ Web application (customers access)

Solution:
┌──────────────────────────────────────┐
│        Company XYZ Network           │
│                                      │
│  ┌──────────┐    FORWARD PROXY      │
│  │Employees │───→ Squid Proxy ───→ Internet
│  └──────────┘    (filter sites)     │
│                                      │
│      ←──── REVERSE PROXY             │
│  Internet ←─ Nginx ←── Web Servers   │
│              (load balance)          │
└──────────────────────────────────────┘

BOTH in same company, different purposes!
```

### Real-World Load Balancer + Reverse Proxy Example

```
NETFLIX ARCHITECTURE (Simplified):

                    INTERNET
                       ↓
        ┌──────────────────────────┐
        │    AWS Route 53 (DNS)    │ ← Geolocation routing
        └──────────────────────────┘
                       ↓
        ┌──────────────────────────┐
        │ AWS CloudFront (CDN)     │ ← Reverse Proxy + Cache
        │ (Reverse Proxy)          │   (Static content)
        └──────────────────────────┘
                       ↓
        ┌──────────────────────────┐
        │ AWS ELB (Load Balancer)  │ ← Distribute to regions
        └──────────────────────────┘
                ↓            ↓
        ┌─────────────┐ ┌─────────────┐
        │   US-EAST   │ │   US-WEST   │
        │             │ │             │
        │    ALB      │ │    ALB      │ ← Region load balancers
        │ ↓  ↓  ↓     │ │  ↓  ↓  ↓    │
        │ API Servers │ │ API Servers │
        └─────────────┘ └─────────────┘
                ↓            ↓
        ┌─────────────────────────────┐
        │      Microservices          │
        │ ┌─────┐ ┌─────┐ ┌─────┐    │
        │ │Users│ │Video│ │Recs │    │
        │ └─────┘ └─────┘ └─────┘    │
        └─────────────────────────────┘

LAYERS:
1. DNS Load Balancing (Route 53)
2. CDN/Reverse Proxy (CloudFront)
3. Global Load Balancer (ELB)
4. Regional Load Balancers (ALB)
5. Service Mesh

E-COMMERCE PLATFORM EXAMPLE:

const express = require('express');
const httpProxy = require('http-proxy');
const redis = require('redis');

const app = express();
const proxy = httpProxy.createProxyServer();
const redisClient = redis.createClient();

// Service registry
const services = {
    'users': ['http://localhost:3001', 'http://localhost:3002'],
    'products': ['http://localhost:3003', 'http://localhost:3004'],
    'orders': ['http://localhost:3005', 'http://localhost:3006'],
    'payments': ['http://localhost:3007']
};

// Round-robin counters
const counters = {};

function getNextServer(serviceName) {
    if (!counters[serviceName]) {
        counters[serviceName] = 0;
    }
    
    const servers = services[serviceName];
    const server = servers[counters[serviceName]];
    counters[serviceName] = (counters[serviceName] + 1) % servers.length;
    
    return server;
}

// Middleware: Logging
app.use((req, res, next) => {
    console.log(`${req.method} ${req.url} - ${req.ip}`);
    next();
});

// Middleware: Rate limiting
const rateLimits = new Map();
app.use((req, res, next) => {
    const ip = req.ip;
    const now = Date.now();
    const windowMs = 60000; // 1 minute
    const maxRequests = 100;
    
    if (!rateLimits.has(ip)) {
        rateLimits.set(ip, []);
    }
    
    const requests = rateLimits.get(ip).filter(time => now - time < windowMs);
    
    if (requests.length >= maxRequests) {
        return res.status(429).json({ error: 'Too many requests' });
    }
    
    requests.push(now);
    rateLimits.set(ip, requests);
    next();
});

// Route: Users service
app.use('/api/users', async (req, res) => {
    const target = getNextServer('users');
    console.log(`Routing to users service: ${target}`);
    proxy.web(req, res, { target });
});

// Route: Products service (with caching)
app.get('/api/products/:id', async (req, res) => {
    const productId = req.params.id;
    const cacheKey = `product:${productId}`;
    
    // Check cache
    const cached = await redisClient.get(cacheKey);
    if (cached) {
        console.log(`Cache HIT: ${cacheKey}`);
        return res.json(JSON.parse(cached));
    }
    
    // Cache miss, proxy to backend
    const target = getNextServer('products');
    proxy.web(req, res, { 
        target,
        selfHandleResponse: true 
    });
    
    proxy.once('proxyRes', (proxyRes, req, res) => {
        let body = '';
        proxyRes.on('data', (chunk) => {
            body += chunk;
        });
        proxyRes.on('end', () => {
            // Cache response
            redisClient.setEx(cacheKey, 300, body); // 5 min cache
            res.status(proxyRes.statusCode).send(body);
        });
    });
});

// Route: Orders service (no caching - dynamic data)
app.use('/api/orders', (req, res) => {
    const target = getNextServer('orders');
    proxy.web(req, res, { target });
});

// Route: Payments service (single instance - critical)
app.use('/api/payments', (req, res) => {
    const target = services.payments[0];
    proxy.web(req, res, { target });
});

// Health check
app.get('/health', (req, res) => {
    res.json({
        status: 'healthy',
        services: Object.keys(services),
        uptime: process.uptime()
    });
});

// Error handling
proxy.on('error', (err, req, res) => {
    console.error('Proxy error:', err);
    res.status(502).json({ error: 'Bad Gateway' });
});

app.listen(80, () => {
    console.log('API Gateway running on port 80');
});

FEATURES IMPLEMENTED:
✓ Service routing (microservices)
✓ Load balancing (round-robin)
✓ Caching (Redis)
✓ Rate limiting
✓ Logging
✓ Error handling
✓ Health checks
```

### AWS Load Balancing Services Recap

```
┌────────────────────────────────────────────────────────────────┐
│          AWS LOAD BALANCER COMPARISON                           │
└────────────────────────────────────────────────────────────────┘

1. APPLICATION LOAD BALANCER (ALB)
   Layer 7 (HTTP/HTTPS)
   
   Features:
   ├─ Path-based routing (/api → Service A)
   ├─ Host-based routing (api.domain → Service A)
   ├─ HTTP/2 and WebSocket support
   ├─ SSL termination
   ├─ Request/response headers inspection
   └─ Integration with AWS WAF
   
   Best for:
   ├─ Web applications
   ├─ Microservices
   ├─ Container-based apps
   └─ API gateways
   
   Cost: $0.0225/hour + $0.008/LCU

2. NETWORK LOAD BALANCER (NLB)
   Layer 4 (TCP/UDP)
   
   Features:
   ├─ Ultra-high performance (millions req/sec)
   ├─ Static IP address
   ├─ Preserve client IP
   ├─ TLS termination
   └─ Extreme low latency
   
   Best for:
   ├─ High-performance applications
   ├─ Gaming servers
   ├─ IoT applications
   ├─ Non-HTTP protocols
   └─ When need static IP
   
   Cost: $0.0225/hour + $0.006/LCU

3. GATEWAY LOAD BALANCER (GWLB)
   Layer 3/4
   
   Features:
   ├─ Deploy 3rd party appliances
   ├─ Firewall, IDS/IPS
   ├─ Traffic inspection
   └─ Security appliances
   
   Best for:
   ├─ Security appliances
   ├─ Network virtual appliances
   └─ Advanced traffic inspection
   
   Cost: $0.0125/hour + $0.004/LCU

4. CLASSIC LOAD BALANCER (CLB)
   Legacy - Not recommended for new apps
   
   Layer 4 and 7
   ├─ Being phased out
   └─ Use ALB or NLB instead

DECISION TREE:

Need Layer 7 features (HTTP headers, paths)?
├─ YES → ALB
└─ NO ↓

Need ultra-high performance?
├─ YES → NLB
└─ NO ↓

Need static IP?
├─ YES → NLB
└─ NO ↓

Web application with REST API?
└─ ALB (recommended)
```

---

## Part 2 Summary

You've learned about load balancers and proxies - critical components for scalable systems:

**Key Takeaways:**

✅ **Load Balancer** distributes traffic across multiple servers  
✅ **Algorithms**: Round-robin, least connections, weighted, IP hash  
✅ **Health checks** detect and remove unhealthy servers  
✅ **Forward Proxy** sits in front of clients (outbound control)  
✅ **Reverse Proxy** sits in front of servers (inbound control)  
✅ **Reverse proxy features**: Load balancing, SSL termination, caching, compression  
✅ **AWS offers** ALB (Layer 7), NLB (Layer 4), and GWLB  
✅ **Modern architectures** use reverse proxies as API gateways

**Next in Chapter 4:**
- Part 3: Decoupling Systems (Message queues, pub/sub, event-driven)
- Part 4: Fault Tolerance and Redundancy (Failure recovery, disaster recovery)
