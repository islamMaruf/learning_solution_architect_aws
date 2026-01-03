# Chapter 6: Architectural Styles and Microservices
## Part 1: Traditional Architectural Styles

### Introduction to Architectural Styles

```
┌────────────────────────────────────────────────────────────────┐
│              ARCHITECTURAL STYLES                               │
└────────────────────────────────────────────────────────────────┘

ARCHITECTURAL STYLE = High-level structural pattern for systems

Like architectural styles in buildings:
├─ Gothic (pointed arches, flying buttresses)
├─ Modern (clean lines, minimalism)
├─ Victorian (ornate details, asymmetry)
└─ Each has defining characteristics

Software architectural styles:
├─ Client-Server (distributed responsibilities)
├─ Layered (organized in tiers)
├─ Microservices (small, independent services)
└─ Each has trade-offs and use cases

WHY ARCHITECTURAL STYLES MATTER:

1. SHARED VOCABULARY
   Team understands "we're using microservices"
   No need to explain entire structure

2. PROVEN PATTERNS
   Styles have been battle-tested
   Learn from others' experiences

3. TRADE-OFF AWARENESS
   Each style has strengths/weaknesses
   Choose based on requirements

4. CONSISTENT DECISIONS
   Style guides subsequent choices
   Maintains coherence

5. REUSABLE SOLUTIONS
   Similar problems, similar solutions
   Don't reinvent the wheel

REAL-WORLD ANALOGY:

Restaurant Styles:
├─ Fast Food (McDonald's)
│  └─ Standardized, fast, consistent, low cost
├─ Fine Dining (Michelin star)
│  └─ Custom, slow, unique, expensive
└─ Buffet
   └─ Self-service, variety, moderate

Software is similar:
├─ Monolith (Fast food kitchen)
│  └─ Everything in one place, simple, tight coupling
├─ Microservices (Restaurant chain)
│  └─ Independent kitchens, complex coordination, flexibility
└─ SOA (Shopping mall food court)
   └─ Shared resources, coordinated services, medium complexity

KEY QUALITY ATTRIBUTES AFFECTED BY STYLE:

PERFORMANCE:
How fast does system respond?

SCALABILITY:
Can system handle growth?

MAINTAINABILITY:
How easy to modify/fix?

AVAILABILITY:
System uptime percentage?

SECURITY:
How well protected from threats?

DEPLOYABILITY:
How easy to release changes?

TESTABILITY:
How easy to verify correctness?

DIFFERENT STYLES OPTIMIZE FOR DIFFERENT ATTRIBUTES:

Monolith:
✓ Performance (low latency)
✓ Simplicity (easy to understand)
✗ Scalability (limited)
✗ Deployability (all-or-nothing)

Microservices:
✓ Scalability (independent scaling)
✓ Deployability (independent releases)
✗ Performance (network overhead)
✗ Complexity (distributed system challenges)

EVOLUTION OF ARCHITECTURAL STYLES:

1960s-1970s: Mainframe (centralized)
1980s-1990s: Client-Server (distributed)
1990s-2000s: N-Tier, SOA (layered services)
2000s-2010s: Cloud, Microservices (distributed, scalable)
2020s: Serverless, Edge (event-driven, distributed)

Trend: Increasing distribution and specialization
```

### Client-Server Architecture

```
┌────────────────────────────────────────────────────────────────┐
│              CLIENT-SERVER ARCHITECTURE                         │
└────────────────────────────────────────────────────────────────┘

CLIENT-SERVER = Separation of client and server responsibilities

BASIC PATTERN:

┌──────────────┐                    ┌──────────────┐
│   Client     │────── Request ────→│    Server    │
│              │                    │              │
│ (Presentation│←──── Response ─────│  (Business   │
│   Logic)     │                    │   Logic +    │
└──────────────┘                    │   Data)      │
                                    └──────────────┘

CLIENT RESPONSIBILITIES:
├─ User interface
├─ User input handling
├─ Display results
└─ Some validation

SERVER RESPONSIBILITIES:
├─ Business logic
├─ Data storage
├─ Authentication
└─ Data processing

REAL-WORLD ANALOGY:

Restaurant:
├─ Client: Customer
│  └─ Reads menu, places order, receives food
└─ Server: Kitchen + Waiter
   └─ Takes order, cooks, delivers

Benefits:
✓ Customer doesn't need to know cooking
✓ Kitchen can serve many customers
✓ Can upgrade kitchen without affecting customers

TYPES OF CLIENTS:

1. THIN CLIENT
   Minimal logic on client
   Most work on server
   
   Example: Web browser
   ├─ Just renders HTML
   ├─ Server does everything
   └─ Client is "dumb terminal"
   
   Pros:
   ✓ Easy updates (server-side)
   ✓ Low client requirements
   ✓ Centralized control
   
   Cons:
   ✗ Network dependent
   ✗ Server load
   ✗ Limited offline capability

2. THICK CLIENT
   Substantial logic on client
   Less reliance on server
   
   Example: Desktop application
   ├─ Local processing
   ├─ Server for data only
   └─ Rich UI capabilities
   
   Pros:
   ✓ Better performance
   ✓ Offline capability
   ✓ Reduced server load
   
   Cons:
   ✗ Harder to update
   ✗ Inconsistent versions
   ✗ Higher client requirements

3. HYBRID CLIENT
   Mix of both approaches
   
   Example: Modern web app (SPA)
   ├─ Client: UI + some logic
   ├─ Server: API + data
   └─ Balance between thin/thick
   
   React/Angular/Vue apps:
   ```javascript
   // Client-side logic
   function validateEmail(email) {
       return /\S+@\S+\.\S+/.test(email);
   }
   
   // But server validates too
   async function submitForm(data) {
       // Client validation
       if (!validateEmail(data.email)) {
           return { error: 'Invalid email' };
       }
       
       // Server validation + processing
       const response = await fetch('/api/submit', {
           method: 'POST',
           body: JSON.stringify(data)
       });
       
       return response.json();
   }
   ```

CLIENT-SERVER VARIANTS:

2-TIER ARCHITECTURE:

┌──────────────┐          ┌──────────────┐
│   Client     │←────────→│   Database   │
│              │          │    Server    │
│ Presentation │          │   (Data +    │
│ + Business   │          │   Storage)   │
└──────────────┘          └──────────────┘

Example: Desktop app directly querying database

Pros:
✓ Simple architecture
✓ Fast (direct connection)

Cons:
✗ Business logic duplicated across clients
✗ Security concerns (clients access DB)
✗ Hard to maintain

3-TIER ARCHITECTURE:

┌──────────────┐          ┌──────────────┐          ┌──────────────┐
│ Presentation │───────→│  Application │───────→│   Database   │
│    Tier      │          │     Tier     │          │     Tier     │
│              │          │              │          │              │
│   (Client)   │          │  (Business   │          │   (Data)     │
└──────────────┘          │   Logic)     │          └──────────────┘
                          └──────────────┘

Tiers:
1. Presentation: User interface
2. Application: Business logic
3. Data: Database

Example: Web application

┌─────────────┐
│   Browser   │ Presentation Tier
└──────┬──────┘
       ↓
┌─────────────┐
│ Web Server  │
│ (Node.js,   │ Application Tier
│  Express)   │
└──────┬──────┘
       ↓
┌─────────────┐
│  Database   │
│ (PostgreSQL)│ Data Tier
└─────────────┘

Implementation:

// Application Tier (Node.js/Express)
const express = require('express');
const app = express();
const db = require('./database');

// Business logic
app.post('/api/orders', async (req, res) => {
    const { userId, items } = req.body;
    
    // Validate
    if (!items || items.length === 0) {
        return res.status(400).json({ error: 'No items' });
    }
    
    // Calculate total
    let total = 0;
    for (const item of items) {
        const product = await db.getProduct(item.productId);
        total += product.price * item.quantity;
    }
    
    // Apply discount
    const discount = await db.getUserDiscount(userId);
    total = total * (1 - discount);
    
    // Create order
    const order = await db.createOrder({
        userId,
        items,
        total,
        status: 'pending'
    });
    
    res.json(order);
});

app.listen(3000);

// Data Tier (Database queries)
class Database {
    async getProduct(productId) {
        return this.query(
            'SELECT * FROM products WHERE id = $1',
            [productId]
        );
    }
    
    async getUserDiscount(userId) {
        const user = await this.query(
            'SELECT discount FROM users WHERE id = $1',
            [userId]
        );
        return user.discount || 0;
    }
    
    async createOrder(orderData) {
        return this.query(
            'INSERT INTO orders (user_id, total, status) VALUES ($1, $2, $3) RETURNING *',
            [orderData.userId, orderData.total, orderData.status]
        );
    }
}

// Presentation Tier (React)
function OrderPage() {
    const [cart, setCart] = useState([]);
    
    async function checkout() {
        const response = await fetch('/api/orders', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
                userId: getCurrentUser().id,
                items: cart
            })
        });
        
        const order = await response.json();
        alert(`Order created: ${order.id}`);
    }
    
    return (
        <div>
            <CartItems items={cart} />
            <button onClick={checkout}>Checkout</button>
        </div>
    );
}

ADVANTAGES OF CLIENT-SERVER:

✓ SEPARATION OF CONCERNS
  Each side has clear responsibilities
  
✓ CENTRALIZED CONTROL
  Server manages business rules
  
✓ SCALABILITY
  Can add more servers
  
✓ SECURITY
  Sensitive logic on server
  
✓ MAINTAINABILITY
  Update server without touching clients
  
✓ RESOURCE SHARING
  Multiple clients share server resources

DISADVANTAGES:

✗ NETWORK DEPENDENCY
  Requires reliable connection
  
✗ SERVER BOTTLENECK
  Server can become overloaded
  
✗ SINGLE POINT OF FAILURE
  Server down = system down
  
✗ LATENCY
  Network round-trips

USE CASES:

GOOD FOR:
✓ Web applications
✓ Mobile apps with backend
✓ Enterprise systems
✓ Multi-user applications
✓ Data-intensive applications

NOT IDEAL FOR:
✗ Offline-first apps
✗ Peer-to-peer systems
✗ Real-time gaming (needs lower latency)
✗ Edge computing scenarios

MODERN CLIENT-SERVER (REST API):

// Server (API)
app.get('/api/products', async (req, res) => {
    const products = await db.getAllProducts();
    res.json(products);
});

app.get('/api/products/:id', async (req, res) => {
    const product = await db.getProduct(req.params.id);
    res.json(product);
});

app.post('/api/products', async (req, res) => {
    const product = await db.createProduct(req.body);
    res.json(product);
});

// Client (React)
async function fetchProducts() {
    const response = await fetch('/api/products');
    return response.json();
}

async function createProduct(productData) {
    const response = await fetch('/api/products', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(productData)
    });
    return response.json();
}

STATELESS vs STATEFUL SERVER:

STATELESS (RESTful):
Server doesn't remember client between requests
Each request contains all necessary information

// Every request includes auth token
fetch('/api/products', {
    headers: {
        'Authorization': 'Bearer ' + token
    }
});

Pros:
✓ Easier to scale (no session affinity)
✓ Better reliability
✓ Load balancer friendly

STATEFUL:
Server maintains session for client

// Server remembers logged-in user
app.use(session({
    secret: 'secret-key',
    resave: false,
    saveUninitialized: true
}));

app.post('/login', (req, res) => {
    req.session.userId = user.id;
    res.json({ success: true });
});

app.get('/api/profile', (req, res) => {
    const userId = req.session.userId; // Remembered!
    const user = db.getUser(userId);
    res.json(user);
});

Pros:
✓ Simpler client
✓ Better performance (less data per request)

Cons:
✗ Harder to scale
✗ Session management complexity
```

### Layered (N-Tier) Architecture

```
┌────────────────────────────────────────────────────────────────┐
│              LAYERED ARCHITECTURE                               │
└────────────────────────────────────────────────────────────────┘

LAYERED ARCHITECTURE = Organize system into horizontal layers

Each layer:
├─ Has specific responsibility
├─ Depends only on layer below
├─ Provides services to layer above
└─ Can be replaced independently

CLASSIC 4-LAYER ARCHITECTURE:

┌─────────────────────────────────────────────┐
│         PRESENTATION LAYER                  │
│  (UI, Controllers, Views)                   │
└─────────────────┬───────────────────────────┘
                  ↓
┌─────────────────────────────────────────────┐
│         BUSINESS LOGIC LAYER                │
│  (Services, Domain Logic, Workflows)        │
└─────────────────┬───────────────────────────┘
                  ↓
┌─────────────────────────────────────────────┐
│         DATA ACCESS LAYER                   │
│  (Repositories, DAOs, ORM)                  │
└─────────────────┬───────────────────────────┘
                  ↓
┌─────────────────────────────────────────────┐
│         DATABASE LAYER                      │
│  (SQL Database, NoSQL, Files)               │
└─────────────────────────────────────────────┘

REAL-WORLD ANALOGY:

Company Organization:
├─ Customer Service (Presentation)
│  └─ Interacts with customers
├─ Management (Business Logic)
│  └─ Makes decisions, enforces rules
├─ Administration (Data Access)
│  └─ Manages records and filing
└─ Filing Room (Database)
   └─ Stores all documents

Rules:
- Customer Service doesn't directly access filing room
- Must go through proper channels
- Each layer has specific role

LAYER RESPONSIBILITIES:

1. PRESENTATION LAYER
   User interface and user interaction
   
   Responsibilities:
   ├─ Display data to user
   ├─ Capture user input
   ├─ Format/validate input
   ├─ Route requests
   └─ Handle user sessions
   
   Technologies:
   ├─ HTML/CSS/JavaScript
   ├─ React/Angular/Vue
   ├─ Mobile frameworks
   └─ Desktop UI frameworks
   
   Example (Express + React):
   ```javascript
   // Controller (Express)
   app.get('/products', async (req, res) => {
       try {
           const products = await productService.getAllProducts();
           res.json(products);
       } catch (error) {
           res.status(500).json({ error: error.message });
       }
   });
   
   // View (React)
   function ProductList() {
       const [products, setProducts] = useState([]);
       
       useEffect(() => {
           fetch('/products')
               .then(res => res.json())
               .then(data => setProducts(data));
       }, []);
       
       return (
           <div>
               {products.map(p => (
                   <ProductCard key={p.id} product={p} />
               ))}
           </div>
       );
   }
   ```

2. BUSINESS LOGIC LAYER
   Core business rules and workflows
   
   Responsibilities:
   ├─ Enforce business rules
   ├─ Validate data
   ├─ Orchestrate operations
   ├─ Transaction management
   └─ Domain logic
   
   Example:
   ```javascript
   class ProductService {
       constructor(productRepository) {
           this.productRepository = productRepository;
       }
       
       async getAllProducts() {
           return this.productRepository.findAll();
       }
       
       async createProduct(productData) {
           // Business rule: Price must be positive
           if (productData.price <= 0) {
               throw new Error('Price must be positive');
           }
           
           // Business rule: SKU must be unique
           const existing = await this.productRepository.findBySku(
               productData.sku
           );
           if (existing) {
               throw new Error('SKU already exists');
           }
           
           // Business rule: Calculate discount price
           const discountPrice = productData.price * 0.9;
           
           return this.productRepository.create({
               ...productData,
               discountPrice
           });
       }
       
       async updateStock(productId, quantity) {
           const product = await this.productRepository.findById(productId);
           
           // Business rule: Cannot have negative stock
           if (product.stock + quantity < 0) {
               throw new Error('Insufficient stock');
           }
           
           return this.productRepository.updateStock(productId, quantity);
       }
   }
   ```

3. DATA ACCESS LAYER
   Abstract database operations
   
   Responsibilities:
   ├─ CRUD operations
   ├─ Query building
   ├─ Data mapping (ORM)
   ├─ Connection management
   └─ Transaction handling
   
   Example:
   ```javascript
   class ProductRepository {
       constructor(database) {
           this.db = database;
       }
       
       async findAll() {
           return this.db.query(
               'SELECT * FROM products ORDER BY name'
           );
       }
       
       async findById(id) {
           const result = await this.db.query(
               'SELECT * FROM products WHERE id = $1',
               [id]
           );
           return result.rows[0];
       }
       
       async findBySku(sku) {
           const result = await this.db.query(
               'SELECT * FROM products WHERE sku = $1',
               [sku]
           );
           return result.rows[0];
       }
       
       async create(productData) {
           const result = await this.db.query(
               `INSERT INTO products (name, sku, price, discount_price, stock)
                VALUES ($1, $2, $3, $4, $5)
                RETURNING *`,
               [
                   productData.name,
                   productData.sku,
                   productData.price,
                   productData.discountPrice,
                   productData.stock || 0
               ]
           );
           return result.rows[0];
       }
       
       async updateStock(productId, quantity) {
           const result = await this.db.query(
               `UPDATE products
                SET stock = stock + $1
                WHERE id = $2
                RETURNING *`,
               [quantity, productId]
           );
           return result.rows[0];
       }
       
       async delete(id) {
           await this.db.query(
               'DELETE FROM products WHERE id = $1',
               [id]
           );
       }
   }
   ```

4. DATABASE LAYER
   Physical data storage
   
   ├─ SQL databases (PostgreSQL, MySQL)
   ├─ NoSQL databases (MongoDB, DynamoDB)
   ├─ File systems
   └─ External services

COMPLETE EXAMPLE (E-COMMERCE):

// Database Layer (PostgreSQL)
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    sku VARCHAR(50) UNIQUE NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    discount_price DECIMAL(10,2),
    stock INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW()
);

// Data Access Layer
class ProductRepository {
    // ... (as shown above)
}

// Business Logic Layer
class OrderService {
    constructor(productRepository, orderRepository) {
        this.productRepo = productRepository;
        this.orderRepo = orderRepository;
    }
    
    async createOrder(userId, items) {
        // Business rule: Order must have items
        if (!items || items.length === 0) {
            throw new Error('Order must have at least one item');
        }
        
        // Calculate total and check stock
        let total = 0;
        for (const item of items) {
            const product = await this.productRepo.findById(item.productId);
            
            if (!product) {
                throw new Error(`Product ${item.productId} not found`);
            }
            
            // Business rule: Check stock availability
            if (product.stock < item.quantity) {
                throw new Error(`Insufficient stock for ${product.name}`);
            }
            
            total += product.price * item.quantity;
        }
        
        // Business rule: Minimum order amount
        if (total < 10) {
            throw new Error('Minimum order amount is $10');
        }
        
        // Create order (transaction)
        const order = await this.orderRepo.create({
            userId,
            total,
            status: 'pending'
        });
        
        // Add order items and update stock
        for (const item of items) {
            await this.orderRepo.addItem(order.id, item);
            await this.productRepo.updateStock(item.productId, -item.quantity);
        }
        
        return order;
    }
}

// Presentation Layer (Express API)
const express = require('express');
const app = express();

// Dependency Injection
const db = new Database();
const productRepo = new ProductRepository(db);
const orderRepo = new OrderRepository(db);
const productService = new ProductService(productRepo);
const orderService = new OrderService(productRepo, orderRepo);

// Routes
app.get('/api/products', async (req, res) => {
    try {
        const products = await productService.getAllProducts();
        res.json(products);
    } catch (error) {
        res.status(500).json({ error: error.message });
    }
});

app.post('/api/orders', async (req, res) => {
    try {
        const { userId, items } = req.body;
        const order = await orderService.createOrder(userId, items);
        res.json(order);
    } catch (error) {
        res.status(400).json({ error: error.message });
    }
});

LAYERING PRINCIPLES:

1. DEPENDENCY RULE
   Layers depend only on layers below
   Never upward dependencies
   
   ✓ Presentation → Business Logic
   ✓ Business Logic → Data Access
   ✗ Data Access → Business Logic (WRONG!)

2. SEPARATION OF CONCERNS
   Each layer has one responsibility
   
   ✓ Presentation: Display
   ✓ Business: Logic
   ✓ Data: Storage
   ✗ Presentation doing database queries (WRONG!)

3. ABSTRACTION
   Upper layers don't know lower layer details
   
   Business Logic doesn't know:
   ├─ What database is used (SQL vs NoSQL)
   ├─ How data is stored
   └─ Database connection details
   
   Only knows: Interface (Repository methods)

4. TESTABILITY
   Can test each layer independently
   
   ```javascript
   // Mock repository for testing service
   class MockProductRepository {
       async findById(id) {
           return { id, name: 'Test Product', price: 10 };
       }
   }
   
   // Test business logic without database
   test('createOrder validates minimum amount', async () => {
       const mockRepo = new MockProductRepository();
       const service = new OrderService(mockRepo, mockOrderRepo);
       
       await expect(
           service.createOrder('user1', [])
       ).rejects.toThrow('Order must have at least one item');
   });
   ```

VARIATIONS:

CLOSED LAYERS:
Request must pass through each layer
Cannot skip layers

┌─────────────┐
│Presentation │
└──────┬──────┘
       ↓ (must go through)
┌─────────────┐
│ Business    │
└──────┬──────┘
       ↓ (must go through)
┌─────────────┐
│Data Access  │
└─────────────┘

Pros: Strict separation
Cons: Can be inefficient

OPEN LAYERS:
Can skip layers when appropriate

┌─────────────┐
│Presentation │
└──────┬──────┘
       ↓
       ├──────────────┐
       ↓              ↓ (can skip)
┌─────────────┐      ↓
│ Business    │      ↓
└──────┬──────┘      ↓
       ↓              ↓
┌──────────────────────┐
│   Data Access        │
└──────────────────────┘

Example: Presentation reads cache directly

ADVANTAGES:

✓ CLEAR ORGANIZATION
  Easy to understand structure
  
✓ MAINTAINABILITY
  Changes isolated to one layer
  
✓ REUSABILITY
  Can reuse layers (same business logic, different UI)
  
✓ TESTABILITY
  Test layers independently
  
✓ SEPARATION OF CONCERNS
  Each layer has specific job

DISADVANTAGES:

✗ PERFORMANCE OVERHEAD
  Each layer adds latency
  
✗ CASCADE OF CHANGES
  Interface changes affect all layers
  
✗ MONOLITHIC
  Often deployed as single unit
  
✗ CAN BECOME BLOATED
  "God" services doing too much

USE CASES:

GOOD FOR:
✓ Enterprise applications
✓ CRUD applications
✓ Traditional web apps
✓ Medium-sized systems
✓ Teams new to architecture

NOT IDEAL FOR:
✗ High-performance systems
✗ Microservices
✗ Real-time systems
✗ Frequently changing requirements
```

### Monolithic Architecture

```
┌────────────────────────────────────────────────────────────────┐
│              MONOLITHIC ARCHITECTURE                            │
└────────────────────────────────────────────────────────────────┘

MONOLITH = Single unified codebase and deployment unit

All components together:
├─ User interface
├─ Business logic
├─ Data access
└─ Background jobs

Deployed as one package

STRUCTURE:

┌───────────────────────────────────────────────┐
│         MONOLITHIC APPLICATION                │
│                                               │
│  ┌─────────────────────────────────────────┐ │
│  │        Presentation Layer               │ │
│  └─────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────┐ │
│  │     Business Logic Layer                │ │
│  │  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐  │ │
│  │  │Users │ │Orders│ │Invent│ │Billing│  │ │
│  │  └──────┘ └──────┘ └──────┘ └──────┘  │ │
│  └─────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────┐ │
│  │        Data Access Layer                │ │
│  └─────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────┐ │
│  │         Single Database                 │ │
│  └─────────────────────────────────────────┘ │
└───────────────────────────────────────────────┘
         ↓
    Single Deployment

REAL-WORLD ANALOGY:

Traditional Swiss Army Knife:
├─ All tools in one device
├─ Knife, screwdriver, scissors, etc.
├─ Open/close together
├─ Can't use parts separately
└─ Lose one, lose all

vs

Toolbox (Microservices):
├─ Separate tools
├─ Use independently
├─ Replace individually
└─ More flexible but more to carry

CHARACTERISTICS:

1. SINGLE CODEBASE
   All code in one repository
   
   project/
   ├── src/
   │   ├── controllers/
   │   ├── services/
   │   ├── models/
   │   └── utils/
   ├── tests/
   └── package.json

2. SINGLE DEPLOYMENT
   Deploy entire application
   One change = redeploy everything
   
   git push → Build → Test → Deploy entire app

3. SHARED DATABASE
   All modules access same database
   
   ┌──────┐  ┌──────┐  ┌──────┐
   │Users │  │Orders│  │Invent│
   └───┬──┘  └───┬──┘  └───┬──┘
       └─────────┴─────────┘
               ↓
       ┌───────────────┐
       │   Database    │
       └───────────────┘

4. TIGHT COUPLING
   Modules depend on each other
   
   OrderService → InventoryService → ProductService

EXAMPLE MONOLITHIC E-COMMERCE:

// All in one application
const express = require('express');
const app = express();
const db = require('./database');

// User Management
class UserService {
    async createUser(userData) {
        return db.query(
            'INSERT INTO users (name, email) VALUES ($1, $2)',
            [userData.name, userData.email]
        );
    }
    
    async getUser(id) {
        return db.query('SELECT * FROM users WHERE id = $1', [id]);
    }
}

// Order Management
class OrderService {
    constructor(inventoryService, userService) {
        this.inventoryService = inventoryService;
        this.userService = userService;
    }
    
    async createOrder(userId, items) {
        // Check user exists
        const user = await this.userService.getUser(userId);
        if (!user) throw new Error('User not found');
        
        // Check inventory
        for (const item of items) {
            const available = await this.inventoryService.checkStock(
                item.productId,
                item.quantity
            );
            if (!available) {
                throw new Error(`Insufficient stock for ${item.productId}`);
            }
        }
        
        // Create order (same database, same transaction)
        const order = await db.query(
            'INSERT INTO orders (user_id, total) VALUES ($1, $2) RETURNING *',
            [userId, calculateTotal(items)]
        );
        
        // Update inventory
        for (const item of items) {
            await this.inventoryService.reduceStock(
                item.productId,
                item.quantity
            );
        }
        
        return order;
    }
}

// Inventory Management
class InventoryService {
    async checkStock(productId, quantity) {
        const product = await db.query(
            'SELECT stock FROM products WHERE id = $1',
            [productId]
        );
        return product.stock >= quantity;
    }
    
    async reduceStock(productId, quantity) {
        return db.query(
            'UPDATE products SET stock = stock - $1 WHERE id = $2',
            [quantity, productId]
        );
    }
}

// All services in one app
const userService = new UserService();
const inventoryService = new InventoryService();
const orderService = new OrderService(inventoryService, userService);

// All routes in one app
app.post('/api/users', (req, res) => {
    userService.createUser(req.body);
});

app.post('/api/orders', (req, res) => {
    orderService.createOrder(req.body.userId, req.body.items);
});

app.get('/api/inventory/:id', (req, res) => {
    inventoryService.getProduct(req.params.id);
});

// Single server
app.listen(3000);

ADVANTAGES:

✓ SIMPLICITY
  Easy to understand
  One codebase, one deployment
  
✓ DEVELOPMENT SPEED (initially)
  Fast to start
  No distributed system complexity
  
✓ EASY DEBUGGING
  All code in one place
  Use debugger across entire stack
  
✓ TRANSACTIONS
  Database transactions across all modules
  ACID guarantees
  
  await db.transaction(async (trx) => {
      await trx.query('INSERT INTO orders ...');
      await trx.query('UPDATE inventory ...');
      await trx.query('INSERT INTO billing ...');
      // All succeed or all fail
  });

✓ PERFORMANCE
  No network calls between modules
  Direct method calls (fast)
  
✓ DEPLOYMENT
  Single deployment unit
  One server, one process
  
✓ TESTING
  Easier end-to-end testing
  Everything in one environment

DISADVANTAGES:

✗ SCALABILITY LIMITATIONS
  Must scale entire application
  Can't scale individual components
  
  Need more inventory capacity?
  → Must scale entire app (wasteful)
  
✗ DEPLOYMENT RISK
  Small change requires full redeploy
  Bug in one module breaks everything
  
✗ TECHNOLOGY LOCK-IN
  Stuck with one language/framework
  Can't use best tool for each job
  
✗ SLOW DEVELOPMENT (over time)
  Large codebase hard to navigate
  Changes affect many parts
  Longer build/test times
  
✗ TEAM COORDINATION
  Multiple teams editing same codebase
  Merge conflicts
  Need coordination
  
✗ FAULT ISOLATION
  One bug crashes entire system
  Memory leak in one module affects all

WHEN MONOLITHS MAKE SENSE:

✓ SMALL TEAMS
  < 10 developers
  Everyone knows the codebase
  
✓ SIMPLE APPLICATIONS
  CRUD operations
  Limited functionality
  
✓ EARLY STAGE/MVPS
  Need to move fast
  Requirements unclear
  
✓ LIMITED TRAFFIC
  Thousands, not millions of users
  
✓ TIGHT COUPLING REQUIRED
  Features highly interdependent
  
✓ LIMITED RESOURCES
  No DevOps expertise
  Small infrastructure budget

EXAMPLES OF SUCCESSFUL MONOLITHS:

├─ Basecamp (project management)
│  └─ Ruby on Rails monolith, millions of users
│  └─ "Microservices don't make sense for us"
│
├─ Shopify (e-commerce platform)
│  └─ Started as monolith, still partially monolithic
│  └─ Core is Ruby on Rails monolith
│
└─ Stack Overflow
   └─ .NET monolith serving 100+ million users
   └─ "Boring technology choice" worked well

Quote: "You're not Google. You're probably not even close."
Don't over-engineer based on problems you don't have.

MONOLITH-FIRST APPROACH:

Martin Fowler recommends:
1. Start with well-structured monolith
2. Learn the domain
3. Find natural boundaries
4. Split into microservices later (if needed)

"Almost all successful microservice stories have started with a 
monolith that got too big and was broken up."

MODULAR MONOLITH:

Best of both worlds:
├─ Single deployment (monolith benefit)
├─ Clear module boundaries (microservice benefit)
└─ Can extract modules later

Structure:
project/
├── modules/
│   ├── users/
│   │   ├── service.js
│   │   ├── repository.js
│   │   └── routes.js
│   ├── orders/
│   │   ├── service.js
│   │   ├── repository.js
│   │   └── routes.js
│   └── inventory/
│       ├── service.js
│       ├── repository.js
│       └── routes.js
└── main.js

Rules:
- Modules communicate via interfaces
- No direct database access across modules
- Clear ownership
- Can extract to microservice later

// Modules communicate via interfaces
// orders/service.js
class OrderService {
    constructor(inventoryInterface) {
        this.inventory = inventoryInterface; // Interface, not direct import
    }
    
    async createOrder(userId, items) {
        // Use interface method
        const available = await this.inventory.checkAvailability(items);
        if (!available) throw new Error('Out of stock');
        
        // Create order
        const order = await this.createOrderInDb(userId, items);
        
        // Update inventory via interface
        await this.inventory.reserveItems(order.id, items);
        
        return order;
    }
}

This makes future extraction easier!
```

### Service-Oriented Architecture (SOA)

```
┌────────────────────────────────────────────────────────────────┐
│         SERVICE-ORIENTED ARCHITECTURE (SOA)                     │
└────────────────────────────────────────────────────────────────┘

SOA = Architecture style where functionality is grouped into services

Services:
├─ Self-contained units
├─ Provide business functionality
├─ Communicate via well-defined interfaces
└─ Loosely coupled

EVOLUTION:

Monolith → SOA → Microservices

SOA emerged in 2000s to solve monolith problems
├─ Breaking down large systems
├─ Reusability
├─ Interoperability
└─ Flexibility

ARCHITECTURE:

┌────────────┐  ┌────────────┐  ┌────────────┐
│  Service A │  │  Service B │  │  Service C │
└─────┬──────┘  └─────┬──────┘  └─────┬──────┘
      └───────────────┴────────────────┘
                      ↓
          ┌───────────────────────┐
          │  Enterprise Service   │
          │        Bus (ESB)      │
          └───────────────────────┘
                      ↓
      ┌───────────────┴───────────────┐
      ↓               ↓               ↓
┌──────────┐    ┌──────────┐    ┌──────────┐
│ Database │    │ Database │    │ Database │
└──────────┘    └──────────┘    └──────────┘

KEY CONCEPTS:

1. SERVICES
   Discrete units of functionality
   
   Examples:
   ├─ Customer Service
   ├─ Order Service
   ├─ Inventory Service
   └─ Billing Service

2. ENTERPRISE SERVICE BUS (ESB)
   Central hub for communication
   
   Responsibilities:
   ├─ Message routing
   ├─ Protocol translation
   ├─ Data transformation
   ├─ Service orchestration
   └─ Security enforcement

3. SERVICE CONTRACTS
   Formal interface definitions
   
   Usually SOAP/WSDL:
   ```xml
   <definitions>
     <service name="OrderService">
       <port name="OrderPort" binding="tns:OrderBinding">
         <operation name="CreateOrder">
           <input message="tns:CreateOrderRequest"/>
           <output message="tns:CreateOrderResponse"/>
         </operation>
       </port>
     </service>
   </definitions>
   ```

4. SERVICE REGISTRY
   Directory of available services
   
   Services:
   ├─ Register themselves
   ├─ Publish capabilities
   └─ Discoverable by others

REAL-WORLD ANALOGY:

City Government Services:
├─ DMV (Driver's License Service)
├─ Tax Office (Tax Service)
├─ Utilities (Water, Electric Services)
└─ Building Permits (Construction Service)

Each:
├─ Independent department
├─ Specific purpose
├─ Shared data (your citizen ID)
├─ Can work together (building permit + utility setup)
└─ Communicate through official channels

ESB = City Hall (coordinates departments)

SOA PRINCIPLES:

1. STANDARDIZED SERVICE CONTRACT
   Services follow common standards
   
2. LOOSE COUPLING
   Services minimize dependencies
   
3. ABSTRACTION
   Hide internal implementation
   
4. REUSABILITY
   Services designed for reuse
   
5. AUTONOMY
   Services control their logic
   
6. STATELESSNESS
   Services don't maintain state
   
7. DISCOVERABILITY
   Services can be found and understood
   
8. COMPOSABILITY
   Services can be combined

EXAMPLE SOA IMPLEMENTATION:

// Order Service
class OrderService {
    async createOrder(orderRequest) {
        // Validate with Customer Service
        const customer = await this.callService('CustomerService', {
            operation: 'validateCustomer',
            customerId: orderRequest.customerId
        });
        
        if (!customer.isValid) {
            throw new Error('Invalid customer');
        }
        
        // Check inventory via ESB
        const inventoryCheck = await this.callService('InventoryService', {
            operation: 'checkAvailability',
            items: orderRequest.items
        });
        
        if (!inventoryCheck.available) {
            throw new Error('Items not available');
        }
        
        // Create order
        const order = await this.createOrderInDb(orderRequest);
        
        // Notify Billing Service
        await this.callService('BillingService', {
            operation: 'createInvoice',
            orderId: order.id,
            customerId: orderRequest.customerId,
            amount: order.total
        });
        
        // Notify Shipping Service
        await this.callService('ShippingService', {
            operation: 'scheduleShipment',
            orderId: order.id,
            address: orderRequest.shippingAddress
        });
        
        return order;
    }
    
    async callService(serviceName, request) {
        // Route through ESB
        return esb.route(serviceName, request);
    }
}

// Enterprise Service Bus (simplified)
class EnterpriseServiceBus {
    constructor() {
        this.services = new Map();
    }
    
    registerService(name, endpoint) {
        this.services.set(name, endpoint);
    }
    
    async route(serviceName, request) {
        const endpoint = this.services.get(serviceName);
        if (!endpoint) {
            throw new Error(`Service ${serviceName} not found`);
        }
        
        // Transform request if needed
        const transformedRequest = this.transform(request);
        
        // Route to service
        const response = await this.sendToService(endpoint, transformedRequest);
        
        // Transform response if needed
        return this.transform(response);
    }
    
    transform(data) {
        // Protocol translation, data format conversion, etc.
        return data;
    }
}

SOA vs MICROSERVICES:

┌──────────────────┬─────────────────┬─────────────────┐
│    ASPECT        │       SOA       │  MICROSERVICES  │
├──────────────────┼─────────────────┼─────────────────┤
│ Services         │ Larger          │ Smaller         │
├──────────────────┼─────────────────┼─────────────────┤
│ Communication    │ ESB (centralized│ Point-to-point  │
│                  │                 │ (decentralized) │
├──────────────────┼─────────────────┼─────────────────┤
│ Data             │ Shared database │ Database per    │
│                  │ common          │ service         │
├──────────────────┼─────────────────┼─────────────────┤
│ Deployment       │ Orchestrated    │ Independent     │
├──────────────────┼─────────────────┼─────────────────┤
│ Governance       │ Centralized     │ Decentralized   │
├──────────────────┼─────────────────┼─────────────────┤
│ Coupling         │ More coupled    │ Less coupled    │
├──────────────────┼─────────────────┼─────────────────┤
│ Team Structure   │ Separate teams  │ Cross-functional│
│                  │ per service     │ teams           │
├──────────────────┼─────────────────┼─────────────────┤
│ Technology       │ Standardized    │ Polyglot        │
└──────────────────┴─────────────────┴─────────────────┘

ADVANTAGES:

✓ REUSABILITY
  Services used by multiple applications
  
✓ INTEROPERABILITY
  Different systems communicate
  Standards-based (SOAP, XML)
  
✓ FLEXIBILITY
  Replace individual services
  
✓ MAINTAINABILITY
  Changes isolated to services

DISADVANTAGES:

✗ ESB COMPLEXITY
  Central point of failure
  Performance bottleneck
  Difficult to maintain
  
✗ OVERHEAD
  Heavy protocols (SOAP/XML)
  Slow compared to REST
  
✗ GOVERNANCE
  Too much centralized control
  Slows down changes
  
✗ TESTING
  Complex integration testing

WHEN TO USE SOA:

✓ Large enterprises with many systems
✓ Need for governance and standards
✓ Legacy system integration
✓ Regulated industries
✓ Existing investment in SOA infrastructure

NOT IDEAL FOR:

✗ Startups/small teams
✗ Greenfield projects (use microservices)
✗ Need for speed and agility
✗ Cloud-native applications
```

---

## Part 1 Summary

You've learned about traditional architectural styles:

**Key Takeaways:**

✅ **Client-Server** separates presentation from business logic and data  
✅ **3-Tier Architecture** adds application layer between client and database  
✅ **Layered Architecture** organizes system into horizontal layers with clear dependencies  
✅ **Monolithic Architecture** deploys everything as single unit (simple but limited scalability)  
✅ **Modular Monolith** provides clear boundaries while keeping deployment simple  
✅ **SOA** uses Enterprise Service Bus for service orchestration (enterprise-focused)  
✅ **Choose Monolith** for small teams, MVPs, and simple applications  
✅ **Evolve to Microservices** when monolith becomes too large or complex

**Architecture Selection Guide:**
- **Small team, simple app** → Monolith
- **Need clear organization** → Layered Architecture
- **Enterprise integration** → SOA
- **Scale and flexibility** → Microservices (next part)

**Next in Chapter 6:**
- Part 2: Microservices Architecture Fundamentals
