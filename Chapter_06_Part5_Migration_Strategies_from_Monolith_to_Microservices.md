# Chapter 6: Architectural Styles and Microservices
## Part 5: Migration Strategies

### Introduction to Migration

```
┌────────────────────────────────────────────────────────────────┐
│           MIGRATING TO MICROSERVICES                            │
└────────────────────────────────────────────────────────────────┘

Most organizations don't start with microservices
They start with a monolith and migrate

WHY MIGRATE?

Problems with existing monolith:
├─ Too large to understand
├─ Slow deployments
├─ Scaling challenges
├─ Team bottlenecks
└─ Technology constraints

Migration is risky!
├─ Business still running
├─ Can't stop for months to rewrite
├─ Must maintain features
└─ Risk of breaking production

MIGRATION STRATEGIES:

1. BIG BANG REWRITE
   Stop everything, rewrite completely
   ✗ Very risky
   ✗ Takes months/years
   ✗ Business changes during rewrite
   ✗ NOT RECOMMENDED

2. STRANGLER PATTERN
   Gradually replace parts
   ✓ Low risk
   ✓ Incremental
   ✓ Business continues
   ✓ RECOMMENDED

3. DECOMPOSITION
   Extract services systematically
   ✓ Strategic approach
   ✓ Clear methodology

REAL-WORLD ANALOGY: Renovating a House

BIG BANG (Bad):
├─ Move out for 6 months
├─ Tear down everything
├─ Rebuild from scratch
├─ Hope nothing goes wrong
└─ Can't live there during renovation

STRANGLER PATTERN (Good):
├─ Renovate room by room
├─ Live in house while renovating
├─ Kitchen done? Start on bathroom
├─ Always have working house
└─ Can stop anytime

KEY PRINCIPLES:

✓ Incremental migration (not big bang)
✓ Run old and new side-by-side
✓ Route traffic gradually
✓ Validate at each step
✓ Easy rollback
✓ Feature parity before switching
✓ Monitor constantly

Let's explore migration strategies in detail!
```

### SOA vs Microservices

```
┌────────────────────────────────────────────────────────────────┐
│              SOA vs MICROSERVICES                               │
└────────────────────────────────────────────────────────────────┘

Both are service-oriented, but different!

SERVICE-ORIENTED ARCHITECTURE (SOA):

Enterprise approach from 2000s

Architecture:
┌──────────────────────────────────────────┐
│        Enterprise Service Bus (ESB)      │
│     (Central communication hub)          │
└─────────┬────────┬────────┬──────────────┘
          ↓        ↓        ↓
    ┌─────────┐┌─────────┐┌─────────┐
    │Service A││Service B││Service C│
    └─────────┘└─────────┘└─────────┘

Characteristics:
├─ Enterprise-wide reuse
├─ Heavy standardization
├─ ESB for integration
├─ SOAP/XML protocols
├─ Shared databases common
└─ Coarse-grained services

MICROSERVICES:

Modern approach from 2010s

Architecture:
┌─────────┐  ┌─────────┐  ┌─────────┐
│Service A│  │Service B│  │Service C│
├─────────┤  ├─────────┤  ├─────────┤
│  DB A   │  │  DB B   │  │  DB C   │
└────┬────┘  └────┬────┘  └────┬────┘
     └────────────┴────────────┘
          Point-to-point

Characteristics:
├─ Business capability focus
├─ Decentralized governance
├─ Smart endpoints, dumb pipes
├─ REST/HTTP (lightweight)
├─ Database per service
└─ Fine-grained services

DETAILED COMPARISON:

┌──────────────────┬─────────────────┬──────────────────┐
│ Aspect           │ SOA             │ Microservices    │
├──────────────────┼─────────────────┼──────────────────┤
│ Scope            │ Enterprise-wide │ Application      │
│ Granularity      │ Coarse-grained  │ Fine-grained     │
│ Communication    │ ESB (centralized│ Point-to-point   │
│                  │ smart hub)      │ (dumb pipes)     │
│ Protocol         │ SOAP/XML        │ REST/JSON, gRPC  │
│ Data Management  │ Shared DB       │ DB per service   │
│ Governance       │ Centralized     │ Decentralized    │
│ Deployment       │ Together        │ Independent      │
│ Team Structure   │ Siloed by layer │ Cross-functional │
│ Technology       │ Standardized    │ Polyglot         │
│ Reuse            │ Maximize reuse  │ DRY not priority │
│ Message Format   │ Complex         │ Simple           │
│ Performance      │ Slower (ESB)    │ Faster (direct)  │
│ Complexity       │ ESB complexity  │ Distributed      │
│ Monitoring       │ ESB monitors    │ Distributed trace│
└──────────────────┴─────────────────┴──────────────────┘

COMMUNICATION COMPARISON:

SOA (ESB-based):
Service A ──→ ESB ──→ Service B
              │
              ├─ Message transformation
              ├─ Routing logic
              ├─ Security
              └─ Orchestration

ESB does heavy lifting (smart pipe)

Microservices (Point-to-point):
Service A ──HTTP──→ Service B

Services handle own logic (smart endpoints)

DATA MANAGEMENT:

SOA:
┌─────────┐  ┌─────────┐  ┌─────────┐
│Service A│  │Service B│  │Service C│
└────┬────┘  └────┬────┘  └────┬────┘
     └────────────┴────────────┘
                  ↓
         ┌────────────────┐
         │  Shared Database │
         └────────────────┘

Services share database (tight coupling)

Microservices:
┌─────────┐  ┌─────────┐  ┌─────────┐
│Service A│  │Service B│  │Service C│
├─────────┤  ├─────────┤  ├─────────┤
│  DB A   │  │  DB B   │  │  DB C   │
└─────────┘  └─────────┘  └─────────┘

Each service owns its data (loose coupling)

WHEN TO USE SOA:

✓ Enterprise integration
✓ Legacy system integration
✓ Complex business processes
✓ Regulatory compliance (need centralized control)
✓ Existing ESB infrastructure

WHEN TO USE MICROSERVICES:

✓ New applications
✓ Cloud-native
✓ Need independent deployment
✓ Multiple teams
✓ Rapid iteration
✓ Technology flexibility

EVOLUTION PATH:

Many organizations:
Monolith → SOA → Microservices

SOA can be stepping stone to microservices!

HYBRID APPROACH:

You can have both:
├─ SOA for enterprise integration
└─ Microservices for new applications

Example:
External partners → SOA/ESB → Internal microservices

SOA/ESB acts as adapter layer
```

### Monolith to Microservices Migration

```
┌────────────────────────────────────────────────────────────────┐
│       MONOLITH TO MICROSERVICES MIGRATION                       │
└────────────────────────────────────────────────────────────────┘

Step-by-step process for safe migration

PHASE 1: PREPARATION

1. UNDERSTAND THE MONOLITH
   
   Map the codebase:
   ├─ What modules exist?
   ├─ What are dependencies?
   ├─ What's tightly coupled?
   └─ What's loosely coupled?
   
   Tools:
   ├─ Code analysis tools
   ├─ Dependency graphs
   └─ Architecture diagrams

2. IDENTIFY BOUNDED CONTEXTS (DDD)
   
   Look for natural boundaries:
   ├─ User management
   ├─ Order processing
   ├─ Inventory
   ├─ Billing
   └─ Shipping
   
   Each = potential microservice

3. PRIORITIZE EXTRACTION
   
   Which to extract first?
   
   High Priority:
   ✓ Changes frequently (deploy independently)
   ✓ Different scaling needs
   ✓ Clear boundaries
   ✓ Low dependencies
   ✓ High business value
   
   Low Priority:
   ✗ Stable (doesn't change)
   ✗ Heavily coupled
   ✗ Complex dependencies
   ✗ Low business value

4. SET UP INFRASTRUCTURE
   
   Before extracting services:
   ├─ CI/CD pipelines
   ├─ Containerization (Docker)
   ├─ Orchestration (Kubernetes)
   ├─ Service discovery
   ├─ API Gateway
   ├─ Monitoring/logging
   └─ Distributed tracing

PHASE 2: EXTRACTION

EXTRACTION PROCESS:

1. IDENTIFY MODULE TO EXTRACT
   
   Example: User Management
   ├─ User registration
   ├─ Authentication
   ├─ Profile management
   └─ Password reset

2. CREATE ANTI-CORRUPTION LAYER
   
   Adapter between monolith and new service
   
   Monolith ←→ [Adapter] ←→ New Service
   
   Purpose:
   ├─ Translate between models
   ├─ Protect service from monolith's mess
   └─ Allow gradual migration

3. EXTRACT DATABASE
   
   Option A: Shared database (temporary)
   ┌──────────┐       ┌──────────────┐
   │ Monolith │────→  │              │
   │          │       │  Shared DB   │
   │New Service────→  │              │
   └──────────┘       └──────────────┘
   
   Option B: Database per service (goal)
   ┌──────────┐       ┌──────────────┐
   │ Monolith │────→  │ Monolith DB  │
   └──────────┘       └──────────────┘
   
   ┌──────────┐       ┌──────────────┐
   │New Service────→  │  Service DB  │
   └──────────┘       └──────────────┘
   
   Sync data between databases initially

4. IMPLEMENT NEW SERVICE
   
   Build microservice with:
   ├─ Clean architecture
   ├─ API for communication
   ├─ Own database
   ├─ Tests
   └─ Monitoring

5. ROUTE TRAFFIC GRADUALLY
   
   Use feature flags or API Gateway
   
   Initial: 5% → New Service, 95% → Monolith
   If stable: 25% → New Service
   If stable: 50% → New Service
   If stable: 100% → New Service
   
   Easy rollback at any step!

6. REMOVE FROM MONOLITH
   
   Once new service proven:
   ├─ Remove code from monolith
   ├─ Update references
   └─ Clean up database

EXAMPLE MIGRATION:

Original Monolith:
```javascript
// monolith/app.js
const express = require('express');
const app = express();

// User Management (to be extracted)
app.post('/users/register', async (req, res) => {
    const user = await db.query(
        'INSERT INTO users (email, password) VALUES ($1, $2) RETURNING *',
        [req.body.email, hashPassword(req.body.password)]
    );
    res.json(user);
});

app.post('/users/login', async (req, res) => {
    const user = await db.query(
        'SELECT * FROM users WHERE email = $1',
        [req.body.email]
    );
    
    if (!user || !verifyPassword(req.body.password, user.password)) {
        return res.status(401).json({ error: 'Invalid credentials' });
    }
    
    const token = generateToken(user);
    res.json({ token });
});

// Order Management (stays in monolith for now)
app.post('/orders', async (req, res) => {
    // ... order logic
});
```

Step 1: Create User Service
```javascript
// user-service/app.js
const express = require('express');
const app = express();

// User service with own database
const userDB = new Pool({
    host: process.env.USER_DB_HOST,
    database: 'users'
});

app.post('/users/register', async (req, res) => {
    const user = await userDB.query(
        'INSERT INTO users (email, password) VALUES ($1, $2) RETURNING *',
        [req.body.email, hashPassword(req.body.password)]
    );
    res.json(user);
});

app.post('/users/login', async (req, res) => {
    const user = await userDB.query(
        'SELECT * FROM users WHERE email = $1',
        [req.body.email]
    );
    
    if (!user || !verifyPassword(req.body.password, user.password)) {
        return res.status(401).json({ error: 'Invalid credentials' });
    }
    
    const token = generateToken(user);
    res.json({ token });
});

app.listen(3001);
```

Step 2: Add Anti-Corruption Layer in Monolith
```javascript
// monolith/adapters/userServiceAdapter.js
class UserServiceAdapter {
    constructor() {
        this.userServiceUrl = process.env.USER_SERVICE_URL;
        this.useNewService = process.env.USE_USER_SERVICE === 'true';
    }
    
    async register(email, password) {
        if (this.useNewService) {
            // Call new microservice
            const response = await fetch(`${this.userServiceUrl}/users/register`, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ email, password })
            });
            return response.json();
        } else {
            // Use monolith code (fallback)
            return this.registerInMonolith(email, password);
        }
    }
    
    async registerInMonolith(email, password) {
        // Original monolith logic
        const user = await db.query(
            'INSERT INTO users (email, password) VALUES ($1, $2) RETURNING *',
            [email, hashPassword(password)]
        );
        return user;
    }
    
    async login(email, password) {
        if (this.useNewService) {
            const response = await fetch(`${this.userServiceUrl}/users/login`, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ email, password })
            });
            return response.json();
        } else {
            return this.loginInMonolith(email, password);
        }
    }
    
    async loginInMonolith(email, password) {
        const user = await db.query(
            'SELECT * FROM users WHERE email = $1',
            [email]
        );
        
        if (!user || !verifyPassword(password, user.password)) {
            throw new Error('Invalid credentials');
        }
        
        return { token: generateToken(user) };
    }
}

module.exports = new UserServiceAdapter();
```

Step 3: Update Monolith to Use Adapter
```javascript
// monolith/app.js
const express = require('express');
const userService = require('./adapters/userServiceAdapter');

const app = express();

// Routes now use adapter
app.post('/users/register', async (req, res) => {
    try {
        const user = await userService.register(req.body.email, req.body.password);
        res.json(user);
    } catch (error) {
        res.status(500).json({ error: error.message });
    }
});

app.post('/users/login', async (req, res) => {
    try {
        const result = await userService.login(req.body.email, req.body.password);
        res.json(result);
    } catch (error) {
        res.status(401).json({ error: error.message });
    }
});

// Orders still in monolith
app.post('/orders', async (req, res) => {
    // ... order logic
});
```

Step 4: Gradual Traffic Routing
```javascript
// monolith/adapters/userServiceAdapter.js
class UserServiceAdapter {
    constructor() {
        this.userServiceUrl = process.env.USER_SERVICE_URL;
    }
    
    async register(email, password) {
        // Route based on percentage
        const routeToNewService = Math.random() < 0.25; // 25% to new service
        
        if (routeToNewService) {
            console.log('Routing to new user service');
            try {
                const response = await fetch(`${this.userServiceUrl}/users/register`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({ email, password })
                });
                
                if (!response.ok) {
                    throw new Error('New service failed');
                }
                
                return response.json();
            } catch (error) {
                // Fallback to monolith if new service fails
                console.error('New service failed, falling back to monolith:', error);
                return this.registerInMonolith(email, password);
            }
        } else {
            console.log('Routing to monolith');
            return this.registerInMonolith(email, password);
        }
    }
    
    // ... rest of implementation
}
```

Step 5: Feature Flag Control
```javascript
// Use feature flags for fine-grained control
const FeatureFlags = require('./featureFlags');

class UserServiceAdapter {
    async register(email, password) {
        const useNewService = await FeatureFlags.isEnabled('use-new-user-service', {
            userId: email,
            rolloutPercentage: 25
        });
        
        if (useNewService) {
            return this.registerInNewService(email, password);
        } else {
            return this.registerInMonolith(email, password);
        }
    }
}

// Feature flags can be controlled via admin UI
// Easy to rollback if issues detected
```

Step 6: Remove from Monolith (Final Step)
```javascript
// Once 100% traffic to new service and stable:
// 1. Remove user-related code from monolith
// 2. Monolith just proxies to user service
// 3. Eventually use API Gateway instead of monolith proxy

// monolith/app.js (simplified)
app.use('/users', httpProxy.createProxyMiddleware({
    target: 'http://user-service:3001',
    changeOrigin: true
}));
```

MIGRATION BEST PRACTICES:

✓ Start with loosely coupled modules
✓ Use adapters/facades
✓ Gradual traffic routing
✓ Feature flags for control
✓ Easy rollback at each step
✓ Monitor everything
✓ Validate before full switchover
✓ Keep teams aligned
✓ Document migration process
✓ Don't rush - be patient

COMMON PITFALLS:

✗ Big bang migration (too risky)
✗ Ignoring data migration
✗ No rollback plan
✗ Poor monitoring
✗ Not testing at scale
✗ Ignoring dependencies
✗ Changing too much at once
✗ No feature parity
```

### Decomposition Pattern

```
┌────────────────────────────────────────────────────────────────┐
│              DECOMPOSITION PATTERN                              │
└────────────────────────────────────────────────────────────────┘

Systematic approach to breaking monolith into services

DECOMPOSITION STRATEGIES:

1. BY BUSINESS CAPABILITY
   
   Organize around what business does
   
   E-commerce capabilities:
   ├─ Catalog Management
   ├─ Order Management
   ├─ Customer Management
   ├─ Inventory Management
   ├─ Payment Processing
   └─ Shipping
   
   Each capability = microservice
   
   Benefits:
   ✓ Aligned with business
   ✓ Stable (capabilities don't change much)
   ✓ Clear ownership

2. BY SUBDOMAIN (DDD)
   
   Use Domain-Driven Design
   
   Core Domain:
   ├─ Order Processing (unique to business)
   └─ Pricing Engine
   
   Supporting Domain:
   ├─ Inventory
   └─ Shipping
   
   Generic Domain:
   ├─ Authentication
   └─ Notifications
   
   Extract in order:
   1. Generic (use off-the-shelf)
   2. Supporting (extract when ready)
   3. Core (most important, extract carefully)

3. BY VERB (USE CASE)
   
   Based on operations
   
   User service:
   ├─ User Registration Service
   ├─ User Authentication Service
   └─ User Profile Service
   
   Order service:
   ├─ Order Creation Service
   ├─ Order Fulfillment Service
   └─ Order Tracking Service
   
   Warning: Can lead to too many services!

4. BY NOUN (ENTITY)
   
   Based on data entities
   
   ├─ User Service
   ├─ Product Service
   ├─ Order Service
   └─ Payment Service
   
   Warning: May not align with business capabilities

5. BY SCALABILITY NEEDS
   
   Extract what needs different scaling
   
   Example:
   ├─ Product Catalog (high read, low write)
   ├─ Order Processing (high write)
   └─ Search (needs Elasticsearch)
   
   Different scaling strategies per service

DECOMPOSITION PROCESS:

Step 1: Analyze the Monolith
```javascript
// Example monolith structure
monolith/
├─ controllers/
│  ├─ userController.js
│  ├─ productController.js
│  ├─ orderController.js
│  └─ paymentController.js
├─ services/
│  ├─ userService.js
│  ├─ productService.js
│  ├─ orderService.js
│  └─ paymentService.js
├─ models/
│  ├─ User.js
│  ├─ Product.js
│  ├─ Order.js
│  └─ Payment.js
└─ database/
   └─ schema.sql

// Analyze dependencies
// userService.js depends on orderService (get user's orders)
// orderService.js depends on userService (get user details)
// orderService.js depends on productService (get product details)
// orderService.js depends on paymentService (process payment)
```

Step 2: Create Dependency Graph
```
┌──────────┐
│   User   │
└────┬─────┘
     ↓
┌──────────┐     ┌──────────┐
│  Order   │────→│ Product  │
└────┬─────┘     └──────────┘
     ↓
┌──────────┐
│ Payment  │
└──────────┘

Extract order: Least dependencies
User → Order → Product
     ↓
   Payment
```

Step 3: Identify Seams
```javascript
// Look for natural boundaries (seams)

// Good seam: User service
// - Clear boundary
// - Well-defined interface
// - Few dependencies

class UserService {
    // Can be extracted easily
    createUser(userData) { }
    getUser(userId) { }
    updateUser(userId, updates) { }
}

// Bad seam: OrderService (tightly coupled)
class OrderService {
    createOrder(orderData) {
        // Calls UserService
        const user = userService.getUser(orderData.userId);
        
        // Calls ProductService
        const product = productService.getProduct(orderData.productId);
        
        // Calls PaymentService
        const payment = paymentService.processPayment(orderData.payment);
        
        // Complex logic intertwined
    }
}
```

Step 4: Extract Services by Priority
```
Priority 1: Low coupling, high cohesion
├─ User Service (extract first)
└─ Product Service

Priority 2: Medium coupling
├─ Payment Service
└─ Inventory Service

Priority 3: High coupling (extract last)
└─ Order Service (depends on others)

Strategy: Extract dependencies first!
```

DECOMPOSITION EXAMPLE:

Original Monolith Code:
```javascript
// monolith/orderService.js
class OrderService {
    async createOrder(userId, items) {
        // Get user (tight coupling to User table)
        const user = await db.query('SELECT * FROM users WHERE id = $1', [userId]);
        if (!user) throw new Error('User not found');
        
        // Check product availability (tight coupling to Products table)
        for (const item of items) {
            const product = await db.query('SELECT * FROM products WHERE id = $1', [item.productId]);
            if (!product) throw new Error('Product not found');
            if (product.stock < item.quantity) throw new Error('Insufficient stock');
        }
        
        // Create order (tight coupling to Orders table)
        const order = await db.query(
            'INSERT INTO orders (user_id, status, total) VALUES ($1, $2, $3) RETURNING *',
            [userId, 'pending', calculateTotal(items)]
        );
        
        // Process payment (tight coupling to Payments table)
        const payment = await db.query(
            'INSERT INTO payments (order_id, amount, status) VALUES ($1, $2, $3)',
            [order.id, order.total, 'pending']
        );
        
        return order;
    }
}
```

After Decomposition:
```javascript
// user-service/userService.js
class UserService {
    async getUser(userId) {
        return userDB.query('SELECT * FROM users WHERE id = $1', [userId]);
    }
}

// product-service/productService.js
class ProductService {
    async checkAvailability(items) {
        const results = [];
        for (const item of items) {
            const product = await productDB.query('SELECT * FROM products WHERE id = $1', [item.productId]);
            results.push({
                productId: item.productId,
                available: product.stock >= item.quantity
            });
        }
        return results;
    }
}

// payment-service/paymentService.js
class PaymentService {
    async processPayment(orderId, amount) {
        const payment = await paymentDB.query(
            'INSERT INTO payments (order_id, amount, status) VALUES ($1, $2, $3) RETURNING *',
            [orderId, amount, 'pending']
        );
        return payment;
    }
}

// order-service/orderService.js (now calls other services)
class OrderService {
    constructor(userService, productService, paymentService) {
        this.userService = userService;
        this.productService = productService;
        this.paymentService = paymentService;
    }
    
    async createOrder(userId, items) {
        // Call User Service
        const user = await this.userService.getUser(userId);
        if (!user) throw new Error('User not found');
        
        // Call Product Service
        const availability = await this.productService.checkAvailability(items);
        const allAvailable = availability.every(a => a.available);
        if (!allAvailable) throw new Error('Some items unavailable');
        
        // Create order in own database
        const order = await orderDB.query(
            'INSERT INTO orders (user_id, status, total) VALUES ($1, $2, $3) RETURNING *',
            [userId, 'pending', calculateTotal(items)]
        );
        
        // Call Payment Service
        await this.paymentService.processPayment(order.id, order.total);
        
        return order;
    }
}
```

HANDLING SHARED DATA:

Problem: Multiple services need same data

Solution 1: Duplicate Data
```javascript
// Order Service stores user email (duplicated from User Service)
await orderDB.query(
    'INSERT INTO orders (user_id, user_email, total) VALUES ($1, $2, $3)',
    [userId, userEmail, total]
);

// Keep in sync with events
eventBus.subscribe('UserEmailUpdated', async (event) => {
    await orderDB.query(
        'UPDATE orders SET user_email = $1 WHERE user_id = $2',
        [event.newEmail, event.userId]
    );
});
```

Solution 2: API Calls (Query Time)
```javascript
// Fetch when needed (don't store)
async function getOrderWithUserDetails(orderId) {
    const order = await orderDB.query('SELECT * FROM orders WHERE id = $1', [orderId]);
    const user = await userServiceClient.getUser(order.user_id);
    
    return {
        ...order,
        userEmail: user.email,
        userName: user.name
    };
}
```

Solution 3: CQRS Read Model
```javascript
// Separate read model with joined data
// Updated via events
class OrderReadModel {
    async handleOrderCreated(event) {
        const user = await userServiceClient.getUser(event.userId);
        
        await readDB.query(`
            INSERT INTO order_view 
            (order_id, user_id, user_name, user_email, total)
            VALUES ($1, $2, $3, $4, $5)
        `, [event.orderId, event.userId, user.name, user.email, event.total]);
    }
}
```

DECOMPOSITION BEST PRACTICES:

✓ Use Domain-Driven Design
✓ Extract by business capability
✓ Start with loosely coupled modules
✓ Create clear service boundaries
✓ Handle data duplication strategically
✓ Use events for synchronization
✓ Define service APIs carefully
✓ Monitor service dependencies
✓ Refactor gradually
```

### Strangler Pattern

```
┌────────────────────────────────────────────────────────────────┐
│                 STRANGLER PATTERN                               │
└────────────────────────────────────────────────────────────────┘

Named after strangler fig tree:
├─ Grows around host tree
├─ Eventually replaces it
└─ Host tree can be removed

PATTERN OVERVIEW:

Gradually replace monolith with microservices

Step 1: Route all traffic through facade
Step 2: Implement new functionality as microservice
Step 3: Intercept requests, route to new service
Step 4: Migrate existing functionality piece by piece
Step 5: Eventually remove monolith

ARCHITECTURE:

Phase 1: Initial State
┌────────┐
│ Client │
└────┬───┘
     ↓
┌────────────┐
│  Monolith  │
└────────────┘

Phase 2: Add Facade (Strangler Facade)
┌────────┐
│ Client │
└────┬───┘
     ↓
┌────────────┐
│   Facade   │  (API Gateway / Proxy)
└────┬───────┘
     ↓
┌────────────┐
│  Monolith  │
└────────────┘

Phase 3: Add First Microservice
┌────────┐
│ Client │
└────┬───┘
     ↓
┌────────────┐
│   Facade   │
└────┬───────┘
     ├──→ Monolith (most traffic)
     └──→ New Service (some traffic)

Phase 4: More Services
┌────────┐
│ Client │
└────┬───┘
     ↓
┌────────────┐
│   Facade   │
└────┬───────┘
     ├──→ Monolith (less traffic)
     ├──→ Service A
     ├──→ Service B
     └──→ Service C

Phase 5: Remove Monolith
┌────────┐
│ Client │
└────┬───┘
     ↓
┌────────────┐
│   Facade   │
└────┬───────┘
     ├──→ Service A
     ├──→ Service B
     └──→ Service C

Monolith strangled! 🎉

IMPLEMENTATION:

Strangler Facade with API Gateway:
```javascript
// strangler-facade/gateway.js
const express = require('express');
const httpProxy = require('http-proxy-middleware');

const app = express();

// Feature flags to control routing
const featureFlags = {
    'user-service': {
        enabled: true,
        rollout: 100 // 100% traffic to new service
    },
    'product-service': {
        enabled: true,
        rollout: 50 // 50% traffic to new service
    },
    'order-service': {
        enabled: false // Still in monolith
    }
};

// Routing middleware
function stranglerRouter(serviceName, newServiceUrl) {
    return async (req, res, next) => {
        const config = featureFlags[serviceName];
        
        if (!config || !config.enabled) {
            // Route to monolith
            return next();
        }
        
        // Gradual rollout
        const useNewService = Math.random() * 100 < config.rollout;
        
        if (useNewService) {
            // Route to new microservice
            console.log(`Routing ${req.path} to new ${serviceName}`);
            
            const proxy = httpProxy.createProxyMiddleware({
                target: newServiceUrl,
                changeOrigin: true,
                onError: (err, req, res) => {
                    console.error(`Error calling ${serviceName}:`, err);
                    // Fallback to monolith on error
                    next();
                }
            });
            
            return proxy(req, res, next);
        } else {
            // Route to monolith
            console.log(`Routing ${req.path} to monolith`);
            next();
        }
    };
}

// User routes
app.use('/api/users',
    stranglerRouter('user-service', 'http://user-service:3001')
);

// Product routes
app.use('/api/products',
    stranglerRouter('product-service', 'http://product-service:3002')
);

// Order routes (still in monolith)
app.use('/api/orders',
    stranglerRouter('order-service', 'http://order-service:3003')
);

// Fallback to monolith for everything else
app.use('*', httpProxy.createProxyMiddleware({
    target: 'http://monolith:8080',
    changeOrigin: true
}));

app.listen(80);
```

Advanced Strangler with Path-Based Routing:
```javascript
// strangler-facade/routes.js
const routingRules = [
    // User Service rules
    {
        path: '/api/users/register',
        method: 'POST',
        target: 'user-service',
        url: 'http://user-service:3001',
        rollout: 100
    },
    {
        path: '/api/users/login',
        method: 'POST',
        target: 'user-service',
        url: 'http://user-service:3001',
        rollout: 100
    },
    {
        path: '/api/users/:id',
        method: 'GET',
        target: 'user-service',
        url: 'http://user-service:3001',
        rollout: 75 // 75% to new service
    },
    
    // Product Service rules
    {
        path: '/api/products',
        method: 'GET',
        target: 'product-service',
        url: 'http://product-service:3002',
        rollout: 50
    },
    
    // Orders still in monolith
    {
        path: '/api/orders',
        method: '*',
        target: 'monolith',
        url: 'http://monolith:8080',
        rollout: 100
    }
];

function findRoute(req) {
    return routingRules.find(rule => {
        const pathMatch = req.path.match(new RegExp(rule.path.replace(':id', '\\d+')));
        const methodMatch = rule.method === '*' || rule.method === req.method;
        return pathMatch && methodMatch;
    });
}

app.use(async (req, res, next) => {
    const route = findRoute(req);
    
    if (!route) {
        // Default to monolith
        return httpProxy.createProxyMiddleware({
            target: 'http://monolith:8080'
        })(req, res, next);
    }
    
    const useNewService = Math.random() * 100 < route.rollout;
    const target = useNewService ? route.url : 'http://monolith:8080';
    
    console.log(`${req.method} ${req.path} → ${useNewService ? route.target : 'monolith'}`);
    
    httpProxy.createProxyMiddleware({
        target: target,
        changeOrigin: true,
        onError: (err, req, res) => {
            console.error('Proxy error:', err);
            // Fallback to monolith
            httpProxy.createProxyMiddleware({
                target: 'http://monolith:8080'
            })(req, res, next);
        }
    })(req, res, next);
});
```

Strangler with User-Based Rollout:
```javascript
// Route based on user ID (beta users)
const betaUsers = new Set(['user-1', 'user-2', 'user-3']);

app.use('/api/users', async (req, res, next) => {
    const userId = req.user?.id; // From authentication
    
    // Beta users always get new service
    if (betaUsers.has(userId)) {
        console.log(`Beta user ${userId} → new user service`);
        return proxy('http://user-service:3001')(req, res, next);
    }
    
    // Regular users: gradual rollout
    const useNewService = Math.random() < 0.25; // 25%
    const target = useNewService ? 'http://user-service:3001' : 'http://monolith:8080';
    
    console.log(`User ${userId} → ${useNewService ? 'new service' : 'monolith'}`);
    return proxy(target)(req, res, next);
});
```

Monitoring and Metrics:
```javascript
const Prometheus = require('prom-client');

// Metrics
const routingCounter = new Prometheus.Counter({
    name: 'strangler_routing_total',
    help: 'Total requests routed',
    labelNames: ['target', 'path', 'method']
});

const routingDuration = new Prometheus.Histogram({
    name: 'strangler_routing_duration_seconds',
    help: 'Request duration',
    labelNames: ['target', 'path', 'method']
});

app.use(async (req, res, next) => {
    const route = findRoute(req);
    const useNewService = Math.random() * 100 < route.rollout;
    const target = useNewService ? route.target : 'monolith';
    
    // Track routing
    routingCounter.inc({ target, path: req.path, method: req.method });
    
    const timer = routingDuration.startTimer();
    
    // Proxy request
    await proxyToTarget(target, route.url)(req, res, next);
    
    timer({ target, path: req.path, method: req.method });
});

// Metrics endpoint
app.get('/metrics', (req, res) => {
    res.set('Content-Type', Prometheus.register.contentType);
    res.end(Prometheus.register.metrics());
});
```

STRANGLER PATTERN BENEFITS:

✓ Low risk (gradual migration)
✓ Easy rollback
✓ Business continuity
✓ Incremental investment
✓ Learn as you go
✓ Validate each step
✓ Parallel development (old and new)

STRANGLER PATTERN CHALLENGES:

✗ Maintain two systems temporarily
✗ Routing complexity
✗ Data synchronization
✗ Testing complexity
✗ Takes longer than big bang

STRANGLER PATTERN BEST PRACTICES:

✓ Start with facade/proxy
✓ Use feature flags
✓ Gradual rollout (5% → 25% → 50% → 100%)
✓ Monitor everything
✓ Easy rollback mechanism
✓ Automated testing
✓ Data migration strategy
✓ Team alignment
✓ Clear success metrics
✓ Document decisions

REAL-WORLD EXAMPLES:

Netflix:
├─ Started with monolith
├─ Used strangler pattern
├─ Took 7 years to fully migrate
└─ Now hundreds of microservices

Amazon:
├─ Migrated from monolith
├─ Gradual service extraction
├─ Now thousands of microservices
└─ Each team owns services

Spotify:
├─ Strangled monolith
├─ Squad-based ownership
└─ Continuous migration
```

### Strangler Pattern with Kubernetes & CNCF Tools

```
┌────────────────────────────────────────────────────────────────┐
│       KUBERNETES & CNCF TOOLS FOR STRANGLER PATTERN             │
└────────────────────────────────────────────────────────────────┘

In production Kubernetes environments, use CNCF tools instead of 
custom JavaScript proxies. These provide enterprise-grade traffic 
management, observability, and progressive delivery.

CNCF TOOLS FOR TRAFFIC ROUTING:

1. ISTIO - Service Mesh (Traffic Management)
2. LINKERD - Lightweight Service Mesh
3. FLAGGER - Progressive Delivery
4. ARGO ROLLOUTS - Advanced Deployment Strategies
5. NGINX/TRAEFIK - Ingress Controllers with Canary
6. AMBASSADOR/EMISSARY - API Gateway for Kubernetes

ARCHITECTURE WITH KUBERNETES:

┌──────────────────────────────────────────────────────────┐
│                    Kubernetes Cluster                     │
│                                                           │
│  ┌─────────────────────────────────────────────────┐    │
│  │        Ingress / Service Mesh                    │    │
│  │  (Istio, NGINX, Traefik, Ambassador)           │    │
│  └──────────────┬──────────────────────────────────┘    │
│                 │                                         │
│     ┌───────────┼───────────────┐                       │
│     │           │               │                       │
│     ↓           ↓               ↓                       │
│  ┌──────┐  ┌─────────┐  ┌─────────┐                   │
│  │Mono- │  │ User    │  │Product  │                   │
│  │lith  │  │Service  │  │Service  │                   │
│  │ Pod  │  │  Pod    │  │  Pod    │                   │
│  └──────┘  └─────────┘  └─────────┘                   │
│                                                           │
└──────────────────────────────────────────────────────────┘

APPROACH 1: ISTIO SERVICE MESH

Istio provides advanced traffic management without changing app code

Application Code (Same JavaScript):
```javascript
// user-service/app.js (no changes needed!)
const express = require('express');
const app = express();

app.get('/api/users/:id', async (req, res) => {
    const user = await userDB.query('SELECT * FROM users WHERE id = $1', [req.params.id]);
    res.json(user);
});

app.listen(3000);
```

Kubernetes Deployment:
```yaml
# k8s/user-service-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service-v2
  labels:
    app: user-service
    version: v2
spec:
  replicas: 3
  selector:
    matchLabels:
      app: user-service
      version: v2
  template:
    metadata:
      labels:
        app: user-service
        version: v2
    spec:
      containers:
      - name: user-service
        image: myregistry/user-service:v2.0
        ports:
        - containerPort: 3000
        env:
        - name: USER_DB_HOST
          value: "user-db.default.svc.cluster.local"
---
# Keep monolith running
apiVersion: apps/v1
kind: Deployment
metadata:
  name: monolith
  labels:
    app: user-service
    version: v1-monolith
spec:
  replicas: 5
  selector:
    matchLabels:
      app: user-service
      version: v1-monolith
  template:
    metadata:
      labels:
        app: user-service
        version: v1-monolith
    spec:
      containers:
      - name: monolith
        image: myregistry/monolith:1.0
        ports:
        - containerPort: 8080
```

Kubernetes Service:
```yaml
# k8s/user-service-svc.yaml
apiVersion: v1
kind: Service
metadata:
  name: user-service
spec:
  selector:
    app: user-service
  ports:
  - port: 80
    targetPort: 3000
    name: http
```

Istio Traffic Routing (Strangler Pattern):
```yaml
# istio/user-service-virtualservice.yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: user-service
spec:
  hosts:
  - user-service
  http:
  - match:
    - headers:
        x-beta-user:
          exact: "true"
    route:
    - destination:
        host: user-service
        subset: v2
      weight: 100
  - route:
    - destination:
        host: user-service
        subset: v2
      weight: 25  # 25% to new service
    - destination:
        host: user-service
        subset: v1-monolith
      weight: 75  # 75% to monolith
---
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: user-service
spec:
  host: user-service
  subsets:
  - name: v2
    labels:
      version: v2
  - name: v1-monolith
    labels:
      version: v1-monolith
```

Gradually increase traffic to new service:
```bash
# Phase 1: 25% to new service
kubectl apply -f istio/user-service-vs-25percent.yaml

# Monitor metrics
kubectl exec -it $(kubectl get pod -l app=istio-ingressgateway -n istio-system -o jsonpath='{.items[0].metadata.name}') \
  -n istio-system -- curl localhost:15000/stats/prometheus | grep user_service

# Phase 2: 50% to new service (if metrics look good)
kubectl apply -f istio/user-service-vs-50percent.yaml

# Phase 3: 75% to new service
kubectl apply -f istio/user-service-vs-75percent.yaml

# Phase 4: 100% to new service
kubectl apply -f istio/user-service-vs-100percent.yaml

# Finally: Delete monolith
kubectl delete deployment monolith
```

Istio Advanced Routing (Header-based):
```yaml
# Route based on headers (for testing)
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: user-service-testing
spec:
  hosts:
  - user-service
  http:
  # Beta users always get new service
  - match:
    - headers:
        x-user-id:
          regex: "^(user-1|user-2|user-3)$"
    route:
    - destination:
        host: user-service
        subset: v2
  # Canary testing (10% random users)
  - match:
    - headers:
        x-canary:
          exact: "true"
    route:
    - destination:
        host: user-service
        subset: v2
  # Regular traffic split
  - route:
    - destination:
        host: user-service
        subset: v2
      weight: 10
    - destination:
        host: user-service
        subset: v1-monolith
      weight: 90
```

APPROACH 2: FLAGGER (Progressive Delivery)

Flagger automates canary deployments and traffic shifting

Install Flagger:
```bash
# Install Flagger with Istio
kubectl apply -k github.com/fluxcd/flagger/kustomize/istio

# Install Prometheus (for metrics)
kubectl apply -f https://raw.githubusercontent.com/fluxcd/flagger/main/kustomize/prometheus/prometheus.yaml
```

Application Code (No changes):
```javascript
// user-service/app.js (same as before)
const express = require('express');
const app = express();

app.get('/api/users/:id', async (req, res) => {
    const user = await userDB.query('SELECT * FROM users WHERE id = $1', [req.params.id]);
    res.json(user);
});

app.get('/health', (req, res) => {
    res.json({ status: 'healthy' });
});

app.listen(3000);
```

Kubernetes Deployment:
```yaml
# k8s/user-service-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
  labels:
    app: user-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
    spec:
      containers:
      - name: user-service
        image: myregistry/user-service:2.0.0
        ports:
        - containerPort: 3000
```

Flagger Canary Configuration:
```yaml
# flagger/user-service-canary.yaml
apiVersion: flagger.app/v1beta1
kind: Canary
metadata:
  name: user-service
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: user-service
  
  # Service configuration
  service:
    port: 80
    targetPort: 3000
  
  # Progressive traffic shifting
  analysis:
    # Schedule: check every 1 minute
    interval: 1m
    # Max traffic percentage routed to canary
    threshold: 5
    # Max number of failed checks before rollback
    maxWeight: 50
    # Increment traffic weight by 10%
    stepWeight: 10
    
    # Metrics to check during rollout
    metrics:
    - name: request-success-rate
      thresholdRange:
        min: 99
      interval: 1m
    - name: request-duration
      thresholdRange:
        max: 500
      interval: 1m
    
    # Load testing
    webhooks:
    - name: load-test
      url: http://flagger-loadtester/
      timeout: 5s
      metadata:
        type: cmd
        cmd: "hey -z 1m -q 10 -c 2 http://user-service/"
```

Deployment with Flagger:
```bash
# Initial deployment
kubectl apply -f k8s/user-service-deployment.yaml
kubectl apply -f flagger/user-service-canary.yaml

# Flagger creates primary and canary deployments automatically
# user-service-primary (stable)
# user-service (canary)

# Update to new version
kubectl set image deployment/user-service user-service=myregistry/user-service:2.1.0

# Flagger automatically:
# 1. Deploys canary (0% traffic)
# 2. Runs load tests
# 3. Checks metrics
# 4. Gradually increases traffic: 0 -> 10 -> 20 -> 30 -> 40 -> 50
# 5. If metrics good: promotes canary to primary
# 6. If metrics bad: rolls back

# Watch progress
watch kubectl get canaries

# View events
kubectl describe canary user-service
```

APPROACH 3: ARGO ROLLOUTS

Argo Rollouts provides advanced deployment strategies

Install Argo Rollouts:
```bash
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml

# Install kubectl plugin
curl -LO https://github.com/argoproj/argo-rollouts/releases/latest/download/kubectl-argo-rollouts-linux-amd64
chmod +x kubectl-argo-rollouts-linux-amd64
sudo mv kubectl-argo-rollouts-linux-amd64 /usr/local/bin/kubectl-argo-rollouts
```

Application Code (No changes):
```javascript
// user-service/app.js
const express = require('express');
const app = express();

app.get('/api/users/:id', async (req, res) => {
    const user = await userDB.query('SELECT * FROM users WHERE id = $1', [req.params.id]);
    res.json(user);
});

app.listen(3000);
```

Argo Rollout Configuration (Canary Strategy):
```yaml
# argo/user-service-rollout.yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: user-service
spec:
  replicas: 5
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
    spec:
      containers:
      - name: user-service
        image: myregistry/user-service:2.0.0
        ports:
        - containerPort: 3000
  
  # Canary deployment strategy
  strategy:
    canary:
      # Reference to stable/canary services
      stableService: user-service-stable
      canaryService: user-service-canary
      
      # Traffic routing (using Istio, NGINX, or Traefik)
      trafficRouting:
        istio:
          virtualService:
            name: user-service
            routes:
            - primary
      
      # Canary steps
      steps:
      # 1. Deploy canary with 20% traffic
      - setWeight: 20
      - pause: {duration: 5m}
      
      # 2. Run analysis
      - analysis:
          templates:
          - templateName: success-rate
          args:
          - name: service-name
            value: user-service
      
      # 3. Increase to 40%
      - setWeight: 40
      - pause: {duration: 5m}
      
      # 4. Increase to 60%
      - setWeight: 60
      - pause: {duration: 5m}
      
      # 5. Increase to 80%
      - setWeight: 80
      - pause: {duration: 5m}
      
      # 6. Fully promote (or manual approval)
      - pause: {}  # Manual approval
---
# Kubernetes Services
apiVersion: v1
kind: Service
metadata:
  name: user-service-stable
spec:
  selector:
    app: user-service
  ports:
  - port: 80
    targetPort: 3000
---
apiVersion: v1
kind: Service
metadata:
  name: user-service-canary
spec:
  selector:
    app: user-service
  ports:
  - port: 80
    targetPort: 3000
```

Analysis Template (Metrics Check):
```yaml
# argo/analysis-template.yaml
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate
spec:
  args:
  - name: service-name
  
  metrics:
  # Check success rate from Prometheus
  - name: success-rate
    interval: 1m
    count: 5
    successCondition: result[0] >= 0.95
    provider:
      prometheus:
        address: http://prometheus:9090
        query: |
          sum(rate(
            http_requests_total{
              service="{{args.service-name}}",
              status=~"2.."
            }[1m]
          )) 
          / 
          sum(rate(
            http_requests_total{
              service="{{args.service-name}}"
            }[1m]
          ))
  
  # Check latency (p95)
  - name: latency
    interval: 1m
    count: 5
    successCondition: result[0] <= 500
    provider:
      prometheus:
        address: http://prometheus:9090
        query: |
          histogram_quantile(0.95,
            sum(rate(
              http_request_duration_seconds_bucket{
                service="{{args.service-name}}"
              }[1m]
            )) by (le)
          ) * 1000
```

Deploy and Manage:
```bash
# Deploy rollout
kubectl apply -f argo/user-service-rollout.yaml
kubectl apply -f argo/analysis-template.yaml

# Update to new version
kubectl argo rollouts set image user-service user-service=myregistry/user-service:2.1.0

# Watch rollout progress
kubectl argo rollouts get rollout user-service --watch

# Dashboard (optional)
kubectl argo rollouts dashboard

# Promote manually (if paused)
kubectl argo rollouts promote user-service

# Abort rollout
kubectl argo rollouts abort user-service

# Rollback
kubectl argo rollouts undo user-service
```

Blue-Green Strategy with Argo:
```yaml
# argo/user-service-bluegreen.yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: user-service
spec:
  replicas: 5
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
    spec:
      containers:
      - name: user-service
        image: myregistry/user-service:2.0.0
        ports:
        - containerPort: 3000
  
  strategy:
    blueGreen:
      # Service names
      activeService: user-service-active
      previewService: user-service-preview
      
      # Auto promotion
      autoPromotionEnabled: false
      
      # Preview time
      scaleDownDelaySeconds: 30
      
      # Run tests before switching
      prePromotionAnalysis:
        templates:
        - templateName: smoke-tests
      
      # Run tests after switching
      postPromotionAnalysis:
        templates:
        - templateName: integration-tests
```

APPROACH 4: NGINX INGRESS CONTROLLER

NGINX Ingress with Canary annotations

Application Code (No changes):
```javascript
// user-service/app.js
const express = require('express');
const app = express();

app.get('/api/users/:id', async (req, res) => {
    const user = await userDB.query('SELECT * FROM users WHERE id = $1', [req.params.id]);
    res.json(user);
});

app.listen(3000);
```

Kubernetes Services:
```yaml
# k8s/services.yaml
# Stable service (monolith)
apiVersion: v1
kind: Service
metadata:
  name: user-service-stable
spec:
  selector:
    app: user-service
    version: stable
  ports:
  - port: 80
    targetPort: 8080
---
# Canary service (new microservice)
apiVersion: v1
kind: Service
metadata:
  name: user-service-canary
spec:
  selector:
    app: user-service
    version: canary
  ports:
  - port: 80
    targetPort: 3000
```

NGINX Ingress (Main):
```yaml
# k8s/ingress-stable.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: user-service
  annotations:
    kubernetes.io/ingress.class: nginx
spec:
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /api/users
        pathType: Prefix
        backend:
          service:
            name: user-service-stable
            port:
              number: 80
```

NGINX Ingress (Canary - 25% traffic):
```yaml
# k8s/ingress-canary.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: user-service-canary
  annotations:
    kubernetes.io/ingress.class: nginx
    nginx.ingress.kubernetes.io/canary: "true"
    nginx.ingress.kubernetes.io/canary-weight: "25"  # 25% to canary
spec:
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /api/users
        pathType: Prefix
        backend:
          service:
            name: user-service-canary
            port:
              number: 80
```

Header-based Canary:
```yaml
# k8s/ingress-canary-header.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: user-service-canary
  annotations:
    kubernetes.io/ingress.class: nginx
    nginx.ingress.kubernetes.io/canary: "true"
    nginx.ingress.kubernetes.io/canary-by-header: "X-Canary"
    nginx.ingress.kubernetes.io/canary-by-header-value: "true"
spec:
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /api/users
        pathType: Prefix
        backend:
          service:
            name: user-service-canary
            port:
              number: 80
```

Gradual Rollout with NGINX:
```bash
# Phase 1: Deploy canary with 10% traffic
kubectl apply -f k8s/ingress-canary-10percent.yaml

# Phase 2: Increase to 25%
kubectl patch ingress user-service-canary -p '{"metadata":{"annotations":{"nginx.ingress.kubernetes.io/canary-weight":"25"}}}'

# Phase 3: Increase to 50%
kubectl patch ingress user-service-canary -p '{"metadata":{"annotations":{"nginx.ingress.kubernetes.io/canary-weight":"50"}}}'

# Phase 4: Increase to 75%
kubectl patch ingress user-service-canary -p '{"metadata":{"annotations":{"nginx.ingress.kubernetes.io/canary-weight":"75"}}}'

# Phase 5: Full promotion - update main ingress
kubectl apply -f k8s/ingress-stable-to-canary.yaml
kubectl delete ingress user-service-canary

# Phase 6: Scale down old service
kubectl scale deployment user-service-stable --replicas=0
```

COMPARISON OF CNCF TOOLS:

┌──────────────┬─────────────┬─────────────┬─────────────┐
│ Tool         │ Complexity  │ Features    │ Best For    │
├──────────────┼─────────────┼─────────────┼─────────────┤
│ Istio        │ High        │ Most        │ Enterprise  │
│ Linkerd      │ Low         │ Essential   │ Simplicity  │
│ Flagger      │ Medium      │ Automated   │ GitOps      │
│ Argo Rollouts│ Medium      │ Advanced    │ CD Pipeline │
│ NGINX Ingress│ Low         │ Basic       │ Simple Apps │
│ Traefik      │ Low         │ Modern      │ Cloud Native│
└──────────────┴─────────────┴─────────────┴─────────────┘

CHOOSING THE RIGHT TOOL:

Use Istio when:
✓ Need full service mesh features
✓ Complex traffic routing
✓ Security (mTLS, authorization)
✓ Multi-cluster deployments

Use Flagger when:
✓ GitOps workflow
✓ Automated progressive delivery
✓ Metric-driven deployments
✓ Works with existing mesh

Use Argo Rollouts when:
✓ Advanced deployment strategies
✓ Manual approval gates
✓ Analysis and experimentation
✓ Works with Argo CD

Use NGINX Ingress when:
✓ Simple canary deployments
✓ No service mesh needed
✓ Ingress-level routing sufficient
✓ Quick to set up

MONITORING STRANGLER MIGRATION:

Prometheus Queries:
```yaml
# Traffic distribution
sum(rate(istio_requests_total{destination_service="user-service"}[5m])) by (destination_version)

# Error rates by version
sum(rate(istio_requests_total{destination_service="user-service",response_code=~"5.."}[5m])) by (destination_version)

# Latency by version
histogram_quantile(0.95, sum(rate(istio_request_duration_milliseconds_bucket{destination_service="user-service"}[5m])) by (le, destination_version))
```

Grafana Dashboard:
```json
{
  "dashboard": {
    "title": "Strangler Pattern Migration",
    "panels": [
      {
        "title": "Traffic Split",
        "targets": [{
          "expr": "sum(rate(istio_requests_total{destination_service=\"user-service\"}[5m])) by (destination_version)"
        }],
        "type": "piechart"
      },
      {
        "title": "Error Rate Comparison",
        "targets": [{
          "expr": "sum(rate(istio_requests_total{destination_service=\"user-service\",response_code=~\"5..\"}[5m])) by (destination_version) / sum(rate(istio_requests_total{destination_service=\"user-service\"}[5m])) by (destination_version)"
        }],
        "type": "graph"
      }
    ]
  }
}
```

KUBERNETES & CNCF BENEFITS:

✓ Declarative configuration (GitOps)
✓ Automated traffic shifting
✓ Built-in observability
✓ No application code changes
✓ Easy rollback
✓ Production-grade tools
✓ Community support
✓ Platform-agnostic
```

---

## Part 5 Summary

You've learned strategies for migrating to microservices:

**Key Takeaways:**

✅ **SOA vs Microservices** - Different approaches to service orientation  
✅ **Incremental Migration** - Gradual approach is safer than big bang  
✅ **Decomposition** - Break monolith by business capability or subdomain  
✅ **Strangler Pattern** - Gradually replace monolith with services  
✅ **Facade/Gateway** - Route traffic between old and new  
✅ **Feature Flags** - Control rollout percentage  
✅ **Monitoring** - Track every step of migration  
✅ **Rollback Strategy** - Essential safety net

**Migration Process:**
1. Analyze monolith and identify boundaries
2. Set up infrastructure (CI/CD, monitoring)
3. Create strangler facade
4. Extract services one by one
5. Gradual traffic routing (5% → 25% → 50% → 100%)
6. Monitor and validate
7. Remove from monolith when stable

**Next in Chapter 6:**
- Part 6: Serverless Architecture and Chapter Summary
