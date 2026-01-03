# Chapter 4: Core Architecture Principles
## Part 3: Decoupling Systems

### Introduction to Coupling and Decoupling

```
┌────────────────────────────────────────────────────────────────┐
│              WHAT IS COUPLING?                                  │
└────────────────────────────────────────────────────────────────┘

COUPLING = How much components depend on each other

REAL-WORLD ANALOGY #1: Car Parts

TIGHTLY COUPLED:
Old Car (1960s):
├─ Engine built into frame
├─ Radiator welded to engine
├─ Alternator custom-designed for this model
└─ If engine breaks → Replace entire front end!

LOOSELY COUPLED:
Modern Car:
├─ Engine: Modular, can be swapped
├─ Radiator: Standard interface
├─ Alternator: Generic part
└─ If engine breaks → Just replace engine!

REAL-WORLD ANALOGY #2: Building Construction

TIGHTLY COUPLED:
Traditional House:
├─ Walls are load-bearing
├─ Plumbing inside walls
├─ Electrical wired through structure
└─ Change layout → Rebuild everything!

LOOSELY COUPLED:
Modern Office:
├─ Walls are movable partitions
├─ Plumbing in accessible ceiling
├─ Electrical in cable trays
└─ Change layout → Move partitions!

SOFTWARE COUPLING:

TIGHTLY COUPLED:
Service A directly calls Service B's database
Service A ──[SQL Query]──→ Service B's Database

Problems:
├─ If database schema changes → Service A breaks
├─ Service A must know database location
├─ Can't scale independently
└─ Changes cascade

LOOSELY COUPLED:
Service A calls Service B's API
Service A ──[HTTP API]──→ Service B

Benefits:
├─ Service B can change database freely
├─ Service A only knows API contract
├─ Scale independently
└─ Changes isolated

WHY DECOUPLE?

Benefits:
✓ Independent deployment
✓ Independent scaling
✓ Easier testing
✓ Parallel development
✓ Fault isolation
✓ Technology flexibility
✓ Easier maintenance

Costs:
✗ More complexity
✗ Network overhead
✗ Eventual consistency challenges
✗ Distributed debugging harder
```

### Types of Coupling

```
┌────────────────────────────────────────────────────────────────┐
│              COUPLING LEVELS                                    │
└────────────────────────────────────────────────────────────────┘

1. TIGHT COUPLING (BAD)
   Direct dependencies, hard to change

   Example: Direct Database Access
   
   // Service A directly queries Service B's database
   const mysql = require('mysql');
   const connection = mysql.createConnection({
       host: 'service-b-db.internal',
       user: 'service-a',
       database: 'service_b_production'
   });
   
   // Service A knows Service B's database schema!
   connection.query(
       'SELECT * FROM users WHERE user_id = ?',
       [userId],
       (error, results) => {
           // Use results
       }
   );
   
   Problems:
   ├─ Service A depends on Service B's database schema
   ├─ If Service B changes schema → Service A breaks
   ├─ Service B can't change database technology
   ├─ No abstraction layer
   └─ Tight coupling!

2. TEMPORAL COUPLING (MODERATE)
   Both systems must be available simultaneously

   Example: Synchronous HTTP Call
   
   // Service A waits for Service B
   const response = await axios.get('http://service-b/api/users/123');
   
   Timeline:
   00:00 - Service A makes request
   00:00 - Service A WAITS...
   00:05 - Service B processes
   00:05 - Service A receives response
   00:05 - Service A continues
   
   Problems:
   ├─ Service A blocked while waiting
   ├─ If Service B is down → Service A fails
   ├─ If Service B is slow → Service A is slow
   └─ Temporal coupling!

3. LOOSE COUPLING (GOOD)
   Components interact via well-defined interfaces

   Example: REST API with Contract
   
   // Service A calls Service B's public API
   const response = await fetch('https://service-b.com/api/users/123', {
       headers: {
           'Content-Type': 'application/json',
           'API-Version': 'v1'
       }
   });
   
   Benefits:
   ├─ Service B controls implementation
   ├─ API contract is stable
   ├─ Service B can change database
   ├─ Version management
   └─ Loose coupling!

4. COMPLETE DECOUPLING (BEST for some cases)
   No direct interaction, communicate via events

   Example: Message Queue
   
   // Service A publishes event
   await queue.publish('user.created', {
       userId: 123,
       email: 'john@example.com',
       timestamp: Date.now()
   });
   
   // Service A doesn't wait!
   // Service A continues immediately
   
   // Service B subscribes (different time)
   queue.subscribe('user.created', async (event) => {
       // Process whenever ready
       await sendWelcomeEmail(event.email);
   });
   
   Benefits:
   ├─ Services don't know about each other
   ├─ Service A doesn't wait for Service B
   ├─ Service B can be down temporarily
   ├─ Add Service C without changing A or B
   └─ Complete decoupling!

COUPLING COMPARISON:

┌────────────────────┬──────────┬─────────┬───────────┐
│      Aspect        │  Tight   │ Loose   │ Decoupled │
├────────────────────┼──────────┼─────────┼───────────┤
│ Dependency         │ High     │ Medium  │ None      │
│ Flexibility        │ Low      │ Medium  │ High      │
│ Deployment         │ Together │ Separate│ Fully ind.│
│ Fault Isolation    │ Poor     │ Good    │ Excellent │
│ Complexity         │ Low      │ Medium  │ High      │
│ Performance        │ Fast     │ Medium  │ Async     │
│ Debugging          │ Easy     │ Medium  │ Hard      │
└────────────────────┴──────────┴─────────┴───────────┘
```

### Decoupling Patterns

```
┌────────────────────────────────────────────────────────────────┐
│           PATTERN 1: MESSAGE QUEUE                              │
└────────────────────────────────────────────────────────────────┘

Asynchronous communication via queues

ARCHITECTURE:

    Service A          Queue          Service B
       │                │                │
       ├─[Send Msg]────→│                │
       │                │                │
       │ (continues     │                │
       │  immediately)  │                │
       │                │                │
       │                │←─[Poll]────────┤
       │                │                │
       │                ├─[Deliver]─────→│
       │                │                │

EXAMPLE: Order Processing System

// Producer (Order Service)
const AWS = require('aws-sdk');
const sqs = new AWS.SQS();

app.post('/api/orders', async (req, res) => {
    const order = {
        orderId: generateId(),
        userId: req.user.userId,
        items: req.body.items,
        total: calculateTotal(req.body.items),
        timestamp: Date.now()
    };
    
    // Save order to database
    await db.orders.insert(order);
    
    // Publish to queue (async)
    await sqs.sendMessage({
        QueueUrl: process.env.ORDER_QUEUE_URL,
        MessageBody: JSON.stringify(order)
    }).promise();
    
    // Return immediately!
    res.status(201).json({
        orderId: order.orderId,
        message: 'Order received'
    });
    
    // Order service doesn't wait for:
    // - Inventory check
    // - Payment processing
    // - Email notification
    // - Shipping label creation
});

// Consumer 1 (Inventory Service)
async function processOrders() {
    while (true) {
        const messages = await sqs.receiveMessage({
            QueueUrl: process.env.ORDER_QUEUE_URL,
            MaxNumberOfMessages: 10,
            WaitTimeSeconds: 20
        }).promise();
        
        for (const message of messages.Messages || []) {
            const order = JSON.parse(message.Body);
            
            try {
                // Check inventory
                await checkInventory(order.items);
                
                // Update inventory
                await decrementStock(order.items);
                
                // Delete message from queue
                await sqs.deleteMessage({
                    QueueUrl: process.env.ORDER_QUEUE_URL,
                    ReceiptHandle: message.ReceiptHandle
                }).promise();
                
                // Publish to next queue
                await sqs.sendMessage({
                    QueueUrl: process.env.PAYMENT_QUEUE_URL,
                    MessageBody: JSON.stringify(order)
                }).promise();
                
            } catch (error) {
                console.error('Inventory check failed:', error);
                // Message will return to queue for retry
            }
        }
    }
}

// Consumer 2 (Payment Service)
async function processPayments() {
    while (true) {
        const messages = await sqs.receiveMessage({
            QueueUrl: process.env.PAYMENT_QUEUE_URL,
            MaxNumberOfMessages: 10,
            WaitTimeSeconds: 20
        }).promise();
        
        for (const message of messages.Messages || []) {
            const order = JSON.parse(message.Body);
            
            try {
                // Charge customer
                const paymentResult = await chargeCustomer(
                    order.userId,
                    order.total
                );
                
                // Update order status
                await db.orders.update(
                    { orderId: order.orderId },
                    { status: 'paid', paymentId: paymentResult.id }
                );
                
                // Delete from queue
                await sqs.deleteMessage({
                    QueueUrl: process.env.PAYMENT_QUEUE_URL,
                    ReceiptHandle: message.ReceiptHandle
                }).promise();
                
                // Notify shipping service
                await sqs.sendMessage({
                    QueueUrl: process.env.SHIPPING_QUEUE_URL,
                    MessageBody: JSON.stringify(order)
                }).promise();
                
            } catch (error) {
                console.error('Payment failed:', error);
            }
        }
    }
}

BENEFITS:
✓ Order Service returns immediately (fast response)
✓ Services scale independently
✓ If Payment Service down → Orders still accepted
✓ Automatic retry on failure
✓ Can add more services without changing existing ones
✓ Each service can be in different language/technology

FLOW DIAGRAM:

Customer → Order Service (200ms) → Done!
                ↓
           Order Queue
                ↓
         Inventory Service (whenever ready)
                ↓
          Payment Queue
                ↓
          Payment Service (whenever ready)
                ↓
         Shipping Queue
                ↓
         Shipping Service (whenever ready)
                ↓
       Notification Queue
                ↓
          Email Service (whenever ready)

Each service processes at its own pace!
```

```
┌────────────────────────────────────────────────────────────────┐
│           PATTERN 2: PUBLISH-SUBSCRIBE (PUB/SUB)                │
└────────────────────────────────────────────────────────────────┘

One-to-many communication via topics

ARCHITECTURE:

    Publisher         Topic           Subscribers
       │                │            ┌──────────┐
       ├─[Publish]─────→│───────────→│Service A │
       │                │            └──────────┘
       │                │            ┌──────────┐
       │                ├───────────→│Service B │
       │                │            └──────────┘
       │                │            ┌──────────┐
       │                └───────────→│Service C │
                                     └──────────┘

EXAMPLE: User Registration Event

// Publisher (User Service)
const AWS = require('aws-sdk');
const sns = new AWS.SNS();

app.post('/api/register', async (req, res) => {
    const user = {
        userId: generateId(),
        email: req.body.email,
        name: req.body.name,
        createdAt: Date.now()
    };
    
    // Save to database
    await db.users.insert(user);
    
    // Publish event to topic
    await sns.publish({
        TopicArn: process.env.USER_EVENTS_TOPIC,
        Message: JSON.stringify({
            event: 'user.registered',
            data: user
        })
    }).promise();
    
    res.status(201).json({ userId: user.userId });
});

// Subscriber 1 (Email Service)
// Sends welcome email
sns.subscribe({
    TopicArn: process.env.USER_EVENTS_TOPIC,
    Protocol: 'sqs',
    Endpoint: process.env.EMAIL_QUEUE_ARN
});

async function processEmails() {
    while (true) {
        const messages = await sqs.receiveMessage({
            QueueUrl: process.env.EMAIL_QUEUE_URL
        }).promise();
        
        for (const message of messages.Messages || []) {
            const event = JSON.parse(message.Body);
            const notification = JSON.parse(event.Message);
            
            if (notification.event === 'user.registered') {
                await sendWelcomeEmail(notification.data.email);
            }
            
            await sqs.deleteMessage({
                QueueUrl: process.env.EMAIL_QUEUE_URL,
                ReceiptHandle: message.ReceiptHandle
            }).promise();
        }
    }
}

// Subscriber 2 (Analytics Service)
// Tracks user signups
async function processAnalytics() {
    while (true) {
        const messages = await sqs.receiveMessage({
            QueueUrl: process.env.ANALYTICS_QUEUE_URL
        }).promise();
        
        for (const message of messages.Messages || []) {
            const event = JSON.parse(message.Body);
            const notification = JSON.parse(event.Message);
            
            if (notification.event === 'user.registered') {
                await trackEvent('user_registered', {
                    userId: notification.data.userId,
                    timestamp: notification.data.createdAt
                });
            }
            
            await sqs.deleteMessage({
                QueueUrl: process.env.ANALYTICS_QUEUE_URL,
                ReceiptHandle: message.ReceiptHandle
            }).promise();
        }
    }
}

// Subscriber 3 (CRM Service)
// Adds to CRM system
async function processCRM() {
    while (true) {
        const messages = await sqs.receiveMessage({
            QueueUrl: process.env.CRM_QUEUE_URL
        }).promise();
        
        for (const message of messages.Messages || []) {
            const event = JSON.parse(message.Body);
            const notification = JSON.parse(event.Message);
            
            if (notification.event === 'user.registered') {
                await addToCRM({
                    email: notification.data.email,
                    name: notification.data.name,
                    source: 'website'
                });
            }
            
            await sqs.deleteMessage({
                QueueUrl: process.env.CRM_QUEUE_URL,
                ReceiptHandle: message.ReceiptHandle
            }).promise();
        }
    }
}

BENEFITS:
✓ User Service doesn't know about subscribers
✓ Add new subscribers without changing User Service
✓ Remove subscribers without affecting others
✓ Each subscriber processes independently
✓ Complete decoupling

COMPARISON: Queue vs Pub/Sub

MESSAGE QUEUE:
├─ One message → One consumer
├─ First consumer takes message
├─ Good for work distribution
└─ Example: 100 emails → 10 workers

PUB/SUB:
├─ One message → All subscribers
├─ Every subscriber gets copy
├─ Good for broadcasting events
└─ Example: User registered → Email, Analytics, CRM all notified
```

```
┌────────────────────────────────────────────────────────────────┐
│           PATTERN 3: API GATEWAY                                │
└────────────────────────────────────────────────────────────────┘

Single entry point for all clients

ARCHITECTURE:

         Clients
    ┌─────┬─────┬─────┐
    │ Web │ iOS │Android│
    └──┬──┴──┬──┴──┬──┘
       │     │     │
       └──┬──┴──┬──┘
          │     │
      ┌───▼─────▼───┐
      │ API Gateway │
      │             │
      │ ┌─────────┐ │
      │ │ Auth    │ │
      │ │ Routing │ │
      │ │ Rate    │ │
      │ │ Limit   │ │
      │ └─────────┘ │
      └──┬──┬──┬──┬─┘
         │  │  │  │
    ┌────▼──▼──▼──▼────┐
    │  Microservices   │
    │ ┌────┐┌────┐┌───┐│
    │ │User││Prod││Ord││
    │ └────┘└────┘└───┘│
    └──────────────────┘

EXAMPLE: E-Commerce API Gateway

const express = require('express');
const httpProxy = require('http-proxy');
const jwt = require('jsonwebtoken');
const rateLimit = require('express-rate-limit');

const app = express();
const proxy = httpProxy.createProxyServer();

// Service registry
const services = {
    users: 'http://users-service:3001',
    products: 'http://products-service:3002',
    orders: 'http://orders-service:3003',
    payments: 'http://payments-service:3004'
};

// Rate limiting
const limiter = rateLimit({
    windowMs: 15 * 60 * 1000, // 15 minutes
    max: 100 // 100 requests per window
});

app.use(limiter);

// Authentication middleware
function authenticate(req, res, next) {
    const token = req.headers.authorization?.split(' ')[1];
    
    if (!token) {
        return res.status(401).json({ error: 'No token provided' });
    }
    
    try {
        const decoded = jwt.verify(token, process.env.JWT_SECRET);
        req.user = decoded;
        next();
    } catch (error) {
        res.status(401).json({ error: 'Invalid token' });
    }
}

// Logging middleware
app.use((req, res, next) => {
    console.log(`${req.method} ${req.url} - ${req.ip}`);
    next();
});

// Public routes (no auth needed)
app.use('/api/products', (req, res) => {
    proxy.web(req, res, { target: services.products });
});

// Auth routes
app.use('/api/users', authenticate, (req, res) => {
    proxy.web(req, res, { target: services.users });
});

// Protected routes
app.use('/api/orders', authenticate, (req, res) => {
    proxy.web(req, res, { target: services.orders });
});

app.use('/api/payments', authenticate, (req, res) => {
    // Extra validation for payments
    if (!req.user.verified) {
        return res.status(403).json({ error: 'Email not verified' });
    }
    proxy.web(req, res, { target: services.payments });
});

// Aggregation endpoint (combines multiple services)
app.get('/api/dashboard', authenticate, async (req, res) => {
    try {
        // Call multiple services in parallel
        const [user, orders, recommendations] = await Promise.all([
            fetch(`${services.users}/api/users/${req.user.userId}`),
            fetch(`${services.orders}/api/orders?userId=${req.user.userId}`),
            fetch(`${services.products}/api/recommendations/${req.user.userId}`)
        ]);
        
        res.json({
            user: await user.json(),
            recentOrders: await orders.json(),
            recommendations: await recommendations.json()
        });
    } catch (error) {
        res.status(500).json({ error: 'Dashboard load failed' });
    }
});

app.listen(80);

BENEFITS:
✓ Clients have single endpoint
✓ Centralized authentication
✓ Centralized rate limiting
✓ Request aggregation (one call → multiple services)
✓ Protocol translation
✓ Routing logic separated from services
```

```
┌────────────────────────────────────────────────────────────────┐
│           PATTERN 4: EVENT SOURCING                             │
└────────────────────────────────────────────────────────────────┘

Store all changes as events, rebuild state from events

TRADITIONAL:
Store current state only

users table:
user_id | name       | email           | balance
1       | John Doe   | john@email.com  | 100

Problem: History lost!

EVENT SOURCING:
Store all events that led to current state

events table:
event_id | user_id | event_type      | data                | timestamp
1        | 1       | user.created    | {name: "John"...}   | 1704277200
2        | 1       | deposit         | {amount: 50}        | 1704277300
3        | 1       | withdrawal      | {amount: 20}        | 1704277400
4        | 1       | deposit         | {amount: 70}        | 1704277500

Current balance = sum of events = 50 - 20 + 70 = 100

EXAMPLE: Bank Account with Event Sourcing

// Event Store
class EventStore {
    constructor() {
        this.events = [];
    }
    
    append(event) {
        event.eventId = this.events.length + 1;
        event.timestamp = Date.now();
        this.events.push(event);
    }
    
    getEvents(aggregateId) {
        return this.events.filter(e => e.aggregateId === aggregateId);
    }
}

const eventStore = new EventStore();

// Account Aggregate
class Account {
    constructor(accountId) {
        this.accountId = accountId;
        this.balance = 0;
        this.version = 0;
    }
    
    // Rebuild state from events
    applyEvents(events) {
        for (const event of events) {
            this.apply(event);
        }
    }
    
    apply(event) {
        switch (event.type) {
            case 'account.created':
                this.balance = event.data.initialBalance;
                break;
            case 'account.deposited':
                this.balance += event.data.amount;
                break;
            case 'account.withdrawn':
                this.balance -= event.data.amount;
                break;
        }
        this.version++;
    }
    
    // Commands
    deposit(amount) {
        if (amount <= 0) {
            throw new Error('Amount must be positive');
        }
        
        const event = {
            aggregateId: this.accountId,
            type: 'account.deposited',
            data: { amount }
        };
        
        eventStore.append(event);
        this.apply(event);
        
        return event;
    }
    
    withdraw(amount) {
        if (amount <= 0) {
            throw new Error('Amount must be positive');
        }
        if (this.balance < amount) {
            throw new Error('Insufficient funds');
        }
        
        const event = {
            aggregateId: this.accountId,
            type: 'account.withdrawn',
            data: { amount }
        };
        
        eventStore.append(event);
        this.apply(event);
        
        return event;
    }
}

// Usage
const account = new Account('account-123');

// Create account
eventStore.append({
    aggregateId: 'account-123',
    type: 'account.created',
    data: { initialBalance: 0 }
});

// Deposit
account.deposit(100);  // Event: {type: 'deposited', amount: 100}
account.deposit(50);   // Event: {type: 'deposited', amount: 50}
account.withdraw(30);  // Event: {type: 'withdrawn', amount: 30}

console.log(account.balance); // 120

// Rebuild account from events (time travel!)
const account2 = new Account('account-123');
const events = eventStore.getEvents('account-123');
account2.applyEvents(events);
console.log(account2.balance); // 120

// Get balance at specific point in time
const account3 = new Account('account-123');
const eventsUntilYesterday = events.filter(
    e => e.timestamp < yesterday
);
account3.applyEvents(eventsUntilYesterday);
console.log(account3.balance); // Balance as of yesterday!

BENEFITS:
✓ Complete audit log
✓ Time travel (replay events)
✓ Event replay for debugging
✓ Multiple read models from same events
✓ Never lose data
✓ Can rebuild state any time

CHALLENGES:
✗ More complex
✗ Event schema evolution
✗ Query performance
✗ Storage grows over time
```

### Decoupling with AWS Services

```
┌────────────────────────────────────────────────────────────────┐
│           AWS SERVICES FOR DECOUPLING                           │
└────────────────────────────────────────────────────────────────┘

1. AMAZON SQS (Simple Queue Service)
   Fully managed message queue
   
   Features:
   ├─ Standard Queue (at-least-once, best-effort ordering)
   ├─ FIFO Queue (exactly-once, strict ordering)
   ├─ Dead Letter Queue (failed messages)
   ├─ Message retention: 1 minute to 14 days
   └─ Unlimited throughput
   
   Pricing:
   ├─ Standard: $0.40 per million requests
   ├─ FIFO: $0.50 per million requests
   └─ First 1 million requests free/month
   
   Use cases:
   ├─ Decouple microservices
   ├─ Batch processing
   ├─ Buffer requests
   └─ Async task processing

2. AMAZON SNS (Simple Notification Service)
   Fully managed pub/sub messaging
   
   Features:
   ├─ Fan-out to multiple subscribers
   ├─ Push notifications (SMS, email, mobile)
   ├─ Message filtering
   └─ High throughput
   
   Pricing:
   ├─ $0.50 per million publishes
   ├─ $0.50 per million HTTP deliveries
   └─ First 1 million free/month
   
   Use cases:
   ├─ Broadcast events
   ├─ Fan-out pattern
   ├─ Mobile push notifications
   └─ Email/SMS alerts

3. AMAZON EVENTBRIDGE
   Event bus for application events
   
   Features:
   ├─ Event routing based on rules
   ├─ Event transformation
   ├─ Schema registry
   ├─ Integration with 90+ AWS services
   └─ Custom event buses
   
   Pricing:
   ├─ $1.00 per million events
   └─ No charge for AWS service events
   
   Use cases:
   ├─ Event-driven architecture
   ├─ Application integration
   ├─ SaaS integration
   └─ Serverless workflows

4. AWS STEP FUNCTIONS
   Orchestrate workflows
   
   Features:
   ├─ Visual workflow designer
   ├─ Error handling and retry
   ├─ State management
   └─ Long-running workflows (up to 1 year)
   
   Pricing:
   ├─ Standard: $0.025 per 1,000 transitions
   ├─ Express: $1.00 per million requests
   
   Use cases:
   ├─ Complex workflows
   ├─ Saga pattern
   ├─ Multi-step processing
   └─ Order fulfillment

EXAMPLE ARCHITECTURE:

┌─────────────────────────────────────────────────────────┐
│           E-Commerce Order Processing                   │
└─────────────────────────────────────────────────────────┘

User places order
      ↓
┌─────────────┐
│ API Gateway │
└──────┬──────┘
       ↓
┌─────────────┐
│   Lambda    │ ─→ Save to DynamoDB
└──────┬──────┘
       ↓
┌─────────────┐
│   SNS Topic │
│(order.placed)
└──────┬──────┘
       ↓
   ┌───┴───┬──────┬───────┐
   ↓       ↓      ↓       ↓
┌─────┐┌──────┐┌────┐┌────────┐
│ SQS ││ SQS  ││SQS ││  SQS   │
│Inv. ││Pay.  ││Ship││ Email  │
└──┬──┘└──┬───┘└─┬──┘└───┬────┘
   ↓      ↓      ↓       ↓
Lambda  Lambda Lambda  Lambda

Each service processes independently!

IMPLEMENTATION:

// Order Service
const AWS = require('aws-sdk');
const sns = new AWS.SNS();
const dynamodb = new AWS.DynamoDB.DocumentClient();

exports.handler = async (event) => {
    const order = JSON.parse(event.body);
    
    // Save order
    await dynamodb.put({
        TableName: 'Orders',
        Item: {
            orderId: generateId(),
            ...order,
            status: 'pending',
            createdAt: Date.now()
        }
    }).promise();
    
    // Publish event
    await sns.publish({
        TopicArn: process.env.ORDER_TOPIC_ARN,
        Message: JSON.stringify(order)
    }).promise();
    
    return {
        statusCode: 202,
        body: JSON.stringify({ message: 'Order accepted' })
    };
};

Complete decoupling achieved! ✅
```

### Best Practices for Decoupling

```
1. USE ASYNCHRONOUS COMMUNICATION
   When possible, don't wait for responses
   
   ✓ Good: Publish event and continue
   ✗ Bad: Wait for synchronous response

2. IDEMPOTENCY
   Handle duplicate messages gracefully
   
   const processedMessages = new Set();
   
   async function processMessage(message) {
       if (processedMessages.has(message.id)) {
           console.log('Already processed');
           return;
       }
       
       await doWork(message);
       processedMessages.add(message.id);
   }

3. DEAD LETTER QUEUES
   Handle failed messages
   
   SQS Configuration:
   ├─ Main queue: order-processing
   ├─ DLQ: order-processing-dlq
   └─ Max receives: 3 attempts
   
   After 3 failures → Move to DLQ for investigation

4. MESSAGE ORDERING (when needed)
   Use FIFO queues for strict ordering
   
   SQS FIFO:
   ├─ Queue name must end with .fifo
   ├─ Message group ID for ordering
   └─ Deduplication ID for exactly-once

5. MONITORING AND ALERTING
   Track queue depth, processing time
   
   CloudWatch Alarms:
   ├─ Queue depth > 1000
   ├─ Message age > 5 minutes
   └─ DLQ has messages

6. BACKWARDS COMPATIBILITY
   Don't break consumers when changing messages
   
   ✓ Good: Add optional fields
   ✗ Bad: Remove required fields
   
   Message v1: { userId, amount }
   Message v2: { userId, amount, currency: 'USD' }
                                  └─ Optional field

7. TIMEOUTS AND RETRIES
   Configure appropriate timeouts
   
   Lambda timeout: 30 seconds
   SQS visibility timeout: 60 seconds (2x Lambda)
   Max retries: 3
   Backoff: Exponential (1s, 2s, 4s)
```

---

## Part 3 Summary

You've learned how to decouple system components for better scalability and maintainability:

**Key Takeaways:**

✅ **Coupling** determines how much components depend on each other  
✅ **Tight coupling** creates fragile systems that are hard to change  
✅ **Loose coupling** enables independent deployment and scaling  
✅ **Message queues** enable async communication (SQS)  
✅ **Pub/Sub** broadcasts events to multiple subscribers (SNS)  
✅ **API Gateway** provides single entry point with centralized logic  
✅ **Event Sourcing** stores all changes as events for complete audit trail  
✅ **AWS services** (SQS, SNS, EventBridge) make decoupling easier

**Next: Part 4 - Fault Tolerance and Redundancy**
