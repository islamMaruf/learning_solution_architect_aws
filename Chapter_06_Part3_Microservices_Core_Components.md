# Chapter 6: Architectural Styles and Microservices
## Part 3: Microservices Core Components

### Introduction to Microservices Infrastructure

```
┌────────────────────────────────────────────────────────────────┐
│         MICROSERVICES INFRASTRUCTURE COMPONENTS                 │
└────────────────────────────────────────────────────────────────┘

Microservices need supporting infrastructure to work effectively

KEY COMPONENTS:

┌─────────────────────────────────────────────────────────────┐
│                    CLIENT/USER                               │
└──────────────────────────┬──────────────────────────────────┘
                           ↓
                  ┌────────────────┐
                  │  API GATEWAY   │  ← Single entry point
                  └────────┬───────┘
                           ↓
                  ┌────────────────┐
                  │ LOAD BALANCER  │  ← Distribute traffic
                  └────────┬───────┘
         ┌─────────────────┼─────────────────┐
         ↓                 ↓                  ↓
    ┌────────┐        ┌────────┐        ┌────────┐
    │Service │        │Service │        │Service │
    │   A    │←──────→│   B    │←──────→│   C    │
    └───┬────┘        └───┬────┘        └───┬────┘
        │                 │                  │
        └────────────┬────┴──────────────────┘
                     ↓
            ┌─────────────────┐
            │SERVICE DISCOVERY│  ← Find services
            └─────────────────┘
                     ↓
              ┌─────────────┐
              │SERVICE MESH │  ← Manage communication
              └─────────────┘

REAL-WORLD ANALOGY: Shopping Mall

SERVICE DISCOVERY = Directory
├─ Find stores by name
├─ Get store locations
└─ Check store hours

API GATEWAY = Main Entrance
├─ Security check
├─ Information desk
└─ Route to correct section

LOAD BALANCER = Traffic Director
├─ Multiple entrances to popular stores
├─ Direct people to less crowded entrance
└─ Balance foot traffic

SERVICE MESH = Mall Management
├─ Maintenance and repairs
├─ Monitor all stores
└─ Coordinate between stores

WHY THESE COMPONENTS?

PROBLEM 1: How do services find each other?
├─ Services scale up/down dynamically
├─ IP addresses change
└─ SOLUTION: Service Discovery

PROBLEM 2: How to expose services to clients?
├─ Don't want to expose all services
├─ Need authentication/rate limiting
└─ SOLUTION: API Gateway

PROBLEM 3: How to distribute load?
├─ Multiple instances of each service
├─ Some instances may be slow
└─ SOLUTION: Load Balancer

PROBLEM 4: How to manage service communication?
├─ Retry logic
├─ Monitoring
├─ Security
└─ SOLUTION: Service Mesh

PROBLEM 5: How to deploy consistently?
├─ Different environments
├─ Dependency conflicts
└─ SOLUTION: Containerization

Let's explore each component in detail!
```

### Service Discovery

```
┌────────────────────────────────────────────────────────────────┐
│                    SERVICE DISCOVERY                            │
└────────────────────────────────────────────────────────────────┘

SERVICE DISCOVERY = Registry that tracks service locations

Without Service Discovery:
Service A needs Service B
├─ Where is Service B?
├─ What's the IP address?
├─ What port is it on?
└─ Is it healthy?

Hardcoding doesn't work:
const SERVICE_B_URL = "http://192.168.1.10:3000";
// What if Service B moves? What if there are multiple instances?

HOW SERVICE DISCOVERY WORKS:

1. SERVICE REGISTRATION
   Services register themselves when they start
   
   Service B starts:
   ├─ "Hi, I'm Service B"
   ├─ "I'm at 192.168.1.10:3000"
   ├─ "I'm healthy and ready"
   └─ Registry stores this info

2. SERVICE LOOKUP
   Services query registry to find others
   
   Service A needs Service B:
   ├─ Asks registry: "Where is Service B?"
   ├─ Registry responds: "192.168.1.10:3000"
   └─ Service A connects to that address

3. HEALTH CHECKING
   Registry monitors service health
   
   Registry pings Service B every 10s:
   ├─ If responds: Mark as healthy
   └─ If no response: Remove from registry

ARCHITECTURE:

┌─────────────────────────────────────────────────────────────┐
│                  SERVICE REGISTRY                            │
│                                                              │
│  Services:                                                   │
│  ├─ OrderService: [192.168.1.10:3000, 192.168.1.11:3000]   │
│  ├─ UserService: [192.168.1.20:3001]                       │
│  └─ PaymentService: [192.168.1.30:3002]                    │
└──────────────────┬───────────────────────────────────────────┘
                   ↑
      ┌────────────┼────────────┐
      │ Register   │ Discover   │
      ↓            ↓            ↓
┌──────────┐ ┌──────────┐ ┌──────────┐
│ Order    │ │ User     │ │ Payment  │
│ Service  │ │ Service  │ │ Service  │
└──────────┘ └──────────┘ └──────────┘

PATTERNS:

1. CLIENT-SIDE DISCOVERY
   Client queries registry, then calls service
   
   Client → Registry: "Where is OrderService?"
   Registry → Client: "192.168.1.10:3000"
   Client → OrderService: Make request
   
   Pros:
   ✓ Client controls load balancing
   ✓ No extra hop
   
   Cons:
   ✗ Client needs discovery logic
   ✗ Tight coupling to registry

2. SERVER-SIDE DISCOVERY
   Load balancer queries registry
   
   Client → Load Balancer: Request
   Load Balancer → Registry: "Where is OrderService?"
   Load Balancer → OrderService: Forward request
   
   Pros:
   ✓ Client doesn't need discovery logic
   ✓ Loose coupling
   
   Cons:
   ✗ Extra hop (load balancer)
   ✗ Load balancer complexity

POPULAR SERVICE DISCOVERY TOOLS:

1. CONSUL (HashiCorp)
2. EUREKA (Netflix)
3. ETCD (CoreOS)
4. AWS CLOUD MAP
5. KUBERNETES DNS

┌────────────────────────────────────────────────────────────────┐
│          INFRASTRUCTURE VS APPLICATION CODE                     │
└────────────────────────────────────────────────────────────────┘

IMPORTANT DISTINCTION:

INFRASTRUCTURE CODE (Terraform/CloudFormation/Helm):
├─ Create service discovery namespaces
├─ Define load balancer rules
├─ Configure API Gateway routes
├─ Set up VPCs, subnets, security groups
├─ Define resource limits and policies
└─ Provision cloud resources

APPLICATION CODE (Node.js/Python/Go):
├─ Register service instances on startup
├─ Deregister on shutdown
├─ Discover other service endpoints
├─ Make HTTP/gRPC calls to services
├─ Implement business logic
└─ Handle health checks

EXAMPLE - Service Discovery:

❌ WRONG (Creating infrastructure in app code):
```javascript
// DON'T DO THIS in production!
const aws = require('aws-sdk');
const sd = new aws.ServiceDiscovery();

// Creating namespace in application code
await sd.createPrivateDnsNamespace({
    Name: 'myapp.local'
}).promise();
```

✓ CORRECT (Infrastructure in Terraform):
```hcl
# terraform/service-discovery.tf
resource "aws_service_discovery_private_dns_namespace" "main" {
  name = "myapp.local"
  vpc  = aws_vpc.main.id
}
```

✓ CORRECT (Application code uses existing infrastructure):
```javascript
// Application registers itself with existing namespace
const SERVICE_ID = process.env.SERVICE_DISCOVERY_ID; // From Terraform
await servicediscovery.registerInstance({
    ServiceId: SERVICE_ID,
    InstanceId: os.hostname(),
    Attributes: {
        AWS_INSTANCE_IPV4: getLocalIP(),
        AWS_INSTANCE_PORT: '3000'
    }
}).promise();
```

WHY SEPARATE THEM?

INFRASTRUCTURE AS CODE (IaC):
✓ Version controlled
✓ Repeatable deployments
✓ Infrastructure changes reviewed
✓ Automated via CI/CD
✓ Can recreate entire environment
✓ Team collaboration on infrastructure

APPLICATION CODE CREATING INFRASTRUCTURE:
✗ Hard to track changes
✗ Can't easily rollback
✗ No peer review of infrastructure
✗ Can create duplicate resources
✗ Tightly couples app to cloud provider
✗ Difficult to manage permissions

DEPLOYMENT WORKFLOW:

1. INFRASTRUCTURE FIRST (Terraform):
   terraform apply
   ├─ Creates VPC, subnets
   ├─ Creates service discovery namespace
   ├─ Creates load balancers
   ├─ Creates API Gateway
   └─ Outputs: namespace_id, alb_dns, api_url

2. THEN DEPLOY APPLICATION (Docker/K8s):
   docker run -e SERVICE_DISCOVERY_ID=$namespace_id app:latest
   ├─ App reads infrastructure IDs from env vars
   ├─ Registers itself with service discovery
   ├─ Discovers other services
   └─ Handles business logic

AWS CLOUD MAP EXAMPLE:

NOTE: Infrastructure (namespaces, services) defined using Terraform/IaC.
Application code only registers instances and discovers services.

Infrastructure Setup (Terraform):
```hcl
# terraform/service-discovery.tf

# Create private DNS namespace for service discovery
resource "aws_service_discovery_private_dns_namespace" "app_namespace" {
  name        = "myapp.local"
  description = "Service discovery for my application"
  vpc         = aws_vpc.main.id

  tags = {
    Environment = "production"
  }
}

# Create service discovery service for Order Service
resource "aws_service_discovery_service" "order_service" {
  name = "order-service"

  dns_config {
    namespace_id = aws_service_discovery_private_dns_namespace.app_namespace.id
    
    dns_records {
      ttl  = 60
      type = "A"
    }

    routing_policy = "MULTIVALUE"
  }

  health_check_custom_config {
    failure_threshold = 1
  }

  tags = {
    Service = "order-service"
  }
}

# Create service for User Service
resource "aws_service_discovery_service" "user_service" {
  name = "user-service"

  dns_config {
    namespace_id = aws_service_discovery_private_dns_namespace.app_namespace.id
    
    dns_records {
      ttl  = 60
      type = "A"
    }

    routing_policy = "MULTIVALUE"
  }

  health_check_custom_config {
    failure_threshold = 1
  }
}

# Outputs for application to use
output "order_service_discovery_id" {
  value       = aws_service_discovery_service.order_service.id
  description = "Service Discovery ID for Order Service"
}

output "namespace_id" {
  value = aws_service_discovery_private_dns_namespace.app_namespace.id
}
```

Application Code (Service Registration):
```javascript
const express = require('express');
const AWS = require('aws-sdk');
const os = require('os');

const app = express();
const servicediscovery = new AWS.ServiceDiscovery();

// These values come from Terraform outputs or environment variables
const SERVICE_ID = process.env.SERVICE_DISCOVERY_ID; // From Terraform
const INSTANCE_ID = os.hostname();

// Register instance when starting
async function registerService() {
    const params = {
        ServiceId: SERVICE_ID,
        InstanceId: INSTANCE_ID,
        Attributes: {
            AWS_INSTANCE_IPV4: getLocalIP(),
            AWS_INSTANCE_PORT: '3000'
        }
    };
    
    await servicediscovery.registerInstance(params).promise();
    console.log('Service registered with Cloud Map');
}

// Deregister when shutting down
async function deregisterService() {
    const params = {
        ServiceId: SERVICE_ID,
        InstanceId: INSTANCE_ID
    };
    
    await servicediscovery.deregisterInstance(params).promise();
    console.log('Service deregistered');
}

function getLocalIP() {
    const interfaces = os.networkInterfaces();
    for (const name of Object.keys(interfaces)) {
        for (const iface of interfaces[name]) {
            if (iface.family === 'IPv4' && !iface.internal) {
                return iface.address;
            }
        }
    }
    return '127.0.0.1';
}

// Start server and register
async function start() {
    await registerService();
    
    app.get('/health', (req, res) => {
        res.json({ status: 'healthy' });
    });
    
    app.listen(3000, () => {
        console.log('Order service listening on port 3000');
    });
    
    // Handle shutdown gracefully
    process.on('SIGTERM', async () => {
        await deregisterService();
        process.exit(0);
    });
}

start();
```

Application Code (Service Discovery - Client Side):
```javascript
const AWS = require('aws-sdk');
const fetch = require('node-fetch');

const servicediscovery = new AWS.ServiceDiscovery();

// Service discovery infrastructure already created via Terraform

class ServiceClient {
    constructor(serviceName) {
        this.serviceName = serviceName;
        this.instances = [];
        this.currentIndex = 0;
    }
    
    // Discover service instances
    async discover() {
        const params = {
            NamespaceName: 'myapp.local',
            ServiceName: this.serviceName
        };
        
        const result = await servicediscovery.discoverInstances(params).promise();
        
        this.instances = result.Instances.map(instance => ({
            ip: instance.Attributes.AWS_INSTANCE_IPV4,
            port: instance.Attributes.AWS_INSTANCE_PORT,
            healthy: instance.HealthStatus === 'HEALTHY'
        }));
        
        // Filter only healthy instances
        this.instances = this.instances.filter(i => i.healthy);
        
        console.log(`Discovered ${this.instances.length} healthy instances`);
    }
    
    // Round-robin load balancing
    getNextInstance() {
        if (this.instances.length === 0) {
            throw new Error('No healthy instances available');
        }
        
        const instance = this.instances[this.currentIndex];
        this.currentIndex = (this.currentIndex + 1) % this.instances.length;
        return instance;
    }
    
    // Make request to service
    async request(path, options = {}) {
        // Refresh instances periodically
        if (this.instances.length === 0) {
            await this.discover();
        }
        
        const instance = this.getNextInstance();
        const url = `http://${instance.ip}:${instance.port}${path}`;
        
        try {
            const response = await fetch(url, options);
            return response;
        } catch (error) {
            console.error(`Request failed to ${url}:`, error.message);
            
            // Remove failed instance
            this.instances = this.instances.filter(i => i !== instance);
            
            // Retry with another instance
            if (this.instances.length > 0) {
                return this.request(path, options);
            }
            
            throw error;
        }
    }
}

// Usage
async function example() {
    const orderClient = new ServiceClient('order-service');
    
    // Discover instances
    await orderClient.discover();
    
    // Make requests (automatically load balanced)
    const response = await orderClient.request('/orders/123');
    const order = await response.json();
    console.log('Order:', order);
}
```

KUBERNETES SERVICE DISCOVERY:

In Kubernetes, service discovery is built-in via DNS

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: order-service
spec:
  selector:
    app: order
  ports:
    - protocol: TCP
      port: 80
      targetPort: 3000
```

Services can call each other by name:
```javascript
// Just use service name as hostname!
const response = await fetch('http://order-service/orders/123');

// Kubernetes DNS resolves 'order-service' to correct IP
// Load balances across all pods automatically
```

CONSUL EXAMPLE:

```javascript
const Consul = require('consul');

const consul = new Consul({
    host: 'localhost',
    port: 8500
});

// Register service
async function register() {
    await consul.agent.service.register({
        name: 'order-service',
        id: 'order-service-1',
        address: '192.168.1.10',
        port: 3000,
        check: {
            http: 'http://192.168.1.10:3000/health',
            interval: '10s',
            timeout: '5s'
        }
    });
}

// Discover service
async function discover(serviceName) {
    const result = await consul.health.service({
        service: serviceName,
        passing: true // Only healthy instances
    });
    
    return result.map(entry => ({
        address: entry.Service.Address,
        port: entry.Service.Port
    }));
}

// Usage
async function example() {
    await register();
    
    const instances = await discover('payment-service');
    console.log('Payment service instances:', instances);
    
    // Pick random instance
    const instance = instances[Math.floor(Math.random() * instances.length)];
    const url = `http://${instance.address}:${instance.port}/charge`;
    
    const response = await fetch(url, {
        method: 'POST',
        body: JSON.stringify({ amount: 100 })
    });
}
```

HEALTH CHECKS:

Service discovery relies on health checks

Types:
1. HTTP Health Check
   GET /health returns 200 OK
   
2. TCP Health Check
   Can connect to port?
   
3. Script Health Check
   Run custom script

Example health endpoint:
```javascript
app.get('/health', async (req, res) => {
    // Check database connection
    let dbHealthy = false;
    try {
        await db.query('SELECT 1');
        dbHealthy = true;
    } catch (error) {
        console.error('Database unhealthy:', error);
    }
    
    // Check dependencies
    let paymentServiceHealthy = false;
    try {
        const response = await fetch('http://payment-service/health', {
            timeout: 1000
        });
        paymentServiceHealthy = response.ok;
    } catch (error) {
        console.error('Payment service unhealthy:', error);
    }
    
    const healthy = dbHealthy && paymentServiceHealthy;
    
    res.status(healthy ? 200 : 503).json({
        status: healthy ? 'healthy' : 'unhealthy',
        checks: {
            database: dbHealthy,
            paymentService: paymentServiceHealthy
        }
    });
});
```

SERVICE DISCOVERY BEST PRACTICES:

✓ Always deregister on shutdown
✓ Implement meaningful health checks
✓ Use short TTLs (30-60 seconds)
✓ Cache discovered instances
✓ Handle discovery failures gracefully
✓ Monitor registry health
```

### Load Balancer

```
┌────────────────────────────────────────────────────────────────┐
│                      LOAD BALANCER                              │
└────────────────────────────────────────────────────────────────┘

LOAD BALANCER = Distributes traffic across multiple instances

WHY LOAD BALANCING?

Problem:
├─ Single instance can't handle all traffic
├─ Instance may fail
└─ Some instances faster than others

Solution:
├─ Run multiple instances
├─ Distribute requests among them
└─ Remove failed instances

ARCHITECTURE:

            Client Requests
                  ↓
         ┌────────────────┐
         │ LOAD BALANCER  │
         └───────┬────────┘
        ┌────────┼────────┐
        ↓        ↓        ↓
    ┌───────┐┌───────┐┌───────┐
    │Service││Service││Service│
    │  #1   ││  #2   ││  #3   │
    └───────┘└───────┘└───────┘

LOAD BALANCING ALGORITHMS:

1. ROUND ROBIN
   Rotate through instances sequentially
   
   Request 1 → Instance 1
   Request 2 → Instance 2
   Request 3 → Instance 3
   Request 4 → Instance 1 (back to start)
   
   Pros:
   ✓ Simple
   ✓ Fair distribution
   
   Cons:
   ✗ Doesn't consider instance load
   ✗ Doesn't consider instance performance

2. LEAST CONNECTIONS
   Send to instance with fewest active connections
   
   Instance 1: 5 connections
   Instance 2: 2 connections  ← Choose this
   Instance 3: 8 connections
   
   Pros:
   ✓ Better for long-lived connections
   ✓ Considers current load
   
   Cons:
   ✗ More complex
   ✗ Needs connection tracking

3. LEAST RESPONSE TIME
   Send to fastest instance
   
   Instance 1: 100ms avg
   Instance 2: 50ms avg  ← Choose this
   Instance 3: 150ms avg
   
   Pros:
   ✓ Best performance
   ✓ Adapts to instance capability
   
   Cons:
   ✗ Complex
   ✗ Needs response time tracking

4. IP HASH
   Hash client IP to determine instance
   
   Hash(Client IP) % Instance Count = Instance
   
   Client 192.168.1.10 → Instance 2 (always)
   Client 192.168.1.20 → Instance 1 (always)
   
   Pros:
   ✓ Session affinity (sticky sessions)
   ✓ Predictable routing
   
   Cons:
   ✗ Uneven distribution if few clients
   ✗ Hard to add/remove instances

5. WEIGHTED ROUND ROBIN
   Assign weights based on capacity
   
   Instance 1: Weight 1 (small)
   Instance 2: Weight 3 (large)  ← Gets 3x traffic
   Instance 3: Weight 2 (medium)
   
   Pros:
   ✓ Handles different instance sizes
   ✓ Can gradually shift traffic
   
   Cons:
   ✗ Manual weight configuration

6. RANDOM
   Pick random instance
   
   Pros:
   ✓ Very simple
   ✓ Good enough for many cases
   
   Cons:
   ✗ No optimization

TYPES OF LOAD BALANCERS:

1. LAYER 4 (TRANSPORT) LOAD BALANCER
   Routes based on IP and port
   
   Fast but limited routing logic
   Examples: AWS NLB, HAProxy (L4 mode)

2. LAYER 7 (APPLICATION) LOAD BALANCER
   Routes based on HTTP headers, path, etc.
   
   More powerful but slower
   Examples: AWS ALB, Nginx, HAProxy (L7 mode)

LAYER 4 vs LAYER 7:

Layer 4 (Network Load Balancer):
┌─────────────┐
│   Client    │
└──────┬──────┘
       │ TCP/IP
       ↓
┌─────────────┐
│   NLB       │ ← Routes by IP:Port
└──────┬──────┘
       │
       ↓
┌─────────────┐
│  Service    │
└─────────────┘

Layer 7 (Application Load Balancer):
┌─────────────┐
│   Client    │
└──────┬──────┘
       │ HTTP Request
       │ GET /api/orders
       ↓
┌─────────────┐
│   ALB       │ ← Routes by path/headers
└──────┬──────┘
       │
       ├─ /api/orders → Order Service
       ├─ /api/users → User Service
       └─ /api/products → Product Service

AWS APPLICATION LOAD BALANCER EXAMPLE:

Infrastructure Setup (Terraform):
```hcl
# terraform/load-balancer.tf

# Application Load Balancer
resource "aws_lb" "main" {
  name               = "app-load-balancer"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = aws_subnet.public[*].id

  enable_deletion_protection = false

  tags = {
    Environment = "production"
  }
}

# Target Group for Order Service
resource "aws_lb_target_group" "order_service" {
  name     = "order-service-tg"
  port     = 3000
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id

  health_check {
    enabled             = true
    healthy_threshold   = 2
    unhealthy_threshold = 3
    timeout             = 5
    interval            = 30
    path                = "/health"
    matcher             = "200"
  }

  deregistration_delay = 30

  tags = {
    Service = "order-service"
  }
}

# Target Group for User Service
resource "aws_lb_target_group" "user_service" {
  name     = "user-service-tg"
  port     = 3001
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id

  health_check {
    enabled             = true
    path                = "/health"
    interval            = 30
    timeout             = 5
    healthy_threshold   = 2
    unhealthy_threshold = 3
    matcher             = "200"
  }
}

# ALB Listener
resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.main.arn
  port              = "80"
  protocol          = "HTTP"

  default_action {
    type = "fixed-response"
    fixed_response {
      content_type = "application/json"
      message_body = jsonencode({ error = "Not Found" })
      status_code  = "404"
    }
  }
}

# Listener Rule for Order Service
resource "aws_lb_listener_rule" "order_service" {
  listener_arn = aws_lb_listener.http.arn
  priority     = 100

  action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.order_service.arn
  }

  condition {
    path_pattern {
      values = ["/api/orders/*"]
    }
  }
}

# Listener Rule for User Service
resource "aws_lb_listener_rule" "user_service" {
  listener_arn = aws_lb_listener.http.arn
  priority     = 200

  action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.user_service.arn
  }

  condition {
    path_pattern {
      values = ["/api/users/*"]
    }
  }
}

# Output the ALB DNS name
output "alb_dns_name" {
  value       = aws_lb.main.dns_name
  description = "DNS name of the load balancer"
}
```

Application Code (Order Service):
```javascript
// order-service/server.js
const express = require('express');
const app = express();

// Health check endpoint (ALB uses this)
app.get('/health', (req, res) => {
    res.json({ status: 'healthy' });
});

// Business logic endpoints
app.get('/api/orders/:id', (req, res) => {
    res.json({ orderId: req.params.id });
});

app.post('/api/orders', (req, res) => {
    // Create order logic
    res.status(201).json({ orderId: '12345' });
});

// ALB automatically routes /api/orders/* to this service
// ALB performs health checks on /health
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
    console.log(`Order service listening on port ${PORT}`);
});
```

AWS NETWORK LOAD BALANCER:
```javascript
// Layer 4 - very fast, TCP routing
// Good for high throughput, low latency

// Just listen on port
const net = require('net');

const server = net.createServer((socket) => {
    socket.on('data', (data) => {
        // Handle TCP data
        socket.write('Response');
    });
});

server.listen(3000);
// NLB forwards TCP connections to this port
```

NGINX LOAD BALANCER:

Infrastructure Setup (Terraform - EC2 with NGINX):
```hcl
# terraform/nginx-lb.tf

resource "aws_instance" "nginx_lb" {
  ami           = "ami-0c55b159cbfafe1f0" # Amazon Linux 2
  instance_type = "t3.medium"
  subnet_id     = aws_subnet.public[0].id
  
  vpc_security_group_ids = [aws_security_group.nginx_lb.id]

  user_data = <<-EOF
    #!/bin/bash
    yum update -y
    yum install -y nginx
    
    # Copy nginx config from S3 or template
    aws s3 cp s3://my-configs/nginx.conf /etc/nginx/nginx.conf
    
    systemctl start nginx
    systemctl enable nginx
  EOF

  tags = {
    Name = "nginx-load-balancer"
  }
}

resource "aws_security_group" "nginx_lb" {
  name        = "nginx-lb-sg"
  description = "Security group for NGINX load balancer"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

NGINX Configuration (Deployed via IaC):
```nginx
# nginx.conf (stored in S3 or config management)

upstream order_service {
    # Load balancing algorithm
    least_conn;  # or: round_robin, ip_hash
    
    # Backend servers (discovered via service discovery or hardcoded)
    server 192.168.1.10:3000 weight=3;
    server 192.168.1.11:3000 weight=1;
    server 192.168.1.12:3000 weight=2;
    
    # Health check (requires nginx-plus or custom module)
    # For open-source nginx, use passive health checks
}

server {
    listen 80;
    
    location /api/orders {
        proxy_pass http://order_service;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        
        # Timeouts
        proxy_connect_timeout 5s;
        proxy_send_timeout 10s;
        proxy_read_timeout 10s;
        
        # Retries on error
        proxy_next_upstream error timeout http_502 http_503;
        proxy_next_upstream_tries 2;
    }
}
```

CLIENT-SIDE LOAD BALANCING:

Instead of external load balancer, client does it

```javascript
class ClientSideLoadBalancer {
    constructor(instances) {
        this.instances = instances; // Array of {host, port}
        this.currentIndex = 0;
        this.stats = new Map(); // Track response times
    }
    
    // Round robin
    roundRobin() {
        const instance = this.instances[this.currentIndex];
        this.currentIndex = (this.currentIndex + 1) % this.instances.length;
        return instance;
    }
    
    // Random
    random() {
        const index = Math.floor(Math.random() * this.instances.length);
        return this.instances[index];
    }
    
    // Least response time
    leastResponseTime() {
        let best = this.instances[0];
        let bestTime = this.stats.get(best) || Infinity;
        
        for (const instance of this.instances) {
            const time = this.stats.get(instance) || 0;
            if (time < bestTime) {
                best = instance;
                bestTime = time;
            }
        }
        
        return best;
    }
    
    async request(path, algorithm = 'roundRobin') {
        const instance = this[algorithm]();
        const url = `http://${instance.host}:${instance.port}${path}`;
        
        const startTime = Date.now();
        
        try {
            const response = await fetch(url);
            const responseTime = Date.now() - startTime;
            
            // Update stats
            this.stats.set(instance, responseTime);
            
            return response;
        } catch (error) {
            console.error(`Request failed to ${url}`);
            
            // Remove failed instance
            this.instances = this.instances.filter(i => i !== instance);
            
            // Retry with another instance
            if (this.instances.length > 0) {
                return this.request(path, algorithm);
            }
            
            throw error;
        }
    }
}

// Usage
const lb = new ClientSideLoadBalancer([
    { host: '192.168.1.10', port: 3000 },
    { host: '192.168.1.11', port: 3000 },
    { host: '192.168.1.12', port: 3000 }
]);

const response = await lb.request('/api/orders/123', 'leastResponseTime');
```

STICKY SESSIONS:

Problem: User login on Instance 1, next request goes to Instance 2 (no session!)

Solution: Route same user to same instance

Cookie-based:
```javascript
// Load balancer sets cookie
Set-Cookie: lb_instance=instance-1

// Subsequent requests include cookie
Cookie: lb_instance=instance-1

// Load balancer routes to instance-1
```

NGINX sticky sessions:
```nginx
upstream order_service {
    ip_hash;  # Routes based on client IP
    
    server 192.168.1.10:3000;
    server 192.168.1.11:3000;
    server 192.168.1.12:3000;
}
```

Better approach: Stateless services
```javascript
// Store session in external store (Redis)
// Any instance can handle any request

const session = require('express-session');
const RedisStore = require('connect-redis')(session);

app.use(session({
    store: new RedisStore({ host: 'redis.example.com' }),
    secret: 'secret',
    resave: false,
    saveUninitialized: false
}));

// Now any instance can access session data
// No need for sticky sessions!
```

HEALTH CHECKS IN LOAD BALANCER:

```javascript
// Service provides health endpoint
app.get('/health', async (req, res) => {
    // Check if service ready
    const dbOk = await checkDatabase();
    const externalApiOk = await checkExternalApi();
    
    if (dbOk && externalApiOk) {
        res.status(200).json({ status: 'healthy' });
    } else {
        res.status(503).json({ 
            status: 'unhealthy',
            details: { database: dbOk, externalApi: externalApiOk }
        });
    }
});
```

Load balancer configuration:
```yaml
# AWS ALB Target Group
HealthCheck:
  Path: /health
  Interval: 30  # Check every 30 seconds
  Timeout: 5    # Wait 5 seconds for response
  HealthyThresholdCount: 2    # 2 successes = healthy
  UnhealthyThresholdCount: 3  # 3 failures = unhealthy
```

LOAD BALANCER BEST PRACTICES:

✓ Use health checks
✓ Set appropriate timeouts
✓ Enable connection draining (graceful shutdown)
✓ Monitor backend response times
✓ Use appropriate algorithm for workload
✓ Consider Layer 4 vs Layer 7 trade-offs
✓ Prefer stateless services (no sticky sessions)
```

### API Gateway

```
┌────────────────────────────────────────────────────────────────┐
│                       API GATEWAY                               │
└────────────────────────────────────────────────────────────────┘

API GATEWAY = Single entry point for all client requests

Without API Gateway:
Mobile App ──→ Order Service
          ──→ User Service
          ──→ Payment Service
          ──→ Inventory Service

Problems:
├─ Client knows all service URLs
├─ Must handle authentication in each service
├─ Cross-cutting concerns duplicated
└─ Hard to change backend without updating clients

With API Gateway:
Mobile App ──→ API Gateway ──→ Order Service
                          ──→ User Service
                          ──→ Payment Service
                          ──→ Inventory Service

Benefits:
├─ Single entry point
├─ Authentication centralized
├─ Protocol translation
└─ Easy to modify backends

ARCHITECTURE:

┌──────────────────────────────────────────────────────────┐
│                      CLIENTS                              │
│  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐       │
│  │Mobile  │  │  Web   │  │IoT     │  │3rd Party│       │
│  │  App   │  │Browser │  │Device  │  │  API    │       │
│  └───┬────┘  └───┬────┘  └───┬────┘  └───┬────┘       │
└──────┼───────────┼───────────┼───────────┼─────────────┘
       └───────────┴───────────┴───────────┘
                       ↓
              ┌────────────────┐
              │  API GATEWAY   │
              │                │
              │  ┌──────────┐  │
              │  │  Auth    │  │
              │  ├──────────┤  │
              │  │Rate Limit│  │
              │  ├──────────┤  │
              │  │Caching   │  │
              │  ├──────────┤  │
              │  │Logging   │  │
              │  ├──────────┤  │
              │  │Transform │  │
              │  └──────────┘  │
              └────────┬───────┘
       ┌──────────────┼──────────────┐
       ↓              ↓               ↓
┌────────────┐ ┌────────────┐ ┌────────────┐
│   Order    │ │   User     │ │  Payment   │
│  Service   │ │  Service   │ │  Service   │
└────────────┘ └────────────┘ └────────────┘

API GATEWAY RESPONSIBILITIES:

1. ROUTING
   Route requests to appropriate service
   
   GET /api/orders → Order Service
   GET /api/users → User Service
   POST /api/payments → Payment Service

2. AUTHENTICATION & AUTHORIZATION
   Verify JWT tokens
   Check permissions
   
   Authorization: Bearer eyJhbGciOi...
   ├─ Valid token?
   ├─ User has permission?
   └─ Forward to service (or reject)

3. RATE LIMITING
   Prevent abuse
   
   User A: 100 requests/minute ✓
   User B: 1000 requests/minute ✗ (429 Too Many Requests)

4. REQUEST/RESPONSE TRANSFORMATION
   Adapt protocols
   
   Client (REST) ←→ Gateway ←→ Service (gRPC)

5. CACHING
   Cache responses
   
   GET /api/products (frequently requested)
   ├─ Check cache first
   └─ If miss, call service and cache

6. LOGGING & MONITORING
   Centralized logging
   Track all requests

7. LOAD BALANCING
   Distribute to service instances

8. CIRCUIT BREAKING
   Prevent cascading failures

9. API COMPOSITION
   Combine multiple service calls
   
   GET /api/order-with-customer
   ├─ Call Order Service
   ├─ Call Customer Service
   └─ Combine responses

10. PROTOCOL TRANSLATION
    HTTP/REST ←→ gRPC
    JSON ←→ XML

AWS API GATEWAY EXAMPLE:

NOTE: AWS API Gateway is infrastructure - defined using Terraform/CloudFormation.
For self-hosted API Gateway, you can build one in Node.js (see Custom API Gateway below).

Infrastructure Setup (Terraform):
```hcl
# terraform/api-gateway.tf

resource "aws_apigatewayv2_api" "main" {
  name          = "microservices-api"
  protocol_type = "HTTP"

  cors_configuration {
    allow_origins = ["*"]
    allow_methods = ["GET", "POST", "PUT", "DELETE"]
    allow_headers = ["*"]
  }

  tags = {
    Environment = "production"
  }
}

# Integration with Order Service ALB
resource "aws_apigatewayv2_integration" "order_service" {
  api_id           = aws_apigatewayv2_api.main.id
  integration_type = "HTTP_PROXY"
  integration_uri  = "http://${aws_lb.order_service_lb.dns_name}/{proxy}"
  integration_method = "ANY"
  
  request_parameters = {
    "overwrite:path" = "$request.path"
  }
}

# Route for Order Service
resource "aws_apigatewayv2_route" "order_service" {
  api_id    = aws_apigatewayv2_api.main.id
  route_key = "ANY /api/orders/{proxy+}"
  target    = "integrations/${aws_apigatewayv2_integration.order_service.id}"
}

# JWT Authorizer
resource "aws_apigatewayv2_authorizer" "jwt" {
  api_id           = aws_apigatewayv2_api.main.id
  authorizer_type  = "JWT"
  identity_sources = ["$request.header.Authorization"]
  name             = "jwt-authorizer"

  jwt_configuration {
    audience = ["api://default"]
    issuer   = "https://auth.example.com"
  }
}

# Stage with throttling
resource "aws_apigatewayv2_stage" "prod" {
  api_id      = aws_apigatewayv2_api.main.id
  name        = "prod"
  auto_deploy = true

  default_route_settings {
    throttling_burst_limit = 500
    throttling_rate_limit  = 100
  }

  access_log_settings {
    destination_arn = aws_cloudwatch_log_group.api_gateway.arn
    format = jsonencode({
      requestId      = "$context.requestId"
      ip             = "$context.identity.sourceIp"
      requestTime    = "$context.requestTime"
      httpMethod     = "$context.httpMethod"
      routeKey       = "$context.routeKey"
      status         = "$context.status"
      protocol       = "$context.protocol"
      responseLength = "$context.responseLength"
    })
  }
}

resource "aws_cloudwatch_log_group" "api_gateway" {
  name              = "/aws/apigateway/microservices-api"
  retention_in_days = 7
}

output "api_gateway_url" {
  value       = aws_apigatewayv2_stage.prod.invoke_url
  description = "API Gateway URL"
}
```

CUSTOM API GATEWAY (Self-Hosted with Node.js):

If you want to build your own API Gateway in Node.js:

```javascript
// api-gateway/server.js
const express = require('express');
const { createProxyMiddleware } = require('http-proxy-middleware');
const jwt = require('jsonwebtoken');
const rateLimit = require('express-rate-limit');

const app = express();

// Rate limiting
const limiter = rateLimit({
    windowMs: 1 * 60 * 1000, // 1 minute
    max: 100, // 100 requests per minute
    message: 'Too many requests, please try again later'
});

app.use(limiter);

// Authentication middleware
function authenticate(req, res, next) {
    const token = req.headers.authorization?.replace('Bearer ', '');
    
    if (!token) {
        return res.status(401).json({ error: 'No token provided' });
    }
    
    try {
        const decoded = jwt.verify(token, process.env.JWT_SECRET);
        req.user = decoded;
        next();
    } catch (error) {
        return res.status(401).json({ error: 'Invalid token' });
    }
}

// Logging middleware
app.use((req, res, next) => {
    console.log(`${new Date().toISOString()} ${req.method} ${req.path}`);
    next();
});

// Route to Order Service
app.use('/api/orders', authenticate, httpProxy.createProxyMiddleware({
    target: 'http://order-service:3000',
    changeOrigin: true,
    pathRewrite: {
        '^/api/orders': '/orders'
    },
    onProxyReq: (proxyReq, req) => {
        // Add user info to request
        proxyReq.setHeader('X-User-Id', req.user.id);
        proxyReq.setHeader('X-User-Role', req.user.role);
    }
}));

// Route to User Service
app.use('/api/users', authenticate, httpProxy.createProxyMiddleware({
    target: 'http://user-service:3001',
    changeOrigin: true,
    pathRewrite: {
        '^/api/users': '/users'
    }
}));

// Route to Payment Service (admin only)
app.use('/api/payments', authenticate, (req, res, next) => {
    if (req.user.role !== 'admin') {
        return res.status(403).json({ error: 'Forbidden' });
    }
    next();
}, httpProxy.createProxyMiddleware({
    target: 'http://payment-service:3002',
    changeOrigin: true
}));

// Health check
app.get('/health', (req, res) => {
    res.json({ status: 'healthy' });
});

app.listen(8080, () => {
    console.log('API Gateway listening on port 8080');
});
```

ADVANCED API GATEWAY WITH CACHING:

```javascript
const express = require('express');
const Redis = require('ioredis');
const fetch = require('node-fetch');

const app = express();
const redis = new Redis(process.env.REDIS_URL);

// Caching middleware
function cache(duration) {
    return async (req, res, next) => {
        // Only cache GET requests
        if (req.method !== 'GET') {
            return next();
        }
        
        const key = `cache:${req.originalUrl}`;
        
        try {
            const cached = await redis.get(key);
            
            if (cached) {
                console.log('Cache hit:', key);
                return res.json(JSON.parse(cached));
            }
            
            // Override res.json to cache response
            const originalJson = res.json.bind(res);
            res.json = (body) => {
                redis.setex(key, duration, JSON.stringify(body));
                return originalJson(body);
            };
            
            next();
        } catch (error) {
            console.error('Cache error:', error);
            next();
        }
    };
}

// API Composition: Get order with customer details
app.get('/api/order-details/:id', authenticate, cache(60), async (req, res) => {
    try {
        // Call Order Service
        const orderRes = await fetch(`http://order-service:3000/orders/${req.params.id}`);
        const order = await orderRes.json();
        
        // Call Customer Service
        const customerRes = await fetch(`http://customer-service:3001/customers/${order.customerId}`);
        const customer = await customerRes.json();
        
        // Call Product Service for each item (in parallel)
        const productPromises = order.items.map(item =>
            fetch(`http://product-service:3002/products/${item.productId}`)
                .then(res => res.json())
        );
        const products = await Promise.all(productPromises);
        
        // Combine responses
        const result = {
            order: {
                id: order.id,
                status: order.status,
                total: order.total
            },
            customer: {
                name: customer.name,
                email: customer.email
            },
            items: order.items.map((item, index) => ({
                productName: products[index].name,
                quantity: item.quantity,
                price: item.price
            }))
        };
        
        res.json(result);
    } catch (error) {
        console.error('Error composing API response:', error);
        res.status(500).json({ error: 'Internal server error' });
    }
});
```

AWS API GATEWAY:

Fully managed API Gateway service

Features:
├─ REST and WebSocket APIs
├─ Request/response transformation
├─ Built-in caching
├─ API keys and usage plans
├─ Request validation
├─ Integration with Lambda, EC2, etc.

Example configuration:
```javascript
// Lambda function behind API Gateway
exports.handler = async (event) => {
    // event.pathParameters.id
    // event.queryStringParameters.name
    // event.headers['Authorization']
    // event.body (JSON string)
    
    const orderId = event.pathParameters.id;
    
    // Business logic
    const order = await getOrder(orderId);
    
    return {
        statusCode: 200,
        headers: {
            'Content-Type': 'application/json',
            'Access-Control-Allow-Origin': '*'
        },
        body: JSON.stringify(order)
    };
};
```

KONG API GATEWAY - COMPREHENSIVE GUIDE:

```
┌────────────────────────────────────────────────────────────────┐
│              KONG API GATEWAY ARCHITECTURE                      │
└────────────────────────────────────────────────────────────────┘

Kong = Open-source API Gateway and Microservices Management Layer

ARCHITECTURE:

                    Clients
                      ↓
              ┌───────────────┐
              │  Kong Proxy   │ (Port 8000/8443)
              │  Layer        │
              └───────┬───────┘
                      ↓
        ┌─────────────┴─────────────┐
        │     Plugin Pipeline       │
        │  ┌─────────────────────┐ │
        │  │ Authentication      │ │
        │  ├─────────────────────┤ │
        │  │ Rate Limiting       │ │
        │  ├─────────────────────┤ │
        │  │ Request Transform   │ │
        │  ├─────────────────────┤ │
        │  │ Logging/Monitoring  │ │
        │  ├─────────────────────┤ │
        │  │ Circuit Breaker     │ │
        │  └─────────────────────┘ │
        └─────────────┬─────────────┘
                      ↓
              ┌───────────────┐
              │  Load Balancer │
              └───────┬───────┘
        ┌─────────────┼─────────────┐
        ↓             ↓              ↓
    [Service 1]  [Service 2]   [Service 3]

KONG COMPONENTS:

1. KONG PROXY (Port 8000/8443)
   ├─ Handles client requests
   ├─ Executes plugin pipeline
   └─ Forwards to upstream services

2. KONG ADMIN API (Port 8001)
   ├─ Configure services
   ├─ Manage routes
   ├─ Add/remove plugins
   └─ Monitor Kong

3. KONG DATABASE (PostgreSQL/Cassandra)
   ├─ Stores configuration
   ├─ Services, routes, plugins
   └─ Consumer information

4. PLUGINS
   ├─ Authentication (JWT, OAuth2, Key Auth)
   ├─ Security (ACL, IP Restriction)
   ├─ Traffic Control (Rate Limiting, Request Size)
   ├─ Serverless (AWS Lambda, Azure Functions)
   ├─ Analytics & Monitoring
   └─ Transformations
```

INFRASTRUCTURE SETUP:

1. Docker Compose (Development):
```yaml
# docker-compose.yml
version: '3.8'

networks:
  kong-net:
    driver: bridge

services:
  # PostgreSQL Database
  kong-database:
    image: postgres:13
    container_name: kong-database
    environment:
      POSTGRES_USER: kong
      POSTGRES_DB: kong
      POSTGRES_PASSWORD: kongpass
      POSTGRES_HOST_AUTH_METHOD: trust
    networks:
      - kong-net
    volumes:
      - kong-db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "kong"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Kong Database Migration
  kong-migrations:
    image: kong:3.4
    container_name: kong-migrations
    command: kong migrations bootstrap
    environment:
      KONG_DATABASE: postgres
      KONG_PG_HOST: kong-database
      KONG_PG_USER: kong
      KONG_PG_PASSWORD: kongpass
      KONG_PG_DATABASE: kong
    networks:
      - kong-net
    depends_on:
      kong-database:
        condition: service_healthy
    restart: on-failure

  # Kong Gateway
  kong:
    image: kong:3.4
    container_name: kong-gateway
    environment:
      KONG_DATABASE: postgres
      KONG_PG_HOST: kong-database
      KONG_PG_USER: kong
      KONG_PG_PASSWORD: kongpass
      KONG_PG_DATABASE: kong
      KONG_PROXY_ACCESS_LOG: /dev/stdout
      KONG_ADMIN_ACCESS_LOG: /dev/stdout
      KONG_PROXY_ERROR_LOG: /dev/stderr
      KONG_ADMIN_ERROR_LOG: /dev/stderr
      KONG_ADMIN_LISTEN: 0.0.0.0:8001
      KONG_ADMIN_GUI_URL: http://localhost:8002
      KONG_PROXY_LISTEN: 0.0.0.0:8000, 0.0.0.0:8443 ssl
    networks:
      - kong-net
    ports:
      - "8000:8000"   # Proxy HTTP
      - "8443:8443"   # Proxy HTTPS
      - "8001:8001"   # Admin API HTTP
      - "8444:8444"   # Admin API HTTPS
      - "8002:8002"   # Kong Manager (GUI)
    depends_on:
      kong-database:
        condition: service_healthy
      kong-migrations:
        condition: service_completed_successfully
    healthcheck:
      test: ["CMD", "kong", "health"]
      interval: 10s
      timeout: 10s
      retries: 10

  # Konga (Kong Admin UI - Optional)
  konga:
    image: pantsel/konga:latest
    container_name: konga
    environment:
      NODE_ENV: production
      DB_ADAPTER: postgres
      DB_HOST: kong-database
      DB_USER: kong
      DB_PASSWORD: kongpass
      DB_DATABASE: konga
    networks:
      - kong-net
    ports:
      - "1337:1337"
    depends_on:
      kong-database:
        condition: service_healthy

  # Sample Backend Services
  order-service:
    image: node:18-alpine
    container_name: order-service
    working_dir: /app
    command: node server.js
    volumes:
      - ./services/order:/app
    networks:
      - kong-net
    environment:
      PORT: 3000

  user-service:
    image: node:18-alpine
    container_name: user-service
    working_dir: /app
    command: node server.js
    volumes:
      - ./services/user:/app
    networks:
      - kong-net
    environment:
      PORT: 3001

  payment-service:
    image: node:18-alpine
    container_name: payment-service
    working_dir: /app
    command: node server.js
    volumes:
      - ./services/payment:/app
    networks:
      - kong-net
    environment:
      PORT: 3002

volumes:
  kong-db-data:
```

2. Kubernetes Deployment (Production):
```yaml
# kubernetes/kong-deployment.yaml
---
apiVersion: v1
kind: Namespace
metadata:
  name: kong

---
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: kong
spec:
  ports:
    - port: 5432
  selector:
    app: postgres

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: kong
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:13
          env:
            - name: POSTGRES_USER
              value: kong
            - name: POSTGRES_DB
              value: kong
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: kong-postgres
                  key: password
          ports:
            - containerPort: 5432
          volumeMounts:
            - name: postgres-storage
              mountPath: /var/lib/postgresql/data
      volumes:
        - name: postgres-storage
          persistentVolumeClaim:
            claimName: postgres-pvc

---
apiVersion: v1
kind: Service
metadata:
  name: kong-proxy
  namespace: kong
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: nlb
spec:
  type: LoadBalancer
  ports:
    - name: proxy
      port: 80
      targetPort: 8000
      protocol: TCP
    - name: proxy-ssl
      port: 443
      targetPort: 8443
      protocol: TCP
  selector:
    app: kong

---
apiVersion: v1
kind: Service
metadata:
  name: kong-admin
  namespace: kong
spec:
  type: ClusterIP
  ports:
    - name: admin
      port: 8001
      targetPort: 8001
      protocol: TCP
  selector:
    app: kong

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kong
  namespace: kong
spec:
  replicas: 3
  selector:
    matchLabels:
      app: kong
  template:
    metadata:
      labels:
        app: kong
    spec:
      initContainers:
        - name: migrations
          image: kong:3.4
          env:
            - name: KONG_DATABASE
              value: postgres
            - name: KONG_PG_HOST
              value: postgres
            - name: KONG_PG_USER
              value: kong
            - name: KONG_PG_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: kong-postgres
                  key: password
          command: ["kong", "migrations", "bootstrap"]
      containers:
        - name: kong
          image: kong:3.4
          env:
            - name: KONG_DATABASE
              value: postgres
            - name: KONG_PG_HOST
              value: postgres
            - name: KONG_PG_USER
              value: kong
            - name: KONG_PG_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: kong-postgres
                  key: password
            - name: KONG_PROXY_LISTEN
              value: "0.0.0.0:8000, 0.0.0.0:8443 ssl"
            - name: KONG_ADMIN_LISTEN
              value: "0.0.0.0:8001"
            - name: KONG_PROXY_ACCESS_LOG
              value: /dev/stdout
            - name: KONG_ADMIN_ACCESS_LOG
              value: /dev/stdout
          ports:
            - name: proxy
              containerPort: 8000
            - name: proxy-ssl
              containerPort: 8443
            - name: admin
              containerPort: 8001
          livenessProbe:
            httpGet:
              path: /status
              port: 8001
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /status
              port: 8001
            initialDelaySeconds: 30
            periodSeconds: 10
```

KONG CONFIGURATION:

1. Using Admin API (Programmatic):
```javascript
// kong-setup.js - Configure Kong via Admin API
const axios = require('axios');

const KONG_ADMIN_URL = 'http://localhost:8001';

class KongAdmin {
    constructor(adminUrl = KONG_ADMIN_URL) {
        this.adminUrl = adminUrl;
        this.client = axios.create({
            baseURL: adminUrl,
            headers: { 'Content-Type': 'application/json' }
        });
    }

    // Create Service
    async createService(name, url, options = {}) {
        try {
            const response = await this.client.post('/services', {
                name,
                url,
                ...options
            });
            console.log(`✓ Created service: ${name}`);
            return response.data;
        } catch (error) {
            if (error.response?.status === 409) {
                console.log(`Service ${name} already exists`);
                return this.getService(name);
            }
            throw error;
        }
    }

    // Get Service
    async getService(name) {
        const response = await this.client.get(`/services/${name}`);
        return response.data;
    }

    // Create Route
    async createRoute(serviceName, routeConfig) {
        try {
            const response = await this.client.post(
                `/services/${serviceName}/routes`,
                routeConfig
            );
            console.log(`✓ Created route for ${serviceName}`);
            return response.data;
        } catch (error) {
            console.error(`Error creating route:`, error.response?.data);
            throw error;
        }
    }

    // Add Plugin to Service
    async addPlugin(serviceName, pluginName, config = {}) {
        try {
            const response = await this.client.post(
                `/services/${serviceName}/plugins`,
                {
                    name: pluginName,
                    config
                }
            );
            console.log(`✓ Added plugin ${pluginName} to ${serviceName}`);
            return response.data;
        } catch (error) {
            console.error(`Error adding plugin:`, error.response?.data);
            throw error;
        }
    }

    // Add Global Plugin
    async addGlobalPlugin(pluginName, config = {}) {
        try {
            const response = await this.client.post('/plugins', {
                name: pluginName,
                config
            });
            console.log(`✓ Added global plugin: ${pluginName}`);
            return response.data;
        } catch (error) {
            console.error(`Error adding global plugin:`, error.response?.data);
            throw error;
        }
    }

    // Create Consumer
    async createConsumer(username, customId = null) {
        try {
            const response = await this.client.post('/consumers', {
                username,
                custom_id: customId
            });
            console.log(`✓ Created consumer: ${username}`);
            return response.data;
        } catch (error) {
            if (error.response?.status === 409) {
                console.log(`Consumer ${username} already exists`);
                return this.getConsumer(username);
            }
            throw error;
        }
    }

    // Get Consumer
    async getConsumer(username) {
        const response = await this.client.get(`/consumers/${username}`);
        return response.data;
    }

    // Create JWT Credential for Consumer
    async createJWTCredential(username, key, secret = null) {
        try {
            const response = await this.client.post(
                `/consumers/${username}/jwt`,
                { key, secret }
            );
            console.log(`✓ Created JWT credential for ${username}`);
            return response.data;
        } catch (error) {
            console.error(`Error creating JWT credential:`, error.response?.data);
            throw error;
        }
    }

    // Create API Key for Consumer
    async createAPIKey(username, key = null) {
        try {
            const response = await this.client.post(
                `/consumers/${username}/key-auth`,
                key ? { key } : {}
            );
            console.log(`✓ Created API key for ${username}`);
            return response.data;
        } catch (error) {
            console.error(`Error creating API key:`, error.response?.data);
            throw error;
        }
    }

    // Create ACL Group for Consumer
    async addConsumerToACL(username, group) {
        try {
            const response = await this.client.post(
                `/consumers/${username}/acls`,
                { group }
            );
            console.log(`✓ Added ${username} to ACL group: ${group}`);
            return response.data;
        } catch (error) {
            console.error(`Error adding to ACL:`, error.response?.data);
            throw error;
        }
    }

    // Create Upstream (for load balancing)
    async createUpstream(name, options = {}) {
        try {
            const response = await this.client.post('/upstreams', {
                name,
                algorithm: 'round-robin',
                ...options
            });
            console.log(`✓ Created upstream: ${name}`);
            return response.data;
        } catch (error) {
            if (error.response?.status === 409) {
                console.log(`Upstream ${name} already exists`);
                return this.getUpstream(name);
            }
            throw error;
        }
    }

    // Get Upstream
    async getUpstream(name) {
        const response = await this.client.get(`/upstreams/${name}`);
        return response.data;
    }

    // Add Target to Upstream
    async addTarget(upstreamName, target, weight = 100) {
        try {
            const response = await this.client.post(
                `/upstreams/${upstreamName}/targets`,
                { target, weight }
            );
            console.log(`✓ Added target ${target} to upstream ${upstreamName}`);
            return response.data;
        } catch (error) {
            console.error(`Error adding target:`, error.response?.data);
            throw error;
        }
    }

    // Health Check
    async getHealth() {
        const response = await this.client.get('/status');
        return response.data;
    }
}

// Complete Setup Example
async function setupKongGateway() {
    const kong = new KongAdmin();

    try {
        console.log('🚀 Setting up Kong Gateway...\n');

        // Health check
        const health = await kong.getHealth();
        console.log('✓ Kong is healthy\n');

        // 1. Create Services
        await kong.createService('order-service', 'http://order-service:3000', {
            protocol: 'http',
            path: '/api',
            retries: 3,
            connect_timeout: 60000,
            write_timeout: 60000,
            read_timeout: 60000
        });

        await kong.createService('user-service', 'http://user-service:3001');
        await kong.createService('payment-service', 'http://payment-service:3002');

        // 2. Create Routes
        await kong.createRoute('order-service', {
            name: 'order-route',
            paths: ['/orders'],
            methods: ['GET', 'POST', 'PUT', 'DELETE'],
            strip_path: false
        });

        await kong.createRoute('user-service', {
            name: 'user-route',
            paths: ['/users'],
            methods: ['GET', 'POST', 'PUT', 'DELETE']
        });

        await kong.createRoute('payment-service', {
            name: 'payment-route',
            paths: ['/payments'],
            methods: ['POST']
        });

        // 3. Add Authentication Plugins
        await kong.addPlugin('order-service', 'jwt', {
            uri_param_names: ['jwt']
        });

        await kong.addPlugin('user-service', 'key-auth', {
            key_names: ['apikey'],
            hide_credentials: true
        });

        await kong.addPlugin('payment-service', 'jwt');

        // 4. Add Rate Limiting
        await kong.addPlugin('order-service', 'rate-limiting', {
            minute: 100,
            hour: 5000,
            policy: 'redis',
            redis_host: 'redis',
            redis_port: 6379,
            fault_tolerant: true
        });

        await kong.addPlugin('user-service', 'rate-limiting', {
            minute: 50,
            policy: 'local'
        });

        // 5. Add Request/Response Transformation
        await kong.addPlugin('order-service', 'request-transformer', {
            add: {
                headers: ['X-Service:order-service']
            }
        });

        await kong.addPlugin('order-service', 'response-transformer', {
            add: {
                headers: ['X-Kong-Response:true']
            }
        });

        // 6. Add CORS
        await kong.addGlobalPlugin('cors', {
            origins: ['*'],
            methods: ['GET', 'POST', 'PUT', 'DELETE', 'OPTIONS'],
            headers: ['Accept', 'Content-Type', 'Authorization'],
            exposed_headers: ['X-Auth-Token'],
            credentials: true,
            max_age: 3600
        });

        // 7. Add Logging
        await kong.addGlobalPlugin('file-log', {
            path: '/var/log/kong/requests.log'
        });

        // 8. Add Prometheus Metrics
        await kong.addGlobalPlugin('prometheus');

        // 9. Create Consumers
        await kong.createConsumer('mobile-app', 'mobile-app-001');
        await kong.createConsumer('web-app', 'web-app-001');
        await kong.createConsumer('admin-user', 'admin-001');

        // 10. Create JWT Credentials
        const mobileJWT = await kong.createJWTCredential(
            'mobile-app',
            'mobile-app-key'
        );
        console.log(`Mobile App JWT Secret: ${mobileJWT.secret}`);

        // 11. Create API Keys
        const webAPIKey = await kong.createAPIKey('web-app', 'web-app-api-key-12345');
        console.log(`Web App API Key: ${webAPIKey.key}`);

        // 12. Setup ACL for Payment Service
        await kong.addPlugin('payment-service', 'acl', {
            whitelist: ['admin-group'],
            hide_groups_header: true
        });

        await kong.addConsumerToACL('admin-user', 'admin-group');

        // 13. Setup Load Balancing with Upstreams
        await kong.createUpstream('order-service-upstream', {
            algorithm: 'least-connections',
            healthchecks: {
                active: {
                    http_path: '/health',
                    healthy: {
                        interval: 5,
                        successes: 2
                    },
                    unhealthy: {
                        interval: 5,
                        http_failures: 3
                    }
                }
            }
        });

        // Add multiple targets
        await kong.addTarget('order-service-upstream', 'order-service-1:3000', 100);
        await kong.addTarget('order-service-upstream', 'order-service-2:3000', 100);
        await kong.addTarget('order-service-upstream', 'order-service-3:3000', 50);

        // 14. Add Circuit Breaker (requires Enterprise or custom plugin)
        // Using proxy-cache as alternative
        await kong.addPlugin('order-service', 'proxy-cache', {
            strategy: 'memory',
            content_type: ['application/json'],
            cache_ttl: 300,
            cache_control: false
        });

        console.log('\n✅ Kong Gateway setup complete!');
        console.log('\nEndpoints:');
        console.log('  - Orders: http://localhost:8000/orders');
        console.log('  - Users: http://localhost:8000/users');
        console.log('  - Payments: http://localhost:8000/payments');
        console.log('\nAdmin API: http://localhost:8001');
        console.log('Konga UI: http://localhost:1337');

    } catch (error) {
        console.error('❌ Setup failed:', error.message);
        if (error.response) {
            console.error('Response:', error.response.data);
        }
        process.exit(1);
    }
}

// Run setup
setupKongGateway();
```

2. Using Declarative Configuration (GitOps):
```yaml
# kong.yml - Declarative Configuration
_format_version: "3.0"

services:
  # Order Service
  - name: order-service
    url: http://order-service:3000
    protocol: http
    path: /api
    retries: 3
    connect_timeout: 60000
    write_timeout: 60000
    read_timeout: 60000
    
    routes:
      - name: order-route
        paths:
          - /orders
        methods:
          - GET
          - POST
          - PUT
          - DELETE
        strip_path: false
        
    plugins:
      - name: jwt
        config:
          uri_param_names:
            - jwt
      
      - name: rate-limiting
        config:
          minute: 100
          hour: 5000
          policy: redis
          redis_host: redis
          redis_port: 6379
          fault_tolerant: true
      
      - name: request-transformer
        config:
          add:
            headers:
              - X-Service:order-service
              - X-Request-ID:$(uuid)
      
      - name: response-transformer
        config:
          add:
            headers:
              - X-Kong-Response:true
      
      - name: correlation-id
        config:
          header_name: X-Correlation-ID
          generator: uuid
      
      - name: proxy-cache
        config:
          strategy: memory
          content_type:
            - application/json
          cache_ttl: 300
          cache_control: false

  # User Service
  - name: user-service
    url: http://user-service:3001
    
    routes:
      - name: user-route
        paths:
          - /users
        methods:
          - GET
          - POST
          - PUT
          - DELETE
        
    plugins:
      - name: key-auth
        config:
          key_names:
            - apikey
          hide_credentials: true
      
      - name: rate-limiting
        config:
          minute: 50
          policy: local
      
      - name: request-size-limiting
        config:
          allowed_payload_size: 10

  # Payment Service (Protected with ACL)
  - name: payment-service
    url: http://payment-service:3002
    
    routes:
      - name: payment-route
        paths:
          - /payments
        methods:
          - POST
        
    plugins:
      - name: jwt
      
      - name: acl
        config:
          whitelist:
            - admin-group
          hide_groups_header: true
      
      - name: request-validator
        config:
          body_schema: |
            {
              "type": "object",
              "properties": {
                "amount": {"type": "number"},
                "currency": {"type": "string"}
              },
              "required": ["amount", "currency"]
            }

# Upstreams for Load Balancing
upstreams:
  - name: order-service-upstream
    algorithm: least-connections
    hash_on: none
    hash_fallback: none
    slots: 10000
    
    healthchecks:
      active:
        http_path: /health
        timeout: 1
        concurrency: 10
        healthy:
          interval: 5
          successes: 2
        unhealthy:
          interval: 5
          http_failures: 3
          timeouts: 3
      passive:
        healthy:
          successes: 3
        unhealthy:
          http_failures: 3
          timeouts: 3
    
    targets:
      - target: order-service-1:3000
        weight: 100
      - target: order-service-2:3000
        weight: 100
      - target: order-service-3:3000
        weight: 50

# Consumers
consumers:
  - username: mobile-app
    custom_id: mobile-app-001
    
    jwt_secrets:
      - key: mobile-app-key
        algorithm: HS256
        secret: your-secret-key-here
    
    plugins:
      - name: rate-limiting
        config:
          minute: 200
          policy: local

  - username: web-app
    custom_id: web-app-001
    
    keyauth_credentials:
      - key: web-app-api-key-12345
    
    plugins:
      - name: rate-limiting
        config:
          minute: 150

  - username: admin-user
    custom_id: admin-001
    
    jwt_secrets:
      - key: admin-key
        secret: admin-secret-key
    
    acls:
      - group: admin-group

# Global Plugins
plugins:
  - name: cors
    config:
      origins:
        - "*"
      methods:
        - GET
        - POST
        - PUT
        - DELETE
        - OPTIONS
      headers:
        - Accept
        - Content-Type
        - Authorization
      exposed_headers:
        - X-Auth-Token
      credentials: true
      max_age: 3600

  - name: prometheus
    config:
      per_consumer: true

  - name: tcp-log
    config:
      host: logstash
      port: 5000
      timeout: 10000

  - name: ip-restriction
    config:
      deny:
        - 192.168.1.0/24
```

ADVANCED KONG FEATURES:

1. Custom Plugins (Lua):
```lua
-- kong/plugins/custom-auth/handler.lua
local BasePlugin = require "kong.plugins.base_plugin"
local CustomAuthHandler = BasePlugin:extend()

CustomAuthHandler.PRIORITY = 1000
CustomAuthHandler.VERSION = "1.0.0"

function CustomAuthHandler:new()
  CustomAuthHandler.super.new(self, "custom-auth")
end

function CustomAuthHandler:access(conf)
  CustomAuthHandler.super.access(self)
  
  -- Get custom header
  local custom_token = kong.request.get_header("X-Custom-Token")
  
  if not custom_token then
    return kong.response.exit(401, { message = "Missing custom token" })
  end
  
  -- Validate token (custom logic)
  if not validate_token(custom_token) then
    return kong.response.exit(403, { message = "Invalid token" })
  end
  
  -- Add user info to headers
  kong.service.request.set_header("X-User-ID", get_user_id(custom_token))
end

function validate_token(token)
  -- Custom validation logic
  return token:match("^valid%-")
end

function get_user_id(token)
  return token:gsub("valid%-", "")
end

return CustomAuthHandler
```

```lua
-- kong/plugins/custom-auth/schema.lua
return {
  name = "custom-auth",
  fields = {
    { config = {
        type = "record",
        fields = {
          { token_header = { type = "string", default = "X-Custom-Token" } },
          { validation_endpoint = { type = "string" } }
        }
      }
    }
  }
}
```

2. Service Mesh Integration:
```javascript
// Kong + Consul Service Discovery
const kong = new KongAdmin();
const consul = require('consul')();

// Watch Consul for service changes
const watch = consul.watch({
    method: consul.health.service,
    options: { service: 'order-service', passing: true }
});

watch.on('change', async (data) => {
    console.log('Service instances changed:', data.length);
    
    // Update Kong upstream targets
    const upstream = await kong.getUpstream('order-service-upstream');
    
    // Remove all existing targets
    // Add new targets from Consul
    for (const instance of data) {
        await kong.addTarget(
            'order-service-upstream',
            `${instance.Service.Address}:${instance.Service.Port}`
        );
    }
});

watch.on('error', (err) => {
    console.error('Consul watch error:', err);
});
```

3. GraphQL Plugin:
```yaml
# Enable GraphQL plugin
plugins:
  - name: graphql-proxy-cache-advanced
    service: graphql-service
    config:
      cache_ttl: 300
      strategy: memory
```

4. Serverless Functions:
```yaml
# AWS Lambda Integration
services:
  - name: lambda-service
    url: http://lambda-upstream
    
    routes:
      - name: lambda-route
        paths:
          - /lambda
    
    plugins:
      - name: aws-lambda
        config:
          aws_key: YOUR_AWS_KEY
          aws_secret: YOUR_AWS_SECRET
          aws_region: us-east-1
          function_name: myFunction
```

MONITORING & OBSERVABILITY:

1. Prometheus Integration:
```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'kong'
    static_configs:
      - targets: ['kong:8001']
    metrics_path: /metrics
```

2. Logging to ELK Stack:
```javascript
// Configure Logstash plugin
await kong.addGlobalPlugin('tcp-log', {
    host: 'logstash',
    port: 5000,
    timeout: 10000
});

// Or HTTP Log
await kong.addGlobalPlugin('http-log', {
    http_endpoint: 'http://logstash:5044',
    method: 'POST',
    timeout: 10000,
    keepalive: 60000
});
```

3. Distributed Tracing:
```yaml
# Add Zipkin tracing
plugins:
  - name: zipkin
    config:
      http_endpoint: http://zipkin:9411/api/v2/spans
      sample_ratio: 1.0
      include_credential: true
```

CLIENT USAGE EXAMPLES:

1. JWT Authentication:
```javascript
// Generate JWT token
const jwt = require('jsonwebtoken');

const token = jwt.sign(
    {
        iss: 'mobile-app-key',  // Kong consumer key
        sub: 'user-123',
        exp: Math.floor(Date.now() / 1000) + (60 * 60) // 1 hour
    },
    'your-secret-key-here',  // Kong JWT secret
    { algorithm: 'HS256' }
);

// Make request with JWT
const response = await fetch('http://localhost:8000/orders', {
    headers: {
        'Authorization': `Bearer ${token}`
    }
});
```

2. API Key Authentication:
```javascript
// Make request with API key
const response = await fetch('http://localhost:8000/users', {
    headers: {
        'apikey': 'web-app-api-key-12345'
    }
});
```

3. Rate Limit Handling:
```javascript
async function makeRequestWithRetry(url, options, maxRetries = 3) {
    for (let i = 0; i < maxRetries; i++) {
        const response = await fetch(url, options);
        
        if (response.status === 429) {
            // Rate limited
            const retryAfter = response.headers.get('X-RateLimit-Remaining-Minute');
            console.log(`Rate limited. Retry after: ${retryAfter}s`);
            await new Promise(resolve => setTimeout(resolve, retryAfter * 1000));
            continue;
        }
        
        return response;
    }
    
    throw new Error('Max retries exceeded');
}
```

KONG BEST PRACTICES:

✓ Use declarative configuration for GitOps
✓ Version your Kong configuration
✓ Use upstreams for load balancing
✓ Enable health checks on upstreams
✓ Use Redis for distributed rate limiting
✓ Implement circuit breakers
✓ Enable request/response logging
✓ Use Prometheus for metrics
✓ Implement proper authentication (JWT/OAuth2)
✓ Use ACLs for authorization
✓ Cache frequently accessed endpoints
✓ Set appropriate timeouts
✓ Use connection pooling
✓ Monitor Kong performance
✓ Regular backups of Kong database
✓ Use DB-less mode for cloud-native deployments
```

KONG DETAILED FEATURE DIAGRAMS & REAL-WORLD EXAMPLES:

```
┌────────────────────────────────────────────────────────────────┐
│             KONG REQUEST PROCESSING FLOW                        │
└────────────────────────────────────────────────────────────────┘

STEP-BY-STEP REQUEST LIFECYCLE:

1. CLIENT REQUEST
   ┌─────────────┐
   │   Client    │ GET /orders/123
   │ (Mobile App)│ Headers: Authorization: Bearer xyz...
   └──────┬──────┘
          ↓
2. KONG PROXY (Port 8000)
   ┌──────────────────────────────────────┐
   │  Request arrives at Kong             │
   │  Kong matches URL pattern            │
   │  /orders/* → order-service route     │
   └──────┬───────────────────────────────┘
          ↓
3. PLUGIN EXECUTION (Sequential Pipeline)
   
   ┌─────────────────────────────────────┐
   │ Phase 1: CERTIFICATE                │ (SSL/TLS verification)
   └─────────────┬───────────────────────┘
                 ↓
   ┌─────────────────────────────────────┐
   │ Phase 2: REWRITE                    │ (URL rewriting)
   └─────────────┬───────────────────────┘
                 ↓
   ┌─────────────────────────────────────┐
   │ Phase 3: ACCESS (Authentication)    │
   │  ┌──────────────────────────────┐  │
   │  │ JWT Plugin                   │  │
   │  │ ✓ Verify JWT signature       │  │
   │  │ ✓ Check expiry               │  │
   │  │ ✓ Extract user claims        │  │
   │  │ Result: user_id=42, role=admin│ │
   │  └──────────────────────────────┘  │
   └─────────────┬───────────────────────┘
                 ↓
   ┌─────────────────────────────────────┐
   │ Phase 4: ACCESS (Authorization)     │
   │  ┌──────────────────────────────┐  │
   │  │ ACL Plugin                   │  │
   │  │ ✓ Check user in admin-group  │  │
   │  │ Result: ✓ ALLOWED            │  │
   │  └──────────────────────────────┘  │
   └─────────────┬───────────────────────┘
                 ↓
   ┌─────────────────────────────────────┐
   │ Phase 5: ACCESS (Rate Limiting)     │
   │  ┌──────────────────────────────┐  │
   │  │ Rate Limiting Plugin         │  │
   │  │ Check Redis:                 │  │
   │  │   key: user_42_requests      │  │
   │  │   count: 45/100 per minute   │  │
   │  │ Result: ✓ WITHIN LIMITS      │  │
   │  │ Increment counter            │  │
   │  └──────────────────────────────┘  │
   └─────────────┬───────────────────────┘
                 ↓
   ┌─────────────────────────────────────┐
   │ Phase 6: REQUEST TRANSFORMATION     │
   │  ┌──────────────────────────────┐  │
   │  │ Transform Plugin             │  │
   │  │ Add headers:                 │  │
   │  │   X-User-ID: 42              │  │
   │  │   X-User-Role: admin         │  │
   │  │   X-Correlation-ID: uuid()   │  │
   │  │   X-Request-Time: 2026-01-04T...│
   │  └──────────────────────────────┘  │
   └─────────────┬───────────────────────┘
                 ↓
4. LOAD BALANCING
   ┌─────────────────────────────────────┐
   │ Upstream: order-service-upstream    │
   │  ┌──────────────────────────────┐  │
   │  │ Available targets:           │  │
   │  │  • 10.0.1.10:3000 (healthy) │  │
   │  │  • 10.0.1.11:3000 (healthy) │  │
   │  │  • 10.0.1.12:3000 (unhealthy)│ │
   │  │ Algorithm: least-connections │  │
   │  │ Selected: 10.0.1.10:3000     │  │
   │  └──────────────────────────────┘  │
   └─────────────┬───────────────────────┘
                 ↓
5. FORWARD TO SERVICE
   ┌─────────────────────────────────────┐
   │  Order Service (10.0.1.10:3000)     │
   │  GET /orders/123                     │
   │  Headers:                            │
   │    X-User-ID: 42                     │
   │    X-User-Role: admin                │
   │    X-Correlation-ID: abc-123         │
   └─────────────┬───────────────────────┘
                 ↓
6. SERVICE PROCESSES REQUEST
   ┌─────────────────────────────────────┐
   │  Service reads headers               │
   │  Knows user_id without JWT parsing   │
   │  Fetches order from database         │
   │  Returns: { id: 123, status: "..." }│
   └─────────────┬───────────────────────┘
                 ↓
7. RESPONSE PLUGINS (Reverse Order)
   ┌─────────────────────────────────────┐
   │ Phase 7: HEADER FILTER              │
   │  ┌──────────────────────────────┐  │
   │  │ Response Transform Plugin    │  │
   │  │ Add headers:                 │  │
   │  │   X-Kong-Proxy-Latency: 12ms │  │
   │  │   X-Kong-Upstream-Latency: 45ms│
   │  │   X-RateLimit-Remaining: 54  │  │
   │  └──────────────────────────────┘  │
   └─────────────┬───────────────────────┘
                 ↓
   ┌─────────────────────────────────────┐
   │ Phase 8: BODY FILTER                │
   │  ┌──────────────────────────────┐  │
   │  │ Response Transform Plugin    │  │
   │  │ Modify body if needed        │  │
   │  │ (Usually passthrough)        │  │
   │  └──────────────────────────────┘  │
   └─────────────┬───────────────────────┘
                 ↓
   ┌─────────────────────────────────────┐
   │ Phase 9: LOG                         │
   │  ┌──────────────────────────────┐  │
   │  │ Logging Plugin               │  │
   │  │ Send to:                     │  │
   │  │  • Logstash (ELK)            │  │
   │  │  • Prometheus metrics        │  │
   │  │  • Zipkin tracing            │  │
   │  │ Log:                         │  │
   │  │   method: GET                │  │
   │  │   path: /orders/123          │  │
   │  │   status: 200                │  │
   │  │   latency: 57ms              │  │
   │  │   user: 42                   │  │
   │  └──────────────────────────────┘  │
   └─────────────┬───────────────────────┘
                 ↓
8. RETURN TO CLIENT
   ┌─────────────┐
   │   Client    │ ← 200 OK
   │ (Mobile App)│   { id: 123, status: "shipped" }
   └─────────────┘   Headers: X-RateLimit-Remaining: 54

TIMING BREAKDOWN:
├─ Client → Kong: 5ms (network)
├─ Kong plugins: 12ms (processing)
├─ Kong → Service: 3ms (network)
├─ Service processing: 45ms (database query)
├─ Service → Kong: 3ms (network)
├─ Kong response plugins: 2ms (processing)
├─ Kong → Client: 5ms (network)
└─ TOTAL: 75ms (end-to-end)

PLUGIN EXECUTION PHASES:

┌──────────────────────────────────────────────────────────────┐
│  PLUGIN PHASE              │  USE CASE                       │
├──────────────────────────────────────────────────────────────┤
│  1. certificate            │  SSL/TLS client verification    │
│  2. rewrite                │  URL rewriting before routing   │
│  3. access                 │  Auth, ACL, rate limiting       │
│  4. balancer               │  Custom load balancing          │
│  5. header_filter          │  Modify response headers        │
│  6. body_filter            │  Modify response body           │
│  7. log                    │  Logging, metrics, analytics    │
└──────────────────────────────────────────────────────────────┘
```

REAL-WORLD EXAMPLE 1: E-COMMERCE PLATFORM

```
┌────────────────────────────────────────────────────────────────┐
│              E-COMMERCE PLATFORM WITH KONG                      │
└────────────────────────────────────────────────────────────────┘

BUSINESS REQUIREMENTS:
├─ Mobile app, web app, and partner APIs
├─ Different rate limits per customer tier (Free/Pro/Enterprise)
├─ JWT authentication for customers
├─ API key authentication for partners
├─ Product catalog caching (updated every 5 minutes)
├─ Payment endpoints require extra security
├─ Track all API usage for billing
└─ 99.99% uptime SLA

ARCHITECTURE:

                    ┌──────────────┐
                    │ Mobile App   │ (JWT Auth, 100 req/min)
                    └──────┬───────┘
                           │
       ┌───────────────────┼────────────────────┐
       │                   ↓                    │
       │           ┌───────────────┐            │
       │           │  KONG GATEWAY │            │
       │           │  (Port 8000)  │            │
       │           └───────┬───────┘            │
       │                   ↓                    │
       │    ┌──────────────┼──────────────┐    │
       ↓    ↓              ↓              ↓    ↓
  ┌─────────────┐  ┌──────────────┐  ┌──────────────┐
  │  Product    │  │   Cart       │  │  Payment     │
  │  Service    │  │   Service    │  │  Service     │
  │             │  │              │  │  (PCI DSS)   │
  │ • Catalog   │  │ • Add items  │  │ • Process    │
  │ • Search    │  │ • Checkout   │  │ • Refund     │
  │ • Reviews   │  │              │  │              │
  └─────────────┘  └──────────────┘  └──────────────┘
       │                  │                  │
       └──────────────────┴──────────────────┘
                          ↓
                  ┌───────────────┐
                  │   PostgreSQL  │ (Orders, Products)
                  └───────────────┘

KONG CONFIGURATION:

services:
  # Product Service (Cached)
  - name: product-service
    url: http://product-svc:3000
    routes:
      - name: products-route
        paths:
          - /api/v1/products
        methods: [GET]
        
    plugins:
      # JWT for mobile/web
      - name: jwt
        config:
          claims_to_verify:
            - exp
      
      # Aggressive caching for product catalog
      - name: proxy-cache
        config:
          strategy: redis
          redis:
            host: redis
            port: 6379
          content_type:
            - application/json
          cache_ttl: 300  # 5 minutes
          cache_control: false
      
      # Rate limit by consumer tier
      - name: rate-limiting
        config:
          minute: 100  # Base tier
          hour: 5000
          policy: redis
          redis_host: redis
          fault_tolerant: true
      
      # Track usage for billing
      - name: http-log
        config:
          http_endpoint: http://analytics:8080/track
          method: POST
          content_type: application/json

  # Cart Service (Stateful)
  - name: cart-service
    url: http://cart-svc:3001
    routes:
      - name: cart-route
        paths:
          - /api/v1/cart
        methods: [GET, POST, PUT, DELETE]
        
    plugins:
      - name: jwt
      
      # No caching (stateful operations)
      
      # Rate limit per user
      - name: rate-limiting
        config:
          minute: 50
          policy: local
          limit_by: consumer
      
      # Add user context to requests
      - name: request-transformer
        config:
          add:
            headers:
              - X-User-ID:$(claims.sub)
              - X-Session-ID:$(headers.session-id)

  # Payment Service (High Security)
  - name: payment-service
    url: http://payment-svc:3002
    routes:
      - name: payment-route
        paths:
          - /api/v1/payments
        methods: [POST]
        
    plugins:
      # JWT authentication
      - name: jwt
      
      # ACL - only verified users
      - name: acl
        config:
          whitelist:
            - verified-users
            - enterprise-users
      
      # Strict rate limiting
      - name: rate-limiting
        config:
          minute: 10  # Only 10 payment attempts per minute
          hour: 100
          policy: redis
      
      # Request validation
      - name: request-validator
        config:
          body_schema: |
            {
              "type": "object",
              "required": ["amount", "currency", "payment_method"],
              "properties": {
                "amount": {"type": "number", "minimum": 0},
                "currency": {"type": "string", "enum": ["USD", "EUR"]},
                "payment_method": {"type": "string"}
              }
            }
      
      # IP restriction (only from trusted regions)
      - name: ip-restriction
        config:
          deny:
            - 192.168.0.0/16  # Block internal IPs
      
      # Bot detection
      - name: bot-detection
        config:
          deny:
            - googlebot
            - bingbot

# Consumer Tiers
consumers:
  # Free tier user
  - username: user-free-123
    custom_id: free-tier
    jwt_secrets:
      - key: free-user-key
        secret: secret123
    plugins:
      - name: rate-limiting
        config:
          minute: 60
          hour: 1000

  # Pro tier user
  - username: user-pro-456
    custom_id: pro-tier
    jwt_secrets:
      - key: pro-user-key
        secret: secret456
    plugins:
      - name: rate-limiting
        config:
          minute: 500
          hour: 20000

  # Enterprise partner (API key)
  - username: partner-enterprise-789
    custom_id: enterprise-tier
    key-auth:
      - key: enterprise-api-key-xyz
    plugins:
      - name: rate-limiting
        config:
          minute: 5000  # Very high limits
          hour: 200000
    acls:
      - group: enterprise-users

# Global Plugins
plugins:
  # CORS for web apps
  - name: cors
    config:
      origins:
        - https://shop.example.com
        - https://mobile.example.com
      methods:
        - GET
        - POST
        - PUT
        - DELETE
      headers:
        - Authorization
        - Content-Type
      exposed_headers:
        - X-RateLimit-Remaining
      credentials: true
      max_age: 3600
  
  # Prometheus metrics
  - name: prometheus
    config:
      per_consumer: true
      status_code_metrics: true
      latency_metrics: true
  
  # Zipkin tracing
  - name: zipkin
    config:
      http_endpoint: http://zipkin:9411/api/v2/spans
      sample_ratio: 0.1  # Sample 10% of requests
```

REAL-WORLD EXAMPLE 2: BANKING API PLATFORM

```
┌────────────────────────────────────────────────────────────────┐
│              BANKING API PLATFORM WITH KONG                     │
└────────────────────────────────────────────────────────────────┘

BUSINESS REQUIREMENTS:
├─ PSD2 compliance (EU banking regulations)
├─ OAuth2 for third-party access
├─ MFA (Multi-Factor Authentication) for sensitive operations
├─ Fraud detection on all transactions
├─ Audit logging for regulatory compliance
├─ Geographic restrictions (GDPR)
├─ Rate limiting per API partner
└─ Circuit breaker for downstream services

ARCHITECTURE:

                ┌──────────────┐
                │ Third-Party  │ (Fintech Apps)
                │     Apps     │ OAuth2 + mTLS
                └──────┬───────┘
                       │
                       ↓
               ┌───────────────┐
               │  KONG GATEWAY │
               │  (HA Cluster) │
               └───────┬───────┘
                       │
        ┌──────────────┼──────────────┐
        ↓              ↓               ↓
  ┌──────────┐  ┌──────────┐   ┌──────────┐
  │ Account  │  │ Payment  │   │  Fraud   │
  │ Service  │  │ Service  │   │ Detection│
  │          │  │          │   │  Service │
  │ • Balance│  │ • Transfer│  │          │
  │ • History│  │ • Standing│  │ • ML Model│
  │          │  │   orders │   │ • Rules  │
  └────┬─────┘  └────┬─────┘   └────┬─────┘
       │             │              │
       └─────────────┴──────────────┘
                     ↓
            ┌────────────────┐
            │ Core Banking   │ (Legacy System)
            │ System (COBOL) │
            └────────────────┘

KONG CONFIGURATION:

services:
  # Account Information Service (PSD2 AIS)
  - name: account-info-service
    url: http://account-svc:4000
    retries: 0  # Don't retry for banking
    connect_timeout: 5000
    read_timeout: 10000
    
    routes:
      - name: accounts-route
        paths:
          - /psd2/v1/accounts
        methods: [GET]
        
    plugins:
      # OAuth2 with Mutual TLS
      - name: oauth2
        config:
          scopes:
            - accounts.read
          mandatory_scope: true
          enable_authorization_code: true
          token_expiration: 3600
      
      # mTLS (Mutual TLS)
      - name: mtls-auth
        config:
          ca_certificates:
            - psd2-ca-cert
          skip_consumer_lookup: false
      
      # Geographic restrictions (GDPR)
      - name: ip-restriction
        config:
          allow:
            - 10.0.0.0/8      # EU data centers only
            - 172.16.0.0/12   # EU private networks
      
      # Rate limiting per partner
      - name: rate-limiting
        config:
          minute: 100
          hour: 5000
          limit_by: consumer
          policy: redis
          redis_host: redis-cluster
      
      # Audit logging (regulatory compliance)
      - name: file-log
        config:
          path: /var/log/kong/psd2-audit.log
          reopen: true
      
      # Response caching (read-only)
      - name: proxy-cache
        config:
          strategy: redis
          cache_ttl: 60  # 1 minute for account balance
          vary_headers:
            - Authorization
      
      # Add correlation ID for tracing
      - name: correlation-id
        config:
          header_name: X-Request-ID
          generator: uuid
          echo_downstream: true

  # Payment Initiation Service (PSD2 PIS)
  - name: payment-initiation-service
    url: http://payment-svc:4001
    retries: 0
    
    routes:
      - name: payments-route
        paths:
          - /psd2/v1/payments
        methods: [POST]
        
    plugins:
      # OAuth2 + MFA
      - name: oauth2
        config:
          scopes:
            - payments.write
          mandatory_scope: true
      
      # Custom MFA plugin
      - name: mfa-verification
        config:
          required_factors: 2
          otp_endpoint: http://mfa-service:5000/verify
      
      # Fraud detection (pre-flight)
      - name: pre-function
        config:
          functions:
            - |
              -- Lua function to call fraud service
              local http = require "resty.http"
              local httpc = http.new()
              
              local body = kong.request.get_raw_body()
              local fraud_res = httpc:request_uri("http://fraud-svc:6000/check", {
                method = "POST",
                body = body,
                headers = {
                  ["Content-Type"] = "application/json"
                }
              })
              
              local fraud_data = cjson.decode(fraud_res.body)
              if fraud_data.risk_score > 0.8 then
                return kong.response.exit(403, {
                  error = "Transaction blocked due to fraud risk"
                })
              end
      
      # Request validation (strict schema)
      - name: request-validator
        config:
          body_schema: |
            {
              "type": "object",
              "required": ["debtor_account", "creditor_account", "amount"],
              "properties": {
                "debtor_account": {
                  "type": "object",
                  "required": ["iban"],
                  "properties": {
                    "iban": {
                      "type": "string",
                      "pattern": "^[A-Z]{2}[0-9]{2}[A-Z0-9]{1,30}$"
                    }
                  }
                },
                "creditor_account": {
                  "type": "object",
                  "required": ["iban"],
                  "properties": {
                    "iban": {
                      "type": "string",
                      "pattern": "^[A-Z]{2}[0-9]{2}[A-Z0-9]{1,30}$"
                    }
                  }
                },
                "amount": {
                  "type": "object",
                  "required": ["currency", "value"],
                  "properties": {
                    "currency": {
                      "type": "string",
                      "enum": ["EUR", "USD", "GBP"]
                    },
                    "value": {
                      "type": "string",
                      "pattern": "^[0-9]+(\\.[0-9]{1,2})?$"
                    }
                  }
                }
              }
            }
      
      # Circuit breaker for legacy system
      - name: circuit-breaker
        config:
          window_size: 60
          threshold: 10  # Open after 10 failures
          timeout: 30    # Stay open for 30 seconds
      
      # Strict rate limiting for payments
      - name: rate-limiting
        config:
          minute: 10     # Max 10 payments per minute
          hour: 100      # Max 100 per hour
          day: 1000      # Max 1000 per day
          limit_by: consumer
          policy: redis
      
      # Response transformation (mask sensitive data)
      - name: response-transformer
        config:
          remove:
            json:
              - internal_transaction_id
              - routing_details
      
      # Comprehensive audit logging
      - name: http-log
        config:
          http_endpoint: http://audit-service:7000/log
          method: POST
          timeout: 5000
          keepalive: 60000

# OAuth2 Consumers (Partner Banks/Fintechs)
consumers:
  - username: fintech-app-revolut
    custom_id: revolut
    
  - username: fintech-app-n26
    custom_id: n26

# Global Plugins
plugins:
  # All requests logged for compliance
  - name: request-termination
    enabled: false  # Placeholder for emergency killswitch
  
  # Global security headers
  - name: response-transformer
    config:
      add:
        headers:
          - Strict-Transport-Security:max-age=31536000
          - X-Content-Type-Options:nosniff
          - X-Frame-Options:DENY
          - X-XSS-Protection:1; mode=block
  
  # Prometheus metrics
  - name: prometheus
    config:
      per_consumer: true
  
  # Distributed tracing
  - name: opentracing
    config:
      sampling_rate: 1.0  # 100% sampling for banking
```

REAL-WORLD EXAMPLE 3: IOT PLATFORM

```
┌────────────────────────────────────────────────────────────────┐
│              IOT PLATFORM WITH KONG                             │
└────────────────────────────────────────────────────────────────┘

BUSINESS REQUIREMENTS:
├─ 10 million IoT devices sending telemetry
├─ MQTT and HTTP protocols
├─ Device authentication (X.509 certificates)
├─ Extreme rate limiting (millions of requests/sec)
├─ Data ingestion pipeline
├─ Device management API
├─ Real-time alerts
└─ Multi-tenancy (different customers)

ARCHITECTURE:

  ┌─────────┐ ┌─────────┐ ┌─────────┐
  │ Smart   │ │ Sensors │ │ Cameras │ (Millions of devices)
  │ Home    │ │ (Temp)  │ │ (Video) │
  └────┬────┘ └────┬────┘ └────┬────┘
       │           │           │
       └───────────┼───────────┘
                   ↓ MQTT / HTTP
           ┌───────────────┐
           │  KONG GATEWAY │
           │  (Multi-Node) │
           └───────┬───────┘
                   │
    ┌──────────────┼──────────────┐
    ↓              ↓               ↓
┌──────────┐  ┌──────────┐  ┌──────────┐
│ Ingestion│  │ Device   │  │  Alert   │
│ Service  │  │ Mgmt     │  │ Service  │
│          │  │ Service  │  │          │
│ • Store  │  │ • CRUD   │  │ • Rules  │
│ • Buffer │  │ • Groups │  │ • Notify │
│ • Process│  │ • Config │  │          │
└────┬─────┘  └──────────┘  └──────────┘
     │
     ↓
┌────────────────┐
│ Time Series DB │ (InfluxDB/TimescaleDB)
│ (Telemetry)    │
└────────────────┘

KONG CONFIGURATION:

services:
  # Telemetry Ingestion (High Throughput)
  - name: telemetry-ingestion
    url: http://ingestion-svc:5000
    
    routes:
      - name: telemetry-route
        paths:
          - /v1/telemetry
        methods: [POST]
        
    plugins:
      # mTLS device authentication
      - name: mtls-auth
        config:
          ca_certificates:
            - iot-device-ca
          skip_consumer_lookup: false
          revocation_check_mode: IGNORE_CA_ERROR
      
      # Per-device rate limiting (very high)
      - name: rate-limiting
        config:
          second: 100     # 100 msgs/second per device
          minute: 5000
          limit_by: consumer
          policy: redis
          redis_host: redis-cluster
          hide_client_headers: true  # Performance optimization
      
      # Request size limiting (telemetry is small)
      - name: request-size-limiting
        config:
          allowed_payload_size: 10  # 10KB max
      
      # Batch logging to Kafka (not per-request)
      - name: kafka-log
        config:
          bootstrap_servers:
            - kafka-1:9092
            - kafka-2:9092
          topic: iot-telemetry-logs
          timeout: 1000
          keepalive: 60000
      
      # No response body (save bandwidth)
      - name: response-transformer
        config:
          replace:
            body: '{"status":"ok"}'

  # Device Management API (Admin)
  - name: device-management
    url: http://device-mgmt-svc:5001
    
    routes:
      - name: devices-route
        paths:
          - /v1/devices
        methods: [GET, POST, PUT, DELETE]
        
    plugins:
      # API key for admin users
      - name: key-auth
        config:
          key_names:
            - X-API-Key
          hide_credentials: true
      
      # ACL - only admin group
      - name: acl
        config:
          whitelist:
            - admin-group
      
      # Standard rate limiting
      - name: rate-limiting
        config:
          minute: 60
          hour: 1000
          limit_by: consumer
      
      # Caching for GET requests
      - name: proxy-cache
        config:
          strategy: redis
          cache_ttl: 300
          request_method:
            - GET
          response_code:
            - 200
            - 301
            - 404

  # Alert Configuration (Webhook endpoints)
  - name: alert-service
    url: http://alert-svc:5002
    
    routes:
      - name: alerts-route
        paths:
          - /v1/alerts
        
    plugins:
      - name: key-auth
      
      # Webhook transformation
      - name: request-transformer
        config:
          add:
            headers:
              - X-Tenant-ID:$(headers.tenant-id)
              - X-Timestamp:$(time)

# Consumers (Devices and Tenants)
consumers:
  # Tenant A - Smart Home Company
  - username: tenant-smarthome-a
    custom_id: tenant-a
    key-auth:
      - key: tenant-a-admin-key
    acls:
      - group: admin-group
  
  # Device example (millions of these)
  - username: device-therm-001
    custom_id: device-001
    # mTLS cert used for auth

# Global Plugins
plugins:
  # Prometheus metrics with cardinality control
  - name: prometheus
    config:
      per_consumer: false  # Too many devices!
      status_code_metrics: true
      latency_metrics: true
      bandwidth_metrics: true
  
  # Datadog APM
  - name: datadog
    config:
      host: datadog-agent
      port: 8126
      service_name_tag: iot-gateway
      environment_tag: production
```

KONG PLUGIN CATEGORIES & USE CASES:

```
┌────────────────────────────────────────────────────────────────┐
│                  KONG PLUGIN ECOSYSTEM                          │
└────────────────────────────────────────────────────────────────┘

1. AUTHENTICATION & AUTHORIZATION
   ┌─────────────────────────────────────┐
   │ Plugin Name      │ Use Case         │
   ├─────────────────────────────────────┤
   │ jwt              │ Stateless auth   │
   │ oauth2           │ Third-party apps │
   │ key-auth         │ API keys         │
   │ basic-auth       │ Simple auth      │
   │ hmac-auth        │ Signed requests  │
   │ ldap-auth        │ Enterprise SSO   │
   │ acl              │ Authorization    │
   │ mtls-auth        │ Certificate auth │
   │ openid-connect   │ OIDC providers   │
   └─────────────────────────────────────┘

   Real-World:
   - E-commerce: JWT for customers, Key Auth for partners
   - Banking: OAuth2 + mTLS for PSD2 compliance
   - IoT: mTLS for device authentication
   - Enterprise: LDAP for employee access

2. SECURITY
   ┌─────────────────────────────────────┐
   │ Plugin Name      │ Use Case         │
   ├─────────────────────────────────────┤
   │ ip-restriction   │ Geo-blocking     │
   │ bot-detection    │ Block bots       │
   │ cors             │ Browser security │
   │ acl              │ Access control   │
   │ request-validator│ Schema validation│
   └─────────────────────────────────────┘

   Real-World:
   - Banking: IP restriction to specific regions (GDPR)
   - E-commerce: Bot detection to prevent scraping
   - SaaS: CORS for web apps
   - Payment: Request validation for PCI compliance

3. TRAFFIC CONTROL
   ┌─────────────────────────────────────┐
   │ Plugin Name          │ Use Case     │
   ├─────────────────────────────────────┤
   │ rate-limiting        │ Quota mgmt   │
   │ request-size-limiting│ Payload limit│
   │ response-ratelimiting│ Based on API │
   │ request-termination  │ Maintenance  │
   └─────────────────────────────────────┘

   Real-World:
   - SaaS: Different rate limits per pricing tier
   - IoT: Prevent device flooding
   - API Marketplace: Billing based on usage
   - DDoS Protection: Global rate limiting

4. SERVERLESS
   ┌─────────────────────────────────────┐
   │ Plugin Name      │ Use Case         │
   ├─────────────────────────────────────┤
   │ aws-lambda       │ AWS Lambda proxy │
   │ azure-functions  │ Azure Functions  │
   │ pre-function     │ Custom Lua logic │
   │ post-function    │ Response modify  │
   └─────────────────────────────────────┘

   Real-World:
   - Image Processing: Lambda for thumbnail generation
   - ML Inference: Azure Functions for predictions
   - Business Rules: Pre-function for custom logic
   - Data Masking: Post-function to remove PII

5. TRANSFORMATIONS
   ┌─────────────────────────────────────┐
   │ Plugin Name          │ Use Case     │
   ├─────────────────────────────────────┤
   │ request-transformer  │ Modify request│
   │ response-transformer │ Modify response│
   │ correlation-id       │ Tracing ID   │
   │ grpc-gateway         │ REST↔gRPC    │
   │ grpc-web             │ Browser gRPC │
   └─────────────────────────────────────┘

   Real-World:
   - Legacy Systems: Transform JSON to XML
   - Microservices: Add user context headers
   - Mobile Apps: Remove unused fields
   - Distributed Tracing: Add correlation IDs

6. LOGGING & MONITORING
   ┌─────────────────────────────────────┐
   │ Plugin Name      │ Use Case         │
   ├─────────────────────────────────────┤
   │ file-log         │ Local logs       │
   │ http-log         │ HTTP endpoint    │
   │ tcp-log          │ Logstash/Splunk  │
   │ udp-log          │ Fast logging     │
   │ syslog           │ Syslog server    │
   │ prometheus       │ Metrics          │
   │ zipkin           │ Tracing          │
   │ datadog          │ APM              │
   │ statsd           │ StatsD metrics   │
   └─────────────────────────────────────┘

   Real-World:
   - Compliance: File logs for auditing
   - Analytics: HTTP log to analytics platform
   - ELK Stack: TCP log to Logstash
   - Observability: Prometheus + Zipkin + Datadog

7. CACHING & PERFORMANCE
   ┌─────────────────────────────────────┐
   │ Plugin Name      │ Use Case         │
   ├─────────────────────────────────────┤
   │ proxy-cache      │ Response caching │
   │ upstream-timeout │ Custom timeouts  │
   └─────────────────────────────────────┘

   Real-World:
   - E-commerce: Cache product catalog
   - Weather API: Cache forecasts
   - CMS: Cache articles
   - CDN Alternative: Cache static content

8. SERVICE MESH
   ┌─────────────────────────────────────┐
   │ Plugin Name      │ Use Case         │
   ├─────────────────────────────────────┤
   │ circuit-breaker  │ Fault tolerance  │
   │ request-retry    │ Auto retry       │
   │ health-check     │ Service health   │
   └─────────────────────────────────────┘

   Real-World:
   - Payment Gateway: Circuit breaker for card processor
   - Microservices: Retry on transient failures
   - Load Balancing: Health checks for upstreams
```

KONG DEPLOYMENT PATTERNS:

```
┌────────────────────────────────────────────────────────────────┐
│              KONG DEPLOYMENT PATTERNS                           │
└────────────────────────────────────────────────────────────────┘

PATTERN 1: DB-LESS MODE (Declarative)

Perfect for: Kubernetes, GitOps, Cloud-Native

            Git Repository
                 ↓
            CI/CD Pipeline
                 ↓
         kong.yml (ConfigMap)
                 ↓
       ┌──────────────────────┐
       │  Kong Pod 1          │
       │  (No DB Required)    │
       └──────────────────────┘
       ┌──────────────────────┐
       │  Kong Pod 2          │
       │  (No DB Required)    │
       └──────────────────────┘

Pros:
✓ No database overhead
✓ Fast startup
✓ GitOps friendly
✓ Declarative config
✓ Easy rollback

Cons:
✗ No Admin API writes
✗ Config via file only
✗ No dynamic updates

Use Case:
- Kubernetes native
- Immutable infrastructure
- Microservices

PATTERN 2: HYBRID MODE (Control Plane + Data Plane)

Perfect for: Multi-region, Edge deployments

    ┌─────────────────────────────┐
    │   CONTROL PLANE (Region 1)  │
    │                              │
    │  ┌──────────────┐            │
    │  │ Kong CP      │            │
    │  │ (Admin API)  │            │
    │  └──────┬───────┘            │
    │         │                    │
    │  ┌──────┴───────┐            │
    │  │ PostgreSQL   │            │
    │  └──────────────┘            │
    └─────────────┬────────────────┘
                  │
         ┌────────┴────────┐
         │                 │
         ↓                 ↓
┌─────────────────┐ ┌─────────────────┐
│ DATA PLANE      │ │ DATA PLANE      │
│ (Edge - US)     │ │ (Edge - EU)     │
│                 │ │                 │
│ ┌─────────────┐ │ │ ┌─────────────┐ │
│ │ Kong DP     │ │ │ │ Kong DP     │ │
│ │ (Proxy)     │ │ │ │ (Proxy)     │ │
│ └─────────────┘ │ │ └─────────────┘ │
│ No DB needed    │ │ No DB needed    │
└─────────────────┘ └─────────────────┘

Pros:
✓ Centralized management
✓ Edge deployment
✓ Low latency at edge
✓ Resilient (DP works without CP)

Cons:
✗ More complex
✗ Network between CP/DP

Use Case:
- Multi-region deployments
- Edge computing
- CDN-like architecture

PATTERN 3: CLUSTERED MODE (Traditional)

Perfect for: High availability, Traditional deployments

    ┌─────────────────────────────┐
    │   Load Balancer             │
    └────────┬────────────────────┘
             │
     ┌───────┴───────┐
     ↓               ↓
┌─────────┐     ┌─────────┐
│ Kong 1  │     │ Kong 2  │
│ (Proxy) │     │ (Proxy) │
└────┬────┘     └────┬────┘
     │               │
     └───────┬───────┘
             ↓
    ┌─────────────────┐
    │  PostgreSQL     │
    │  (HA Cluster)   │
    └─────────────────┘

Pros:
✓ High availability
✓ Admin API available
✓ Dynamic configuration
✓ Well understood

Cons:
✗ Database dependency
✗ Database becomes SPOF

Use Case:
- Traditional deployments
- Need dynamic config
- Admin API required

PATTERN 4: SERVICE MESH INTEGRATION

Perfect for: Kubernetes, Istio/Linkerd users

    ┌─────────────────────────────┐
    │  Kubernetes Cluster         │
    │                             │
    │  ┌────────────┐             │
    │  │ Kong       │             │
    │  │ (Ingress)  │             │
    │  └─────┬──────┘             │
    │        │                    │
    │  ┌─────┴──────────────┐     │
    │  │   Service Mesh     │     │
    │  │   (Istio/Linkerd)  │     │
    │  └─────┬──────────────┘     │
    │        │                    │
    │  ┌─────┴─────┐              │
    │  │ Services  │              │
    │  └───────────┘              │
    └─────────────────────────────┘

Kong handles:
- North-South traffic (ingress)
- Authentication
- Rate limiting

Service Mesh handles:
- East-West traffic (service-to-service)
- mTLS
- Observability

PATTERN 5: MULTI-TENANT

Perfect for: SaaS, API platforms

    ┌─────────────────────────────┐
    │      Kong Gateway           │
    │                             │
    │  Route by hostname:         │
    │  • tenant-a.api.com → Svc A │
    │  • tenant-b.api.com → Svc B │
    │                             │
    │  OR Route by header:        │
    │  • X-Tenant-ID: A → Svc A   │
    │  • X-Tenant-ID: B → Svc B   │
    └─────────────────────────────┘

Configuration:
routes:
  - name: tenant-a-route
    hosts:
      - tenant-a.api.example.com
    service: tenant-a-service
    plugins:
      - name: rate-limiting
        config:
          minute: 1000  # Tenant A limits

  - name: tenant-b-route
    hosts:
      - tenant-b.api.example.com
    service: tenant-b-service
    plugins:
      - name: rate-limiting
        config:
          minute: 5000  # Tenant B limits
```

BACKEND FOR FRONTEND (BFF) PATTERN:

Different API Gateways for different clients

┌────────────┐
│Mobile App  │──→ Mobile API Gateway (lightweight responses)
└────────────┘           ↓
                  Backend Services

┌────────────┐
│  Web App   │──→ Web API Gateway (rich responses)
└────────────┘           ↓
                  Backend Services

Reason:
├─ Mobile needs smaller payloads
├─ Web can handle more data
└─ Different authentication methods

```javascript
// Mobile BFF
app.get('/mobile/api/orders/:id', async (req, res) => {
    const order = await orderService.getOrder(req.params.id);
    
    // Return minimal data for mobile
    res.json({
        id: order.id,
        status: order.status,
        total: order.total
    });
});

// Web BFF
app.get('/web/api/orders/:id', async (req, res) => {
    const order = await orderService.getOrder(req.params.id);
    const customer = await customerService.getCustomer(order.customerId);
    const items = await Promise.all(
        order.items.map(item => productService.getProduct(item.productId))
    );
    
    // Return complete data for web
    res.json({
        order: order,
        customer: customer,
        items: items,
        recommendations: await getRecommendations(order)
    });
});
```

API GATEWAY BEST PRACTICES:

✓ Keep gateway lightweight (don't add business logic)
✓ Cache aggressively
✓ Set timeouts
✓ Implement circuit breakers
✓ Log all requests
✓ Use API versioning (/v1/orders, /v2/orders)
✓ Rate limit per client
✓ Validate requests
✓ Transform responses minimally
✓ Consider BFF pattern for different client types
```

### API Gateway vs Load Balancer

```
┌────────────────────────────────────────────────────────────────┐
│               API GATEWAY vs LOAD BALANCER                      │
└────────────────────────────────────────────────────────────────┘

Often confused! Let's clarify:

LOAD BALANCER:
Purpose: Distribute traffic to instances of SAME service

     Client
       ↓
  Load Balancer
   ↓    ↓    ↓
  [Order Service Instance 1]
  [Order Service Instance 2]
  [Order Service Instance 3]

Responsibilities:
├─ Health checks
├─ Traffic distribution
├─ Session persistence
└─ SSL termination

Focus: Availability and performance of ONE service

API GATEWAY:
Purpose: Route traffic to DIFFERENT services

     Client
       ↓
  API Gateway
   ↓    ↓    ↓
  Order   User   Payment
  Service Service Service

Responsibilities:
├─ Routing by path
├─ Authentication
├─ Rate limiting
├─ Request transformation
├─ API composition
└─ Protocol translation

Focus: API management across ALL services

COMPARISON TABLE:

┌──────────────────────┬────────────────┬────────────────┐
│ Feature              │ Load Balancer  │ API Gateway    │
├──────────────────────┼────────────────┼────────────────┤
│ OSI Layer            │ L4 or L7       │ L7 only        │
│ Routing Logic        │ Simple         │ Complex        │
│ Authentication       │ No             │ Yes            │
│ Rate Limiting        │ Basic          │ Advanced       │
│ Caching              │ No             │ Yes            │
│ Request Transform    │ No             │ Yes            │
│ API Composition      │ No             │ Yes            │
│ Multiple Services    │ No (one)       │ Yes (many)     │
│ Health Checks        │ Yes            │ Limited        │
│ Session Affinity     │ Yes            │ Limited        │
│ Performance          │ Very Fast      │ Slower         │
│ Use Case             │ Scale service  │ API management │
└──────────────────────┴────────────────┴────────────────┘

USING BOTH TOGETHER:

Common architecture uses BOTH:

     Client
       ↓
  API Gateway ──→ Load Balancer ──→ [Order Service #1]
             ↓                   ──→ [Order Service #2]
             │
             ├──→ Load Balancer ──→ [User Service #1]
             │                   ──→ [User Service #2]
             │
             └──→ Load Balancer ──→ [Payment Service #1]
                                 ──→ [Payment Service #2]

Flow:
1. API Gateway handles routing, auth, rate limiting
2. Load Balancer handles distributing to instances
3. Both work together!

Example:
├─ Client requests: GET /api/orders/123
├─ API Gateway: Authenticates, routes to Order Service LB
├─ Load Balancer: Picks healthy Order Service instance
└─ Order Service Instance: Processes request

WHEN TO USE WHAT:

Use ONLY Load Balancer when:
✓ Single service/application
✓ Need high performance
✓ Simple routing
Example: Traditional monolith with multiple instances

Use ONLY API Gateway when:
✓ Few requests per service (no scaling needed)
✓ Need API management features
✓ Serverless (Lambda functions)
Example: Early-stage microservices

Use BOTH when:
✓ Multiple services (microservices)
✓ Each service has multiple instances
✓ Need API management + load distribution
Example: Production microservices architecture

AWS EXAMPLE:

API Gateway + ALB:
```
Internet
   ↓
API Gateway (AWS API Gateway)
   ├─ Authenticates (JWT)
   ├─ Rate limits
   ├─ Validates requests
   ↓
Application Load Balancer
   ├─ Health checks
   ├─ Distributes load
   ├─ Target groups
   ↓
ECS Tasks / EC2 Instances
   [Service Instance 1]
   [Service Instance 2]
   [Service Instance 3]
```

Configuration example:
```javascript
// API Gateway integration with ALB
{
  "type": "HTTP_PROXY",
  "httpMethod": "ANY",
  "uri": "http://order-service-alb-123.us-east-1.elb.amazonaws.com/{proxy}",
  "connectionType": "VPC_LINK",
  "requestParameters": {
    "integration.request.path.proxy": "method.request.path.proxy"
  }
}
```

REAL-WORLD ANALOGY:

LOAD BALANCER = Airport Security Checkpoint
├─ Multiple TSA agents (instances) doing same job
├─ Queue management system distributes passengers
└─ All agents perform same function (security screening)

API GATEWAY = Airport Information Desk
├─ Routes you to different areas (gates, baggage, shops)
├─ Checks your ticket (authentication)
├─ Provides different info based on your needs
└─ Coordinates access to different services

You need BOTH:
├─ Information desk routes you to Security
└─ Security checkpoint distributes you to available agents

CAN API GATEWAY REPLACE LOAD BALANCER?

API Gateway can do basic load balancing
But dedicated LB is better for:
├─ High throughput
├─ Advanced health checks
├─ Session affinity
└─ TCP/UDP (not just HTTP)

Can Load Balancer replace API Gateway?

No! Load balancer can't:
├─ Authenticate requests
├─ Transform requests
├─ Compose APIs
├─ Manage API versions
└─ Cache responses

DECISION TREE:

START: Do you have multiple microservices?
├─ NO: Just use Load Balancer
│      (Scale single service)
│
└─ YES: Use API Gateway
       │
       └─ Do services need to scale (multiple instances)?
          ├─ NO: API Gateway only
          └─ YES: API Gateway + Load Balancer
```

---

## Part 3 Summary

You've learned about core microservices infrastructure components:

**Key Takeaways:**

✅ **Service Discovery** helps services find each other dynamically  
✅ **Load Balancers** distribute traffic across service instances  
✅ **API Gateway** provides single entry point for all clients  
✅ **Different algorithms** (round-robin, least connections, etc.) for different needs  
✅ **Layer 4 vs Layer 7** load balancing trade-offs  
✅ **API Gateway handles** auth, rate limiting, caching, routing  
✅ **Use both** API Gateway and Load Balancer together in production  
✅ **Service Mesh** and **Containerization** coming in Part 4

**Decision Framework:**
- **Multiple services?** → API Gateway
- **Multiple instances per service?** → Load Balancer  
- **Production microservices?** → Both!

**Next in Chapter 6:**
- Part 4: Microservices Design Patterns (Circuit Breaker, SAGA, CQRS, Event Sourcing)
