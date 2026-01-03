# Chapter 6: Architectural Styles and Microservices
## Part 4: Microservices Design Patterns

### Introduction to Microservices Patterns

```
┌────────────────────────────────────────────────────────────────┐
│           MICROSERVICES DESIGN PATTERNS                         │
└────────────────────────────────────────────────────────────────┘

Design patterns = Proven solutions to common problems

In microservices, we face unique challenges:
├─ Distributed data management
├─ Resilience and fault tolerance
├─ Consistency across services
├─ Complex workflows
└─ Querying across services

These patterns solve these challenges!

PATTERNS WE'LL COVER:

1. DATABASE PER SERVICE
   Each service owns its data
   
2. CIRCUIT BREAKER
   Prevent cascading failures
   
3. SAGA PATTERN
   Distributed transactions
   
4. CQRS (Command Query Responsibility Segregation)
   Separate reads from writes
   
5. EVENT SOURCING
   Store events, not state
   
6. AGGREGATOR PATTERN
   Combine data from multiple services
   
7. BFF (Backend for Frontend)
   Different APIs for different clients

REAL-WORLD ANALOGY: Restaurant Kitchen

TRADITIONAL (Monolith):
├─ One big kitchen
├─ One shared storage room
├─ All chefs access everything
└─ Simple but limited scalability

MICROSERVICES PATTERNS:

Database per Service:
├─ Each station has own supplies
├─ Salad station: vegetables, dressing
├─ Grill station: meat, seasonings
└─ Dessert station: sugar, cream

Circuit Breaker:
├─ If oven broken, don't send orders
├─ Use backup (microwave)
└─ Prevent wasting resources

SAGA Pattern:
├─ Order: appetizer → main → dessert
├─ If dessert fails, refund everything
└─ Coordinate multi-step process

CQRS:
├─ Different menus for ordering vs checking status
├─ Order menu: detailed with options
└─ Status board: simple "ready" or "preparing"

Event Sourcing:
├─ Keep log of all orders
├─ Can replay to see what happened
└─ Audit trail

Let's dive into each pattern!
```

### Database per Service Pattern

```
┌────────────────────────────────────────────────────────────────┐
│              DATABASE PER SERVICE                               │
└────────────────────────────────────────────────────────────────┘

PRINCIPLE: Each microservice has its own database

BAD (Shared Database):
┌──────────┐  ┌──────────┐  ┌──────────┐
│  Order   │  │   User   │  │ Payment  │
│ Service  │  │ Service  │  │ Service  │
└────┬─────┘  └────┬─────┘  └────┬─────┘
     └─────────────┴─────────────┘
              ↓
        ┌─────────────┐
        │   Shared    │
        │  Database   │
        └─────────────┘

Problems:
✗ Tight coupling (schema changes affect all)
✗ No independent scaling
✗ No technology flexibility
✗ Single point of failure

GOOD (Database per Service):
┌──────────┐  ┌──────────┐  ┌──────────┐
│  Order   │  │   User   │  │ Payment  │
│ Service  │  │ Service  │  │ Service  │
├──────────┤  ├──────────┤  ├──────────┤
│Order DB  │  │ User DB  │  │Payment DB│
│(Postgres)│  │(MongoDB) │  │(MySQL)   │
└──────────┘  └──────────┘  └──────────┘

Benefits:
✓ Loose coupling
✓ Independent scaling
✓ Technology choice per service
✓ Fault isolation

WHY DATABASE PER SERVICE?

1. LOOSE COUPLING
   Services don't share schema
   Can change database without affecting others

2. INDEPENDENT DEPLOYMENT
   Deploy service without coordinating DB changes

3. TECHNOLOGY FLEXIBILITY
   Choose best database for each service
   
   Order Service: PostgreSQL (relational)
   User Service: MongoDB (document)
   Analytics Service: Elasticsearch (search)
   Cache Service: Redis (key-value)

4. SCALABILITY
   Scale databases independently
   
   Order DB: Heavy writes → write-optimized
   Product DB: Heavy reads → read replicas

5. FAULT ISOLATION
   User DB crash doesn't affect Order Service

CHALLENGES:

1. NO JOINS ACROSS SERVICES
   Can't JOIN orders with users
   
   Instead: Call User Service API
   ```javascript
   const order = await orderDB.findById(orderId);
   const user = await userService.getUser(order.userId); // API call
   ```

2. DISTRIBUTED TRANSACTIONS
   Can't use database transactions across services
   
   Solution: SAGA pattern (covered next)

3. DATA CONSISTENCY
   Eventual consistency instead of immediate
   
   Order created → eventually notify Inventory

4. DATA DUPLICATION
   May need to duplicate some data
   
   Order Service stores: userId, userName (duplicated)
   Reason: Don't want to call User Service every time

IMPLEMENTATION EXAMPLE:

Order Service (PostgreSQL):
```javascript
// order-service/database.js
const { Pool } = require('pg');

const pool = new Pool({
    host: process.env.ORDER_DB_HOST,
    database: 'orders',
    user: 'orderservice',
    password: process.env.ORDER_DB_PASSWORD
});

// order-service/orderRepository.js
class OrderRepository {
    async create(order) {
        const query = `
            INSERT INTO orders (id, user_id, user_email, status, total, created_at)
            VALUES ($1, $2, $3, $4, $5, $6)
            RETURNING *
        `;
        
        const values = [
            order.id,
            order.userId,
            order.userEmail, // Duplicated from User Service
            order.status,
            order.total,
            new Date()
        ];
        
        const result = await pool.query(query, values);
        return result.rows[0];
    }
    
    async findById(id) {
        const query = 'SELECT * FROM orders WHERE id = $1';
        const result = await pool.query(query, [id]);
        return result.rows[0];
    }
    
    async findByUserId(userId) {
        const query = 'SELECT * FROM orders WHERE user_id = $1';
        const result = await pool.query(query, [userId]);
        return result.rows;
    }
}

module.exports = new OrderRepository();
```

User Service (MongoDB):
```javascript
// user-service/database.js
const mongoose = require('mongoose');

mongoose.connect(process.env.USER_DB_URI, {
    dbName: 'users'
});

// user-service/userModel.js
const userSchema = new mongoose.Schema({
    email: { type: String, required: true, unique: true },
    name: String,
    address: {
        street: String,
        city: String,
        zipCode: String
    },
    createdAt: { type: Date, default: Date.now }
});

const User = mongoose.model('User', userSchema);

// user-service/userRepository.js
class UserRepository {
    async create(userData) {
        const user = new User(userData);
        await user.save();
        return user;
    }
    
    async findById(id) {
        return User.findById(id);
    }
    
    async findByEmail(email) {
        return User.findOne({ email });
    }
    
    async update(id, updates) {
        return User.findByIdAndUpdate(id, updates, { new: true });
    }
}

module.exports = new UserRepository();
```

Payment Service (MySQL):
```javascript
// payment-service/database.js
const mysql = require('mysql2/promise');

const pool = mysql.createPool({
    host: process.env.PAYMENT_DB_HOST,
    database: 'payments',
    user: 'paymentservice',
    password: process.env.PAYMENT_DB_PASSWORD
});

// payment-service/paymentRepository.js
class PaymentRepository {
    async create(payment) {
        const query = `
            INSERT INTO payments (id, order_id, amount, status, payment_method, created_at)
            VALUES (?, ?, ?, ?, ?, ?)
        `;
        
        await pool.execute(query, [
            payment.id,
            payment.orderId,
            payment.amount,
            payment.status,
            payment.paymentMethod,
            new Date()
        ]);
        
        return payment;
    }
    
    async findByOrderId(orderId) {
        const query = 'SELECT * FROM payments WHERE order_id = ?';
        const [rows] = await pool.execute(query, [orderId]);
        return rows[0];
    }
}

module.exports = new PaymentRepository();
```

HANDLING DATA CONSISTENCY:

Problem: User updates email, Order Service has old email

Solution 1: Event-Driven Update
```javascript
// User Service publishes event
class UserService {
    async updateEmail(userId, newEmail) {
        await userRepo.update(userId, { email: newEmail });
        
        // Publish event
        await eventBus.publish('UserEmailUpdated', {
            userId,
            newEmail,
            timestamp: new Date()
        });
    }
}

// Order Service subscribes
class OrderService {
    constructor(eventBus) {
        eventBus.subscribe('UserEmailUpdated', this.handleEmailUpdate.bind(this));
    }
    
    async handleEmailUpdate(event) {
        // Update all orders with new email
        await orderRepo.updateUserEmail(event.userId, event.newEmail);
        console.log(`Updated email for user ${event.userId}`);
    }
}
```

Solution 2: API Enrichment (Query Time)
```javascript
// Don't store email, fetch when needed
class OrderService {
    async getOrderWithUserDetails(orderId) {
        const order = await orderRepo.findById(orderId);
        
        // Fetch latest user data
        const user = await userServiceClient.getUser(order.userId);
        
        return {
            ...order,
            userEmail: user.email, // Fresh data
            userName: user.name
        };
    }
}
```

Solution 3: Cache with TTL
```javascript
const Redis = require('ioredis');
const redis = new Redis();

class OrderService {
    async getUserEmail(userId) {
        // Check cache first
        const cached = await redis.get(`user:${userId}:email`);
        if (cached) return cached;
        
        // Fetch from User Service
        const user = await userServiceClient.getUser(userId);
        
        // Cache for 5 minutes
        await redis.setex(`user:${userId}:email`, 300, user.email);
        
        return user.email;
    }
}
```

QUERYING ACROSS SERVICES:

Challenge: How to query orders by user name?
Order DB doesn't have user names!

Solution 1: API Composition (Synchronous)
```javascript
async function findOrdersByUserName(name) {
    // 1. Find users by name
    const users = await userService.findByName(name);
    const userIds = users.map(u => u.id);
    
    // 2. Find orders for those users
    const ordersPromises = userIds.map(userId =>
        orderService.findByUserId(userId)
    );
    const ordersArrays = await Promise.all(ordersPromises);
    
    // 3. Flatten results
    return ordersArrays.flat();
}
```

Solution 2: CQRS with Read Model (Covered later)
Maintain separate database for queries

Solution 3: Event Sourcing (Covered later)
Replay events to build query model

DATABASE PER SERVICE BEST PRACTICES:

✓ Each service owns its database
✓ No direct database access from other services
✓ Use APIs to access other service data
✓ Duplicate data when needed for performance
✓ Use events to keep duplicated data in sync
✓ Choose appropriate database per service
✓ Accept eventual consistency
✓ Use SAGA for distributed transactions
✓ Consider CQRS for complex queries
```

### Circuit Breaker Pattern

```
┌────────────────────────────────────────────────────────────────┐
│                 CIRCUIT BREAKER PATTERN                         │
└────────────────────────────────────────────────────────────────┘

CIRCUIT BREAKER = Prevent cascading failures

Analogy: Electrical circuit breaker
├─ Too much current? Circuit breaks
├─ Prevents fire
└─ Can be reset later

PROBLEM WITHOUT CIRCUIT BREAKER:

Service A calls Service B
Service B is down (or slow)
Service A keeps trying
├─ Wastes resources
├─ Slow responses
├─ Threads blocked
└─ Service A becomes unresponsive too!

Cascading failure:
Service C → Service B (down) → Service A (struggling) → All fail!

CIRCUIT BREAKER STATES:

1. CLOSED (Normal)
   ├─ Requests pass through
   ├─ If failures exceed threshold → OPEN
   └─ Counting failures

2. OPEN (Failing)
   ├─ Requests immediately fail (don't call service)
   ├─ After timeout → HALF-OPEN
   └─ Fast fail, no waiting

3. HALF-OPEN (Testing)
   ├─ Allow limited requests through
   ├─ If success → CLOSED (recovered)
   └─ If failure → OPEN (still broken)

STATE DIAGRAM:

         ┌─────────┐
         │ CLOSED  │
         │(Normal) │
         └────┬────┘
              │ Too many failures
              ↓
         ┌─────────┐
         │  OPEN   │
         │(Failing)│
         └────┬────┘
              │ Timeout elapsed
              ↓
         ┌─────────┐
         │  HALF-  │
         │  OPEN   │
         └────┬────┘
         │         │
    Success│    │Failure
         │         │
         ↓         ↓
    ┌─────────┐ ┌─────────┐
    │ CLOSED  │ │  OPEN   │
    └─────────┘ └─────────┘

CONFIGURATION:

Parameters:
├─ Failure Threshold: 5 failures
├─ Timeout: 60 seconds
├─ Success Threshold (half-open): 2 successes
└─ Failure Rate: 50% failures

IMPLEMENTATION:

```javascript
class CircuitBreaker {
    constructor(options = {}) {
        this.failureThreshold = options.failureThreshold || 5;
        this.timeout = options.timeout || 60000; // 60 seconds
        this.successThreshold = options.successThreshold || 2;
        
        this.state = 'CLOSED';
        this.failureCount = 0;
        this.successCount = 0;
        this.nextAttempt = Date.now();
    }
    
    async call(fn) {
        if (this.state === 'OPEN') {
            // Check if timeout elapsed
            if (Date.now() < this.nextAttempt) {
                throw new Error('Circuit breaker is OPEN');
            }
            
            // Move to HALF-OPEN
            this.state = 'HALF-OPEN';
            console.log('Circuit breaker moving to HALF-OPEN');
        }
        
        try {
            const result = await fn();
            this.onSuccess();
            return result;
        } catch (error) {
            this.onFailure();
            throw error;
        }
    }
    
    onSuccess() {
        this.failureCount = 0;
        
        if (this.state === 'HALF-OPEN') {
            this.successCount++;
            
            if (this.successCount >= this.successThreshold) {
                this.state = 'CLOSED';
                this.successCount = 0;
                console.log('Circuit breaker CLOSED (recovered)');
            }
        }
    }
    
    onFailure() {
        this.failureCount++;
        this.successCount = 0;
        
        if (this.failureCount >= this.failureThreshold) {
            this.state = 'OPEN';
            this.nextAttempt = Date.now() + this.timeout;
            console.log(`Circuit breaker OPEN (will retry after ${this.timeout}ms)`);
        }
    }
    
    getState() {
        return this.state;
    }
}

// Usage
const breaker = new CircuitBreaker({
    failureThreshold: 3,
    timeout: 30000, // 30 seconds
    successThreshold: 2
});

async function callPaymentService(orderId) {
    try {
        const result = await breaker.call(async () => {
            const response = await fetch(`http://payment-service/charge/${orderId}`, {
                timeout: 5000
            });
            
            if (!response.ok) {
                throw new Error(`Payment service returned ${response.status}`);
            }
            
            return response.json();
        });
        
        return result;
    } catch (error) {
        if (error.message === 'Circuit breaker is OPEN') {
            // Fallback behavior
            return { status: 'pending', message: 'Payment service unavailable' };
        }
        throw error;
    }
}
```

ADVANCED CIRCUIT BREAKER WITH METRICS:

```javascript
class AdvancedCircuitBreaker {
    constructor(options = {}) {
        this.failureThreshold = options.failureThreshold || 5;
        this.failureRate = options.failureRate || 0.5; // 50%
        this.timeout = options.timeout || 60000;
        this.successThreshold = options.successThreshold || 2;
        this.volumeThreshold = options.volumeThreshold || 10; // Min requests
        
        this.state = 'CLOSED';
        this.metrics = {
            totalRequests: 0,
            failedRequests: 0,
            successfulRequests: 0
        };
        this.successCount = 0;
        this.nextAttempt = Date.now();
        
        // Reset metrics every minute
        setInterval(() => this.resetMetrics(), 60000);
    }
    
    resetMetrics() {
        if (this.state === 'CLOSED') {
            this.metrics = {
                totalRequests: 0,
                failedRequests: 0,
                successfulRequests: 0
            };
        }
    }
    
    async call(fn, fallback) {
        if (this.state === 'OPEN') {
            if (Date.now() < this.nextAttempt) {
                if (fallback) {
                    return fallback();
                }
                throw new Error('Circuit breaker is OPEN');
            }
            
            this.state = 'HALF-OPEN';
            console.log('Circuit breaker → HALF-OPEN');
        }
        
        try {
            const result = await fn();
            this.onSuccess();
            return result;
        } catch (error) {
            this.onFailure();
            
            // Try fallback
            if (fallback) {
                console.log('Using fallback');
                return fallback();
            }
            
            throw error;
        }
    }
    
    onSuccess() {
        this.metrics.totalRequests++;
        this.metrics.successfulRequests++;
        
        if (this.state === 'HALF-OPEN') {
            this.successCount++;
            
            if (this.successCount >= this.successThreshold) {
                this.state = 'CLOSED';
                this.successCount = 0;
                this.resetMetrics();
                console.log('Circuit breaker → CLOSED');
            }
        }
    }
    
    onFailure() {
        this.metrics.totalRequests++;
        this.metrics.failedRequests++;
        this.successCount = 0;
        
        // Only open if we have enough volume
        if (this.metrics.totalRequests < this.volumeThreshold) {
            return;
        }
        
        const currentFailureRate = this.metrics.failedRequests / this.metrics.totalRequests;
        
        if (currentFailureRate >= this.failureRate) {
            this.state = 'OPEN';
            this.nextAttempt = Date.now() + this.timeout;
            console.log(`Circuit breaker → OPEN (${(currentFailureRate * 100).toFixed(1)}% failure rate)`);
        }
    }
    
    getMetrics() {
        return {
            state: this.state,
            ...this.metrics,
            failureRate: this.metrics.totalRequests > 0
                ? this.metrics.failedRequests / this.metrics.totalRequests
                : 0
        };
    }
}

// Usage with fallback
const paymentBreaker = new AdvancedCircuitBreaker({
    failureThreshold: 5,
    failureRate: 0.5,
    timeout: 30000,
    volumeThreshold: 10
});

async function processPayment(orderId, amount) {
    return paymentBreaker.call(
        // Primary function
        async () => {
            const response = await fetch('http://payment-service/charge', {
                method: 'POST',
                body: JSON.stringify({ orderId, amount }),
                timeout: 5000
            });
            
            if (!response.ok) throw new Error('Payment failed');
            return response.json();
        },
        // Fallback function
        () => {
            // Queue payment for later processing
            paymentQueue.add({ orderId, amount });
            return { 
                status: 'queued',
                message: 'Payment queued for processing'
            };
        }
    );
}

// Monitor circuit breaker
setInterval(() => {
    const metrics = paymentBreaker.getMetrics();
    console.log('Payment Circuit Breaker:', metrics);
}, 5000);
```

USING CIRCUIT BREAKER LIBRARY (Opossum):

```javascript
const CircuitBreaker = require('opossum');

const options = {
    timeout: 5000, // Request timeout
    errorThresholdPercentage: 50, // 50% error rate
    resetTimeout: 30000, // Try again after 30s
    rollingCountTimeout: 10000, // 10s window
    rollingCountBuckets: 10 // 10 buckets
};

// Wrap function with circuit breaker
const breaker = new CircuitBreaker(async (orderId) => {
    const response = await fetch(`http://inventory-service/reserve/${orderId}`);
    if (!response.ok) throw new Error('Inventory service error');
    return response.json();
}, options);

// Fallback
breaker.fallback(() => ({ 
    status: 'pending', 
    message: 'Inventory check deferred' 
}));

// Events
breaker.on('open', () => console.log('Circuit opened'));
breaker.on('halfOpen', () => console.log('Circuit half-open'));
breaker.on('close', () => console.log('Circuit closed'));
breaker.on('fallback', () => console.log('Fallback executed'));

// Use breaker
async function reserveInventory(orderId) {
    try {
        return await breaker.fire(orderId);
    } catch (error) {
        console.error('Inventory reservation failed:', error);
        throw error;
    }
}
```

MULTIPLE CIRCUIT BREAKERS:

Different breaker for each dependency

```javascript
class ServiceClient {
    constructor() {
        this.breakers = {
            payment: new CircuitBreaker({
                failureThreshold: 5,
                timeout: 30000
            }),
            inventory: new CircuitBreaker({
                failureThreshold: 3,
                timeout: 20000
            }),
            shipping: new CircuitBreaker({
                failureThreshold: 10,
                timeout: 60000
            })
        };
    }
    
    async callPaymentService(orderId) {
        return this.breakers.payment.call(() =>
            fetch(`http://payment-service/charge/${orderId}`)
        );
    }
    
    async callInventoryService(productId) {
        return this.breakers.inventory.call(() =>
            fetch(`http://inventory-service/check/${productId}`)
        );
    }
    
    async callShippingService(orderId) {
        return this.breakers.shipping.call(() =>
            fetch(`http://shipping-service/schedule/${orderId}`)
        );
    }
    
    getHealth() {
        return {
            payment: this.breakers.payment.getState(),
            inventory: this.breakers.inventory.getState(),
            shipping: this.breakers.shipping.getState()
        };
    }
}
```

CIRCUIT BREAKER BEST PRACTICES:

✓ Use for external dependencies
✓ Configure thresholds appropriately
✓ Provide fallback behavior
✓ Monitor circuit breaker states
✓ Log when circuit opens/closes
✓ Different breakers for different services
✓ Consider bulkhead pattern (limit concurrent calls)
✓ Fail fast when circuit open
✓ Test circuit breaker behavior
```

### SAGA Pattern

```
┌────────────────────────────────────────────────────────────────┐
│                    SAGA PATTERN                                 │
└────────────────────────────────────────────────────────────────┘

SAGA = Distributed transaction pattern for microservices

PROBLEM:
Traditional transaction (ACID) doesn't work across services

Bad approach:
```sql
BEGIN TRANSACTION
    -- Order Service DB
    INSERT INTO orders ...
    -- Payment Service DB (different database!)
    INSERT INTO payments ...
    -- Inventory Service DB (different database!)
    UPDATE inventory ...
COMMIT
```
Can't span multiple databases!

SAGA SOLUTION:
Sequence of local transactions
Each service completes its transaction
If one fails, compensate previous steps

SAGA EXAMPLE: E-commerce order

Steps:
1. Create Order (Order Service)
2. Reserve Inventory (Inventory Service)
3. Charge Payment (Payment Service)
4. Confirm Order (Order Service)

If payment fails:
├─ Compensate: Release inventory reservation
└─ Compensate: Cancel order

SAGA PATTERNS:

1. CHOREOGRAPHY
   No central coordinator
   Services react to events
   
   Order Service ──OrderCreated──→ Event Bus
                                       ↓
                              Inventory Service
                                       │
                         InventoryReserved event
                                       ↓
                              Payment Service
                                       │
                          PaymentFailed event
                                       ↓
                              Inventory Service
                              (Release reservation)

2. ORCHESTRATION
   Central coordinator manages flow
   
   ┌──────────────────┐
   │ Order Saga       │
   │ Orchestrator     │
   └────────┬─────────┘
            │
            ├──→ Create Order
            ├──→ Reserve Inventory
            ├──→ Charge Payment
            └──→ Confirm Order

CHOREOGRAPHY IMPLEMENTATION:

```javascript
// Order Service
class OrderService {
    constructor(eventBus) {
        this.eventBus = eventBus;
        
        // Subscribe to events
        eventBus.subscribe('InventoryReserved', this.handleInventoryReserved.bind(this));
        eventBus.subscribe('InventoryReserveFailed', this.handleInventoryFailed.bind(this));
        eventBus.subscribe('PaymentCompleted', this.handlePaymentCompleted.bind(this));
        eventBus.subscribe('PaymentFailed', this.handlePaymentFailed.bind(this));
    }
    
    async createOrder(customerId, items) {
        // Local transaction
        const order = await orderRepo.create({
            id: generateId(),
            customerId,
            items,
            status: 'pending'
        });
        
        // Publish event
        await this.eventBus.publish('OrderCreated', {
            orderId: order.id,
            customerId,
            items
        });
        
        return order;
    }
    
    async handleInventoryReserved(event) {
        console.log('Inventory reserved, order can proceed:', event.orderId);
        await orderRepo.updateStatus(event.orderId, 'inventory_reserved');
    }
    
    async handleInventoryFailed(event) {
        console.log('Inventory reservation failed, canceling order:', event.orderId);
        await this.cancelOrder(event.orderId);
    }
    
    async handlePaymentCompleted(event) {
        console.log('Payment completed, confirming order:', event.orderId);
        await orderRepo.updateStatus(event.orderId, 'confirmed');
    }
    
    async handlePaymentFailed(event) {
        console.log('Payment failed, canceling order:', event.orderId);
        await this.cancelOrder(event.orderId);
    }
    
    async cancelOrder(orderId) {
        await orderRepo.updateStatus(orderId, 'canceled');
        await this.eventBus.publish('OrderCanceled', { orderId });
    }
}

// Inventory Service
class InventoryService {
    constructor(eventBus) {
        this.eventBus = eventBus;
        eventBus.subscribe('OrderCreated', this.handleOrderCreated.bind(this));
        eventBus.subscribe('OrderCanceled', this.handleOrderCanceled.bind(this));
        eventBus.subscribe('PaymentFailed', this.handlePaymentFailed.bind(this));
    }
    
    async handleOrderCreated(event) {
        try {
            // Reserve inventory (local transaction)
            for (const item of event.items) {
                const product = await inventoryRepo.findById(item.productId);
                
                if (product.stock < item.quantity) {
                    throw new Error(`Insufficient stock for ${item.productId}`);
                }
                
                await inventoryRepo.reserveStock(item.productId, item.quantity);
            }
            
            // Success - publish event
            await this.eventBus.publish('InventoryReserved', {
                orderId: event.orderId,
                items: event.items
            });
            
        } catch (error) {
            // Failure - publish event
            await this.eventBus.publish('InventoryReserveFailed', {
                orderId: event.orderId,
                reason: error.message
            });
        }
    }
    
    // Compensation: Release reserved inventory
    async handlePaymentFailed(event) {
        console.log('Payment failed, releasing inventory:', event.orderId);
        await this.releaseInventory(event.orderId);
    }
    
    async handleOrderCanceled(event) {
        console.log('Order canceled, releasing inventory:', event.orderId);
        await this.releaseInventory(event.orderId);
    }
    
    async releaseInventory(orderId) {
        const reservations = await inventoryRepo.findReservations(orderId);
        
        for (const reservation of reservations) {
            await inventoryRepo.releaseStock(
                reservation.productId,
                reservation.quantity
            );
        }
    }
}

// Payment Service
class PaymentService {
    constructor(eventBus) {
        this.eventBus = eventBus;
        eventBus.subscribe('InventoryReserved', this.handleInventoryReserved.bind(this));
    }
    
    async handleInventoryReserved(event) {
        try {
            // Charge payment (local transaction)
            const payment = await this.chargeCard(event.orderId, event.total);
            
            // Success
            await this.eventBus.publish('PaymentCompleted', {
                orderId: event.orderId,
                paymentId: payment.id
            });
            
        } catch (error) {
            // Failure - triggers compensation in other services
            await this.eventBus.publish('PaymentFailed', {
                orderId: event.orderId,
                reason: error.message
            });
        }
    }
    
    async chargeCard(orderId, amount) {
        // Actual payment logic
        const payment = await paymentGateway.charge({
            orderId,
            amount
        });
        
        if (!payment.success) {
            throw new Error('Payment declined');
        }
        
        return payment;
    }
}
```

ORCHESTRATION IMPLEMENTATION:

```javascript
class OrderSagaOrchestrator {
    constructor(services) {
        this.orderService = services.orderService;
        this.inventoryService = services.inventoryService;
        this.paymentService = services.paymentService;
    }
    
    async executeOrderSaga(customerId, items, paymentInfo) {
        let orderId;
        let inventoryReserved = false;
        let paymentProcessed = false;
        
        try {
            // Step 1: Create Order
            const order = await this.orderService.createOrder({
                customerId,
                items,
                status: 'pending'
            });
            orderId = order.id;
            console.log(`Step 1: Order created - ${orderId}`);
            
            // Step 2: Reserve Inventory
            await this.inventoryService.reserveStock(orderId, items);
            inventoryReserved = true;
            console.log(`Step 2: Inventory reserved - ${orderId}`);
            
            // Step 3: Process Payment
            await this.paymentService.charge(orderId, order.total, paymentInfo);
            paymentProcessed = true;
            console.log(`Step 3: Payment processed - ${orderId}`);
            
            // Step 4: Confirm Order
            await this.orderService.confirmOrder(orderId);
            console.log(`Step 4: Order confirmed - ${orderId}`);
            
            return { success: true, orderId };
            
        } catch (error) {
            console.error('Saga failed:', error.message);
            
            // Compensate in reverse order
            await this.compensate({
                orderId,
                inventoryReserved,
                paymentProcessed
            });
            
            return { success: false, error: error.message };
        }
    }
    
    async compensate(context) {
        console.log('Starting compensation...');
        
        // Compensate payment (if processed)
        if (context.paymentProcessed) {
            try {
                await this.paymentService.refund(context.orderId);
                console.log('Compensated: Payment refunded');
            } catch (error) {
                console.error('Failed to refund payment:', error);
            }
        }
        
        // Compensate inventory (if reserved)
        if (context.inventoryReserved) {
            try {
                await this.inventoryService.releaseStock(context.orderId);
                console.log('Compensated: Inventory released');
            } catch (error) {
                console.error('Failed to release inventory:', error);
            }
        }
        
        // Cancel order
        if (context.orderId) {
            try {
                await this.orderService.cancelOrder(context.orderId);
                console.log('Compensated: Order canceled');
            } catch (error) {
                console.error('Failed to cancel order:', error);
            }
        }
    }
}

// Usage
const saga = new OrderSagaOrchestrator({
    orderService: new OrderService(),
    inventoryService: new InventoryService(),
    paymentService: new PaymentService()
});

const result = await saga.executeOrderSaga(
    'customer-123',
    [
        { productId: 'prod-1', quantity: 2 },
        { productId: 'prod-2', quantity: 1 }
    ],
    { cardNumber: '****', cvv: '***' }
);

if (result.success) {
    console.log('Order completed:', result.orderId);
} else {
    console.log('Order failed:', result.error);
}
```

SAGA WITH STATE MACHINE (AWS Step Functions):

REAL IMPLEMENTATION - Lambda Functions + Terraform Deployment

**Lambda Function Implementations:**

```javascript
// lambda/createOrder/index.js
const AWS = require('aws-sdk');
const dynamodb = new AWS.DynamoDB.DocumentClient();

exports.handler = async (event) => {
    console.log('CreateOrder:', JSON.stringify(event));
    
    const orderId = `order-${Date.now()}`;
    const order = {
        orderId,
        customerId: event.customerId,
        items: event.items,
        total: event.items.reduce((sum, item) => sum + item.price * item.quantity, 0),
        status: 'created',
        createdAt: new Date().toISOString()
    };
    
    try {
        // Save to DynamoDB
        await dynamodb.put({
            TableName: process.env.ORDERS_TABLE,
            Item: order
        }).promise();
        
        console.log('Order created:', orderId);
        
        return {
            statusCode: 200,
            orderId: order.orderId,
            total: order.total,
            items: order.items
        };
    } catch (error) {
        console.error('CreateOrder failed:', error);
        throw new Error('Failed to create order');
    }
};

// lambda/reserveInventory/index.js
const AWS = require('aws-sdk');
const dynamodb = new AWS.DynamoDB.DocumentClient();

exports.handler = async (event) => {
    console.log('ReserveInventory:', JSON.stringify(event));
    
    const { orderId, items } = event.order;
    
    try {
        // Check and reserve inventory for each item
        for (const item of items) {
            const product = await dynamodb.get({
                TableName: process.env.INVENTORY_TABLE,
                Key: { productId: item.productId }
            }).promise();
            
            if (!product.Item || product.Item.stock < item.quantity) {
                throw new Error(`Insufficient stock for product ${item.productId}`);
            }
            
            // Reserve inventory (decrease stock)
            await dynamodb.update({
                TableName: process.env.INVENTORY_TABLE,
                Key: { productId: item.productId },
                UpdateExpression: 'SET stock = stock - :quantity, reserved = reserved + :quantity',
                ExpressionAttributeValues: {
                    ':quantity': item.quantity,
                    ':minStock': item.quantity
                },
                ConditionExpression: 'stock >= :minStock'
            }).promise();
        }
        
        // Record reservation
        await dynamodb.put({
            TableName: process.env.RESERVATIONS_TABLE,
            Item: {
                orderId,
                items,
                reservedAt: new Date().toISOString()
            }
        }).promise();
        
        console.log('Inventory reserved for order:', orderId);
        
        return {
            statusCode: 200,
            reserved: true,
            orderId
        };
    } catch (error) {
        console.error('ReserveInventory failed:', error);
        throw new Error(`Inventory reservation failed: ${error.message}`);
    }
};

// lambda/processPayment/index.js
const AWS = require('aws-sdk');
const dynamodb = new AWS.DynamoDB.DocumentClient();

exports.handler = async (event) => {
    console.log('ProcessPayment:', JSON.stringify(event));
    
    const { orderId, total } = event.order;
    const customerId = event.customerId;
    
    try {
        // Simulate payment processing
        // In real app, integrate with Stripe, PayPal, etc.
        const paymentId = `pay-${Date.now()}`;
        
        // Simulate payment gateway call
        const paymentSuccessful = await simulatePaymentGateway(customerId, total);
        
        if (!paymentSuccessful) {
            throw new Error('Payment declined by gateway');
        }
        
        // Record payment
        await dynamodb.put({
            TableName: process.env.PAYMENTS_TABLE,
            Item: {
                paymentId,
                orderId,
                customerId,
                amount: total,
                status: 'completed',
                processedAt: new Date().toISOString()
            }
        }).promise();
        
        console.log('Payment processed:', paymentId);
        
        return {
            statusCode: 200,
            paymentId,
            amount: total,
            status: 'completed'
        };
    } catch (error) {
        console.error('ProcessPayment failed:', error);
        throw new Error(`Payment processing failed: ${error.message}`);
    }
};

async function simulatePaymentGateway(customerId, amount) {
    // Simulate payment processing delay
    await new Promise(resolve => setTimeout(resolve, 100));
    
    // 90% success rate for demo
    return Math.random() > 0.1;
}

// lambda/confirmOrder/index.js
const AWS = require('aws-sdk');
const dynamodb = new AWS.DynamoDB.DocumentClient();
const sns = new AWS.SNS();

exports.handler = async (event) => {
    console.log('ConfirmOrder:', JSON.stringify(event));
    
    const { orderId } = event.order;
    
    try {
        // Update order status
        await dynamodb.update({
            TableName: process.env.ORDERS_TABLE,
            Key: { orderId },
            UpdateExpression: 'SET #status = :status, confirmedAt = :confirmedAt',
            ExpressionAttributeNames: {
                '#status': 'status'
            },
            ExpressionAttributeValues: {
                ':status': 'confirmed',
                ':confirmedAt': new Date().toISOString()
            }
        }).promise();
        
        // Send confirmation notification
        await sns.publish({
            TopicArn: process.env.NOTIFICATION_TOPIC_ARN,
            Message: JSON.stringify({
                type: 'OrderConfirmed',
                orderId,
                paymentId: event.payment.paymentId
            }),
            Subject: 'Order Confirmed'
        }).promise();
        
        console.log('Order confirmed:', orderId);
        
        return {
            statusCode: 200,
            orderId,
            status: 'confirmed',
            message: 'Order successfully confirmed'
        };
    } catch (error) {
        console.error('ConfirmOrder failed:', error);
        throw new Error('Failed to confirm order');
    }
};

// lambda/releaseInventory/index.js (Compensation)
const AWS = require('aws-sdk');
const dynamodb = new AWS.DynamoDB.DocumentClient();

exports.handler = async (event) => {
    console.log('ReleaseInventory (compensation):', JSON.stringify(event));
    
    const { orderId } = event.order;
    
    try {
        // Get reservation
        const reservation = await dynamodb.get({
            TableName: process.env.RESERVATIONS_TABLE,
            Key: { orderId }
        }).promise();
        
        if (!reservation.Item) {
            console.log('No reservation found for order:', orderId);
            return { statusCode: 200, message: 'No reservation to release' };
        }
        
        // Release inventory for each item
        for (const item of reservation.Item.items) {
            await dynamodb.update({
                TableName: process.env.INVENTORY_TABLE,
                Key: { productId: item.productId },
                UpdateExpression: 'SET stock = stock + :quantity, reserved = reserved - :quantity',
                ExpressionAttributeValues: {
                    ':quantity': item.quantity
                }
            }).promise();
        }
        
        // Delete reservation record
        await dynamodb.delete({
            TableName: process.env.RESERVATIONS_TABLE,
            Key: { orderId }
        }).promise();
        
        console.log('Inventory released for order:', orderId);
        
        return {
            statusCode: 200,
            orderId,
            message: 'Inventory released'
        };
    } catch (error) {
        console.error('ReleaseInventory failed:', error);
        // Don't throw - best effort compensation
        return {
            statusCode: 500,
            error: error.message
        };
    }
};

// lambda/cancelOrder/index.js (Compensation)
const AWS = require('aws-sdk');
const dynamodb = new AWS.DynamoDB.DocumentClient();
const sns = new AWS.SNS();

exports.handler = async (event) => {
    console.log('CancelOrder (compensation):', JSON.stringify(event));
    
    const { orderId } = event.order;
    
    try {
        // Update order status to canceled
        await dynamodb.update({
            TableName: process.env.ORDERS_TABLE,
            Key: { orderId },
            UpdateExpression: 'SET #status = :status, canceledAt = :canceledAt, cancelReason = :reason',
            ExpressionAttributeNames: {
                '#status': 'status'
            },
            ExpressionAttributeValues: {
                ':status': 'canceled',
                ':canceledAt': new Date().toISOString(),
                ':reason': event.error?.Error || 'Order processing failed'
            }
        }).promise();
        
        // Send cancellation notification
        await sns.publish({
            TopicArn: process.env.NOTIFICATION_TOPIC_ARN,
            Message: JSON.stringify({
                type: 'OrderCanceled',
                orderId,
                reason: event.error?.Error
            }),
            Subject: 'Order Canceled'
        }).promise();
        
        console.log('Order canceled:', orderId);
        
        return {
            statusCode: 200,
            orderId,
            status: 'canceled'
        };
    } catch (error) {
        console.error('CancelOrder failed:', error);
        return {
            statusCode: 500,
            error: error.message
        };
    }
};
```

**Infrastructure Setup (Terraform):**

```hcl
# terraform/saga-step-functions.tf

# DynamoDB Tables
resource "aws_dynamodb_table" "orders" {
  name           = "orders"
  billing_mode   = "PAY_PER_REQUEST"
  hash_key       = "orderId"

  attribute {
    name = "orderId"
    type = "S"
  }

  tags = {
    Name = "Orders Table"
  }
}

resource "aws_dynamodb_table" "inventory" {
  name           = "inventory"
  billing_mode   = "PAY_PER_REQUEST"
  hash_key       = "productId"

  attribute {
    name = "productId"
    type = "S"
  }
}

resource "aws_dynamodb_table" "payments" {
  name           = "payments"
  billing_mode   = "PAY_PER_REQUEST"
  hash_key       = "paymentId"

  attribute {
    name = "paymentId"
    type = "S"
  }
}

resource "aws_dynamodb_table" "reservations" {
  name           = "reservations"
  billing_mode   = "PAY_PER_REQUEST"
  hash_key       = "orderId"

  attribute {
    name = "orderId"
    type = "S"
  }
}

# SNS Topic for notifications
resource "aws_sns_topic" "order_notifications" {
  name = "order-notifications"
}

# IAM Role for Lambda functions
resource "aws_iam_role" "lambda_role" {
  name = "saga-lambda-execution-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "lambda.amazonaws.com"
      }
    }]
  })
}

resource "aws_iam_role_policy" "lambda_policy" {
  name = "saga-lambda-policy"
  role = aws_iam_role.lambda_role.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "dynamodb:GetItem",
          "dynamodb:PutItem",
          "dynamodb:UpdateItem",
          "dynamodb:DeleteItem",
          "dynamodb:Query"
        ]
        Resource = [
          aws_dynamodb_table.orders.arn,
          aws_dynamodb_table.inventory.arn,
          aws_dynamodb_table.payments.arn,
          aws_dynamodb_table.reservations.arn
        ]
      },
      {
        Effect = "Allow"
        Action = [
          "sns:Publish"
        ]
        Resource = aws_sns_topic.order_notifications.arn
      },
      {
        Effect = "Allow"
        Action = [
          "logs:CreateLogGroup",
          "logs:CreateLogStream",
          "logs:PutLogEvents"
        ]
        Resource = "arn:aws:logs:*:*:*"
      }
    ]
  })
}

# Lambda Functions
resource "aws_lambda_function" "create_order" {
  filename      = "lambda/createOrder.zip"
  function_name = "CreateOrder"
  role          = aws_iam_role.lambda_role.arn
  handler       = "index.handler"
  runtime       = "nodejs18.x"
  timeout       = 30

  environment {
    variables = {
      ORDERS_TABLE = aws_dynamodb_table.orders.name
    }
  }
}

resource "aws_lambda_function" "reserve_inventory" {
  filename      = "lambda/reserveInventory.zip"
  function_name = "ReserveInventory"
  role          = aws_iam_role.lambda_role.arn
  handler       = "index.handler"
  runtime       = "nodejs18.x"
  timeout       = 30

  environment {
    variables = {
      INVENTORY_TABLE    = aws_dynamodb_table.inventory.name
      RESERVATIONS_TABLE = aws_dynamodb_table.reservations.name
    }
  }
}

resource "aws_lambda_function" "process_payment" {
  filename      = "lambda/processPayment.zip"
  function_name = "ProcessPayment"
  role          = aws_iam_role.lambda_role.arn
  handler       = "index.handler"
  runtime       = "nodejs18.x"
  timeout       = 30

  environment {
    variables = {
      PAYMENTS_TABLE = aws_dynamodb_table.payments.name
    }
  }
}

resource "aws_lambda_function" "confirm_order" {
  filename      = "lambda/confirmOrder.zip"
  function_name = "ConfirmOrder"
  role          = aws_iam_role.lambda_role.arn
  handler       = "index.handler"
  runtime       = "nodejs18.x"
  timeout       = 30

  environment {
    variables = {
      ORDERS_TABLE           = aws_dynamodb_table.orders.name
      NOTIFICATION_TOPIC_ARN = aws_sns_topic.order_notifications.arn
    }
  }
}

resource "aws_lambda_function" "release_inventory" {
  filename      = "lambda/releaseInventory.zip"
  function_name = "ReleaseInventory"
  role          = aws_iam_role.lambda_role.arn
  handler       = "index.handler"
  runtime       = "nodejs18.x"
  timeout       = 30

  environment {
    variables = {
      INVENTORY_TABLE    = aws_dynamodb_table.inventory.name
      RESERVATIONS_TABLE = aws_dynamodb_table.reservations.name
    }
  }
}

resource "aws_lambda_function" "cancel_order" {
  filename      = "lambda/cancelOrder.zip"
  function_name = "CancelOrder"
  role          = aws_iam_role.lambda_role.arn
  handler       = "index.handler"
  runtime       = "nodejs18.x"
  timeout       = 30

  environment {
    variables = {
      ORDERS_TABLE           = aws_dynamodb_table.orders.name
      NOTIFICATION_TOPIC_ARN = aws_sns_topic.order_notifications.arn
    }
  }
}

# IAM Role for Step Functions
resource "aws_iam_role" "step_functions_role" {
  name = "saga-step-functions-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "states.amazonaws.com"
      }
    }]
  })
}

resource "aws_iam_role_policy" "step_functions_policy" {
  name = "saga-step-functions-policy"
  role = aws_iam_role.step_functions_role.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Action = [
        "lambda:InvokeFunction"
      ]
      Resource = [
        aws_lambda_function.create_order.arn,
        aws_lambda_function.reserve_inventory.arn,
        aws_lambda_function.process_payment.arn,
        aws_lambda_function.confirm_order.arn,
        aws_lambda_function.release_inventory.arn,
        aws_lambda_function.cancel_order.arn
      ]
    }]
  })
}

# Step Functions State Machine
resource "aws_sfn_state_machine" "order_saga" {
  name     = "OrderProcessingSaga"
  role_arn = aws_iam_role.step_functions_role.arn

  definition = jsonencode({
    Comment = "Order Processing Saga with Compensation"
    StartAt = "CreateOrder"
    States = {
      CreateOrder = {
        Type     = "Task"
        Resource = aws_lambda_function.create_order.arn
        ResultPath = "$.order"
        Next     = "ReserveInventory"
        Catch = [{
          ErrorEquals = ["States.ALL"]
          Next        = "OrderFailed"
        }]
      }
      
      ReserveInventory = {
        Type     = "Task"
        Resource = aws_lambda_function.reserve_inventory.arn
        ResultPath = "$.inventory"
        Next     = "ProcessPayment"
        Catch = [{
          ErrorEquals = ["States.ALL"]
          ResultPath  = "$.error"
          Next        = "CancelOrder"
        }]
      }
      
      ProcessPayment = {
        Type     = "Task"
        Resource = aws_lambda_function.process_payment.arn
        ResultPath = "$.payment"
        Next     = "ConfirmOrder"
        Catch = [{
          ErrorEquals = ["States.ALL"]
          ResultPath  = "$.error"
          Next        = "ReleaseInventory"
        }]
      }
      
      ConfirmOrder = {
        Type     = "Task"
        Resource = aws_lambda_function.confirm_order.arn
        End      = true
      }
      
      ReleaseInventory = {
        Type     = "Task"
        Resource = aws_lambda_function.release_inventory.arn
        ResultPath = "$.compensation.inventory"
        Next     = "CancelOrder"
      }
      
      CancelOrder = {
        Type     = "Task"
        Resource = aws_lambda_function.cancel_order.arn
        ResultPath = "$.compensation.order"
        Next     = "OrderFailed"
      }
      
      OrderFailed = {
        Type  = "Fail"
        Error = "OrderProcessingFailed"
        Cause = "Order processing failed and was compensated"
      }
    }
  })

  logging_configuration {
    level                  = "ALL"
    include_execution_data = true
    log_destination        = "${aws_cloudwatch_log_group.step_functions_logs.arn}:*"
  }
}

resource "aws_cloudwatch_log_group" "step_functions_logs" {
  name              = "/aws/stepfunctions/order-saga"
  retention_in_days = 7
}

# Outputs
output "state_machine_arn" {
  value = aws_sfn_state_machine.order_saga.arn
}

output "orders_table" {
  value = aws_dynamodb_table.orders.name
}
```

**Deployment & Execution:**

```bash
# 1. Package Lambda functions
cd lambda/createOrder && zip -r ../createOrder.zip . && cd ../..
cd lambda/reserveInventory && zip -r ../reserveInventory.zip . && cd ../..
cd lambda/processPayment && zip -r ../processPayment.zip . && cd ../..
cd lambda/confirmOrder && zip -r ../confirmOrder.zip . && cd ../..
cd lambda/releaseInventory && zip -r ../releaseInventory.zip . && cd ../..
cd lambda/cancelOrder && zip -r ../cancelOrder.zip . && cd ../..

# 2. Deploy infrastructure
cd terraform
terraform init
terraform plan
terraform apply -auto-approve

# 3. Seed test data (inventory)
aws dynamodb put-item \
  --table-name inventory \
  --item '{
    "productId": {"S": "prod-1"},
    "name": {"S": "Laptop"},
    "stock": {"N": "50"},
    "reserved": {"N": "0"},
    "price": {"N": "999.99"}
  }'

aws dynamodb put-item \
  --table-name inventory \
  --item '{
    "productId": {"S": "prod-2"},
    "name": {"S": "Mouse"},
    "stock": {"N": "100"},
    "reserved": {"N": "0"},
    "price": {"N": "29.99"}
  }'

# 4. Start execution
STATE_MACHINE_ARN=$(terraform output -raw state_machine_arn)

aws stepfunctions start-execution \
  --state-machine-arn $STATE_MACHINE_ARN \
  --name "order-execution-$(date +%s)" \
  --input '{
    "customerId": "customer-123",
    "items": [
      {
        "productId": "prod-1",
        "quantity": 1,
        "price": 999.99
      },
      {
        "productId": "prod-2",
        "quantity": 2,
        "price": 29.99
      }
    ]
  }'

# 5. List executions
aws stepfunctions list-executions \
  --state-machine-arn $STATE_MACHINE_ARN \
  --max-results 10

# 6. Get execution details
EXECUTION_ARN="<execution-arn-from-above>"
aws stepfunctions describe-execution \
  --execution-arn $EXECUTION_ARN

# 7. Get execution history (see each step)
aws stepfunctions get-execution-history \
  --execution-arn $EXECUTION_ARN \
  --max-results 50

# 8. View logs
aws logs tail /aws/stepfunctions/order-saga --follow

# 9. Check results in DynamoDB
aws dynamodb get-item \
  --table-name orders \
  --key '{"orderId": {"S": "order-1704326400000"}}'

# 10. Test failure scenario (insufficient stock)
aws stepfunctions start-execution \
  --state-machine-arn $STATE_MACHINE_ARN \
  --name "order-failure-$(date +%s)" \
  --input '{
    "customerId": "customer-456",
    "items": [
      {
        "productId": "prod-1",
        "quantity": 1000,
        "price": 999.99
      }
    ]
  }'
# This should fail at ReserveInventory and trigger compensation

# 11. Cleanup
terraform destroy -auto-approve
```

**Testing Script (test-saga.js):**

```javascript
// test-saga.js - Run saga and monitor results
const AWS = require('aws-sdk');
const stepfunctions = new AWS.StepFunctions();
const dynamodb = new AWS.DynamoDB.DocumentClient();

const STATE_MACHINE_ARN = process.env.STATE_MACHINE_ARN;

async function runSaga(testCase) {
    console.log(`\n=== Running ${testCase.name} ===`);
    
    const executionName = `test-${testCase.name}-${Date.now()}`;
    
    // Start execution
    const execution = await stepfunctions.startExecution({
        stateMachineArn: STATE_MACHINE_ARN,
        name: executionName,
        input: JSON.stringify(testCase.input)
    }).promise();
    
    console.log('Execution started:', execution.executionArn);
    
    // Poll for completion
    let status;
    do {
        await new Promise(resolve => setTimeout(resolve, 2000));
        
        const result = await stepfunctions.describeExecution({
            executionArn: execution.executionArn
        }).promise();
        
        status = result.status;
        console.log('Status:', status);
        
    } while (status === 'RUNNING');
    
    // Get final result
    const finalResult = await stepfunctions.describeExecution({
        executionArn: execution.executionArn
    }).promise();
    
    console.log('\nFinal Status:', finalResult.status);
    if (finalResult.output) {
        console.log('Output:', JSON.parse(finalResult.output));
    }
    
    return finalResult;
}

async function main() {
    // Test Case 1: Successful order
    await runSaga({
        name: 'success',
        input: {
            customerId: 'customer-123',
            items: [
                { productId: 'prod-1', quantity: 1, price: 999.99 },
                { productId: 'prod-2', quantity: 2, price: 29.99 }
            ]
        }
    });
    
    // Test Case 2: Insufficient inventory (should compensate)
    await runSaga({
        name: 'inventory-failure',
        input: {
            customerId: 'customer-456',
            items: [
                { productId: 'prod-1', quantity: 10000, price: 999.99 }
            ]
        }
    });
    
    console.log('\n=== All tests completed ===');
}

main().catch(console.error);
```

Run tests:
```bash
export STATE_MACHINE_ARN=$(terraform output -raw state_machine_arn)
node test-saga.js
```

CHOREOGRAPHY vs ORCHESTRATION:

CHOREOGRAPHY:
Pros:
✓ Loose coupling
✓ No single point of failure
✓ Services independent

Cons:
✗ Hard to understand flow
✗ Difficult to track progress
✗ Cyclic dependencies possible

Use when:
✓ Simple workflow
✓ Few services
✓ High autonomy needed

ORCHESTRATION:
Pros:
✓ Clear workflow
✓ Easy to track
✓ Centralized logic

Cons:
✗ Orchestrator is bottleneck
✗ Tight coupling to orchestrator
✗ Single point of failure

Use when:
✓ Complex workflow
✓ Need transaction-like guarantees
✓ Many services
✓ Need visibility

SAGA BEST PRACTICES:

✓ Design idempotent operations (can be retried safely)
✓ Design compensating transactions carefully
✓ Store saga state for recovery
✓ Use unique IDs for deduplication
✓ Log all saga steps
✓ Monitor saga completion rates
✓ Handle partial failures gracefully
✓ Consider eventual consistency
✓ Timeout long-running sagas
✓ Alert on compensation failures
```

### CQRS (Command Query Responsibility Segregation)

```
┌────────────────────────────────────────────────────────────────┐
│                          CQRS                                   │
└────────────────────────────────────────────────────────────────┘

CQRS = Separate models for reading and writing data

Traditional approach:
┌──────────────┐
│   Service    │
│              │
│  Single      │
│  Model       │
│              │
└──────┬───────┘
       ↓
  ┌─────────┐
  │Database │
  └─────────┘

Same model for:
├─ CREATE/UPDATE (writes)
└─ READ (queries)

Problems:
✗ Writes and reads have different needs
✗ Complex queries slow down writes
✗ Hard to optimize for both

CQRS APPROACH:

Separate models:

WRITE MODEL (Commands):
┌──────────────┐
│Command Model │
│              │
│ CreateOrder  │
│ UpdateOrder  │
│              │
└──────┬───────┘
       ↓
  ┌─────────┐
  │Write DB │
  │(Optimized│
  │for writes│
  └─────────┘

READ MODEL (Queries):
┌──────────────┐
│ Query Model  │
│              │
│GetOrderList  │
│GetOrderStats │
│              │
└──────┬───────┘
       ↓
  ┌─────────┐
  │ Read DB  │
  │(Optimized│
  │for reads)│
  └─────────┘

SYNCHRONIZATION:

Write → Event → Update Read Model

┌──────────┐      Event       ┌──────────┐
│  Write   │──────────────→   │   Read   │
│  Model   │  OrderCreated    │  Model   │
└──────────┘                  └──────────┘

WHY CQRS?

1. OPTIMIZED READS AND WRITES
   Write DB: Normalized, consistent
   Read DB: Denormalized, fast queries

2. SCALABILITY
   Scale read and write databases independently
   More reads? Add read replicas
   More writes? Optimize write DB

3. FLEXIBILITY
   Use different database types
   Write: PostgreSQL (ACID)
   Read: Elasticsearch (search), Redis (cache)

4. COMPLEX QUERIES
   Pre-compute complex views in read model
   No expensive joins at query time

5. SECURITY
   Separate permissions for reads and writes

SIMPLE CQRS EXAMPLE:

```javascript
// Write Model (Commands)
class OrderCommandService {
    constructor(writeDB, eventBus) {
        this.writeDB = writeDB;
        this.eventBus = eventBus;
    }
    
    async createOrder(command) {
        // Validate command
        if (!command.customerId || !command.items) {
            throw new Error('Invalid order command');
        }
        
        // Write to write database (normalized)
        const order = {
            id: generateId(),
            customerId: command.customerId,
            status: 'pending',
            createdAt: new Date()
        };
        
        await this.writeDB.query(
            'INSERT INTO orders (id, customer_id, status, created_at) VALUES ($1, $2, $3, $4)',
            [order.id, order.customerId, order.status, order.createdAt]
        );
        
        // Insert order items
        for (const item of command.items) {
            await this.writeDB.query(
                'INSERT INTO order_items (order_id, product_id, quantity, price) VALUES ($1, $2, $3, $4)',
                [order.id, item.productId, item.quantity, item.price]
            );
        }
        
        // Publish event for read model
        await this.eventBus.publish('OrderCreated', {
            orderId: order.id,
            customerId: order.customerId,
            items: command.items,
            total: command.items.reduce((sum, item) => sum + (item.quantity * item.price), 0),
            createdAt: order.createdAt
        });
        
        return order;
    }
    
    async updateOrderStatus(orderId, status) {
        await this.writeDB.query(
            'UPDATE orders SET status = $1 WHERE id = $2',
            [status, orderId]
        );
        
        await this.eventBus.publish('OrderStatusUpdated', {
            orderId,
            status,
            updatedAt: new Date()
        });
    }
}

// Read Model (Queries)
class OrderQueryService {
    constructor(readDB, eventBus) {
        this.readDB = readDB;
        
        // Subscribe to events to update read model
        eventBus.subscribe('OrderCreated', this.handleOrderCreated.bind(this));
        eventBus.subscribe('OrderStatusUpdated', this.handleOrderStatusUpdated.bind(this));
    }
    
    // Update read model when order created
    async handleOrderCreated(event) {
        // Store denormalized view (optimized for reading)
        await this.readDB.query(`
            INSERT INTO order_view 
            (order_id, customer_id, items, total, status, created_at)
            VALUES ($1, $2, $3, $4, $5, $6)
        `, [
            event.orderId,
            event.customerId,
            JSON.stringify(event.items), // Denormalized
            event.total,
            'pending',
            event.createdAt
        ]);
    }
    
    async handleOrderStatusUpdated(event) {
        await this.readDB.query(
            'UPDATE order_view SET status = $1 WHERE order_id = $2',
            [event.status, event.orderId]
        );
    }
    
    // Query methods (read-only)
    async getOrderById(orderId) {
        const result = await this.readDB.query(
            'SELECT * FROM order_view WHERE order_id = $1',
            [orderId]
        );
        return result.rows[0];
    }
    
    async getOrdersByCustomer(customerId) {
        const result = await this.readDB.query(
            'SELECT * FROM order_view WHERE customer_id = $1 ORDER BY created_at DESC',
            [customerId]
        );
        return result.rows;
    }
    
    async getOrderStats() {
        const result = await this.readDB.query(`
            SELECT 
                status,
                COUNT(*) as count,
                SUM(total) as total_amount
            FROM order_view
            GROUP BY status
        `);
        return result.rows;
    }
}

// API Layer
const express = require('express');
const app = express();

const commandService = new OrderCommandService(writeDB, eventBus);
const queryService = new OrderQueryService(readDB, eventBus);

// Commands (POST, PUT, DELETE)
app.post('/orders', async (req, res) => {
    const order = await commandService.createOrder(req.body);
    res.status(201).json(order);
});

app.put('/orders/:id/status', async (req, res) => {
    await commandService.updateOrderStatus(req.params.id, req.body.status);
    res.json({ success: true });
});

// Queries (GET)
app.get('/orders/:id', async (req, res) => {
    const order = await queryService.getOrderById(req.params.id);
    res.json(order);
});

app.get('/customers/:id/orders', async (req, res) => {
    const orders = await queryService.getOrdersByCustomer(req.params.id);
    res.json(orders);
});

app.get('/orders/stats', async (req, res) => {
    const stats = await queryService.getOrderStats();
    res.json(stats);
});
```

ADVANCED CQRS WITH DIFFERENT DATABASES:

```javascript
// Write Model: PostgreSQL (relational, ACID)
class OrderCommandService {
    constructor(postgresDB, eventBus) {
        this.db = postgresDB;
        this.eventBus = eventBus;
    }
    
    async createOrder(command) {
        const client = await this.db.getClient();
        
        try {
            await client.query('BEGIN');
            
            // Normalized tables
            const order = await client.query(
                'INSERT INTO orders (customer_id, status) VALUES ($1, $2) RETURNING *',
                [command.customerId, 'pending']
            );
            
            for (const item of command.items) {
                await client.query(
                    'INSERT INTO order_items (order_id, product_id, quantity, price) VALUES ($1, $2, $3, $4)',
                    [order.rows[0].id, item.productId, item.quantity, item.price]
                );
            }
            
            await client.query('COMMIT');
            
            // Publish event
            await this.eventBus.publish('OrderCreated', {
                orderId: order.rows[0].id,
                customerId: command.customerId,
                items: command.items
            });
            
            return order.rows[0];
            
        } catch (error) {
            await client.query('ROLLBACK');
            throw error;
        } finally {
            client.release();
        }
    }
}

// Read Model: MongoDB (denormalized, fast queries)
class OrderQueryService {
    constructor(mongodb, eventBus) {
        this.db = mongodb;
        this.collection = this.db.collection('order_views');
        
        eventBus.subscribe('OrderCreated', this.handleOrderCreated.bind(this));
    }
    
    async handleOrderCreated(event) {
        // Denormalized document with all data
        await this.collection.insertOne({
            _id: event.orderId,
            customerId: event.customerId,
            items: event.items,
            total: event.items.reduce((sum, item) => sum + (item.quantity * item.price), 0),
            status: 'pending',
            createdAt: new Date(),
            // Pre-computed fields for fast queries
            itemCount: event.items.length,
            productIds: event.items.map(i => i.productId)
        });
    }
    
    async getOrderById(orderId) {
        return this.collection.findOne({ _id: orderId });
    }
    
    async getOrdersByCustomer(customerId) {
        return this.collection
            .find({ customerId })
            .sort({ createdAt: -1 })
            .toArray();
    }
    
    // Complex query - fast because data is denormalized
    async searchOrders(query) {
        return this.collection
            .find({
                $or: [
                    { productIds: query.productId },
                    { status: query.status },
                    { total: { $gte: query.minTotal } }
                ]
            })
            .toArray();
    }
}

// Read Model: Elasticsearch (full-text search)
class OrderSearchService {
    constructor(elasticsearch, eventBus) {
        this.client = elasticsearch;
        eventBus.subscribe('OrderCreated', this.indexOrder.bind(this));
    }
    
    async indexOrder(event) {
        await this.client.index({
            index: 'orders',
            id: event.orderId,
            body: {
                orderId: event.orderId,
                customerId: event.customerId,
                items: event.items,
                status: 'pending',
                createdAt: new Date(),
                // Full text fields
                customerEmail: event.customerEmail,
                itemNames: event.items.map(i => i.name)
            }
        });
    }
    
    async searchOrders(searchText) {
        const result = await this.client.search({
            index: 'orders',
            body: {
                query: {
                    multi_match: {
                        query: searchText,
                        fields: ['customerEmail', 'itemNames']
                    }
                }
            }
        });
        
        return result.hits.hits.map(hit => hit._source);
    }
}

// Read Model: Redis (cached aggregations)
class OrderStatsService {
    constructor(redis, eventBus) {
        this.redis = redis;
        eventBus.subscribe('OrderCreated', this.updateStats.bind(this));
        eventBus.subscribe('OrderStatusUpdated', this.updateStats.bind(this));
    }
    
    async updateStats(event) {
        // Increment counters
        await this.redis.hincrby('order_stats', 'total_orders', 1);
        await this.redis.hincrby('order_stats', `status_${event.status}`, 1);
        
        if (event.total) {
            await this.redis.hincrbyfloat('order_stats', 'total_revenue', event.total);
        }
    }
    
    async getStats() {
        const stats = await this.redis.hgetall('order_stats');
        return {
            totalOrders: parseInt(stats.total_orders) || 0,
            totalRevenue: parseFloat(stats.total_revenue) || 0,
            statusBreakdown: {
                pending: parseInt(stats.status_pending) || 0,
                confirmed: parseInt(stats.status_confirmed) || 0,
                shipped: parseInt(stats.status_shipped) || 0
            }
        };
    }
}
```

EVENTUAL CONSISTENCY:

CQRS uses eventual consistency

Write → Event → Read Model (takes time)

```javascript
// Client creates order
const order = await commandService.createOrder({
    customerId: '123',
    items: [...]
});

// Immediately query - might not be there yet!
const queryResult = await queryService.getOrderById(order.id);
// queryResult might be null if read model not updated yet

// Solution 1: Return write model result
return order; // From write operation

// Solution 2: Poll until available
async function getOrderWithRetry(orderId, maxRetries = 5) {
    for (let i = 0; i < maxRetries; i++) {
        const order = await queryService.getOrderById(orderId);
        if (order) return order;
        
        await sleep(100 * Math.pow(2, i)); // Exponential backoff
    }
    throw new Error('Order not found in read model');
}

// Solution 3: Use version numbers
// Write model: version 1
// Read model: version 0 (old), version 1 (updated)
```

CQRS BENEFITS:

✓ Optimized for different access patterns
✓ Scale reads and writes independently
✓ Flexible database choices
✓ Better performance (no complex joins)
✓ Audit trail (events)
✓ Multiple read models for different purposes

CQRS CHALLENGES:

✗ Increased complexity
✗ Eventual consistency
✗ More infrastructure (multiple databases)
✗ Synchronization overhead
✗ Must handle duplicate events

WHEN TO USE CQRS:

Use CQRS when:
✓ Different read/write patterns
✓ Complex queries
✓ High read-to-write ratio
✓ Need multiple views of same data
✓ Different scaling requirements

Don't use CQRS when:
✗ Simple CRUD application
✗ Tight consistency requirements
✗ Small scale
✗ Limited team experience

CQRS BEST PRACTICES:

✓ Start simple, add complexity as needed
✓ Use events for synchronization
✓ Handle idempotency (duplicate events)
✓ Monitor synchronization lag
✓ Provide clear consistency guarantees to clients
✓ Version your read models
✓ Consider using Event Sourcing with CQRS
```

### Event Sourcing

```
┌────────────────────────────────────────────────────────────────┐
│                    EVENT SOURCING                               │
└────────────────────────────────────────────────────────────────┘

EVENT SOURCING = Store events, not current state

Traditional approach:
Store current state only

Order table:
┌────┬───────┬────────┬───────┐
│ ID │Status │ Total  │ Date  │
├────┼───────┼────────┼───────┤
│ 1  │shipped│ $100   │Jan 10 │
└────┴───────┴────────┴───────┘

Problems:
✗ Lost history (how did we get here?)
✗ Can't audit changes
✗ Can't replay for debugging
✗ Can't project to different views

EVENT SOURCING APPROACH:

Store all events (state changes)

Event Store:
┌────┬──────────────────┬─────────────────────┐
│ ID │ Event Type       │ Data                │
├────┼──────────────────┼─────────────────────┤
│ 1  │OrderCreated      │{orderId:1,total:100}│
│ 2  │OrderPaid         │{orderId:1}          │
│ 3  │OrderShipped      │{orderId:1}          │
└────┴──────────────────┴─────────────────────┘

Current state = Replay all events

WHY EVENT SOURCING?

1. COMPLETE AUDIT TRAIL
   See all changes that ever happened
   Who, what, when, why

2. TIME TRAVEL
   Recreate state at any point in time
   "What was order status on Jan 5?"

3. DEBUGGING
   Replay events to reproduce bugs

4. MULTIPLE PROJECTIONS
   Build different views from same events
   
   Events → Projection 1: Order summary
         → Projection 2: Revenue report
         → Projection 3: Customer analytics

5. EVENT REPLAY
   Add new feature? Replay all events to populate it

6. COMPLIANCE
   Financial/medical apps need audit trails

REAL-WORLD ANALOGY:

Traditional: Bank Account Balance
├─ Current balance: $1,000
└─ Don't know how we got here

Event Sourcing: Bank Statement
├─ Jan 1: Deposit $500
├─ Jan 5: Withdrawal $100
├─ Jan 10: Deposit $600
└─ Current balance: $1,000 (calculated from events)

Benefits:
├─ Can see all transactions
├─ Can dispute transactions
├─ Can calculate balance at any date
└─ Regulatory compliance

BASIC EVENT SOURCING:

```javascript
// Event Store
class EventStore {
    constructor(db) {
        this.db = db;
    }
    
    async appendEvent(aggregateId, eventType, eventData) {
        const event = {
            aggregateId,
            eventType,
            eventData,
            timestamp: new Date(),
            version: await this.getNextVersion(aggregateId)
        };
        
        await this.db.query(`
            INSERT INTO events (aggregate_id, event_type, event_data, timestamp, version)
            VALUES ($1, $2, $3, $4, $5)
        `, [
            event.aggregateId,
            event.eventType,
            JSON.stringify(event.eventData),
            event.timestamp,
            event.version
        ]);
        
        return event;
    }
    
    async getEvents(aggregateId) {
        const result = await this.db.query(`
            SELECT * FROM events
            WHERE aggregate_id = $1
            ORDER BY version ASC
        `, [aggregateId]);
        
        return result.rows.map(row => ({
            ...row,
            eventData: JSON.parse(row.event_data)
        }));
    }
    
    async getNextVersion(aggregateId) {
        const result = await this.db.query(`
            SELECT COALESCE(MAX(version), 0) + 1 as next_version
            FROM events
            WHERE aggregate_id = $1
        `, [aggregateId]);
        
        return result.rows[0].next_version;
    }
}

// Aggregate (reconstructed from events)
class Order {
    constructor(id) {
        this.id = id;
        this.items = [];
        this.status = 'new';
        this.total = 0;
        this.version = 0;
    }
    
    // Apply event to change state
    apply(event) {
        switch (event.eventType) {
            case 'OrderCreated':
                this.items = event.eventData.items;
                this.total = event.eventData.total;
                this.status = 'pending';
                break;
                
            case 'OrderPaid':
                this.status = 'paid';
                break;
                
            case 'OrderShipped':
                this.status = 'shipped';
                this.shippedAt = event.eventData.shippedAt;
                break;
                
            case 'OrderCanceled':
                this.status = 'canceled';
                break;
        }
        
        this.version = event.version;
    }
    
    // Reconstruct aggregate from events
    static async load(orderId, eventStore) {
        const events = await eventStore.getEvents(orderId);
        const order = new Order(orderId);
        
        for (const event of events) {
            order.apply(event);
        }
        
        return order;
    }
}

// Command Handler
class OrderCommandHandler {
    constructor(eventStore) {
        this.eventStore = eventStore;
    }
    
    async createOrder(orderId, customerId, items) {
        // Create event
        await this.eventStore.appendEvent(orderId, 'OrderCreated', {
            customerId,
            items,
            total: items.reduce((sum, item) => sum + (item.quantity * item.price), 0),
            createdAt: new Date()
        });
    }
    
    async payOrder(orderId) {
        // Load current state
        const order = await Order.load(orderId, this.eventStore);
        
        // Business logic validation
        if (order.status !== 'pending') {
            throw new Error(`Cannot pay order in status: ${order.status}`);
        }
        
        // Append event
        await this.eventStore.appendEvent(orderId, 'OrderPaid', {
            paidAt: new Date()
        });
    }
    
    async shipOrder(orderId) {
        const order = await Order.load(orderId, this.eventStore);
        
        if (order.status !== 'paid') {
            throw new Error(`Cannot ship order in status: ${order.status}`);
        }
        
        await this.eventStore.appendEvent(orderId, 'OrderShipped', {
            shippedAt: new Date()
        });
    }
    
    async cancelOrder(orderId) {
        const order = await Order.load(orderId, this.eventStore);
        
        if (order.status === 'shipped') {
            throw new Error('Cannot cancel shipped order');
        }
        
        await this.eventStore.appendEvent(orderId, 'OrderCanceled', {
            canceledAt: new Date()
        });
    }
}

// Query - Reconstruct state
class OrderQueryHandler {
    constructor(eventStore) {
        this.eventStore = eventStore;
    }
    
    async getOrder(orderId) {
        return Order.load(orderId, this.eventStore);
    }
    
    async getOrderHistory(orderId) {
        const events = await this.eventStore.getEvents(orderId);
        return events.map(e => ({
            type: e.eventType,
            data: e.eventData,
            timestamp: e.timestamp
        }));
    }
    
    // Time travel - state at specific time
    async getOrderAtTime(orderId, timestamp) {
        const events = await this.eventStore.getEvents(orderId);
        const order = new Order(orderId);
        
        for (const event of events) {
            if (event.timestamp > timestamp) break;
            order.apply(event);
        }
        
        return order;
    }
}

// Usage
const eventStore = new EventStore(db);
const commandHandler = new OrderCommandHandler(eventStore);
const queryHandler = new OrderQueryHandler(eventStore);

// Create order
await commandHandler.createOrder('order-1', 'customer-123', [
    { productId: 'prod-1', quantity: 2, price: 25 },
    { productId: 'prod-2', quantity: 1, price: 50 }
]);

// Pay order
await commandHandler.payOrder('order-1');

// Ship order
await commandHandler.shipOrder('order-1');

// Query current state
const order = await queryHandler.getOrder('order-1');
console.log(order.status); // 'shipped'

// Query history
const history = await queryHandler.getOrderHistory('order-1');
// [
//   { type: 'OrderCreated', data: {...}, timestamp: ... },
//   { type: 'OrderPaid', data: {...}, timestamp: ... },
//   { type: 'OrderShipped', data: {...}, timestamp: ... }
// ]

// Time travel
const orderYesterday = await queryHandler.getOrderAtTime(
    'order-1',
    new Date('2026-01-02')
);
console.log(orderYesterday.status); // State as it was yesterday
```

SNAPSHOTS (Performance Optimization):

Problem: Many events = slow to reconstruct

Solution: Periodic snapshots

```javascript
class EventStore {
    async saveSnapshot(aggregateId, snapshot) {
        await this.db.query(`
            INSERT INTO snapshots (aggregate_id, snapshot_data, version, created_at)
            VALUES ($1, $2, $3, $4)
            ON CONFLICT (aggregate_id) DO UPDATE
            SET snapshot_data = $2, version = $3, created_at = $4
        `, [
            aggregateId,
            JSON.stringify(snapshot),
            snapshot.version,
            new Date()
        ]);
    }
    
    async getSnapshot(aggregateId) {
        const result = await this.db.query(`
            SELECT * FROM snapshots WHERE aggregate_id = $1
        `, [aggregateId]);
        
        if (result.rows.length === 0) return null;
        
        return JSON.parse(result.rows[0].snapshot_data);
    }
    
    async getEventsAfterVersion(aggregateId, version) {
        const result = await this.db.query(`
            SELECT * FROM events
            WHERE aggregate_id = $1 AND version > $2
            ORDER BY version ASC
        `, [aggregateId, version]);
        
        return result.rows.map(row => ({
            ...row,
            eventData: JSON.parse(row.event_data)
        }));
    }
}

class Order {
    static async load(orderId, eventStore) {
        // Try to load from snapshot
        const snapshot = await eventStore.getSnapshot(orderId);
        
        let order;
        let startVersion = 0;
        
        if (snapshot) {
            // Start from snapshot
            order = Object.assign(new Order(orderId), snapshot);
            startVersion = snapshot.version;
            console.log(`Loaded from snapshot at version ${startVersion}`);
        } else {
            // Start from beginning
            order = new Order(orderId);
        }
        
        // Load events after snapshot
        const events = await eventStore.getEventsAfterVersion(orderId, startVersion);
        
        for (const event of events) {
            order.apply(event);
        }
        
        // Save snapshot every 10 events
        if (order.version % 10 === 0) {
            await eventStore.saveSnapshot(orderId, order);
        }
        
        return order;
    }
}
```

PROJECTIONS (Read Models):

Build different views from events

```javascript
// Projection 1: Order Summary
class OrderSummaryProjection {
    constructor(db, eventBus) {
        this.db = db;
        eventBus.subscribe('OrderCreated', this.handleOrderCreated.bind(this));
        eventBus.subscribe('OrderPaid', this.handleOrderPaid.bind(this));
        eventBus.subscribe('OrderShipped', this.handleOrderShipped.bind(this));
    }
    
    async handleOrderCreated(event) {
        await this.db.query(`
            INSERT INTO order_summary (order_id, customer_id, total, status)
            VALUES ($1, $2, $3, $4)
        `, [event.aggregateId, event.eventData.customerId, event.eventData.total, 'pending']);
    }
    
    async handleOrderPaid(event) {
        await this.db.query(
            'UPDATE order_summary SET status = $1 WHERE order_id = $2',
            ['paid', event.aggregateId]
        );
    }
    
    async handleOrderShipped(event) {
        await this.db.query(
            'UPDATE order_summary SET status = $1, shipped_at = $2 WHERE order_id = $3',
            ['shipped', event.eventData.shippedAt, event.aggregateId]
        );
    }
    
    async getOrderSummaries() {
        const result = await this.db.query('SELECT * FROM order_summary');
        return result.rows;
    }
}

// Projection 2: Revenue Analytics
class RevenueProjection {
    constructor(db, eventBus) {
        this.db = db;
        eventBus.subscribe('OrderCreated', this.handleOrderCreated.bind(this));
    }
    
    async handleOrderCreated(event) {
        const date = event.timestamp.toISOString().split('T')[0];
        
        await this.db.query(`
            INSERT INTO daily_revenue (date, revenue, order_count)
            VALUES ($1, $2, 1)
            ON CONFLICT (date) DO UPDATE
            SET revenue = daily_revenue.revenue + $2,
                order_count = daily_revenue.order_count + 1
        `, [date, event.eventData.total]);
    }
    
    async getRevenueByDate(startDate, endDate) {
        const result = await this.db.query(`
            SELECT date, revenue, order_count
            FROM daily_revenue
            WHERE date BETWEEN $1 AND $2
            ORDER BY date
        `, [startDate, endDate]);
        
        return result.rows;
    }
}

// Rebuild projections (replay events)
async function rebuildProjections() {
    console.log('Rebuilding projections...');
    
    // Clear projections
    await db.query('TRUNCATE order_summary');
    await db.query('TRUNCATE daily_revenue');
    
    // Replay all events
    const events = await eventStore.getAllEvents();
    
    for (const event of events) {
        await eventBus.publish(event.eventType, event);
    }
    
    console.log(`Rebuilt projections from ${events.length} events`);
}
```

EVENT VERSIONING:

Events schema may change over time

```javascript
class Order {
    apply(event) {
        // Handle different event versions
        switch (event.eventType) {
            case 'OrderCreated':
                // Version 1: Simple
                if (event.version === 1) {
                    this.items = event.eventData.items;
                    this.total = event.eventData.total;
                }
                // Version 2: Added customer info
                else if (event.version === 2) {
                    this.items = event.eventData.items;
                    this.total = event.eventData.total;
                    this.customerName = event.eventData.customerName;
                    this.customerEmail = event.eventData.customerEmail;
                }
                this.status = 'pending';
                break;
        }
    }
}

// Upcasting: Convert old events to new format
function upcastEvent(event) {
    if (event.eventType === 'OrderCreated' && event.version === 1) {
        // Enrich old event with new fields
        return {
            ...event,
            version: 2,
            eventData: {
                ...event.eventData,
                customerName: 'Unknown',
                customerEmail: 'unknown@example.com'
            }
        };
    }
    
    return event;
}
```

EVENT SOURCING BENEFITS:

✓ Complete audit trail
✓ Time travel (state at any point)
✓ Debugging (replay events)
✓ Multiple projections from same events
✓ Event replay for new features
✓ Regulatory compliance

EVENT SOURCING CHALLENGES:

✗ Learning curve
✗ Query complexity (need projections)
✗ Event versioning
✗ Storage (events accumulate)
✗ Eventual consistency

WHEN TO USE EVENT SOURCING:

Use when:
✓ Need audit trail
✓ Temporal queries important
✓ Complex business logic
✓ Multiple views of data
✓ Compliance requirements

Don't use when:
✗ Simple CRUD
✗ Limited team experience
✗ Real-time consistency required
✗ Storage concerns

EVENT SOURCING BEST PRACTICES:

✓ Make events immutable
✓ Include all context in events
✓ Version events from day one
✓ Use snapshots for performance
✓ Separate write and read models (CQRS)
✓ Handle duplicate events (idempotency)
✓ Monitor event store size
✓ Test event replay
```

### Event Sourcing with CQRS

```
┌────────────────────────────────────────────────────────────────┐
│               EVENT SOURCING + CQRS                             │
└────────────────────────────────────────────────────────────────┘

Event Sourcing and CQRS work perfectly together!

ARCHITECTURE:

Commands → Event Store → Events → Projections (Read Models)

┌──────────┐
│ Command  │
│ Handler  │
└────┬─────┘
     ↓
┌────────────┐
│Event Store │ (Write Model)
│ (Events)   │
└────┬───────┘
     ↓ Events
     ├──→ Projection 1 (Order Summary)
     ├──→ Projection 2 (Revenue Analytics)
     └──→ Projection 3 (Customer Stats)

COMPLETE EXAMPLE:

```javascript
// Event Store (Write Model)
class EventSourcingStore {
    constructor(db) {
        this.db = db;
        this.subscribers = [];
    }
    
    subscribe(handler) {
        this.subscribers.push(handler);
    }
    
    async appendEvent(aggregateId, eventType, eventData) {
        const event = {
            id: generateId(),
            aggregateId,
            eventType,
            eventData,
            timestamp: new Date(),
            version: await this.getNextVersion(aggregateId)
        };
        
        // Store event
        await this.db.query(`
            INSERT INTO events (id, aggregate_id, event_type, event_data, timestamp, version)
            VALUES ($1, $2, $3, $4, $5, $6)
        `, [event.id, event.aggregateId, event.eventType, JSON.stringify(event.eventData), event.timestamp, event.version]);
        
        // Notify subscribers (update projections)
        for (const subscriber of this.subscribers) {
            await subscriber(event);
        }
        
        return event;
    }
    
    async getEvents(aggregateId, afterVersion = 0) {
        const result = await this.db.query(`
            SELECT * FROM events
            WHERE aggregate_id = $1 AND version > $2
            ORDER BY version ASC
        `, [aggregateId, afterVersion]);
        
        return result.rows.map(row => ({
            ...row,
            eventData: JSON.parse(row.event_data)
        }));
    }
    
    async getNextVersion(aggregateId) {
        const result = await this.db.query(`
            SELECT COALESCE(MAX(version), 0) + 1 as next_version
            FROM events WHERE aggregate_id = $1
        `, [aggregateId]);
        return result.rows[0].next_version;
    }
}

// Write Model: Command Handlers
class OrderCommandService {
    constructor(eventStore) {
        this.eventStore = eventStore;
    }
    
    async createOrder(orderId, customerId, items) {
        // Validate
        if (!items || items.length === 0) {
            throw new Error('Order must have items');
        }
        
        // Calculate total
        const total = items.reduce((sum, item) => 
            sum + (item.quantity * item.price), 0
        );
        
        // Append event
        await this.eventStore.appendEvent(orderId, 'OrderCreated', {
            customerId,
            items,
            total,
            createdAt: new Date()
        });
        
        return { orderId };
    }
    
    async addItem(orderId, productId, quantity, price) {
        // Load aggregate
        const order = await this.loadOrder(orderId);
        
        // Business rule: can't add to shipped order
        if (order.status === 'shipped') {
            throw new Error('Cannot add items to shipped order');
        }
        
        // Append event
        await this.eventStore.appendEvent(orderId, 'ItemAdded', {
            productId,
            quantity,
            price
        });
    }
    
    async payOrder(orderId, paymentMethod) {
        const order = await this.loadOrder(orderId);
        
        if (order.status !== 'pending') {
            throw new Error(`Cannot pay order in status: ${order.status}`);
        }
        
        await this.eventStore.appendEvent(orderId, 'OrderPaid', {
            paymentMethod,
            paidAt: new Date()
        });
    }
    
    async loadOrder(orderId) {
        const events = await this.eventStore.getEvents(orderId);
        const order = { id: orderId, items: [], status: 'new' };
        
        for (const event of events) {
            this.applyEvent(order, event);
        }
        
        return order;
    }
    
    applyEvent(order, event) {
        switch (event.eventType) {
            case 'OrderCreated':
                order.items = event.eventData.items;
                order.total = event.eventData.total;
                order.status = 'pending';
                break;
            case 'ItemAdded':
                order.items.push(event.eventData);
                order.total += event.eventData.quantity * event.eventData.price;
                break;
            case 'OrderPaid':
                order.status = 'paid';
                break;
        }
    }
}

// Read Model: Projections
class OrderListProjection {
    constructor(db) {
        this.db = db;
    }
    
    async handleEvent(event) {
        switch (event.eventType) {
            case 'OrderCreated':
                await this.db.query(`
                    INSERT INTO order_list 
                    (order_id, customer_id, total, status, created_at)
                    VALUES ($1, $2, $3, $4, $5)
                `, [
                    event.aggregateId,
                    event.eventData.customerId,
                    event.eventData.total,
                    'pending',
                    event.eventData.createdAt
                ]);
                break;
                
            case 'ItemAdded':
                await this.db.query(`
                    UPDATE order_list
                    SET total = total + $1
                    WHERE order_id = $2
                `, [
                    event.eventData.quantity * event.eventData.price,
                    event.aggregateId
                ]);
                break;
                
            case 'OrderPaid':
                await this.db.query(`
                    UPDATE order_list
                    SET status = $1, paid_at = $2
                    WHERE order_id = $3
                `, ['paid', event.eventData.paidAt, event.aggregateId]);
                break;
        }
    }
    
    async getOrders() {
        const result = await this.db.query(
            'SELECT * FROM order_list ORDER BY created_at DESC'
        );
        return result.rows;
    }
    
    async getOrdersByCustomer(customerId) {
        const result = await this.db.query(
            'SELECT * FROM order_list WHERE customer_id = $1 ORDER BY created_at DESC',
            [customerId]
        );
        return result.rows;
    }
}

class RevenueProjection {
    constructor(db) {
        this.db = db;
    }
    
    async handleEvent(event) {
        if (event.eventType === 'OrderCreated') {
            const date = event.eventData.createdAt.toISOString().split('T')[0];
            
            await this.db.query(`
                INSERT INTO daily_revenue (date, revenue, order_count)
                VALUES ($1, $2, 1)
                ON CONFLICT (date) DO UPDATE
                SET revenue = daily_revenue.revenue + $2,
                    order_count = daily_revenue.order_count + 1
            `, [date, event.eventData.total]);
        }
    }
    
    async getRevenue(startDate, endDate) {
        const result = await this.db.query(`
            SELECT * FROM daily_revenue
            WHERE date BETWEEN $1 AND $2
            ORDER BY date
        `, [startDate, endDate]);
        return result.rows;
    }
}

// Setup
const eventStore = new EventSourcingStore(db);

// Wire up projections
const orderListProjection = new OrderListProjection(readDB);
const revenueProjection = new RevenueProjection(readDB);

eventStore.subscribe(orderListProjection.handleEvent.bind(orderListProjection));
eventStore.subscribe(revenueProjection.handleEvent.bind(revenueProjection));

// Services
const commandService = new OrderCommandService(eventStore);

// API
app.post('/orders', async (req, res) => {
    const result = await commandService.createOrder(
        generateId(),
        req.body.customerId,
        req.body.items
    );
    res.status(201).json(result);
});

app.post('/orders/:id/items', async (req, res) => {
    await commandService.addItem(
        req.params.id,
        req.body.productId,
        req.body.quantity,
        req.body.price
    );
    res.json({ success: true });
});

app.post('/orders/:id/pay', async (req, res) => {
    await commandService.payOrder(req.params.id, req.body.paymentMethod);
    res.json({ success: true });
});

app.get('/orders', async (req, res) => {
    const orders = await orderListProjection.getOrders();
    res.json(orders);
});

app.get('/customers/:id/orders', async (req, res) => {
    const orders = await orderListProjection.getOrdersByCustomer(req.params.id);
    res.json(orders);
});

app.get('/revenue', async (req, res) => {
    const revenue = await revenueProjection.getRevenue(
        req.query.startDate,
        req.query.endDate
    );
    res.json(revenue);
});
```

BENEFITS OF COMBINING ES + CQRS:

✓ Complete audit trail (Event Sourcing)
✓ Optimized queries (CQRS projections)
✓ Multiple views from same events
✓ Easy to add new projections (replay events)
✓ Temporal queries (time travel)
✓ Scale reads and writes independently

BEST PRACTICES:

✓ Use events as source of truth
✓ Make projections eventual consistency
✓ Rebuild projections from events when needed
✓ Monitor projection lag
✓ Handle duplicate events in projections
✓ Use snapshots for performance
✓ Version events carefully
```

### Aggregator and BFF Patterns

```
┌────────────────────────────────────────────────────────────────┐
│          AGGREGATOR AND BFF PATTERNS                            │
└────────────────────────────────────────────────────────────────┘

AGGREGATOR PATTERN = Combine data from multiple services

Problem: Client needs data from multiple services

Bad approach:
Mobile App ──→ Order Service (get order)
          ──→ Customer Service (get customer)
          ──→ Product Service (get products)
          
Multiple round trips, slow!

Aggregator approach:
Mobile App ──→ Aggregator ──→ Order Service
                         ──→ Customer Service
                         ──→ Product Service

Single request, aggregator combines data

AGGREGATOR IMPLEMENTATION:

```javascript
class OrderAggregator {
    constructor(services) {
        this.orderService = services.orderService;
        this.customerService = services.customerService;
        this.productService = services.productService;
        this.inventoryService = services.inventoryService;
    }
    
    async getOrderDetails(orderId) {
        // Fetch order
        const order = await this.orderService.getOrder(orderId);
        
        // Fetch related data in parallel
        const [customer, products, inventory] = await Promise.all([
            this.customerService.getCustomer(order.customerId),
            this.getProducts(order.items.map(i => i.productId)),
            this.getInventory(order.items.map(i => i.productId))
        ]);
        
        // Combine data
        return {
            order: {
                id: order.id,
                status: order.status,
                total: order.total,
                createdAt: order.createdAt
            },
            customer: {
                name: customer.name,
                email: customer.email,
                address: customer.address
            },
            items: order.items.map(item => {
                const product = products.find(p => p.id === item.productId);
                const stock = inventory.find(i => i.productId === item.productId);
                
                return {
                    productId: item.productId,
                    name: product.name,
                    quantity: item.quantity,
                    price: item.price,
                    inStock: stock.quantity > 0
                };
            })
        };
    }
    
    async getProducts(productIds) {
        const promises = productIds.map(id =>
            this.productService.getProduct(id)
        );
        return Promise.all(promises);
    }
    
    async getInventory(productIds) {
        const promises = productIds.map(id =>
            this.inventoryService.getStock(id)
        );
        return Promise.all(promises);
    }
}

// API
app.get('/orders/:id/details', async (req, res) => {
    const aggregator = new OrderAggregator(services);
    const details = await aggregator.getOrderDetails(req.params.id);
    res.json(details);
});
```

BFF (BACKEND FOR FRONTEND) PATTERN:

Different clients need different data

Mobile: Limited bandwidth, simple data
Web: Rich data, complex features
IoT: Minimal data

Solution: Separate BFF for each client type

ARCHITECTURE:

┌────────┐     ┌────────┐     ┌────────┐
│ Mobile │     │  Web   │     │  IoT   │
│  App   │     │Browser │     │ Device │
└───┬────┘     └───┬────┘     └───┬────┘
    ↓              ↓              ↓
┌────────┐     ┌────────┐     ┌────────┐
│Mobile  │     │  Web   │     │  IoT   │
│  BFF   │     │  BFF   │     │  BFF   │
└───┬────┘     └───┬────┘     └───┬────┘
    └──────────────┴──────────────┘
                   ↓
        ┌──────────┴──────────┐
        ↓          ↓           ↓
    ┌───────┐ ┌───────┐ ┌───────┐
    │Order  │ │Product│ │Customer│
    │Service│ │Service│ │Service │
    └───────┘ └───────┘ └───────┘

BFF IMPLEMENTATION:

```javascript
// Mobile BFF - Lightweight responses
class MobileBFF {
    constructor(services) {
        this.services = services;
    }
    
    async getOrderDetails(orderId) {
        const order = await this.services.orderService.getOrder(orderId);
        
        // Minimal data for mobile
        return {
            id: order.id,
            status: order.status,
            total: order.total,
            itemCount: order.items.length
        };
    }
    
    async getOrderList(customerId) {
        const orders = await this.services.orderService.getOrdersByCustomer(customerId);
        
        // Paginated, minimal data
        return orders.slice(0, 10).map(order => ({
            id: order.id,
            total: order.total,
            status: order.status
        }));
    }
}

// Web BFF - Rich responses
class WebBFF {
    constructor(services) {
        this.services = services;
    }
    
    async getOrderDetails(orderId) {
        const order = await this.services.orderService.getOrder(orderId);
        const customer = await this.services.customerService.getCustomer(order.customerId);
        
        // Fetch product details for each item
        const itemDetails = await Promise.all(
            order.items.map(async (item) => {
                const product = await this.services.productService.getProduct(item.productId);
                return {
                    ...item,
                    productName: product.name,
                    productImage: product.imageUrl,
                    productDescription: product.description
                };
            })
        );
        
        // Rich data for web
        return {
            order: {
                id: order.id,
                status: order.status,
                total: order.total,
                createdAt: order.createdAt,
                trackingNumber: order.trackingNumber
            },
            customer: {
                name: customer.name,
                email: customer.email,
                phone: customer.phone,
                shippingAddress: customer.address
            },
            items: itemDetails,
            recommendations: await this.getRecommendations(customerId)
        };
    }
    
    async getRecommendations(customerId) {
        // Complex recommendation logic
        return this.services.recommendationService.getForCustomer(customerId);
    }
}

// IoT BFF - Minimal responses
class IoTBFF {
    constructor(services) {
        this.services = services;
    }
    
    async getOrderStatus(orderId) {
        const order = await this.services.orderService.getOrder(orderId);
        
        // Absolute minimal for IoT device
        return {
            status: order.status,
            eta: order.estimatedDelivery
        };
    }
}

// Setup separate Express apps for each BFF
const mobileApp = express();
const webApp = express();
const iotApp = express();

const mobileBFF = new MobileBFF(services);
const webBFF = new WebBFF(services);
const iotBFF = new IoTBFF(services);

// Mobile API
mobileApp.get('/api/orders/:id', async (req, res) => {
    const order = await mobileBFF.getOrderDetails(req.params.id);
    res.json(order);
});

// Web API
webApp.get('/api/orders/:id', async (req, res) => {
    const order = await webBFF.getOrderDetails(req.params.id);
    res.json(order);
});

// IoT API
iotApp.get('/api/orders/:id/status', async (req, res) => {
    const status = await iotBFF.getOrderStatus(req.params.id);
    res.json(status);
});

// Listen on different ports
mobileApp.listen(3001);
webApp.listen(3002);
iotApp.listen(3003);
```

BFF BENEFITS:

✓ Optimized for each client type
✓ Independent evolution (change mobile without affecting web)
✓ Reduced payload size (mobile gets less data)
✓ Client-specific logic (authentication, caching)
✓ Team ownership (mobile team owns mobile BFF)

BFF CHALLENGES:

✗ Code duplication
✗ More services to maintain
✗ Increased complexity

WHEN TO USE:

Aggregator:
✓ Simple data combination
✓ Same data for all clients
✓ Performance optimization

BFF:
✓ Different client needs
✓ Large team (separate ownership)
✓ Very different client capabilities
```

---

## Part 4 Complete Summary

You've mastered essential microservices design patterns:

**Key Takeaways:**

✅ **Database per Service** - Each service owns its data for loose coupling  
✅ **Circuit Breaker** - Fail fast to prevent cascading failures  
✅ **SAGA Pattern** - Distributed transactions with compensation  
✅ **CQRS** - Separate read and write models for optimization  
✅ **Event Sourcing** - Store events for complete audit trail  
✅ **ES + CQRS** - Perfect combination for complex systems  
✅ **Aggregator** - Combine data from multiple services  
✅ **BFF** - Optimize APIs for different client types

**Pattern Selection Guide:**
- **Need distributed transactions?** → SAGA
- **Prevent cascading failures?** → Circuit Breaker  
- **Different read/write patterns?** → CQRS
- **Need audit trail?** → Event Sourcing
- **Multiple client types?** → BFF
- **Combine service data?** → Aggregator

**Next in Chapter 6:**
- Part 5: Migration Strategies (Monolith to Microservices, Strangler Pattern)
- Part 6: Serverless Architecture
