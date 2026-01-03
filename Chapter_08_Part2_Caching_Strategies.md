# Chapter 8: Scalability
## Part 2: Caching Strategies

### Introduction to Caching

```
┌────────────────────────────────────────────────────────────────┐
│                    CACHING                                      │
└────────────────────────────────────────────────────────────────┘

CACHING = Store frequently accessed data in fast storage

REAL-WORLD ANALOGY:

Library System:
├─ Main library (Database): All books, slow to access
├─ Personal bookshelf (Cache): Favorite books, instant access
└─ When you need a book, check bookshelf first!

WITHOUT CACHE:
User Request → Database Query (100ms) → Response
Every request hits database

WITH CACHE:
User Request → Cache Check (1ms) → Response (90% of requests)
             ↘ Database Query (100ms) → Update Cache → Response (10% of requests)

PERFORMANCE IMPROVEMENT:
├─ 100x faster response time
├─ 90% reduction in database load
└─ Better user experience

CACHE HIT RATIO:
Cache Hit Ratio = Cache Hits / Total Requests

Good cache hit ratio: 80-95%
Example: 90% hit ratio = 90% of requests served from cache

WHY CACHE?

1. SPEED
   RAM is 100x faster than disk

2. REDUCE LOAD
   Less database queries

3. COST SAVINGS
   Cheaper than scaling database

4. AVAILABILITY
   Serve requests even if database is slow

5. BETTER UX
   Faster response times

CACHE HIERARCHY:

L1 Cache (Fastest):
├─ Browser cache
├─ In-memory objects
└─ 0-1ms latency

L2 Cache (Fast):
├─ Redis/Memcached
├─ Shared across instances
└─ 1-5ms latency

L3 Cache (Medium):
├─ CDN
├─ Static content
└─ 10-100ms latency

L4 Cache (Slower):
├─ Database query cache
└─ 10-50ms latency

Origin (Slowest):
├─ Database
├─ External API
└─ 100-1000ms latency

CACHE PATTERNS:

1. CACHE-ASIDE (Lazy Loading)
   Application manages cache

   Read:
   1. Check cache
   2. If miss, query database
   3. Store in cache
   4. Return result

   Write:
   1. Write to database
   2. Invalidate cache

2. WRITE-THROUGH
   Write to cache and database simultaneously

   Write:
   1. Write to cache
   2. Cache writes to database
   3. Return success

3. WRITE-BEHIND (Write-Back)
   Write to cache, async write to database

   Write:
   1. Write to cache
   2. Return success
   3. Async write to database later

4. READ-THROUGH
   Cache manages database reads

   Read:
   1. Check cache
   2. If miss, cache loads from database
   3. Return result

CACHE INVALIDATION:

"There are only two hard things in Computer Science: 
cache invalidation and naming things." - Phil Karlton

Strategies:
1. TTL (Time To Live): Expire after X seconds
2. Manual invalidation: Delete on update
3. Event-based: Invalidate on specific events
4. Write-through: Update cache on write
```

### Application-Level Caching

```
┌────────────────────────────────────────────────────────────────┐
│              APPLICATION CACHING                                │
└────────────────────────────────────────────────────────────────┘

In-memory caching within application

```javascript
// Simple in-memory cache
class SimpleCache {
    constructor() {
        this.cache = new Map();
    }
    
    set(key, value, ttl = 3600) {
        const expiry = Date.now() + (ttl * 1000);
        this.cache.set(key, { value, expiry });
    }
    
    get(key) {
        const item = this.cache.get(key);
        
        if (!item) {
            return null; // Cache miss
        }
        
        if (Date.now() > item.expiry) {
            this.cache.delete(key); // Expired
            return null;
        }
        
        return item.value; // Cache hit
    }
    
    delete(key) {
        this.cache.delete(key);
    }
    
    clear() {
        this.cache.clear();
    }
    
    size() {
        return this.cache.size;
    }
}

// Usage
const cache = new SimpleCache();

// Set value with 1 hour TTL
cache.set('user:123', { name: 'John', email: 'john@example.com' }, 3600);

// Get value
const user = cache.get('user:123');
console.log(user); // { name: 'John', email: 'john@example.com' }

// After 1 hour
const expiredUser = cache.get('user:123');
console.log(expiredUser); // null
```

ADVANCED IN-MEMORY CACHE:

```javascript
// LRU (Least Recently Used) Cache
class LRUCache {
    constructor(maxSize = 100) {
        this.maxSize = maxSize;
        this.cache = new Map();
    }
    
    get(key) {
        if (!this.cache.has(key)) {
            return null;
        }
        
        // Move to end (most recently used)
        const value = this.cache.get(key);
        this.cache.delete(key);
        this.cache.set(key, value);
        
        return value;
    }
    
    set(key, value) {
        // Delete if exists
        if (this.cache.has(key)) {
            this.cache.delete(key);
        }
        
        // Add to end
        this.cache.set(key, value);
        
        // Evict oldest if over size
        if (this.cache.size > this.maxSize) {
            const firstKey = this.cache.keys().next().value;
            this.cache.delete(firstKey);
        }
    }
    
    has(key) {
        return this.cache.has(key);
    }
    
    delete(key) {
        this.cache.delete(key);
    }
    
    clear() {
        this.cache.clear();
    }
    
    size() {
        return this.cache.size;
    }
}

// Usage
const lruCache = new LRUCache(3);

lruCache.set('a', 1);
lruCache.set('b', 2);
lruCache.set('c', 3);
console.log(lruCache.size()); // 3

lruCache.set('d', 4); // Evicts 'a'
console.log(lruCache.get('a')); // null
console.log(lruCache.get('b')); // 2
```

CACHE-ASIDE PATTERN:

```javascript
const express = require('express');
const { Pool } = require('pg');

const app = express();
const pool = new Pool({
    host: 'localhost',
    database: 'myapp',
    user: 'postgres',
    password: 'password'
});

// Simple cache
const cache = new SimpleCache();

// Get user with caching
app.get('/users/:id', async (req, res) => {
    const userId = req.params.id;
    const cacheKey = `user:${userId}`;
    
    // 1. Check cache first
    let user = cache.get(cacheKey);
    
    if (user) {
        console.log('Cache hit!');
        return res.json({
            source: 'cache',
            data: user
        });
    }
    
    // 2. Cache miss - query database
    console.log('Cache miss - querying database');
    const result = await pool.query(
        'SELECT * FROM users WHERE id = $1',
        [userId]
    );
    
    if (result.rows.length === 0) {
        return res.status(404).json({ error: 'User not found' });
    }
    
    user = result.rows[0];
    
    // 3. Store in cache
    cache.set(cacheKey, user, 3600); // 1 hour TTL
    
    res.json({
        source: 'database',
        data: user
    });
});

// Update user - invalidate cache
app.put('/users/:id', async (req, res) => {
    const userId = req.params.id;
    const { name, email } = req.body;
    
    // 1. Update database
    const result = await pool.query(
        'UPDATE users SET name = $1, email = $2 WHERE id = $3 RETURNING *',
        [name, email, userId]
    );
    
    if (result.rows.length === 0) {
        return res.status(404).json({ error: 'User not found' });
    }
    
    // 2. Invalidate cache
    const cacheKey = `user:${userId}`;
    cache.delete(cacheKey);
    
    res.json({ data: result.rows[0] });
});

app.listen(3000);
```

MULTI-LEVEL CACHING:

```javascript
class MultiLevelCache {
    constructor() {
        this.l1Cache = new LRUCache(100); // Fast, small
        this.l2Cache = null; // Redis (configured separately)
    }
    
    async get(key) {
        // Check L1 cache (in-memory)
        let value = this.l1Cache.get(key);
        if (value) {
            console.log('L1 cache hit');
            return value;
        }
        
        // Check L2 cache (Redis)
        if (this.l2Cache) {
            value = await this.l2Cache.get(key);
            if (value) {
                console.log('L2 cache hit');
                // Promote to L1
                this.l1Cache.set(key, value);
                return value;
            }
        }
        
        console.log('Cache miss');
        return null;
    }
    
    async set(key, value, ttl) {
        // Set in both caches
        this.l1Cache.set(key, value);
        
        if (this.l2Cache) {
            await this.l2Cache.set(key, value, ttl);
        }
    }
    
    async delete(key) {
        this.l1Cache.delete(key);
        
        if (this.l2Cache) {
            await this.l2Cache.del(key);
        }
    }
}
```

CACHING COMPUTED RESULTS:

```javascript
// Memoization - cache function results
function memoize(fn) {
    const cache = new Map();
    
    return function(...args) {
        const key = JSON.stringify(args);
        
        if (cache.has(key)) {
            console.log('Returning cached result');
            return cache.get(key);
        }
        
        console.log('Computing result');
        const result = fn.apply(this, args);
        cache.set(key, result);
        
        return result;
    };
}

// Expensive calculation
function fibonacci(n) {
    if (n <= 1) return n;
    return fibonacci(n - 1) + fibonacci(n - 2);
}

// Memoized version
const memoizedFib = memoize(fibonacci);

console.time('First call');
console.log(memoizedFib(40)); // Slow
console.timeEnd('First call'); // ~1000ms

console.time('Second call');
console.log(memoizedFib(40)); // Fast
console.timeEnd('Second call'); // ~0.1ms
```

APPLICATION CACHE BEST PRACTICES:

✓ Use for frequently accessed data
✓ Set appropriate TTL
✓ Implement cache invalidation
✓ Monitor cache hit ratio
✓ Use LRU eviction for bounded cache
✓ Consider memory limits
✓ Use for read-heavy workloads
✗ Don't cache user-specific data across users
✗ Don't cache sensitive data without encryption
✗ Don't cache data that changes frequently
```

### Redis Caching

```
┌────────────────────────────────────────────────────────────────┐
│              REDIS                                              │
└────────────────────────────────────────────────────────────────┘

Redis = Remote Dictionary Server
In-memory data store

FEATURES:
├─ In-memory (super fast)
├─ Key-value store
├─ Rich data structures
├─ Persistence options
├─ Replication
├─ Pub/Sub
└─ Lua scripting

DATA STRUCTURES:

1. STRING
   Simple key-value

2. HASH
   Field-value pairs (like objects)

3. LIST
   Ordered collection

4. SET
   Unique unordered collection

5. SORTED SET
   Ordered set with scores

6. BITMAP
   Bit-level operations

7. HYPERLOGLOG
   Cardinality estimation

```javascript
const redis = require('redis');
const { promisify } = require('util');

// Create Redis client
const client = redis.createClient({
    host: 'localhost',
    port: 6379
});

// Promisify Redis commands
const getAsync = promisify(client.get).bind(client);
const setAsync = promisify(client.set).bind(client);
const delAsync = promisify(client.del).bind(client);
const existsAsync = promisify(client.exists).bind(client);
const expireAsync = promisify(client.expire).bind(client);
const ttlAsync = promisify(client.ttl).bind(client);

// STRING operations
async function stringOperations() {
    // Set value
    await setAsync('user:name', 'John Doe');
    
    // Set with expiration (EX = seconds)
    await client.set('session:abc123', 'user-data', 'EX', 3600);
    
    // Get value
    const name = await getAsync('user:name');
    console.log(name); // 'John Doe'
    
    // Set if not exists
    await client.set('counter', '0', 'NX');
    
    // Increment
    await client.incr('counter'); // 1
    await client.incr('counter'); // 2
    
    // Decrement
    await client.decr('counter'); // 1
    
    // Increment by amount
    await client.incrby('counter', 10); // 11
    
    // Check if exists
    const exists = await existsAsync('user:name');
    console.log(exists); // 1 (true)
    
    // Get TTL (time to live)
    const ttl = await ttlAsync('session:abc123');
    console.log(ttl); // ~3600
    
    // Delete
    await delAsync('user:name');
}

// HASH operations (for objects)
async function hashOperations() {
    // Set hash fields
    await client.hset('user:123', 'name', 'John Doe');
    await client.hset('user:123', 'email', 'john@example.com');
    await client.hset('user:123', 'age', '30');
    
    // Set multiple fields at once
    await client.hmset('user:456', {
        name: 'Jane Smith',
        email: 'jane@example.com',
        age: '25'
    });
    
    // Get single field
    const name = await client.hget('user:123', 'name');
    console.log(name); // 'John Doe'
    
    // Get all fields
    const user = await client.hgetall('user:123');
    console.log(user); 
    // { name: 'John Doe', email: 'john@example.com', age: '30' }
    
    // Get multiple fields
    const fields = await client.hmget('user:123', 'name', 'email');
    console.log(fields); // ['John Doe', 'john@example.com']
    
    // Check if field exists
    const hasEmail = await client.hexists('user:123', 'email');
    console.log(hasEmail); // 1 (true)
    
    // Delete field
    await client.hdel('user:123', 'age');
    
    // Increment field
    await client.hincrby('user:123', 'login_count', 1);
    
    // Get all keys
    const keys = await client.hkeys('user:123');
    console.log(keys); // ['name', 'email', 'login_count']
    
    // Get all values
    const values = await client.hvals('user:123');
    console.log(values); // ['John Doe', 'john@example.com', '1']
}

// LIST operations (queues, recent items)
async function listOperations() {
    // Push to right (end)
    await client.rpush('queue', 'task1');
    await client.rpush('queue', 'task2');
    await client.rpush('queue', 'task3');
    
    // Push to left (beginning)
    await client.lpush('queue', 'urgent-task');
    
    // Get length
    const length = await client.llen('queue');
    console.log(length); // 4
    
    // Get range
    const items = await client.lrange('queue', 0, -1);
    console.log(items); // ['urgent-task', 'task1', 'task2', 'task3']
    
    // Pop from left (FIFO queue)
    const task = await client.lpop('queue');
    console.log(task); // 'urgent-task'
    
    // Pop from right (LIFO stack)
    const lastTask = await client.rpop('queue');
    console.log(lastTask); // 'task3'
    
    // Blocking pop (wait for item)
    const result = await client.blpop('queue', 10); // Wait 10 seconds
    console.log(result); // ['queue', 'task1']
    
    // Trim list to range
    await client.ltrim('recent-posts', 0, 99); // Keep only 100 most recent
}

// SET operations (unique items)
async function setOperations() {
    // Add members
    await client.sadd('tags:post1', 'nodejs');
    await client.sadd('tags:post1', 'redis');
    await client.sadd('tags:post1', 'caching');
    
    // Add multiple members
    await client.sadd('tags:post2', 'nodejs', 'express', 'api');
    
    // Check if member exists
    const isMember = await client.sismember('tags:post1', 'nodejs');
    console.log(isMember); // 1 (true)
    
    // Get all members
    const tags = await client.smembers('tags:post1');
    console.log(tags); // ['nodejs', 'redis', 'caching']
    
    // Get count
    const count = await client.scard('tags:post1');
    console.log(count); // 3
    
    // Remove member
    await client.srem('tags:post1', 'redis');
    
    // Random member
    const randomTag = await client.srandmember('tags:post1');
    console.log(randomTag);
    
    // Pop random member
    const poppedTag = await client.spop('tags:post1');
    
    // Set operations
    const union = await client.sunion('tags:post1', 'tags:post2');
    console.log('Union:', union); // All unique tags
    
    const intersection = await client.sinter('tags:post1', 'tags:post2');
    console.log('Intersection:', intersection); // Common tags ('nodejs')
    
    const difference = await client.sdiff('tags:post1', 'tags:post2');
    console.log('Difference:', difference); // Tags only in post1
}

// SORTED SET operations (leaderboards, rankings)
async function sortedSetOperations() {
    // Add members with scores
    await client.zadd('leaderboard', 100, 'player1');
    await client.zadd('leaderboard', 250, 'player2');
    await client.zadd('leaderboard', 175, 'player3');
    
    // Add multiple members
    await client.zadd('leaderboard', 
        300, 'player4',
        225, 'player5'
    );
    
    // Get rank (0-based, lowest score first)
    const rank = await client.zrank('leaderboard', 'player2');
    console.log(rank); // 3
    
    // Get reverse rank (highest score first)
    const revRank = await client.zrevrank('leaderboard', 'player2');
    console.log(revRank); // 1
    
    // Get score
    const score = await client.zscore('leaderboard', 'player2');
    console.log(score); // '250'
    
    // Increment score
    await client.zincrby('leaderboard', 50, 'player1'); // Now 150
    
    // Get range (ascending)
    const bottom3 = await client.zrange('leaderboard', 0, 2);
    console.log(bottom3); // ['player1', 'player3', 'player5']
    
    // Get range with scores
    const top3WithScores = await client.zrevrange('leaderboard', 0, 2, 'WITHSCORES');
    console.log(top3WithScores); 
    // ['player4', '300', 'player2', '250', 'player5', '225']
    
    // Get by score range
    const midRange = await client.zrangebyscore('leaderboard', 150, 250);
    console.log(midRange); // Players with scores 150-250
    
    // Count in score range
    const count = await client.zcount('leaderboard', 150, 250);
    console.log(count);
    
    // Remove member
    await client.zrem('leaderboard', 'player1');
    
    // Remove by rank range
    await client.zremrangebyrank('leaderboard', 0, 0); // Remove lowest
    
    // Remove by score range
    await client.zremrangebyscore('leaderboard', 0, 100); // Remove scores 0-100
}
```

REDIS CACHING WRAPPER:

```javascript
class RedisCache {
    constructor(redisClient) {
        this.client = redisClient;
    }
    
    async get(key) {
        const value = await this.client.get(key);
        return value ? JSON.parse(value) : null;
    }
    
    async set(key, value, ttl = 3600) {
        const serialized = JSON.stringify(value);
        if (ttl) {
            await this.client.setex(key, ttl, serialized);
        } else {
            await this.client.set(key, serialized);
        }
    }
    
    async delete(key) {
        await this.client.del(key);
    }
    
    async deletePattern(pattern) {
        const keys = await this.client.keys(pattern);
        if (keys.length > 0) {
            await this.client.del(...keys);
        }
    }
    
    async exists(key) {
        return await this.client.exists(key);
    }
    
    async ttl(key) {
        return await this.client.ttl(key);
    }
    
    async expire(key, ttl) {
        await this.client.expire(key, ttl);
    }
}

// Usage
const cache = new RedisCache(client);

// Cache user data
await cache.set('user:123', { 
    name: 'John',
    email: 'john@example.com'
}, 3600);

// Get user data
const user = await cache.get('user:123');
console.log(user); // { name: 'John', email: 'john@example.com' }

// Delete all user caches
await cache.deletePattern('user:*');
```

REDIS WITH EXPRESS:

```javascript
const express = require('express');
const redis = require('redis');
const { Pool } = require('pg');

const app = express();
const client = redis.createClient();
const pool = new Pool({
    host: 'localhost',
    database: 'myapp'
});

const cache = new RedisCache(client);

// Middleware for caching
function cacheMiddleware(ttl = 3600) {
    return async (req, res, next) => {
        const key = `cache:${req.originalUrl}`;
        
        // Check cache
        const cachedData = await cache.get(key);
        if (cachedData) {
            console.log('Cache hit');
            return res.json({
                source: 'cache',
                data: cachedData
            });
        }
        
        // Store original json method
        const originalJson = res.json.bind(res);
        
        // Override json method to cache response
        res.json = (data) => {
            // Cache the response
            cache.set(key, data, ttl).catch(console.error);
            
            // Send response
            return originalJson({
                source: 'database',
                data
            });
        };
        
        next();
    };
}

// Use caching middleware
app.get('/users/:id', cacheMiddleware(3600), async (req, res) => {
    const userId = req.params.id;
    const result = await pool.query(
        'SELECT * FROM users WHERE id = $1',
        [userId]
    );
    
    if (result.rows.length === 0) {
        return res.status(404).json({ error: 'User not found' });
    }
    
    res.json(result.rows[0]);
});

// List with pagination (cache each page)
app.get('/posts', cacheMiddleware(600), async (req, res) => {
    const page = parseInt(req.query.page) || 1;
    const limit = 20;
    const offset = (page - 1) * limit;
    
    const result = await pool.query(
        'SELECT * FROM posts ORDER BY created_at DESC LIMIT $1 OFFSET $2',
        [limit, offset]
    );
    
    res.json({
        page,
        posts: result.rows
    });
});

// Update user - invalidate cache
app.put('/users/:id', async (req, res) => {
    const userId = req.params.id;
    const { name, email } = req.body;
    
    // Update database
    const result = await pool.query(
        'UPDATE users SET name = $1, email = $2 WHERE id = $3 RETURNING *',
        [name, email, userId]
    );
    
    // Invalidate cache
    await cache.delete(`cache:/users/${userId}`);
    
    res.json(result.rows[0]);
});

app.listen(3000);
```

REDIS PUB/SUB FOR CACHE INVALIDATION:

```javascript
// Publisher (when data changes)
async function invalidateCache(pattern) {
    const publisher = redis.createClient();
    await publisher.publish('cache-invalidation', JSON.stringify({
        pattern,
        timestamp: Date.now()
    }));
}

// Subscriber (listen for invalidation events)
const subscriber = redis.createClient();

subscriber.subscribe('cache-invalidation');

subscriber.on('message', async (channel, message) => {
    const { pattern } = JSON.parse(message);
    console.log(`Invalidating cache pattern: ${pattern}`);
    await cache.deletePattern(pattern);
});

// Usage
await invalidateCache('user:*'); // All instances will clear user caches
```

REDIS BEST PRACTICES:

✓ Use appropriate data structures
✓ Set TTL on all keys
✓ Use connection pooling
✓ Monitor memory usage
✓ Use pipelining for multiple commands
✓ Use Redis Cluster for horizontal scaling
✓ Enable persistence (AOF or RDB)
✓ Use Redis Sentinel for high availability
✓ Compress large values
✓ Use key prefixes for organization
✗ Don't store huge values (>1MB)
✗ Don't use KEYS in production (use SCAN)
✗ Don't block with long operations
```

### AWS ElastiCache

```
┌────────────────────────────────────────────────────────────────┐
│              AWS ELASTICACHE                                    │
└────────────────────────────────────────────────────────────────┘

ElastiCache = Managed Redis/Memcached

FEATURES:
├─ Fully managed
├─ Automatic failover
├─ Backups
├─ Scaling
├─ Monitoring
└─ Security (VPC, encryption)

REDIS VS MEMCACHED:

REDIS:
✓ Rich data structures
✓ Persistence
✓ Replication
✓ Pub/Sub
✓ Lua scripting
✓ Transactions
✓ Sorted sets

MEMCACHED:
✓ Simple key-value
✓ Multi-threaded
✓ Slightly faster for simple operations
✗ No persistence
✗ No replication
✗ No data structures

RECOMMENDATION: Use Redis unless you need multi-threading

**Infrastructure as Code (Terraform):**

```hcl
# terraform/elasticache.tf

# Data source for VPC and subnets
data "aws_vpc" "main" {
  tags = {
    Name = "main-vpc"
  }
}

data "aws_subnets" "private" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.main.id]
  }

  tags = {
    Tier = "private"
  }
}

# Security group for ElastiCache
resource "aws_security_group" "elasticache" {
  name_prefix = "elasticache-redis-"
  description = "Security group for ElastiCache Redis cluster"
  vpc_id      = data.aws_vpc.main.id

  ingress {
    description = "Redis from VPC"
    from_port   = 6379
    to_port     = 6379
    protocol    = "tcp"
    cidr_blocks = [data.aws_vpc.main.cidr_block]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name        = "elasticache-redis-sg"
    Environment = "production"
  }
}

# Cache subnet group
resource "aws_elasticache_subnet_group" "main" {
  name       = "my-cache-subnet-group"
  subnet_ids = data.aws_subnets.private.ids

  tags = {
    Name        = "My cache subnet group"
    Environment = "production"
  }
}

# Parameter group for Redis 7.0
resource "aws_elasticache_parameter_group" "redis7" {
  name   = "redis7-params"
  family = "redis7"

  parameter {
    name  = "maxmemory-policy"
    value = "allkeys-lru"
  }

  parameter {
    name  = "timeout"
    value = "300"
  }

  tags = {
    Environment = "production"
  }
}

# Cluster mode parameter group
resource "aws_elasticache_parameter_group" "redis7_cluster" {
  name   = "redis7-cluster-params"
  family = "redis7.cluster.on"

  parameter {
    name  = "maxmemory-policy"
    value = "allkeys-lru"
  }

  parameter {
    name  = "cluster-enabled"
    value = "yes"
  }

  tags = {
    Environment = "production"
  }
}

# Simple Redis cluster (single node - for dev/test)
resource "aws_elasticache_cluster" "redis_simple" {
  cluster_id           = "simple-redis"
  engine               = "redis"
  engine_version       = "7.0"
  node_type            = "cache.t3.micro"
  num_cache_nodes      = 1
  parameter_group_name = aws_elasticache_parameter_group.redis7.name
  subnet_group_name    = aws_elasticache_subnet_group.main.name
  security_group_ids   = [aws_security_group.elasticache.id]

  snapshot_retention_limit   = 7
  snapshot_window            = "03:00-05:00"
  maintenance_window         = "sun:05:00-sun:06:00"
  auto_minor_version_upgrade = true

  tags = {
    Name        = "Simple Redis Cluster"
    Environment = "development"
    Application = "api-cache"
  }
}

# Redis Replication Group (High Availability)
resource "aws_elasticache_replication_group" "redis_ha" {
  replication_group_id       = "prod-redis"
  replication_group_description = "Production Redis cluster with replication"
  
  engine               = "redis"
  engine_version       = "7.0"
  node_type            = "cache.r6g.large"
  port                 = 6379
  parameter_group_name = aws_elasticache_parameter_group.redis7.name
  
  # High availability configuration
  num_cache_clusters         = 3  # 1 primary + 2 replicas
  automatic_failover_enabled = true
  multi_az_enabled           = true
  
  # Network configuration
  subnet_group_name  = aws_elasticache_subnet_group.main.name
  security_group_ids = [aws_security_group.elasticache.id]
  
  # Security
  at_rest_encryption_enabled = true
  transit_encryption_enabled = true
  auth_token                 = var.redis_auth_token  # Must be 16-128 chars
  
  # Backup configuration
  snapshot_retention_limit = 7
  snapshot_window         = "03:00-05:00"
  maintenance_window      = "sun:05:00-sun:06:00"
  
  # Upgrade configuration
  auto_minor_version_upgrade = true
  
  # Notification topic for events
  notification_topic_arn = aws_sns_topic.elasticache_events.arn
  
  # Logging
  log_delivery_configuration {
    destination      = aws_cloudwatch_log_group.redis_slow_log.name
    destination_type = "cloudwatch-logs"
    log_format       = "json"
    log_type         = "slow-log"
  }

  log_delivery_configuration {
    destination      = aws_cloudwatch_log_group.redis_engine_log.name
    destination_type = "cloudwatch-logs"
    log_format       = "json"
    log_type         = "engine-log"
  }

  tags = {
    Name        = "Production Redis HA"
    Environment = "production"
    Application = "api-cache"
  }
}

# Redis Cluster Mode (Horizontal Scaling with Sharding)
resource "aws_elasticache_replication_group" "redis_cluster" {
  replication_group_id       = "prod-redis-cluster"
  replication_group_description = "Redis cluster mode for horizontal scaling"
  
  engine               = "redis"
  engine_version       = "7.0"
  node_type            = "cache.r6g.large"
  port                 = 6379
  parameter_group_name = aws_elasticache_parameter_group.redis7_cluster.name
  
  # Cluster mode configuration
  num_node_groups         = 3  # Number of shards
  replicas_per_node_group = 2  # 2 replicas per shard = 9 total nodes (3 primaries + 6 replicas)
  
  # High availability
  automatic_failover_enabled = true
  multi_az_enabled           = true
  
  # Network configuration
  subnet_group_name  = aws_elasticache_subnet_group.main.name
  security_group_ids = [aws_security_group.elasticache.id]
  
  # Security
  at_rest_encryption_enabled = true
  transit_encryption_enabled = true
  auth_token                 = var.redis_auth_token
  
  # Backup configuration
  snapshot_retention_limit = 7
  snapshot_window         = "03:00-05:00"
  maintenance_window      = "sun:05:00-sun:06:00"
  
  # Upgrade configuration
  auto_minor_version_upgrade = true
  
  # Notification topic
  notification_topic_arn = aws_sns_topic.elasticache_events.arn

  tags = {
    Name        = "Production Redis Cluster Mode"
    Environment = "production"
    Application = "api-cache"
    Shards      = "3"
  }
}

# SNS topic for ElastiCache events
resource "aws_sns_topic" "elasticache_events" {
  name = "elasticache-events"

  tags = {
    Name        = "ElastiCache Events"
    Environment = "production"
  }
}

# CloudWatch log groups
resource "aws_cloudwatch_log_group" "redis_slow_log" {
  name              = "/aws/elasticache/redis/slow-log"
  retention_in_days = 7

  tags = {
    Name        = "Redis Slow Log"
    Environment = "production"
  }
}

resource "aws_cloudwatch_log_group" "redis_engine_log" {
  name              = "/aws/elasticache/redis/engine-log"
  retention_in_days = 7

  tags = {
    Name        = "Redis Engine Log"
    Environment = "production"
  }
}

# CloudWatch alarms for monitoring
resource "aws_cloudwatch_metric_alarm" "redis_cpu_high" {
  alarm_name          = "elasticache-redis-cpu-high"
  alarm_description   = "Redis CPU utilization is too high"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "EngineCPUUtilization"
  namespace           = "AWS/ElastiCache"
  period              = 300
  statistic           = "Average"
  threshold           = 75
  treat_missing_data  = "notBreaching"

  dimensions = {
    ReplicationGroupId = aws_elasticache_replication_group.redis_ha.id
  }

  alarm_actions = [aws_sns_topic.elasticache_events.arn]

  tags = {
    Name        = "Redis High CPU"
    Environment = "production"
  }
}

resource "aws_cloudwatch_metric_alarm" "redis_memory_high" {
  alarm_name          = "elasticache-redis-memory-high"
  alarm_description   = "Redis memory utilization is too high"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "DatabaseMemoryUsagePercentage"
  namespace           = "AWS/ElastiCache"
  period              = 300
  statistic           = "Average"
  threshold           = 80
  treat_missing_data  = "notBreaching"

  dimensions = {
    ReplicationGroupId = aws_elasticache_replication_group.redis_ha.id
  }

  alarm_actions = [aws_sns_topic.elasticache_events.arn]

  tags = {
    Name        = "Redis High Memory"
    Environment = "production"
  }
}

resource "aws_cloudwatch_metric_alarm" "redis_evictions" {
  alarm_name          = "elasticache-redis-evictions"
  alarm_description   = "Redis is evicting keys"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 1
  metric_name         = "Evictions"
  namespace           = "AWS/ElastiCache"
  period              = 300
  statistic           = "Sum"
  threshold           = 100
  treat_missing_data  = "notBreaching"

  dimensions = {
    ReplicationGroupId = aws_elasticache_replication_group.redis_ha.id
  }

  alarm_actions = [aws_sns_topic.elasticache_events.arn]

  tags = {
    Name        = "Redis Evictions"
    Environment = "production"
  }
}

resource "aws_cloudwatch_metric_alarm" "redis_low_cache_hit_ratio" {
  alarm_name          = "elasticache-redis-low-cache-hit-ratio"
  alarm_description   = "Redis cache hit ratio is too low"
  comparison_operator = "LessThanThreshold"
  evaluation_periods  = 2
  threshold           = 0.8
  treat_missing_data  = "notBreaching"

  metric_query {
    id          = "hit_ratio"
    expression  = "hits / (hits + misses)"
    label       = "Cache Hit Ratio"
    return_data = true
  }

  metric_query {
    id = "hits"
    metric {
      metric_name = "CacheHits"
      namespace   = "AWS/ElastiCache"
      period      = 300
      stat        = "Sum"
      dimensions = {
        ReplicationGroupId = aws_elasticache_replication_group.redis_ha.id
      }
    }
  }

  metric_query {
    id = "misses"
    metric {
      metric_name = "CacheMisses"
      namespace   = "AWS/ElastiCache"
      period      = 300
      stat        = "Sum"
      dimensions = {
        ReplicationGroupId = aws_elasticache_replication_group.redis_ha.id
      }
    }
  }

  alarm_actions = [aws_sns_topic.elasticache_events.arn]

  tags = {
    Name        = "Redis Low Cache Hit Ratio"
    Environment = "production"
  }
}

# Variables
variable "redis_auth_token" {
  description = "Auth token for Redis (must be 16-128 characters)"
  type        = string
  sensitive   = true
}

# Outputs
output "redis_ha_primary_endpoint" {
  description = "Primary endpoint for Redis HA cluster"
  value       = aws_elasticache_replication_group.redis_ha.primary_endpoint_address
}

output "redis_ha_reader_endpoint" {
  description = "Reader endpoint for Redis HA cluster"
  value       = aws_elasticache_replication_group.redis_ha.reader_endpoint_address
}

output "redis_cluster_configuration_endpoint" {
  description = "Configuration endpoint for Redis cluster mode"
  value       = aws_elasticache_replication_group.redis_cluster.configuration_endpoint_address
}

output "redis_ha_port" {
  description = "Port for Redis connections"
  value       = aws_elasticache_replication_group.redis_ha.port
}
```

**Application Code (JavaScript):**

Connect to ElastiCache Redis:

```javascript
// redis-client/connection.js
const redis = require('redis');
const Redis = require('ioredis');

// Connect to non-cluster mode (standard replication group)
function createStandardClient(endpoint, port, authToken) {
    const client = redis.createClient({
        host: endpoint,
        port: port || 6379,
        password: authToken,
        tls: {} // Enable TLS for transit encryption
    });

    client.on('error', (err) => {
        console.error('Redis Client Error:', err);
    });

    client.on('connect', () => {
        console.log('Connected to Redis');
    });

    return client;
}

// Connect to cluster mode
function createClusterClient(configEndpoint, authToken) {
    const cluster = new Redis.Cluster([
        {
            host: configEndpoint,
            port: 6379
        }
    ], {
        redisOptions: {
            password: authToken,
            tls: {}
        },
        clusterRetryStrategy: (times) => {
            const delay = Math.min(100 + times * 2, 2000);
            return delay;
        }
    });

    cluster.on('error', (err) => {
        console.error('Redis Cluster Error:', err);
    });

    cluster.on('connect', () => {
        console.log('Connected to Redis Cluster');
    });

    return cluster;
}

// Usage examples
// Standard mode
const standardClient = createStandardClient(
    process.env.REDIS_PRIMARY_ENDPOINT,
    6379,
    process.env.REDIS_AUTH_TOKEN
);

// Cluster mode
const clusterClient = createClusterClient(
    process.env.REDIS_CLUSTER_CONFIG_ENDPOINT,
    process.env.REDIS_AUTH_TOKEN
);

// Use clients
async function examples() {
    // Standard client
    await standardClient.set('key', 'value');
    const value = await standardClient.get('key');
    console.log(value);

    // Cluster client
    await clusterClient.set('key', 'value');
    const clusterValue = await clusterClient.get('key');
    console.log(clusterValue);
}

module.exports = {
    createStandardClient,
    createClusterClient
};
```

ElastiCache Monitoring:

```javascript
// monitoring/elasticache-monitor.js
const AWS = require('aws-sdk');

const cloudwatch = new AWS.CloudWatch({ region: process.env.AWS_REGION || 'us-east-1' });
const elasticache = new AWS.ElastiCache({ region: process.env.AWS_REGION || 'us-east-1' });

/**
 * Get ElastiCache CloudWatch metrics
 */
async function getElastiCacheMetrics(replicationGroupId, hoursBack = 1) {
    const metrics = [
        'CPUUtilization',
        'EngineCPUUtilization',
        'DatabaseMemoryUsagePercentage',
        'NetworkBytesIn',
        'NetworkBytesOut',
        'CacheHits',
        'CacheMisses',
        'Evictions',
        'CurrConnections',
        'NewConnections',
        'Reclaimed',
        'ReplicationLag'
    ];

    const endTime = new Date();
    const startTime = new Date(endTime - hoursBack * 3600000);
    const results = {};

    for (const metricName of metrics) {
        try {
            const params = {
                Namespace: 'AWS/ElastiCache',
                MetricName: metricName,
                Dimensions: [
                    {
                        Name: 'ReplicationGroupId',
                        Value: replicationGroupId
                    }
                ],
                StartTime: startTime,
                EndTime: endTime,
                Period: 300,
                Statistics: ['Average', 'Maximum', 'Minimum']
            };

            const result = await cloudwatch.getMetricStatistics(params).promise();
            
            if (result.Datapoints.length > 0) {
                const latest = result.Datapoints.sort((a, b) => 
                    b.Timestamp - a.Timestamp
                )[0];

                results[metricName] = {
                    average: latest.Average,
                    maximum: latest.Maximum,
                    minimum: latest.Minimum,
                    timestamp: latest.Timestamp
                };
            }
        } catch (error) {
            console.error(`Error fetching ${metricName}:`, error.message);
        }
    }

    return results;
}

/**
 * Calculate cache hit ratio
 */
async function getCacheHitRatio(replicationGroupId, hoursBack = 1) {
    const endTime = new Date();
    const startTime = new Date(endTime - hoursBack * 3600000);

    const baseParams = {
        Namespace: 'AWS/ElastiCache',
        Dimensions: [
            {
                Name: 'ReplicationGroupId',
                Value: replicationGroupId
            }
        ],
        StartTime: startTime,
        EndTime: endTime,
        Period: 300,
        Statistics: ['Sum']
    };

    const [hitsResult, missesResult] = await Promise.all([
        cloudwatch.getMetricStatistics({
            ...baseParams,
            MetricName: 'CacheHits'
        }).promise(),
        cloudwatch.getMetricStatistics({
            ...baseParams,
            MetricName: 'CacheMisses'
        }).promise()
    ]);

    const totalHits = hitsResult.Datapoints.reduce((sum, dp) => sum + dp.Sum, 0);
    const totalMisses = missesResult.Datapoints.reduce((sum, dp) => sum + dp.Sum, 0);
    const total = totalHits + totalMisses;
    
    const hitRatio = total > 0 ? (totalHits / total) : 0;

    return {
        hits: totalHits,
        misses: totalMisses,
        total: total,
        hitRatio: hitRatio,
        hitRatioPercentage: (hitRatio * 100).toFixed(2)
    };
}

/**
 * Get cluster information
 */
async function getClusterInfo(replicationGroupId) {
    const params = {
        ReplicationGroupId: replicationGroupId
    };

    const result = await elasticache.describeReplicationGroups(params).promise();
    const group = result.ReplicationGroups[0];

    return {
        id: group.ReplicationGroupId,
        status: group.Status,
        clusterEnabled: group.ClusterEnabled,
        nodeType: group.CacheNodeType,
        engineVersion: group.EngineVersion,
        automaticFailover: group.AutomaticFailover,
        multiAZ: group.MultiAZ,
        authTokenEnabled: group.AuthTokenEnabled,
        transitEncryptionEnabled: group.TransitEncryptionEnabled,
        atRestEncryptionEnabled: group.AtRestEncryptionEnabled,
        snapshotRetentionLimit: group.SnapshotRetentionLimit,
        nodeGroups: group.NodeGroups.map(ng => ({
            id: ng.NodeGroupId,
            status: ng.Status,
            primaryEndpoint: ng.PrimaryEndpoint,
            readerEndpoint: ng.ReaderEndpoint,
            slots: ng.Slots,
            members: ng.NodeGroupMembers.map(m => ({
                id: m.CacheClusterId,
                role: m.CurrentRole,
                endpoint: m.ReadEndpoint,
                az: m.PreferredAvailabilityZone
            }))
        }))
    };
}

/**
 * Monitor ElastiCache health
 */
async function monitorElastiCacheHealth(replicationGroupId, intervalSeconds = 60) {
    console.log(`Starting ElastiCache monitoring for ${replicationGroupId}...`);

    const monitor = async () => {
        try {
            const [metrics, hitRatio, clusterInfo] = await Promise.all([
                getElastiCacheMetrics(replicationGroupId, 1),
                getCacheHitRatio(replicationGroupId, 1),
                getClusterInfo(replicationGroupId)
            ]);

            console.log('\n--- ElastiCache Health Report ---');
            console.log(`Time: ${new Date().toISOString()}`);
            console.log(`Cluster: ${replicationGroupId}`);
            console.log(`Status: ${clusterInfo.status}`);
            console.log(`Node Type: ${clusterInfo.nodeType}`);
            console.log(`Engine Version: ${clusterInfo.engineVersion}`);
            
            console.log('\nPerformance Metrics:');
            if (metrics.EngineCPUUtilization) {
                console.log(`  CPU: ${metrics.EngineCPUUtilization.average.toFixed(2)}%`);
            }
            if (metrics.DatabaseMemoryUsagePercentage) {
                console.log(`  Memory: ${metrics.DatabaseMemoryUsagePercentage.average.toFixed(2)}%`);
            }
            if (metrics.CurrConnections) {
                console.log(`  Connections: ${metrics.CurrConnections.average.toFixed(0)}`);
            }
            
            console.log('\nCache Performance:');
            console.log(`  Hit Ratio: ${hitRatio.hitRatioPercentage}%`);
            console.log(`  Cache Hits: ${hitRatio.hits.toLocaleString()}`);
            console.log(`  Cache Misses: ${hitRatio.misses.toLocaleString()}`);
            
            if (metrics.Evictions && metrics.Evictions.average > 0) {
                console.log(`  ⚠️  Evictions: ${metrics.Evictions.average.toFixed(0)}`);
            }

            console.log('\nNode Groups:');
            clusterInfo.nodeGroups.forEach((ng, idx) => {
                console.log(`  Shard ${idx + 1}: ${ng.status}`);
                console.log(`    Primary: ${ng.members.find(m => m.role === 'primary')?.endpoint?.Address || 'N/A'}`);
                console.log(`    Replicas: ${ng.members.filter(m => m.role === 'replica').length}`);
            });

            // Alert on issues
            if (metrics.EngineCPUUtilization && metrics.EngineCPUUtilization.average > 75) {
                console.warn('  ⚠️  HIGH CPU UTILIZATION');
            }
            if (metrics.DatabaseMemoryUsagePercentage && metrics.DatabaseMemoryUsagePercentage.average > 80) {
                console.warn('  ⚠️  HIGH MEMORY USAGE');
            }
            if (parseFloat(hitRatio.hitRatioPercentage) < 80) {
                console.warn('  ⚠️  LOW CACHE HIT RATIO');
            }

        } catch (error) {
            console.error('Monitoring error:', error.message);
        }
    };

    // Initial check
    await monitor();

    // Schedule periodic checks
    const intervalId = setInterval(monitor, intervalSeconds * 1000);

    // Return cleanup function
    return () => clearInterval(intervalId);
}

/**
 * Get connection pool statistics
 */
async function getConnectionStats(replicationGroupId, hoursBack = 24) {
    const endTime = new Date();
    const startTime = new Date(endTime - hoursBack * 3600000);

    const params = {
        Namespace: 'AWS/ElastiCache',
        Dimensions: [
            {
                Name: 'ReplicationGroupId',
                Value: replicationGroupId
            }
        ],
        StartTime: startTime,
        EndTime: endTime,
        Period: 3600,
        Statistics: ['Average', 'Maximum']
    };

    const [currentConnections, newConnections] = await Promise.all([
        cloudwatch.getMetricStatistics({
            ...params,
            MetricName: 'CurrConnections'
        }).promise(),
        cloudwatch.getMetricStatistics({
            ...params,
            MetricName: 'NewConnections'
        }).promise()
    ]);

    return {
        currentConnections: currentConnections.Datapoints.map(dp => ({
            timestamp: dp.Timestamp,
            average: dp.Average,
            maximum: dp.Maximum
        })),
        newConnections: newConnections.Datapoints.map(dp => ({
            timestamp: dp.Timestamp,
            average: dp.Average,
            maximum: dp.Maximum
        }))
    };
}

module.exports = {
    getElastiCacheMetrics,
    getCacheHitRatio,
    getClusterInfo,
    monitorElastiCacheHealth,
    getConnectionStats
};
```

ELASTICACHE BEST PRACTICES:

✓ Use replication groups for HA
✓ Enable Multi-AZ
✓ Enable automatic failover
✓ Enable encryption (at rest and in transit)
✓ Use AUTH token
✓ Monitor cache hit ratio (aim for >80%)
✓ Set up CloudWatch alarms
✓ Use cluster mode for horizontal scaling
✓ Regular backups
✓ Use appropriate instance type
✓ Place in private subnets
✓ Use VPC security groups
```

### Cache Invalidation Strategies

```
┌────────────────────────────────────────────────────────────────┐
│              CACHE INVALIDATION                                 │
└────────────────────────────────────────────────────────────────┘

"There are only two hard things in Computer Science: 
cache invalidation and naming things." - Phil Karlton

STRATEGIES:

1. TIME-BASED (TTL)
   Expire after X seconds
   
   Pros: Simple, automatic
   Cons: May serve stale data before expiry

2. EVENT-BASED
   Invalidate when data changes
   
   Pros: Fresh data
   Cons: More complex, must track all changes

3. VERSION-BASED
   Include version in cache key
   
   Pros: No invalidation needed
   Cons: More cache misses

4. WRITE-THROUGH
   Update cache on write
   
   Pros: Always fresh
   Cons: Slower writes

5. LAZY INVALIDATION
   Mark as stale, update on next read
   
   Pros: Fast
   Cons: First reader gets slow response

```javascript
// 1. TTL-based invalidation
async function ttlInvalidation(cache, key, value, ttl) {
    await cache.set(key, value, ttl);
    // Automatically expires after TTL seconds
}

// 2. Event-based invalidation
class EventBasedCache {
    constructor(cache, eventEmitter) {
        this.cache = cache;
        this.events = eventEmitter;
        
        // Listen for data change events
        this.events.on('user:updated', this.onUserUpdated.bind(this));
        this.events.on('post:updated', this.onPostUpdated.bind(this));
    }
    
    async onUserUpdated(userId) {
        // Invalidate all user-related caches
        await this.cache.delete(`user:${userId}`);
        await this.cache.deletePattern(`user:${userId}:*`);
        await this.cache.deletePattern(`posts:by-user:${userId}`);
    }
    
    async onPostUpdated(postId) {
        await this.cache.delete(`post:${postId}`);
        await this.cache.deletePattern('posts:list:*'); // Invalidate all list caches
    }
}

// Emit events when data changes
async function updateUser(userId, data) {
    // Update database
    await db.query('UPDATE users SET ... WHERE id = $1', [userId]);
    
    // Emit event
    events.emit('user:updated', userId);
}

// 3. Version-based caching
class VersionedCache {
    constructor(cache) {
        this.cache = cache;
        this.versions = new Map();
    }
    
    getVersion(key) {
        return this.versions.get(key) || 1;
    }
    
    incrementVersion(key) {
        const current = this.getVersion(key);
        this.versions.set(key, current + 1);
    }
    
    async get(key) {
        const version = this.getVersion(key);
        const versionedKey = `${key}:v${version}`;
        return await this.cache.get(versionedKey);
    }
    
    async set(key, value, ttl) {
        const version = this.getVersion(key);
        const versionedKey = `${key}:v${version}`;
        await this.cache.set(versionedKey, value, ttl);
    }
    
    async invalidate(key) {
        // Just increment version - old cache becomes unreachable
        this.incrementVersion(key);
    }
}

// Usage
const versionedCache = new VersionedCache(cache);

await versionedCache.set('user:123', userData, 3600);
// Cached as 'user:123:v1'

await versionedCache.invalidate('user:123');
// Version incremented to 2

await versionedCache.get('user:123');
// Looks for 'user:123:v2' (miss)

// 4. Write-through caching
async function writeThrough(userId, data) {
    // Update database
    const result = await db.query(
        'UPDATE users SET name = $1 WHERE id = $2 RETURNING *',
        [data.name, userId]
    );
    
    // Update cache immediately
    await cache.set(`user:${userId}`, result.rows[0], 3600);
    
    return result.rows[0];
}

// 5. Cache-aside with lazy invalidation
class LazyCache {
    constructor(cache) {
        this.cache = cache;
        this.staleKeys = new Set();
    }
    
    async get(key, loader) {
        // Check if marked stale
        if (this.staleKeys.has(key)) {
            // Remove stale marker
            this.staleKeys.delete(key);
            
            // Reload from source
            const value = await loader();
            await this.cache.set(key, value, 3600);
            return value;
        }
        
        // Try cache
        let value = await this.cache.get(key);
        if (value) {
            return value;
        }
        
        // Load from source
        value = await loader();
        await this.cache.set(key, value, 3600);
        return value;
    }
    
    async markStale(key) {
        // Don't delete immediately, just mark as stale
        this.staleKeys.add(key);
    }
}

// Usage
const lazyCache = new LazyCache(cache);

// Get with loader function
const user = await lazyCache.get('user:123', async () => {
    const result = await db.query('SELECT * FROM users WHERE id = $1', [123]);
    return result.rows[0];
});

// Mark stale on update
await db.query('UPDATE users SET name = $1 WHERE id = $2', ['New Name', 123]);
await lazyCache.markStale('user:123');
// Next read will reload from database

// 6. Tag-based invalidation
class TaggedCache {
    constructor(cache) {
        this.cache = cache;
    }
    
    async set(key, value, tags, ttl) {
        // Store value
        await this.cache.set(key, value, ttl);
        
        // Store key in tag sets
        for (const tag of tags) {
            await this.cache.sadd(`tag:${tag}`, key);
            await this.cache.expire(`tag:${tag}`, ttl + 60); // Tag TTL slightly longer
        }
    }
    
    async get(key) {
        return await this.cache.get(key);
    }
    
    async invalidateTag(tag) {
        // Get all keys with this tag
        const keys = await this.cache.smembers(`tag:${tag}`);
        
        // Delete all keys
        if (keys.length > 0) {
            await this.cache.del(...keys);
        }
        
        // Delete tag set
        await this.cache.del(`tag:${tag}`);
    }
}

// Usage
const taggedCache = new TaggedCache(cache);

// Cache with tags
await taggedCache.set(
    'post:123',
    postData,
    ['user:456', 'category:tech', 'posts'],
    3600
);

// Invalidate all posts by user
await taggedCache.invalidateTag('user:456');

// Invalidate all posts in category
await taggedCache.invalidateTag('category:tech');

// 7. Two-tier invalidation
async function twoTierInvalidation(key) {
    // Mark as stale with short TTL
    await cache.set(`${key}:stale`, true, 60);
    
    // Serve stale data while revalidating
    const staleValue = await cache.get(key);
    
    // Async revalidation
    revalidate(key).catch(console.error);
    
    return staleValue;
}

async function revalidate(key) {
    // Load fresh data
    const freshValue = await loadFromDatabase(key);
    
    // Update cache
    await cache.set(key, freshValue, 3600);
    
    // Remove stale marker
    await cache.del(`${key}:stale`);
}
```

CACHE WARMING:

```javascript
// Warm cache on startup
async function warmCache() {
    console.log('Warming cache...');
    
    // Cache popular items
    const popularPosts = await db.query(
        'SELECT * FROM posts ORDER BY views DESC LIMIT 100'
    );
    
    for (const post of popularPosts.rows) {
        await cache.set(`post:${post.id}`, post, 3600);
    }
    
    // Cache categories
    const categories = await db.query('SELECT * FROM categories');
    await cache.set('categories', categories.rows, 3600);
    
    console.log('Cache warmed!');
}

// Warm cache periodically
setInterval(warmCache, 3600000); // Every hour
```

CACHE INVALIDATION BEST PRACTICES:

✓ Use TTL as safety net
✓ Combine multiple strategies
✓ Monitor cache hit ratio
✓ Log invalidation events
✓ Invalidate related caches together
✓ Use tags for group invalidation
✓ Consider eventual consistency
✓ Test invalidation logic
✗ Don't invalidate too aggressively
✗ Don't forget to invalidate dependent data
✗ Don't use same TTL for everything
```

---

**Part 2 Summary:**

✅ **Application Caching** - In-memory cache, LRU, memoization  
✅ **Redis** - Data structures, operations, pub/sub  
✅ **AWS ElastiCache** - Redis clusters, replication, monitoring  
✅ **Cache Invalidation** - TTL, event-based, version-based, tag-based

**Next:** Chapter 8 Part 3 - CDN & Edge Computing
