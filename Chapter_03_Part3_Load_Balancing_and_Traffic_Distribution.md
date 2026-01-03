# Chapter 3.4 (Continued): Load Balancers

## Elastic Load Balancer (Application Load Balancer)

### What is a Load Balancer?

```
┌────────────────────────────────────────────────────────────────┐
│                  LOAD BALANCER CONCEPT                          │
└────────────────────────────────────────────────────────────────┘

WITHOUT LOAD BALANCER:
    Users → Single Server
    
    Problems:
    ├─ Server crashes = All users affected
    ├─ Too much traffic = Server overwhelmed
    └─ Updates = Downtime required

WITH LOAD BALANCER:
    Users → Load Balancer → Multiple Servers
    
    Benefits:
    ├─ Distribute traffic evenly
    ├─ Health checks (skip unhealthy servers)
    ├─ Rolling updates (zero downtime)
    └─ Auto-scaling integration

REAL-WORLD ANALOGY: Restaurant Host
    Without: Customers pick their own table (chaos!)
    With: Host distributes customers evenly across sections
```

### Visual Architecture

```
┌────────────────────────────────────────────────────────────────┐
│              LOAD BALANCER ARCHITECTURE                         │
└────────────────────────────────────────────────────────────────┘

         Internet
            │
            ▼
    ┌───────────────┐
    │    Route 53   │  ← DNS: yourdomain.com
    │     (DNS)     │
    └───────────────┘
            │
            ▼
    ┌───────────────┐
    │ Application   │  ← Load Balancer
    │Load Balancer  │     (ALB)
    └───────────────┘
            │
    ┌───────┼───────────┐
    │       │           │
    ▼       ▼           ▼
┌──────┐ ┌──────┐ ┌──────┐
│ EC2  │ │ EC2  │ │ EC2  │  ← Target servers
│  #1  │ │  #2  │ │  #3  │
└──────┘ └──────┘ └──────┘
us-east-1a us-east-1b us-east-1c

Traffic Distribution:
Request 1 → EC2 #1 (33%)
Request 2 → EC2 #2 (33%)
Request 3 → EC2 #3 (33%)

If EC2 #2 fails:
Request 1 → EC2 #1 (50%)
Request 2 → EC2 #3 (50%)  ← Automatic failover!
```

### AWS Load Balancer Types

```
┌────────────────────────────────────────────────────────────────┐
│           AWS LOAD BALANCER COMPARISON                          │
└────────────────────────────────────────────────────────────────┘

TYPE                LAYER    USE CASE               SPEED
────                ─────    ────────               ─────

Application         Layer 7  Web apps, HTTP/HTTPS   Good
Load Balancer       (HTTP)   Content-based routing
(ALB)

Network             Layer 4  TCP/UDP traffic        Fast
Load Balancer       (TCP)    High performance       (Millions RPS)
(NLB)                        Static IP needed

Gateway             Layer 3  Firewall integration   N/A
Load Balancer       (IP)     Security appliances
(GWLB)

Classic             Layer 4/7 Legacy (deprecated)   Avoid
Load Balancer       (Both)   Don't use for new apps
(CLB)
```

### Application Load Balancer (ALB) Deep Dive

**Key Features:**

```
1. HOST-BASED ROUTING
   ├─ api.example.com → API servers
   └─ www.example.com → Web servers

2. PATH-BASED ROUTING
   ├─ example.com/api/* → API servers
   ├─ example.com/images/* → Image servers
   └─ example.com/* → Web servers

3. HTTP HEADER ROUTING
   ├─ User-Agent: Mobile → Mobile app servers
   └─ User-Agent: Desktop → Desktop servers

4. QUERY STRING ROUTING
   ├─ example.com?version=v1 → Old API
   └─ example.com?version=v2 → New API

5. HEALTH CHECKS
   ├─ Ping /health every 30 seconds
   ├─ Unhealthy threshold: 2 failures
   └─ Remove unhealthy targets automatically

6. SSL/TLS TERMINATION
   ├─ Handle HTTPS at load balancer
   ├─ Backend servers use HTTP (less load)
   └─ Centralized certificate management

7. STICKY SESSIONS
   ├─ Keep user on same server
   └─ Useful for session-based apps

8. WEBSOCKET SUPPORT
   └─ Long-lived connections
```

### Creating an Application Load Balancer

```
STEP 1: EC2 Console → Load Balancers → Create

STEP 2: Choose Type
    Select: Application Load Balancer

STEP 3: Basic Configuration
    Name: my-web-alb
    Scheme: 
    ├─ Internet-facing (public access)
    └─ Internal (VPC only)
    
    Choose: Internet-facing
    
    IP address type: IPv4

STEP 4: Network Mapping
    VPC: Select your VPC
    
    Availability Zones:
    ☑ us-east-1a (subnet: public-1a)
    ☑ us-east-1b (subnet: public-1b)
    ☑ us-east-1c (subnet: public-1c)
    
    ⚠️ Must select at least 2 AZs
    ⚠️ Use public subnets for internet-facing

STEP 5: Security Groups
    Create new security group:
    Name: alb-sg
    Inbound rules:
    ├─ Type: HTTP, Port: 80, Source: 0.0.0.0/0
    └─ Type: HTTPS, Port: 443, Source: 0.0.0.0/0

STEP 6: Listeners and Routing
    Default listener:
    ├─ Protocol: HTTP
    ├─ Port: 80
    └─ Default action: Forward to target group
    
    Create target group:
    ├─ Name: web-servers-tg
    ├─ Target type: Instances
    ├─ Protocol: HTTP
    ├─ Port: 80
    └─ Health check path: /

STEP 7: Register Targets
    Available instances:
    ☑ web-server-1 (us-east-1a)
    ☑ web-server-2 (us-east-1b)
    ☑ web-server-3 (us-east-1c)
    
    Click: Include as pending

STEP 8: Create Load Balancer
    Review settings → Create
    
    Status: Provisioning → Active (2-3 minutes)
    
    DNS Name: my-web-alb-123456.us-east-1.elb.amazonaws.com
    
    ✅ Access via DNS name to test!
```

### Target Groups Explained

```
┌────────────────────────────────────────────────────────────────┐
│                    TARGET GROUPS                                │
└────────────────────────────────────────────────────────────────┘

TARGET GROUP = Collection of servers that receive traffic

TYPES:
1. INSTANCE TARGETS
   └─ Route to EC2 instance IDs

2. IP TARGETS
   └─ Route to specific IP addresses
      Use: On-premise servers, containers

3. LAMBDA TARGETS
   └─ Route to Lambda functions
      Use: Serverless backends

HEALTH CHECKS:
┌──────────────────────────────────────┐
│ Protocol: HTTP                       │
│ Path: /health                        │
│ Port: 80                             │
│ Interval: 30 seconds                 │
│ Timeout: 5 seconds                   │
│ Healthy threshold: 2 (consecutive)   │
│ Unhealthy threshold: 2 (consecutive) │
└──────────────────────────────────────┘

HEALTH CHECK FLOW:
    ALB → GET /health → Server
         ← 200 OK ← Server
    
    If 200 OK:    Healthy ✅
    If 500 Error: Start failure count
    If 2 failures: Mark unhealthy ❌
    If unhealthy: Stop routing traffic
```

### Advanced Routing Rules

```
EXAMPLE 1: API Versioning

Rule 1: Path = /api/v2/*
    → Forward to: api-v2-target-group

Rule 2: Path = /api/v1/*
    → Forward to: api-v1-target-group

Rule 3: Default
    → Forward to: web-target-group

EXAMPLE 2: Mobile vs Desktop

Rule 1: Header User-Agent contains "Mobile"
    → Forward to: mobile-target-group

Rule 2: Header User-Agent contains "Desktop"
    → Forward to: desktop-target-group

EXAMPLE 3: Canary Deployment

Rule 1: Header X-Canary = "true"
    → Forward to: new-version-tg (100%)

Rule 2: Default
    → Forward to:
       ├─ old-version-tg (95% weight)
       └─ new-version-tg (5% weight)

This routes 5% of normal traffic to new version!
```

### Load Balancer Setup with Multiple EC2 Instances

**Complete Example: E-Commerce Site**

```
ARCHITECTURE:
    Users
      ↓
    ALB (my-shop-alb)
      ↓
    ┌─────┴──────┬──────────┐
    ▼            ▼          ▼
  EC2-1        EC2-2      EC2-3
  (PHP)        (PHP)      (PHP)
    ↓            ↓          ↓
  [Shared Storage: EFS]
    ↓
  [Database: RDS MySQL]

STEP-BY-STEP SETUP:

STEP 1: Create 3 EC2 Instances
    Name: web-server-1, web-server-2, web-server-3
    AMI: Amazon Linux 2023
    Type: t2.micro
    AZs: us-east-1a, 1b, 1c
    
    User data (all instances):
    #!/bin/bash
    yum update -y
    yum install -y httpd
    systemctl start httpd
    systemctl enable httpd
    
    # Show which server is responding
    INSTANCE_ID=$(ec2-metadata --instance-id | cut -d " " -f 2)
    echo "<h1>Server: $INSTANCE_ID</h1>" > /var/www/html/index.html
    
    Security Group:
    ├─ Type: HTTP, Port: 80, Source: alb-sg
    └─ Type: SSH, Port: 22, Source: My IP

STEP 2: Create Application Load Balancer
    (Follow previous steps)
    Name: my-shop-alb

STEP 3: Create Target Group
    Name: shop-servers
    Targets: web-server-1, 2, 3
    Health check: /index.html

STEP 4: Test Load Distribution
    # Get ALB DNS
    my-shop-alb-123456.us-east-1.elb.amazonaws.com
    
    # Test multiple times
    curl http://my-shop-alb-123456.us-east-1.elb.amazonaws.com
    Response: <h1>Server: i-0abc123</h1>
    
    curl http://my-shop-alb-123456.us-east-1.elb.amazonaws.com
    Response: <h1>Server: i-0def456</h1>
    
    curl http://my-shop-alb-123456.us-east-1.elb.amazonaws.com
    Response: <h1>Server: i-0ghi789</h1>
    
    ✅ Traffic distributed across servers!

STEP 5: Test Failover
    # Stop one server
    EC2 Console → Stop web-server-2
    
    # Health check detects failure
    Target Group → Targets → web-server-2: Unhealthy
    
    # Test again
    curl (multiple times)
    Response: Only i-0abc123 and i-0ghi789
    
    ✅ Automatic failover working!

STEP 6: Add HTTPS Support
    ALB → Listeners → Add listener
    ├─ Protocol: HTTPS
    ├─ Port: 443
    ├─ Certificate: Request from ACM or upload
    └─ Forward to: shop-servers
    
    Optional: Redirect HTTP to HTTPS
    ├─ Edit HTTP listener
    └─ Default action: Redirect to HTTPS
```

### Load Balancer Cost Considerations

```
┌────────────────────────────────────────────────────────────────┐
│              ALB COST BREAKDOWN                                 │
└────────────────────────────────────────────────────────────────┘

PRICING COMPONENTS:

1. LOAD BALANCER HOURS
   └─ $0.0225/hour = $16.43/month (running 24/7)

2. LOAD BALANCER CAPACITY UNITS (LCU)
   └─ $0.008/LCU-hour
   
   1 LCU includes:
   ├─ 25 new connections/sec
   ├─ 3,000 active connections/min
   ├─ 1 GB/hour for EC2 targets
   └─ 0.4 GB/hour for Lambda targets

COST EXAMPLES:

SMALL WEBSITE (1,000 visitors/day):
├─ Load Balancer: $16.43/month
├─ LCUs: ~$5/month
├─ Data Transfer: ~$5/month
└─ Total: ~$26/month

MEDIUM APP (100,000 visitors/day):
├─ Load Balancer: $16.43/month
├─ LCUs: ~$50/month
├─ Data Transfer: ~$100/month
└─ Total: ~$166/month

LARGE APP (1M visitors/day):
├─ Load Balancer: $16.43/month
├─ LCUs: ~$500/month
├─ Data Transfer: ~$1,000/month
└─ Total: ~$1,516/month

⚠️ DATA TRANSFER COSTS:
├─ Traffic to ALB: Free
├─ Traffic from ALB to EC2 (same AZ): Free
├─ Traffic from ALB to EC2 (diff AZ): $0.01/GB
└─ Traffic to internet: $0.09/GB

COST OPTIMIZATION TIPS:
1. Keep ALB and targets in same AZ when possible
2. Use caching (CloudFront) to reduce traffic
3. Compress responses (gzip)
4. Use connection pooling
5. Consider Network Load Balancer for simple TCP
   (NLB is cheaper for high throughput)
```

### Network Load Balancer

```
┌────────────────────────────────────────────────────────────────┐
│           APPLICATION VS NETWORK LOAD BALANCER                  │
└────────────────────────────────────────────────────────────────┘

ASPECT              ALB                    NLB
──────              ───                    ───

Layer               7 (HTTP/HTTPS)         4 (TCP/UDP)
Performance         Good (100K RPS)        Excellent (Millions RPS)
Latency             ~10ms                  ~100μs (ultra-low)
Features            Rich (routing)         Basic
Static IP           No                     Yes ✅
WebSocket           Yes                    Yes
SSL Termination     Yes                    Yes
Pricing             Higher                 Lower
Target Ports        One                    Multiple

USE ALB FOR:
├─ Web applications
├─ RESTful APIs
├─ Microservices with complex routing
├─ Content-based routing
└─ HTTP/HTTPS traffic

USE NLB FOR:
├─ Gaming servers
├─ IoT applications
├─ TCP/UDP protocols
├─ Millions of requests per second
├─ Need static IP addresses
├─ Extreme performance requirements
└─ Non-HTTP protocols

EXAMPLE: Gaming Server

    Players
       ↓
     NLB (static IPs: 54.x.x.x, 18.y.y.y)
       ↓
    ┌──┴────┬──────┐
    ▼       ▼      ▼
  Game1   Game2  Game3
  (TCP    (TCP   (TCP
  :7777)  :7778) :7779)

Benefits:
├─ Ultra-low latency (critical for gaming)
├─ Static IPs (players can whitelist in firewall)
├─ Millions of concurrent connections
└─ Supports multiple ports
```

### NLB Creation Example

```
STEP 1: Create Network Load Balancer
    EC2 Console → Load Balancers → Create
    Type: Network Load Balancer
    Name: gaming-nlb

STEP 2: Network Mapping
    VPC: my-vpc
    Subnets: Select public subnets in 2+ AZs
    
    ☑ Enable static IP (Elastic IP)
    
    Result:
    ├─ us-east-1a: 18.234.x.x
    └─ us-east-1b: 3.123.y.y

STEP 3: Listeners
    Protocol: TCP
    Port: 7777
    Default action: Forward to target group

STEP 4: Target Group
    Name: game-servers
    Protocol: TCP
    Port: 7777
    Health check:
    ├─ Protocol: TCP
    └─ Port: 7777

STEP 5: Register Targets
    Add EC2 instances running game servers

STEP 6: Test
    # Connect to static IP
    telnet 18.234.x.x 7777
    Connected! ✅
    
    # Players can whitelist this IP
    Firewall: Allow 18.234.x.x
```

### Load Balancer Best Practices

```
1. MULTI-AZ DEPLOYMENT
   ├─ Always deploy in at least 2 AZs
   ├─ Use 3 AZs for production
   └─ Each AZ has independent power/network

2. HEALTH CHECKS
   ├─ Check critical path (/api/health, not /ping)
   ├─ Set appropriate thresholds
   ├─ Monitor health check failures
   └─ Return 200 only if service truly healthy

3. CONNECTION DRAINING
   ├─ Enable deregistration delay (300 seconds)
   ├─ Allows in-flight requests to complete
   └─ Prevents abrupt disconnections

4. ACCESS LOGS
   ├─ Enable for debugging
   ├─ Store in S3
   ├─ Analyze traffic patterns
   └─ Identify bot traffic

5. MONITORING
   ├─ CloudWatch metrics: Request count, latency
   ├─ Set alarms for high latency
   ├─ Track 5xx errors
   └─ Monitor unhealthy target count

6. SECURITY
   ├─ Use security groups to restrict access
   ├─ Enable HTTPS with ACM certificates
   ├─ Use WAF for application protection
   └─ Implement rate limiting

7. COST OPTIMIZATION
   ├─ Use single ALB with path routing vs multiple ALBs
   ├─ Enable cross-zone load balancing carefully
   ├─ Consider NLB for simple TCP workloads
   └─ Use CloudFront in front of ALB
```

### Troubleshooting Common Issues

```
PROBLEM 1: 502 Bad Gateway
Causes:
├─ Target application returning errors
├─ Target not responding within timeout
├─ Security group blocking traffic
└─ Health check path returns error

Solution:
1. Check target group health status
2. Verify security group allows traffic from ALB
3. Check application logs on targets
4. Increase idle timeout if needed

PROBLEM 2: Unhealthy Targets
Causes:
├─ Application not running
├─ Health check path doesn't exist
├─ Security group blocking health checks
└─ Application too slow to respond

Solution:
1. Test health check URL manually:
   curl http://target-ip/health
2. Check security group inbound rules
3. Increase health check timeout
4. Fix application health endpoint

PROBLEM 3: Uneven Traffic Distribution
Causes:
├─ Sticky sessions enabled
├─ Some targets in unhealthy state
├─ Long-lived connections
└─ Different target capacities

Solution:
1. Disable sticky sessions if not needed
2. Ensure all targets healthy
3. Use connection draining
4. Use same instance types

PROBLEM 4: High Latency
Causes:
├─ Targets in different AZ (cross-AZ latency)
├─ SSL termination at target
├─ Application slow to respond
└─ Health check interval too aggressive

Solution:
1. Use targets in same AZ as ALB
2. Terminate SSL at ALB
3. Optimize application performance
4. Cache static content
```

### Real-World Architecture Example

```
E-COMMERCE PLATFORM WITH ALB

                  Route 53 (DNS)
                       │
                       ▼
              ┌─────────────────┐
              │   CloudFront    │  ← CDN for static assets
              │      (CDN)      │
              └─────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
        ▼              ▼              ▼
   Static S3     WAF + ALB       API ALB
   (images)    (Web traffic)  (API traffic)
                       │              │
        ┌──────────────┼──────────────┘
        │              │
        ▼              ▼
   Web Server    API Servers
   Target Group  Target Group
        │              │
   ┌────┴────┐    ┌────┴────┐
   ▼    ▼    ▼    ▼    ▼    ▼
  EC2  EC2  EC2  EC2  EC2  EC2
        │              │
        └──────┬───────┘
               ▼
          ┌─────────┐
          │   RDS   │  ← Database (Multi-AZ)
          └─────────┘

Traffic Flow:
1. User → Route 53 → CloudFront
2. Static files → S3
3. Dynamic content → WAF → ALB → Web Servers
4. API calls → API ALB → API Servers
5. All servers → RDS

Benefits:
├─ High availability (multi-AZ)
├─ Auto-scaling with ALB
├─ DDoS protection (WAF)
├─ Global performance (CloudFront)
└─ Cost-effective (pay for usage)
```

---

## Chapter 3.4 Summary

**Key Takeaways:**

1. **Load Balancers** distribute traffic across multiple servers, improving availability and scalability

2. **ALB (Application Load Balancer)** operates at Layer 7, offering rich routing features for HTTP/HTTPS traffic

3. **NLB (Network Load Balancer)** operates at Layer 4, providing ultra-low latency for TCP/UDP traffic

4. **Target Groups** organize backend servers and include health checking

5. **Health Checks** automatically detect and remove unhealthy targets

6. **Cost** includes hourly charge (~$16/month) plus LCU usage (~$5-500/month based on traffic)

7. **Best Practices** include multi-AZ deployment, proper health checks, monitoring, and security

---

**What's Next:** Section 3.5 covers AWS Database Services (RDS, Aurora, DynamoDB)
