# Chapter 6: Architectural Styles and Microservices
## Part 2: Microservices Architecture

### Introduction to Microservices

```
┌────────────────────────────────────────────────────────────────┐
│              MICROSERVICES ARCHITECTURE                         │
└────────────────────────────────────────────────────────────────┘

MICROSERVICES = Architectural style structuring application as collection 
                of small, autonomous services

Key characteristics:
├─ Small, focused services
├─ Independently deployable
├─ Loosely coupled
├─ Organized around business capabilities
└─ Owned by small teams

MONOLITH vs MICROSERVICES:

MONOLITH:
┌─────────────────────────────────────────┐
│         Single Application              │
│                                         │
│  ┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐  │
│  │Users│  │Order│  │Inven│  │Bill │  │
│  └─────┘  └─────┘  └─────┘  └─────┘  │
│                                         │
│         Single Database                 │
└─────────────────────────────────────────┘
        Single Deployment Unit

MICROSERVICES:
┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐
│ User    │  │ Order   │  │Inventory│  │ Billing │
│Service  │  │Service  │  │Service  │  │Service  │
├─────────┤  ├─────────┤  ├─────────┤  ├─────────┤
│   DB    │  │   DB    │  │   DB    │  │   DB    │
└────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘
     └────────────┴────────────┴─────────────┘
              API Communication
         Independent Deployments

REAL-WORLD ANALOGY #1: Restaurant

MONOLITH (Traditional Restaurant):
├─ One large kitchen
├─ All chefs work together
├─ Shared equipment
├─ If kitchen busy, everything slows
└─ Change menu = retrain everyone

MICROSERVICES (Food Court):
├─ Multiple specialized restaurants
│  ├─ Pizza place
│  ├─ Sushi bar
│  ├─ Burger joint
│  └─ Dessert shop
├─ Each operates independently
├─ Each has own kitchen/staff
├─ Pizza busy? Sushi unaffected
└─ Can replace burger joint without affecting others

REAL-WORLD ANALOGY #2: Company Organization

MONOLITH (Small Startup):
├─ Everyone in one office
├─ Everyone knows everything
├─ Easy communication
├─ But: Can't scale indefinitely
└─ Hard to specialize as company grows

MICROSERVICES (Large Corporation):
├─ Separate departments
│  ├─ Sales
│  ├─ Engineering
│  ├─ Marketing
│  └─ Finance
├─ Each has own team/budget
├─ Communicate through defined channels
├─ Can scale departments independently
└─ Can hire specialists for each department

MICROSERVICES PRINCIPLES:

1. SINGLE RESPONSIBILITY
   Each service does ONE thing well
   
   ✓ UserService: Manage users only
   ✓ OrderService: Manage orders only
   ✗ UserAndOrderService: Too broad!

2. AUTONOMY
   Services are independent
   
   ├─ Own database (no shared DB)
   ├─ Own deployment
   ├─ Own technology stack
   └─ Own team

3. BUSINESS-CENTRIC
   Organized by business capabilities
   Not technical layers
   
   ✓ Order Management Service
   ✓ Payment Processing Service
   ✗ Database Access Service (too technical)

4. DECENTRALIZED
   No central control
   Each team makes own decisions
   
   Team A: Uses Node.js
   Team B: Uses Python
   Team C: Uses Go
   All OK!

5. RESILIENCE
   Failure of one doesn't crash all
   
   Payment service down?
   ├─ User service still works
   ├─ Browse catalog still works
   └─ Only checkout affected

6. OBSERVABLE
   Monitoring and logging crucial
   Distributed system needs visibility

WHY MICROSERVICES?

PROBLEMS THEY SOLVE:

1. MONOLITH COMPLEXITY
   Large codebase overwhelming
   → Split into manageable pieces

2. DEPLOYMENT BOTTLENECK
   Small change requires full deploy
   → Deploy services independently

3. SCALING CHALLENGES
   Must scale entire application
   → Scale only what needs scaling

4. TECHNOLOGY CONSTRAINTS
   Stuck with one tech stack
   → Use best tool for each job

5. TEAM COORDINATION
   Everyone editing same code
   → Teams work independently

6. FAULT ISOLATION
   One bug crashes everything
   → Failures contained

WHEN MICROSERVICES MAKE SENSE:

✓ Large, complex application
✓ Multiple teams (> 3 teams)
✓ Need independent deployments
✓ Different scaling requirements
✓ Mature DevOps culture
✓ Need technology flexibility

WHEN THEY DON'T:

✗ Small application
✗ Small team (< 5 people)
✗ Unclear requirements
✗ Limited DevOps expertise
✗ Low traffic
✗ Tight deadline (start with monolith)

WARNING: Microservices add complexity!
Only use when benefits outweigh costs.

"Don't start with microservices – monolith first, 
then extract when you understand the domain." 
- Martin Fowler

MICROSERVICES CHALLENGES:

1. DISTRIBUTED SYSTEM COMPLEXITY
   ├─ Network calls can fail
   ├─ Eventual consistency
   ├─ Distributed transactions hard
   └─ Debugging across services

2. OPERATIONAL OVERHEAD
   ├─ More services to deploy
   ├─ More monitoring needed
   ├─ More infrastructure
   └─ Need automation (CI/CD)

3. DATA CONSISTENCY
   ├─ No ACID transactions across services
   ├─ Eventual consistency
   └─ Must handle conflicts

4. TESTING
   ├─ Integration testing complex
   ├─ End-to-end testing hard
   └─ Need contract testing

5. ORGANIZATIONAL
   ├─ Need cross-functional teams
   ├─ Need clear ownership
   └─ Need good communication

MICROSERVICES CHARACTERISTICS SUMMARY:

✓ Small and focused
✓ Loosely coupled
✓ Independently deployable
✓ Organized around business capabilities
✓ Decentralized governance
✓ Technology diversity
✓ Failure isolation
✓ Evolutionary design
```

### Domain-Driven Design (DDD)

```
┌────────────────────────────────────────────────────────────────┐
│              DOMAIN-DRIVEN DESIGN                               │
└────────────────────────────────────────────────────────────────┘

DDD = Approach to software development focusing on business domain

Created by Eric Evans (2003)
Essential for designing microservices

WHY DDD FOR MICROSERVICES?

Problem: How to split monolith into services?
Answer: Follow business domain boundaries

Bad split:
├─ DatabaseService
├─ EmailService
└─ LoggingService
(Technical split, high coupling)

Good split (DDD):
├─ Order Management
├─ Customer Management
└─ Inventory Management
(Business split, low coupling)

KEY DDD CONCEPTS:

1. DOMAIN
   The problem space your software addresses
   
   Example: E-commerce
   ├─ Products
   ├─ Shopping cart
   ├─ Orders
   ├─ Payments
   └─ Shipping

2. UBIQUITOUS LANGUAGE
   Common vocabulary between devs and domain experts
   
   Everyone uses same terms:
   ├─ "Order" not "Purchase" or "Transaction"
   ├─ "Customer" not "User" or "Client"
   └─ Reduce misunderstanding

3. BOUNDED CONTEXT
   Explicit boundary within which a model applies
   
   Critical for microservices!
   Each microservice = one bounded context

   Example: "Product" in different contexts
   
   Catalog Context:
   Product {
       id, name, description, images, category
   }
   
   Inventory Context:
   Product {
       sku, quantity, location, reorderPoint
   }
   
   Pricing Context:
   Product {
       sku, basePrice, discount, tax
   }
   
   Same concept, different models!

4. CONTEXT MAP
   Visual representation of bounded contexts and relationships
   
   ┌───────────────┐         ┌───────────────┐
   │   Customer    │────────→│    Order      │
   │   Context     │         │   Context     │
   └───────────────┘         └───────────────┘
           ↓                         ↓
   ┌───────────────┐         ┌───────────────┐
   │   Marketing   │         │   Shipping    │
   │   Context     │         │   Context     │
   └───────────────┘         └───────────────┘

5. AGGREGATES
   Cluster of domain objects treated as a single unit
   
   Order Aggregate:
   ┌─────────────────────────┐
   │       Order (Root)      │
   │  ├─ OrderItem           │
   │  ├─ OrderItem           │
   │  └─ ShippingAddress     │
   └─────────────────────────┘
   
   Rules:
   ├─ External objects reference aggregate root only
   ├─ Aggregate maintains consistency
   └─ Transaction boundary = aggregate

6. ENTITIES
   Objects with unique identity
   
   Customer entity:
   - ID: 12345
   - Name: "John Doe"
   - Email: "john@example.com"
   
   Same customer even if name changes
   Identity persists

7. VALUE OBJECTS
   Objects without identity
   Defined by attributes
   
   Address value object:
   {
       street: "123 Main St",
       city: "Boston",
       zip: "02101"
   }
   
   Two addresses with same values = same address
   No unique ID needed

8. REPOSITORIES
   Interface for accessing aggregates
   
   class OrderRepository {
       findById(id)
       findByCustomer(customerId)
       save(order)
       delete(id)
   }
   
   Abstracts data access

APPLYING DDD TO MICROSERVICES:

STEP 1: IDENTIFY BOUNDED CONTEXTS

Example: E-commerce

Contexts identified:
├─ Customer Management
├─ Product Catalog
├─ Shopping Cart
├─ Order Management
├─ Payment Processing
├─ Inventory Management
└─ Shipping & Fulfillment

STEP 2: DEFINE MODELS WITHIN CONTEXTS

Customer Management Context:
```javascript
class Customer {
    constructor(id, email, name, address) {
        this.id = id;
        this.email = email;
        this.name = name;
        this.address = address; // Value object
        this.accountStatus = 'active';
        this.registrationDate = new Date();
    }
    
    updateProfile(name, address) {
        this.name = name;
        this.address = address;
    }
    
    suspend() {
        this.accountStatus = 'suspended';
    }
}

class Address {
    constructor(street, city, state, zip) {
        this.street = street;
        this.city = city;
        this.state = state;
        this.zip = zip;
    }
}
```

Order Management Context:
```javascript
class Order {
    constructor(id, customerId) {
        this.id = id;
        this.customerId = customerId; // Reference to Customer context
        this.items = [];
        this.status = 'pending';
        this.total = 0;
        this.createdAt = new Date();
    }
    
    addItem(productId, quantity, price) {
        const item = new OrderItem(productId, quantity, price);
        this.items.push(item);
        this.recalculateTotal();
    }
    
    removeItem(productId) {
        this.items = this.items.filter(item => item.productId !== productId);
        this.recalculateTotal();
    }
    
    recalculateTotal() {
        this.total = this.items.reduce((sum, item) => 
            sum + (item.quantity * item.price), 0
        );
    }
    
    submit() {
        if (this.items.length === 0) {
            throw new Error('Cannot submit empty order');
        }
        this.status = 'submitted';
    }
}

class OrderItem {
    constructor(productId, quantity, price) {
        this.productId = productId;
        this.quantity = quantity;
        this.price = price;
    }
}
```

STEP 3: IDENTIFY RELATIONSHIPS

Customer → Order: One customer has many orders
Order → Product: Order references products
Inventory → Product: Inventory tracks product quantities
Payment → Order: Payment processes order

STEP 4: MAP TO MICROSERVICES

Each bounded context = one microservice

┌─────────────────┐
│Customer Service │ (Customer Management Context)
└─────────────────┘

┌─────────────────┐
│ Order Service   │ (Order Management Context)
└─────────────────┘

┌─────────────────┐
│Inventory Service│ (Inventory Management Context)
└─────────────────┘

┌─────────────────┐
│ Payment Service │ (Payment Processing Context)
└─────────────────┘

CONTEXT INTEGRATION PATTERNS:

1. SHARED KERNEL
   Two contexts share subset of domain model
   
   Use sparingly (creates coupling)

2. CUSTOMER-SUPPLIER
   Downstream context depends on upstream
   
   Order Service (customer) → Customer Service (supplier)

3. CONFORMIST
   Downstream conforms to upstream model
   
   Your service → Third-party API

4. ANTI-CORRUPTION LAYER
   Translate between contexts
   
   Your Model ←→ [Translation Layer] ←→ External Model
   
   Example:
   ```javascript
   // External API returns different format
   class PaymentGatewayAdapter {
       async processPayment(order) {
           // Translate our model to gateway format
           const gatewayRequest = {
               transaction_id: order.id,
               amount_cents: order.total * 100,
               customer_ref: order.customerId
           };
           
           const gatewayResponse = await paymentGateway.charge(gatewayRequest);
           
           // Translate gateway response to our model
           return {
               paymentId: gatewayResponse.charge_id,
               status: this.translateStatus(gatewayResponse.status),
               paidAt: new Date(gatewayResponse.timestamp)
           };
       }
       
       translateStatus(gatewayStatus) {
           const mapping = {
               'succeeded': 'completed',
               'pending': 'processing',
               'failed': 'failed'
           };
           return mapping[gatewayStatus] || 'unknown';
       }
   }
   ```

5. OPEN HOST SERVICE
   Define protocol for accessing your context
   
   Provide RESTful API for others to use

6. PUBLISHED LANGUAGE
   Well-documented shared language
   
   Use standard formats (JSON, XML)

DDD AGGREGATE DESIGN:

Good Aggregate (Order):
```javascript
class Order {
    // Aggregate root
    constructor(id, customerId) {
        this.id = id;
        this.customerId = customerId;
        this.items = []; // Internal entities
        this.status = 'draft';
    }
    
    // Business logic encapsulated
    addItem(productId, quantity, price) {
        // Validation
        if (quantity <= 0) {
            throw new Error('Quantity must be positive');
        }
        
        // Check if item already exists
        const existing = this.items.find(i => i.productId === productId);
        if (existing) {
            existing.quantity += quantity;
        } else {
            this.items.push(new OrderItem(productId, quantity, price));
        }
        
        // Invariant: order total must be calculated
        this.recalculateTotal();
    }
    
    // Only aggregate root is saved
    // Items are saved as part of order
}

// Repository for aggregate root
class OrderRepository {
    async save(order) {
        // Save entire aggregate in single transaction
        await db.transaction(async (trx) => {
            await trx('orders').insert({
                id: order.id,
                customer_id: order.customerId,
                status: order.status,
                total: order.total
            });
            
            for (const item of order.items) {
                await trx('order_items').insert({
                    order_id: order.id,
                    product_id: item.productId,
                    quantity: item.quantity,
                    price: item.price
                });
            }
        });
    }
}
```

DDD BENEFITS FOR MICROSERVICES:

✓ Clear service boundaries (bounded contexts)
✓ Consistent terminology (ubiquitous language)
✓ Business-focused (not technical)
✓ Maintainable models (aggregates)
✓ Explicit relationships (context map)
✓ Reduced coupling (bounded contexts isolate changes)

DDD CHALLENGES:

✗ Learning curve (complex concepts)
✗ Requires domain expertise
✗ Time investment upfront
✗ Can be overkill for simple domains
✗ Need collaboration with domain experts
```

### Service Interaction Strategies

```
┌────────────────────────────────────────────────────────────────┐
│              SERVICE INTERACTION PATTERNS                       │
└────────────────────────────────────────────────────────────────┘

Microservices must communicate to deliver functionality

COMMUNICATION STYLES:

1. SYNCHRONOUS (Request-Response)
   Caller waits for response
   
   Service A ──Request──→ Service B
   Service A ←─Response─── Service B
   
   Technologies:
   ├─ REST/HTTP
   ├─ gRPC
   └─ GraphQL

2. ASYNCHRONOUS (Event-Driven)
   Caller doesn't wait
   
   Service A ──Event──→ Message Broker ──→ Service B
                                       ──→ Service C
   
   Technologies:
   ├─ Message queues (SQS, RabbitMQ)
   ├─ Event streams (Kafka, Kinesis)
   └─ Pub/Sub (SNS, EventBridge)

SYNCHRONOUS COMMUNICATION:

REST API EXAMPLE:

Order Service → Customer Service:

// Order Service (caller)
class OrderService {
    constructor(customerServiceUrl) {
        this.customerServiceUrl = customerServiceUrl;
    }
    
    async createOrder(customerId, items) {
        // Synchronous call to Customer Service
        const customer = await this.getCustomer(customerId);
        
        if (!customer) {
            throw new Error('Customer not found');
        }
        
        if (customer.status !== 'active') {
            throw new Error('Customer account inactive');
        }
        
        // Create order
        const order = {
            id: generateId(),
            customerId: customer.id,
            customerEmail: customer.email,
            items: items,
            status: 'pending'
        };
        
        await this.saveOrder(order);
        return order;
    }
    
    async getCustomer(customerId) {
        try {
            const response = await fetch(
                `${this.customerServiceUrl}/customers/${customerId}`
            );
            
            if (!response.ok) {
                return null;
            }
            
            return response.json();
        } catch (error) {
            console.error('Failed to fetch customer:', error);
            throw new Error('Customer service unavailable');
        }
    }
}

// Customer Service (provider)
const express = require('express');
const app = express();

app.get('/customers/:id', async (req, res) => {
    const customer = await customerRepository.findById(req.params.id);
    
    if (!customer) {
        return res.status(404).json({ error: 'Customer not found' });
    }
    
    res.json({
        id: customer.id,
        email: customer.email,
        name: customer.name,
        status: customer.status
    });
});

PROS OF SYNCHRONOUS:
✓ Simple to understand
✓ Immediate response
✓ Easy to debug
✓ Natural request-response flow

CONS OF SYNCHRONOUS:
✗ Tight coupling (caller blocked)
✗ Cascade failures (A→B→C, C fails, all fail)
✗ Lower availability (all services must be up)
✗ Network latency compounds

RESILIENCE PATTERNS FOR SYNCHRONOUS:

1. TIMEOUT
   Don't wait forever
   
   ```javascript
   async function fetchWithTimeout(url, timeout = 5000) {
       const controller = new AbortController();
       const timeoutId = setTimeout(() => controller.abort(), timeout);
       
       try {
           const response = await fetch(url, { signal: controller.signal });
           clearTimeout(timeoutId);
           return response;
       } catch (error) {
           if (error.name === 'AbortError') {
               throw new Error('Request timeout');
           }
           throw error;
       }
   }
   ```

2. RETRY WITH BACKOFF
   Retry failed requests
   
   ```javascript
   async function fetchWithRetry(url, maxRetries = 3) {
       for (let i = 0; i < maxRetries; i++) {
           try {
               return await fetch(url);
           } catch (error) {
               if (i === maxRetries - 1) throw error;
               
               // Exponential backoff: 1s, 2s, 4s
               const delay = Math.pow(2, i) * 1000;
               await sleep(delay);
           }
       }
   }
   ```

3. CIRCUIT BREAKER
   Stop calling failing service
   (Covered in detail in Part 4)

4. FALLBACK
   Provide degraded functionality
   
   ```javascript
   async function getCustomer(id) {
       try {
           return await customerService.getCustomer(id);
       } catch (error) {
           console.error('Customer service down, using fallback');
           
           // Return cached data or default
           return {
               id: id,
               email: 'unknown@example.com',
               status: 'unknown'
           };
       }
   }
   ```

ASYNCHRONOUS COMMUNICATION:

EVENT-DRIVEN EXAMPLE:

Order Created Event:

// Order Service (publisher)
class OrderService {
    constructor(eventBus) {
        this.eventBus = eventBus;
    }
    
    async createOrder(customerId, items) {
        // Create order
        const order = {
            id: generateId(),
            customerId: customerId,
            items: items,
            status: 'pending',
            createdAt: new Date()
        };
        
        await this.saveOrder(order);
        
        // Publish event (fire and forget)
        await this.eventBus.publish('OrderCreated', {
            orderId: order.id,
            customerId: order.customerId,
            total: order.total,
            items: order.items
        });
        
        // Don't wait for other services
        return order;
    }
}

// Inventory Service (subscriber)
class InventoryService {
    constructor(eventBus) {
        this.eventBus = eventBus;
        
        // Subscribe to events
        this.eventBus.subscribe('OrderCreated', this.handleOrderCreated.bind(this));
    }
    
    async handleOrderCreated(event) {
        console.log('Order created, updating inventory:', event.orderId);
        
        for (const item of event.items) {
            await this.reduceStock(item.productId, item.quantity);
        }
    }
    
    async reduceStock(productId, quantity) {
        const product = await this.productRepo.findById(productId);
        product.stock -= quantity;
        await this.productRepo.save(product);
    }
}

// Email Service (subscriber)
class EmailService {
    constructor(eventBus) {
        this.eventBus = eventBus;
        this.eventBus.subscribe('OrderCreated', this.handleOrderCreated.bind(this));
    }
    
    async handleOrderCreated(event) {
        console.log('Sending order confirmation email:', event.orderId);
        
        await this.sendEmail({
            to: event.customerEmail,
            subject: 'Order Confirmation',
            body: `Your order #${event.orderId} has been placed.`
        });
    }
}

PROS OF ASYNCHRONOUS:
✓ Loose coupling (services independent)
✓ Better scalability
✓ Higher availability (don't need all services up)
✓ Natural for event-driven domains

CONS OF ASYNCHRONOUS:
✗ Complex to understand
✗ Eventual consistency
✗ Harder to debug
✗ Need message broker infrastructure

CHOOSING SYNCHRONOUS VS ASYNCHRONOUS:

USE SYNCHRONOUS WHEN:

✓ Need immediate response
  Example: Login (need to know if successful now)

✓ Query operations
  Example: Get customer details

✓ Simple request-response
  Example: Validate credit card

✓ Low latency required
  Example: Real-time pricing

USE ASYNCHRONOUS WHEN:

✓ Don't need immediate response
  Example: Send email (can happen later)

✓ Long-running operations
  Example: Video encoding

✓ Fan-out to multiple services
  Example: Order created → notify inventory, billing, shipping

✓ Event notification
  Example: User registered event

✓ Buffering/smoothing load
  Example: Handle traffic spikes

HYBRID APPROACH:

Often best to use both!

Example: E-commerce checkout

1. Synchronous: Validate customer, check inventory
   (Need immediate feedback)

2. Create order in database

3. Return success to user

4. Asynchronous: Send email, update analytics, notify warehouse
   (Can happen in background)

```javascript
async function checkout(customerId, items) {
    // Synchronous validations
    const customer = await customerService.getCustomer(customerId);
    if (!customer) throw new Error('Invalid customer');
    
    const inventory = await inventoryService.checkAvailability(items);
    if (!inventory.available) throw new Error('Out of stock');
    
    // Create order
    const order = await orderRepo.create({ customerId, items });
    
    // Async notifications (fire and forget)
    eventBus.publish('OrderCreated', { order, customer });
    
    // Return immediately
    return { orderId: order.id, status: 'pending' };
}
```

CHOREOGRAPHY VS ORCHESTRATION:

CHOREOGRAPHY (Event-driven):
No central controller
Services react to events

Order Service ──OrderCreated──→ Event Bus
                                    ↓
                    ┌───────────────┼───────────────┐
                    ↓               ↓               ↓
            Inventory         Email           Analytics
            Service          Service           Service

Each service decides what to do

Pros:
✓ Loose coupling
✓ No single point of failure
✓ Flexible

Cons:
✗ Hard to understand flow
✗ No centralized control
✗ Difficult to track progress

ORCHESTRATION (Workflow):
Central controller coordinates

                ┌──────────────────┐
                │ Order Workflow   │
                │  (Orchestrator)  │
                └────────┬─────────┘
        ┌────────────────┼────────────────┐
        ↓                ↓                ↓
  Reserve          Process          Send
  Inventory        Payment          Email

Orchestrator calls services in sequence

Pros:
✓ Clear workflow
✓ Centralized control
✓ Easy to track

Cons:
✗ Orchestrator becomes bottleneck
✗ Tight coupling to orchestrator
✗ Single point of failure

Example (AWS Step Functions - Terraform):
```hcl
# Terraform configuration for Step Functions State Machine

resource "aws_sfn_state_machine" "order_processing" {
  name     = "OrderProcessingWorkflow"
  role_arn = aws_iam_role.step_functions_role.arn

  definition = jsonencode({
    Comment = "Order Processing Workflow"
    StartAt = "ReserveInventory"
    States = {
      ReserveInventory = {
        Type     = "Task"
        Resource = aws_lambda_function.reserve_inventory.arn
        Next     = "ProcessPayment"
      }
      ProcessPayment = {
        Type     = "Task"
        Resource = aws_lambda_function.process_payment.arn
        Next     = "SendConfirmation"
      }
      SendConfirmation = {
        Type     = "Task"
        Resource = aws_lambda_function.send_email.arn
        End      = true
      }
    }
  })

  tags = {
    Environment = "production"
    Service     = "order-processing"
  }
}

# IAM role for Step Functions
resource "aws_iam_role" "step_functions_role" {
  name = "step-functions-order-processing-role"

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

# IAM policy to allow Step Functions to invoke Lambda
resource "aws_iam_role_policy" "step_functions_policy" {
  name = "step-functions-lambda-invoke"
  role = aws_iam_role.step_functions_role.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Action = "lambda:InvokeFunction"
      Resource = [
        aws_lambda_function.reserve_inventory.arn,
        aws_lambda_function.process_payment.arn,
        aws_lambda_function.send_email.arn
      ]
    }]
  })
}

# Lambda functions (simplified)
resource "aws_lambda_function" "reserve_inventory" {
  filename      = "reserve_inventory.zip"
  function_name = "ReserveInventory"
  role          = aws_iam_role.lambda_role.arn
  handler       = "index.handler"
  runtime       = "nodejs18.x"
}

resource "aws_lambda_function" "process_payment" {
  filename      = "process_payment.zip"
  function_name = "ProcessPayment"
  role          = aws_iam_role.lambda_role.arn
  handler       = "index.handler"
  runtime       = "nodejs18.x"
}

resource "aws_lambda_function" "send_email" {
  filename      = "send_email.zip"
  function_name = "SendEmail"
  role          = aws_iam_role.lambda_role.arn
  handler       = "index.handler"
  runtime       = "nodejs18.x"
}

# Output the state machine ARN
output "state_machine_arn" {
  value = aws_sfn_state_machine.order_processing.arn
}
```

Manual AWS Setup (Console/CLI):

**Step 1: Create IAM Role**
```bash
# Create trust policy file
cat > trust-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Service": "states.amazonaws.com"
    },
    "Action": "sts:AssumeRole"
  }]
}
EOF

# Create the role
aws iam create-role \
  --role-name StepFunctionsOrderProcessingRole \
  --assume-role-policy-document file://trust-policy.json

# Attach policy to invoke Lambda
cat > lambda-invoke-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "lambda:InvokeFunction",
    "Resource": [
      "arn:aws:lambda:us-east-1:YOUR_ACCOUNT_ID:function:ReserveInventory",
      "arn:aws:lambda:us-east-1:YOUR_ACCOUNT_ID:function:ProcessPayment",
      "arn:aws:lambda:us-east-1:YOUR_ACCOUNT_ID:function:SendEmail"
    ]
  }]
}
EOF

aws iam put-role-policy \
  --role-name StepFunctionsOrderProcessingRole \
  --policy-name LambdaInvokePolicy \
  --policy-document file://lambda-invoke-policy.json
```

**Step 2: Create State Machine Definition**
```bash
# Create state machine definition file
cat > state-machine.json <<EOF
{
  "Comment": "Order Processing Workflow",
  "StartAt": "ReserveInventory",
  "States": {
    "ReserveInventory": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:YOUR_ACCOUNT_ID:function:ReserveInventory",
      "Next": "ProcessPayment"
    },
    "ProcessPayment": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:YOUR_ACCOUNT_ID:function:ProcessPayment",
      "Next": "SendConfirmation"
    },
    "SendConfirmation": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:YOUR_ACCOUNT_ID:function:SendEmail",
      "End": true
    }
  }
}
EOF
```

**Step 3: Create Step Functions State Machine**
```bash
# Create the state machine
aws stepfunctions create-state-machine \
  --name OrderProcessingWorkflow \
  --definition file://state-machine.json \
  --role-arn arn:aws:iam::YOUR_ACCOUNT_ID:role/StepFunctionsOrderProcessingRole \
  --type STANDARD

# Get the state machine ARN (save this)
aws stepfunctions list-state-machines --query "stateMachines[?name=='OrderProcessingWorkflow'].stateMachineArn" --output text
```

**Step 4: Execute the Workflow**
```bash
# Start execution with input
aws stepfunctions start-execution \
  --state-machine-arn arn:aws:states:us-east-1:YOUR_ACCOUNT_ID:stateMachine:OrderProcessingWorkflow \
  --name execution-$(date +%s) \
  --input '{"orderId": "12345", "customerId": "67890", "items": [{"productId": "ABC", "quantity": 2}]}'

# Check execution status
aws stepfunctions list-executions \
  --state-machine-arn arn:aws:states:us-east-1:YOUR_ACCOUNT_ID:stateMachine:OrderProcessingWorkflow
```

**Via AWS Console:**
1. Go to AWS Step Functions console
2. Click "Create state machine"
3. Choose "Write your workflow in code"
4. Paste the JSON definition from state-machine.json
5. Click "Next"
6. Name: "OrderProcessingWorkflow"
7. Select or create IAM role with Lambda invoke permissions
8. Click "Create state machine"
9. Click "Start execution" to test

AWS STEP FUNCTIONS EXPLAINED:

AWS Step Functions is a serverless orchestration service that coordinates 
distributed applications and microservices using visual workflows.

KEY FEATURES:

1. STATE MACHINE DEFINITION
   Define workflows as state machines using JSON
   
   States can be:
   ├─ Task: Execute a Lambda function, ECS task, or AWS service
   ├─ Choice: Branch based on conditions
   ├─ Parallel: Execute branches in parallel
   ├─ Wait: Delay for specified time
   ├─ Pass: Pass input to output
   ├─ Fail/Succeed: End execution
   └─ Map: Process array items in parallel

2. AUTOMATIC ERROR HANDLING
   Built-in retry and error handling
   
   ```javascript
   "ProcessPayment": {
     "Type": "Task",
     "Resource": "arn:aws:lambda:...:function:ProcessPayment",
     "Retry": [
       {
         "ErrorEquals": ["PaymentTimeoutError"],
         "IntervalSeconds": 2,
         "MaxAttempts": 3,
         "BackoffRate": 2
       }
     ],
     "Catch": [
       {
         "ErrorEquals": ["PaymentFailedError"],
         "Next": "RefundInventory"
       }
     ],
     "Next": "SendConfirmation"
   }
   ```

3. VISUAL WORKFLOW
   AWS Console shows workflow diagram
   Track execution in real-time
   See which steps completed/failed

4. INTEGRATION WITH AWS SERVICES
   Can orchestrate:
   ├─ Lambda functions
   ├─ ECS/Fargate tasks
   ├─ SQS/SNS
   ├─ DynamoDB
   ├─ API Gateway
   ├─ EventBridge
   └─ 200+ AWS services

5. EXECUTION HISTORY
   Complete audit trail of all executions
   Debug failures by seeing exact state

STEP FUNCTIONS USE CASES:

✓ Order processing workflows
✓ Data processing pipelines
✓ ETL orchestration
✓ Microservice coordination
✓ Human approval workflows
✓ IT automation

BENEFITS:

✓ Serverless (no infrastructure to manage)
✓ Automatic scaling
✓ Built-in error handling
✓ Pay per execution
✓ Visual monitoring
✓ Reliable coordination

EXAMPLE WITH ERROR HANDLING (Terraform):

```hcl
# Complete order processing workflow with error handling

resource "aws_sfn_state_machine" "order_processing_advanced" {
  name     = "EcommerceOrderProcessing"
  role_arn = aws_iam_role.step_functions_advanced_role.arn

  definition = jsonencode({
    Comment = "E-commerce Order Processing with Error Handling"
    StartAt = "ValidateOrder"
    States = {
      ValidateOrder = {
        Type     = "Task"
        Resource = aws_lambda_function.validate_order.arn
        Next     = "CheckInventory"
      }
      
      CheckInventory = {
        Type     = "Task"
        Resource = aws_lambda_function.check_inventory.arn
        Next     = "InventoryAvailable?"
      }
      
      "InventoryAvailable?" = {
        Type = "Choice"
        Choices = [{
          Variable      = "$.inventoryAvailable"
          BooleanEquals = true
          Next          = "ReserveInventory"
        }]
        Default = "NotifyOutOfStock"
      }
      
      ReserveInventory = {
        Type     = "Task"
        Resource = aws_lambda_function.reserve_inventory.arn
        Next     = "ProcessPayment"
        Catch = [{
          ErrorEquals = ["States.ALL"]
          Next        = "HandleReservationFailure"
        }]
      }
      
      ProcessPayment = {
        Type     = "Task"
        Resource = aws_lambda_function.process_payment.arn
        Retry = [{
          ErrorEquals     = ["PaymentTimeoutError"]
          IntervalSeconds = 2
          MaxAttempts     = 3
          BackoffRate     = 2
        }]
        Catch = [{
          ErrorEquals = ["PaymentFailedError"]
          Next        = "ReleaseInventory"
        }]
        Next = "FulfillOrder"
      }
      
      FulfillOrder = {
        Type = "Parallel"
        Branches = [
          {
            StartAt = "SendConfirmationEmail"
            States = {
              SendConfirmationEmail = {
                Type     = "Task"
                Resource = aws_lambda_function.send_email.arn
                End      = true
              }
            }
          },
          {
            StartAt = "CreateShipment"
            States = {
              CreateShipment = {
                Type     = "Task"
                Resource = aws_lambda_function.create_shipment.arn
                End      = true
              }
            }
          },
          {
            StartAt = "UpdateAnalytics"
            States = {
              UpdateAnalytics = {
                Type     = "Task"
                Resource = aws_lambda_function.update_analytics.arn
                End      = true
              }
            }
          }
        ]
        Next = "OrderComplete"
      }
      
      ReleaseInventory = {
        Type     = "Task"
        Resource = aws_lambda_function.release_inventory.arn
        Next     = "NotifyPaymentFailed"
      }
      
      NotifyPaymentFailed = {
        Type     = "Task"
        Resource = aws_lambda_function.send_email.arn
        End      = true
      }
      
      NotifyOutOfStock = {
        Type     = "Task"
        Resource = aws_lambda_function.send_email.arn
        End      = true
      }
      
      HandleReservationFailure = {
        Type     = "Task"
        Resource = aws_lambda_function.handle_error.arn
        End      = true
      }
      
      OrderComplete = {
        Type = "Succeed"
      }
    }
  })

  logging_configuration {
    level                  = "ALL"
    include_execution_data = true
    log_destination        = "${aws_cloudwatch_log_group.step_functions_logs.arn}:*"
  }

  tags = {
    Environment = "production"
    Service     = "order-processing"
  }
}

# CloudWatch Log Group for Step Functions execution logs
resource "aws_cloudwatch_log_group" "step_functions_logs" {
  name              = "/aws/stepfunctions/ecommerce-order-processing"
  retention_in_days = 7
}

# IAM Role with enhanced permissions
resource "aws_iam_role" "step_functions_advanced_role" {
  name = "step-functions-ecommerce-role"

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

resource "aws_iam_role_policy" "step_functions_advanced_policy" {
  name = "step-functions-comprehensive-policy"
  role = aws_iam_role.step_functions_advanced_role.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = "lambda:InvokeFunction"
        Resource = [
          aws_lambda_function.validate_order.arn,
          aws_lambda_function.check_inventory.arn,
          aws_lambda_function.reserve_inventory.arn,
          aws_lambda_function.process_payment.arn,
          aws_lambda_function.send_email.arn,
          aws_lambda_function.create_shipment.arn,
          aws_lambda_function.update_analytics.arn,
          aws_lambda_function.release_inventory.arn,
          aws_lambda_function.handle_error.arn
        ]
      },
      {
        Effect = "Allow"
        Action = [
          "logs:CreateLogDelivery",
          "logs:GetLogDelivery",
          "logs:UpdateLogDelivery",
          "logs:DeleteLogDelivery",
          "logs:ListLogDeliveries",
          "logs:PutResourcePolicy",
          "logs:DescribeResourcePolicies",
          "logs:DescribeLogGroups"
        ]
        Resource = "*"
      }
    ]
  })
}

# Outputs
output "advanced_state_machine_arn" {
  value       = aws_sfn_state_machine.order_processing_advanced.arn
  description = "ARN of the advanced order processing state machine"
}

output "state_machine_execution_url" {
  value       = "https://console.aws.amazon.com/states/home?region=${data.aws_region.current.name}#/statemachines/${aws_sfn_state_machine.order_processing_advanced.arn}/executions"
  description = "Console URL to view executions"
}
```

Manual AWS Setup (Detailed Steps):

**Step 1: Create All Lambda Functions First**
```bash
# Create placeholder Lambda functions
for func in ValidateOrder CheckInventory ReserveInventory ProcessPayment \
            SendEmail CreateShipment UpdateAnalytics ReleaseInventory HandleError; do
  
  # Create function code
  cat > ${func}.js <<'EOF'
exports.handler = async (event) => {
    console.log('Event:', JSON.stringify(event));
    return {
        statusCode: 200,
        body: JSON.stringify(event)
    };
};
EOF
  
  # Zip it
  zip ${func}.zip ${func}.js
  
  # Create Lambda function
  aws lambda create-function \
    --function-name ${func} \
    --runtime nodejs18.x \
    --role arn:aws:iam::YOUR_ACCOUNT_ID:role/lambda-execution-role \
    --handler ${func}.handler \
    --zip-file fileb://${func}.zip
    
done
```

**Step 2: Create Enhanced IAM Role**
```bash
# Create trust policy
cat > trust-policy-advanced.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Service": "states.amazonaws.com"
    },
    "Action": "sts:AssumeRole"
  }]
}
EOF

# Create role
aws iam create-role \
  --role-name StepFunctionsEcommerceRole \
  --assume-role-policy-document file://trust-policy-advanced.json

# Create comprehensive policy
cat > step-functions-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "lambda:InvokeFunction",
      "Resource": "arn:aws:lambda:us-east-1:YOUR_ACCOUNT_ID:function:*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogDelivery",
        "logs:GetLogDelivery",
        "logs:UpdateLogDelivery",
        "logs:DeleteLogDelivery",
        "logs:ListLogDeliveries",
        "logs:PutLogEvents",
        "logs:CreateLogGroup",
        "logs:CreateLogStream"
      ],
      "Resource": "*"
    }
  ]
}
EOF

aws iam put-role-policy \
  --role-name StepFunctionsEcommerceRole \
  --policy-name ComprehensivePolicy \
  --policy-document file://step-functions-policy.json
```

**Step 3: Create CloudWatch Log Group**
```bash
aws logs create-log-group \
  --log-group-name /aws/stepfunctions/ecommerce-order-processing
```

**Step 4: Create State Machine Definition**
```bash
cat > ecommerce-workflow.json <<'EOF'
{
  "Comment": "E-commerce Order Processing with Error Handling",
  "StartAt": "ValidateOrder",
  "States": {
    "ValidateOrder": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:YOUR_ACCOUNT_ID:function:ValidateOrder",
      "Next": "CheckInventory"
    },
    "CheckInventory": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:YOUR_ACCOUNT_ID:function:CheckInventory",
      "Next": "InventoryAvailable?"
    },
    "InventoryAvailable?": {
      "Type": "Choice",
      "Choices": [{
        "Variable": "$.inventoryAvailable",
        "BooleanEquals": true,
        "Next": "ReserveInventory"
      }],
      "Default": "NotifyOutOfStock"
    },
    "ReserveInventory": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:YOUR_ACCOUNT_ID:function:ReserveInventory",
      "Next": "ProcessPayment",
      "Catch": [{
        "ErrorEquals": ["States.ALL"],
        "Next": "HandleReservationFailure"
      }]
    },
    "ProcessPayment": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:YOUR_ACCOUNT_ID:function:ProcessPayment",
      "Retry": [{
        "ErrorEquals": ["PaymentTimeoutError"],
        "IntervalSeconds": 2,
        "MaxAttempts": 3,
        "BackoffRate": 2
      }],
      "Catch": [{
        "ErrorEquals": ["PaymentFailedError"],
        "Next": "ReleaseInventory"
      }],
      "Next": "FulfillOrder"
    },
    "FulfillOrder": {
      "Type": "Parallel",
      "Branches": [
        {
          "StartAt": "SendConfirmationEmail",
          "States": {
            "SendConfirmationEmail": {
              "Type": "Task",
              "Resource": "arn:aws:lambda:us-east-1:YOUR_ACCOUNT_ID:function:SendEmail",
              "End": true
            }
          }
        },
        {
          "StartAt": "CreateShipment",
          "States": {
            "CreateShipment": {
              "Type": "Task",
              "Resource": "arn:aws:lambda:us-east-1:YOUR_ACCOUNT_ID:function:CreateShipment",
              "End": true
            }
          }
        },
        {
          "StartAt": "UpdateAnalytics",
          "States": {
            "UpdateAnalytics": {
              "Type": "Task",
              "Resource": "arn:aws:lambda:us-east-1:YOUR_ACCOUNT_ID:function:UpdateAnalytics",
              "End": true
            }
          }
        }
      ],
      "Next": "OrderComplete"
    },
    "ReleaseInventory": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:YOUR_ACCOUNT_ID:function:ReleaseInventory",
      "Next": "NotifyPaymentFailed"
    },
    "NotifyPaymentFailed": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:YOUR_ACCOUNT_ID:function:SendEmail",
      "End": true
    },
    "NotifyOutOfStock": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:YOUR_ACCOUNT_ID:function:SendEmail",
      "End": true
    },
    "HandleReservationFailure": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:YOUR_ACCOUNT_ID:function:HandleError",
      "End": true
    },
    "OrderComplete": {
      "Type": "Succeed"
    }
  }
}
EOF

# Replace YOUR_ACCOUNT_ID with actual account ID
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
sed -i "s/YOUR_ACCOUNT_ID/${ACCOUNT_ID}/g" ecommerce-workflow.json
```

**Step 5: Create State Machine with Logging**
```bash
aws stepfunctions create-state-machine \
  --name EcommerceOrderProcessing \
  --definition file://ecommerce-workflow.json \
  --role-arn arn:aws:iam::${ACCOUNT_ID}:role/StepFunctionsEcommerceRole \
  --type STANDARD \
  --logging-configuration level=ALL,includeExecutionData=true,destinations=[{cloudWatchLogsLogGroup={logGroupArn="arn:aws:logs:us-east-1:${ACCOUNT_ID}:log-group:/aws/stepfunctions/ecommerce-order-processing:*"}}]
```

**Step 6: Test the Workflow**
```bash
# Get state machine ARN
STATE_MACHINE_ARN=$(aws stepfunctions list-state-machines \
  --query "stateMachines[?name=='EcommerceOrderProcessing'].stateMachineArn" \
  --output text)

# Start execution with test data
aws stepfunctions start-execution \
  --state-machine-arn $STATE_MACHINE_ARN \
  --name "test-execution-$(date +%s)" \
  --input '{
    "orderId": "ORD-12345",
    "customerId": "CUST-67890",
    "items": [
      {"productId": "PROD-001", "quantity": 2, "price": 29.99},
      {"productId": "PROD-002", "quantity": 1, "price": 49.99}
    ],
    "inventoryAvailable": true
  }'

# Monitor execution
aws stepfunctions describe-execution \
  --execution-arn <execution-arn-from-previous-command>

# View logs
aws logs tail /aws/stepfunctions/ecommerce-order-processing --follow
```

**Via AWS Console (Step-by-Step):**
1. **Navigate**: AWS Console → Step Functions
2. **Create**: Click "Create state machine"
3. **Choose authoring method**: Select "Write your workflow in code"
4. **Select type**: Choose "Standard"
5. **Definition**: Paste content from ecommerce-workflow.json
6. **Visual check**: Review the workflow diagram that appears
7. **Next**: Click "Next"
8. **Name**: Enter "EcommerceOrderProcessing"
9. **Permissions**: 
   - Select "Create new role" or
   - Choose "StepFunctionsEcommerceRole" (if already created)
10. **Logging**: 
    - Enable "Log level: ALL"
    - Check "Include execution data"
    - Select log group: /aws/stepfunctions/ecommerce-order-processing
11. **Create**: Click "Create state machine"
12. **Test**: 
    - Click "Start execution"
    - Paste test input JSON
    - Click "Start execution"
    - Watch the visual execution flow in real-time
```

ALTERNATIVE AWS ORCHESTRATION SERVICES:

1. AWS STEP FUNCTIONS (Workflow Orchestration)
   Best for: Business workflows, multi-step processes
   
2. AMAZON SWF (Simple Workflow Service)
   Legacy service, being replaced by Step Functions
   
3. AWS GLUE WORKFLOWS (ETL Orchestration)
   Best for: Data processing pipelines
   
4. AMAZON MWAA (Managed Apache Airflow)
   Best for: Complex data pipelines, scheduling

WHEN TO USE EACH:

Choreography:
✓ Simple workflows
✓ Loose coupling important
✓ Independent services
✓ Event notification

Orchestration:
✓ Complex workflows
✓ Need transaction-like behavior
✓ Need to track progress
✓ Business process management
```

---

## Part 2 Summary

You've learned about microservices architecture fundamentals:

**Key Takeaways:**

✅ **Microservices** structure applications as small, independent services  
✅ **Use microservices** for large teams, complex apps, independent deployment needs  
✅ **Start with monolith** for small teams, MVPs, unclear requirements  
✅ **Domain-Driven Design** helps identify service boundaries via bounded contexts  
✅ **Bounded contexts** map to microservices (one context = one service)  
✅ **Aggregates** define transaction boundaries within services  
✅ **Synchronous communication** (REST) for immediate responses and queries  
✅ **Asynchronous communication** (events) for loose coupling and scalability  
✅ **Choreography** uses events with no central control  
✅ **Orchestration** uses central workflow coordinator

**Decision Framework:**
- **Need immediate response?** → Synchronous (REST)
- **Long-running operation?** → Asynchronous (events)
- **Simple flow?** → Choreography
- **Complex workflow?** → Orchestration

**Next in Chapter 6:**
- Part 3: Microservices Core Components (API Gateway, Service Discovery, Service Mesh)
