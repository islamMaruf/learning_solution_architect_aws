# Chapter 8: Scalability
## Part 4: Database Scaling

### Introduction to Database Scaling

```
┌────────────────────────────────────────────────────────────────┐
│                    DATABASE SCALING                             │
└────────────────────────────────────────────────────────────────┘

DATABASE SCALING = Handle more load on database

REAL-WORLD ANALOGY:

Library:
├─ Single librarian (one database): Slow when busy
├─ Multiple librarians (read replicas): Faster for readers
├─ Specialized sections (sharding): Each handles specific books
└─ Reference desk (caching): Quick answers without searching

DATABASE BOTTLENECKS:

1. TOO MANY READS
   Solution: Read replicas, caching

2. TOO MANY WRITES
   Solution: Sharding, partitioning

3. TOO MUCH DATA
   Solution: Sharding, archiving

4. SLOW QUERIES
   Solution: Indexing, query optimization

5. TOO MANY CONNECTIONS
   Solution: Connection pooling

SCALING STRATEGIES:

1. VERTICAL SCALING
   Bigger server (more CPU, RAM, disk)
   
   Pros:
   ✓ Simple (no code changes)
   ✓ No distributed complexity
   
   Cons:
   ✗ Limited (hardware limits)
   ✗ Expensive
   ✗ Single point of failure

2. READ REPLICAS
   Copy database for read operations
   
   Pros:
   ✓ Handle more reads
   ✓ Improve read performance
   ✓ Geographic distribution
   
   Cons:
   ✗ Replication lag
   ✗ Eventually consistent
   ✗ Only helps reads

3. SHARDING
   Split data across multiple databases
   
   Pros:
   ✓ Unlimited scaling
   ✓ Handle more writes
   ✓ Smaller indexes
   
   Cons:
   ✗ Complex queries
   ✗ Cross-shard joins hard
   ✗ Rebalancing difficult

4. PARTITIONING
   Split table into smaller pieces
   
   Pros:
   ✓ Better query performance
   ✓ Easier maintenance
   ✓ Better index efficiency
   
   Cons:
   ✗ Query complexity
   ✗ Join performance

5. CACHING
   Cache query results
   
   Pros:
   ✓ Reduce database load
   ✓ Faster responses
   ✓ Easy to implement
   
   Cons:
   ✗ Cache invalidation
   ✗ Stale data
   ✗ Additional complexity

6. CONNECTION POOLING
   Reuse database connections
   
   Pros:
   ✓ Reduce connection overhead
   ✓ Handle more concurrent requests
   ✓ Better resource usage
   
   Cons:
   ✗ Configuration needed
   ✗ Connection leaks

SCALING DECISION TREE:

Start: Database slow?
│
├─ Reads slow?
│  ├─ Add caching (Redis)
│  ├─ Add read replicas
│  └─ Optimize queries + indexes
│
├─ Writes slow?
│  ├─ Optimize queries
│  ├─ Consider sharding
│  └─ Vertical scaling
│
├─ Too much data?
│  ├─ Archive old data
│  ├─ Partition tables
│  └─ Shard database
│
└─ Too many connections?
   ├─ Connection pooling
   └─ Vertical scaling

WHEN TO USE EACH:

Read Replicas:
├─ 80%+ read operations
├─ Can tolerate slight lag
└─ Need geographic distribution

Sharding:
├─ Write-heavy workload
├─ Data naturally partitions (user ID, region)
└─ Need unlimited scaling

Partitioning:
├─ Large tables (100M+ rows)
├─ Time-series data
└─ Clear partition key (date, region)

Caching:
├─ Frequently read data
├─ Expensive queries
└─ Can tolerate staleness
```

### Read Replicas

```
┌────────────────────────────────────────────────────────────────┐
│              READ REPLICAS                                      │
└────────────────────────────────────────────────────────────────┘

Read Replica = Copy of database for read operations

ARCHITECTURE:

          ┌─────────────┐
          │   PRIMARY   │ ◄── All Writes
          │  (Master)   │
          └──────┬──────┘
                 │
                 │ Replication
                 │
    ┌────────────┼────────────┐
    │            │            │
┌───▼───┐   ┌───▼───┐   ┌───▼───┐
│REPLICA│   │REPLICA│   │REPLICA│ ◄── All Reads
│  #1   │   │  #2   │   │  #3   │
└───────┘   └───────┘   └───────┘

APPLICATION ROUTING:

Write Operations:
└─> Primary (INSERT, UPDATE, DELETE)

Read Operations:
└─> Replicas (SELECT)

REPLICATION LAG:

Primary: User updates email
         ↓ (replicating...)
Replica: Still shows old email (for ~1 second)

Eventually consistent!

```javascript
const { Pool } = require('pg');

// Connection to primary (writes)
const primaryPool = new Pool({
    host: 'primary.db.amazonaws.com',
    port: 5432,
    database: 'myapp',
    user: 'postgres',
    password: 'password',
    max: 20
});

// Connection to read replica (reads)
const replicaPool = new Pool({
    host: 'replica.db.amazonaws.com',
    port: 5432,
    database: 'myapp',
    user: 'postgres',
    password: 'password',
    max: 50 // More connections for reads
});

// Database wrapper with routing
class Database {
    async query(sql, params, { write = false } = {}) {
        const pool = write ? primaryPool : replicaPool;
        return await pool.query(sql, params);
    }
    
    async write(sql, params) {
        return await this.query(sql, params, { write: true });
    }
    
    async read(sql, params) {
        return await this.query(sql, params, { write: false });
    }
}

const db = new Database();

// Usage in application
const express = require('express');
const app = express();

// Read from replica
app.get('/users/:id', async (req, res) => {
    const result = await db.read(
        'SELECT * FROM users WHERE id = $1',
        [req.params.id]
    );
    res.json(result.rows[0]);
});

// Write to primary
app.post('/users', async (req, res) => {
    const { name, email } = req.body;
    const result = await db.write(
        'INSERT INTO users (name, email) VALUES ($1, $2) RETURNING *',
        [name, email]
    );
    res.json(result.rows[0]);
});

// Update on primary
app.put('/users/:id', async (req, res) => {
    const { name, email } = req.body;
    const result = await db.write(
        'UPDATE users SET name = $1, email = $2 WHERE id = $3 RETURNING *',
        [name, email, req.params.id]
    );
    res.json(result.rows[0]);
});

// List with pagination (read from replica)
app.get('/users', async (req, res) => {
    const page = parseInt(req.query.page) || 1;
    const limit = 20;
    const offset = (page - 1) * limit;
    
    const result = await db.read(
        'SELECT * FROM users ORDER BY created_at DESC LIMIT $1 OFFSET $2',
        [limit, offset]
    );
    
    res.json(result.rows);
});

app.listen(3000);
```

MULTIPLE READ REPLICAS WITH LOAD BALANCING:

```javascript
class DatabasePool {
    constructor() {
        this.primary = new Pool({
            host: 'primary.db.amazonaws.com',
            port: 5432,
            database: 'myapp',
            user: 'postgres',
            password: 'password',
            max: 20
        });
        
        // Multiple read replicas
        this.replicas = [
            new Pool({
                host: 'replica1.db.amazonaws.com',
                port: 5432,
                database: 'myapp',
                user: 'postgres',
                password: 'password',
                max: 50
            }),
            new Pool({
                host: 'replica2.db.amazonaws.com',
                port: 5432,
                database: 'myapp',
                user: 'postgres',
                password: 'password',
                max: 50
            }),
            new Pool({
                host: 'replica3.db.amazonaws.com',
                port: 5432,
                database: 'myapp',
                user: 'postgres',
                password: 'password',
                max: 50
            })
        ];
        
        this.replicaIndex = 0;
    }
    
    // Round-robin load balancing
    getReadReplica() {
        const replica = this.replicas[this.replicaIndex];
        this.replicaIndex = (this.replicaIndex + 1) % this.replicas.length;
        return replica;
    }
    
    // Random selection
    getRandomReplica() {
        const index = Math.floor(Math.random() * this.replicas.length);
        return this.replicas[index];
    }
    
    async read(sql, params) {
        const pool = this.getReadReplica();
        return await pool.query(sql, params);
    }
    
    async write(sql, params) {
        return await this.primary.query(sql, params);
    }
}

const dbPool = new DatabasePool();
```

HANDLING REPLICATION LAG:

```javascript
// Read-after-write consistency
class ConsistentDatabase {
    constructor(primary, replicas) {
        this.primary = primary;
        this.replicas = replicas;
        this.recentWrites = new Map(); // Track recent writes
    }
    
    async write(sql, params, key) {
        const result = await this.primary.query(sql, params);
        
        // Track write with timestamp
        if (key) {
            this.recentWrites.set(key, Date.now());
            
            // Clean up after 5 seconds
            setTimeout(() => {
                this.recentWrites.delete(key);
            }, 5000);
        }
        
        return result;
    }
    
    async read(sql, params, key) {
        // Check if recently written
        if (key && this.recentWrites.has(key)) {
            const writeTime = this.recentWrites.get(key);
            const elapsed = Date.now() - writeTime;
            
            // Read from primary if written in last 2 seconds
            if (elapsed < 2000) {
                console.log('Reading from primary (recent write)');
                return await this.primary.query(sql, params);
            }
        }
        
        // Read from replica
        const replica = this.getReadReplica();
        return await replica.query(sql, params);
    }
}

// Usage
const consistentDb = new ConsistentDatabase(primaryPool, replicaPools);

// Update user
app.put('/users/:id', async (req, res) => {
    const userId = req.params.id;
    const { name, email } = req.body;
    
    const result = await consistentDb.write(
        'UPDATE users SET name = $1, email = $2 WHERE id = $3 RETURNING *',
        [name, email, userId],
        `user:${userId}` // Track this write
    );
    
    res.json(result.rows[0]);
});

// Get user (will read from primary if just updated)
app.get('/users/:id', async (req, res) => {
    const userId = req.params.id;
    
    const result = await consistentDb.read(
        'SELECT * FROM users WHERE id = $1',
        [userId],
        `user:${userId}` // Check if recently written
    );
    
    res.json(result.rows[0]);
});
```

AWS RDS READ REPLICAS (Infrastructure as Code):

```hcl
# terraform/rds-replicas.tf

# Primary RDS instance (existing)
data "aws_db_instance" "primary" {
  db_instance_identifier = var.primary_db_identifier
}

# VPC and security group data
data "aws_vpc" "main" {
  id = var.vpc_id
}

data "aws_security_group" "db" {
  id = var.db_security_group_id
}

data "aws_db_subnet_group" "main" {
  name = var.db_subnet_group_name
}

# KMS key for encryption
data "aws_kms_key" "rds" {
  key_id = var.kms_key_id
}

# Read replica in same region (different AZ)
resource "aws_db_instance" "read_replica_1" {
  identifier     = "${var.primary_db_identifier}-replica-1"
  replicate_source_db = data.aws_db_instance.primary.id
  
  # Instance configuration
  instance_class        = var.replica_instance_class
  publicly_accessible   = false
  availability_zone     = var.replica_availability_zone
  
  # Security
  storage_encrypted     = true
  kms_key_id           = data.aws_kms_key.rds.arn
  iam_database_authentication_enabled = true
  
  # Backup
  backup_retention_period = 7
  copy_tags_to_snapshot   = true
  
  # Monitoring
  enabled_cloudwatch_logs_exports = ["postgresql", "upgrade"]
  monitoring_interval             = 60
  monitoring_role_arn            = aws_iam_role.rds_monitoring.arn
  
  # Performance Insights
  performance_insights_enabled    = true
  performance_insights_retention_period = 7
  
  tags = {
    Name        = "${var.project_name}-read-replica-1"
    Environment = var.environment
    Role        = "read-replica"
  }
}

# Read replica 2 (for load balancing)
resource "aws_db_instance" "read_replica_2" {
  identifier     = "${var.primary_db_identifier}-replica-2"
  replicate_source_db = data.aws_db_instance.primary.id
  
  instance_class        = var.replica_instance_class
  publicly_accessible   = false
  availability_zone     = var.replica_availability_zone_2
  
  storage_encrypted     = true
  kms_key_id           = data.aws_kms_key.rds.arn
  iam_database_authentication_enabled = true
  
  backup_retention_period = 7
  copy_tags_to_snapshot   = true
  
  enabled_cloudwatch_logs_exports = ["postgresql", "upgrade"]
  monitoring_interval             = 60
  monitoring_role_arn            = aws_iam_role.rds_monitoring.arn
  
  performance_insights_enabled    = true
  performance_insights_retention_period = 7
  
  tags = {
    Name        = "${var.project_name}-read-replica-2"
    Environment = var.environment
    Role        = "read-replica"
  }
}

# IAM role for enhanced monitoring
resource "aws_iam_role" "rds_monitoring" {
  name = "${var.project_name}-rds-monitoring-role"
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = "monitoring.rds.amazonaws.com"
        }
      }
    ]
  })
}

resource "aws_iam_role_policy_attachment" "rds_monitoring" {
  role       = aws_iam_role.rds_monitoring.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonRDSEnhancedMonitoringRole"
}

# CloudWatch alarms for replicas
resource "aws_cloudwatch_metric_alarm" "replica_lag" {
  count = 2
  
  alarm_name          = "${var.project_name}-replica-${count.index + 1}-lag"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "2"
  metric_name         = "ReplicaLag"
  namespace           = "AWS/RDS"
  period              = "60"
  statistic           = "Average"
  threshold           = "5000" # 5 seconds
  alarm_description   = "Replica lag is too high"
  alarm_actions       = [aws_sns_topic.rds_alerts.arn]
  
  dimensions = {
    DBInstanceIdentifier = count.index == 0 ? aws_db_instance.read_replica_1.id : aws_db_instance.read_replica_2.id
  }
}

resource "aws_cloudwatch_metric_alarm" "replica_cpu" {
  count = 2
  
  alarm_name          = "${var.project_name}-replica-${count.index + 1}-cpu"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "2"
  metric_name         = "CPUUtilization"
  namespace           = "AWS/RDS"
  period              = "300"
  statistic           = "Average"
  threshold           = "80"
  alarm_description   = "Replica CPU is too high"
  alarm_actions       = [aws_sns_topic.rds_alerts.arn]
  
  dimensions = {
    DBInstanceIdentifier = count.index == 0 ? aws_db_instance.read_replica_1.id : aws_db_instance.read_replica_2.id
  }
}

# SNS topic for RDS alerts
resource "aws_sns_topic" "rds_alerts" {
  name = "${var.project_name}-rds-alerts"
}

resource "aws_sns_topic_subscription" "rds_alerts_email" {
  topic_arn = aws_sns_topic.rds_alerts.arn
  protocol  = "email"
  endpoint  = var.alert_email
}

# Variables
variable "primary_db_identifier" {
  description = "Primary database identifier"
  type        = string
}

variable "replica_instance_class" {
  description = "Instance class for read replicas"
  type        = string
  default     = "db.r6g.large"
}

variable "replica_availability_zone" {
  description = "Availability zone for replica 1"
  type        = string
  default     = "us-east-1b"
}

variable "replica_availability_zone_2" {
  description = "Availability zone for replica 2"
  type        = string
  default     = "us-east-1c"
}

variable "vpc_id" {
  description = "VPC ID"
  type        = string
}

variable "db_security_group_id" {
  description = "Database security group ID"
  type        = string
}

variable "db_subnet_group_name" {
  description = "Database subnet group name"
  type        = string
}

variable "kms_key_id" {
  description = "KMS key ID for encryption"
  type        = string
}

variable "project_name" {
  description = "Project name for tagging"
  type        = string
}

variable "environment" {
  description = "Environment (dev, staging, prod)"
  type        = string
}

variable "alert_email" {
  description = "Email for RDS alerts"
  type        = string
}

# Outputs
output "replica_1_endpoint" {
  description = "Read replica 1 endpoint"
  value       = aws_db_instance.read_replica_1.endpoint
}

output "replica_2_endpoint" {
  description = "Read replica 2 endpoint"
  value       = aws_db_instance.read_replica_2.endpoint
}

output "replica_1_arn" {
  description = "Read replica 1 ARN"
  value       = aws_db_instance.read_replica_1.arn
}

output "replica_2_arn" {
  description = "Read replica 2 ARN"
  value       = aws_db_instance.read_replica_2.arn
}
```

CROSS-REGION READ REPLICA:

```hcl
# terraform/rds-cross-region-replica.tf

# Provider for target region
provider "aws" {
  alias  = "eu_west"
  region = "eu-west-1"
}

# KMS key in target region for encryption
resource "aws_kms_key" "rds_eu" {
  provider    = aws.eu_west
  description = "KMS key for RDS encryption in EU"
  
  tags = {
    Name        = "${var.project_name}-rds-kms-eu"
    Environment = var.environment
  }
}

resource "aws_kms_alias" "rds_eu" {
  provider      = aws.eu_west
  name          = "alias/${var.project_name}-rds-eu"
  target_key_id = aws_kms_key.rds_eu.key_id
}

# Cross-region read replica
resource "aws_db_instance" "cross_region_replica" {
  provider    = aws.eu_west
  
  identifier     = "${var.primary_db_identifier}-replica-eu"
  replicate_source_db = data.aws_db_instance.primary.arn
  
  # Instance configuration
  instance_class        = var.replica_instance_class
  publicly_accessible   = false
  
  # Security
  storage_encrypted     = true
  kms_key_id           = aws_kms_key.rds_eu.arn
  iam_database_authentication_enabled = true
  
  # Backup
  backup_retention_period = 7
  copy_tags_to_snapshot   = true
  
  # Monitoring
  enabled_cloudwatch_logs_exports = ["postgresql", "upgrade"]
  monitoring_interval             = 60
  monitoring_role_arn            = aws_iam_role.rds_monitoring_eu.arn
  
  # Performance Insights
  performance_insights_enabled    = true
  performance_insights_retention_period = 7
  
  tags = {
    Name        = "${var.project_name}-read-replica-eu"
    Environment = var.environment
    Role        = "cross-region-replica"
  }
}

# IAM role for monitoring in EU region
resource "aws_iam_role" "rds_monitoring_eu" {
  provider = aws.eu_west
  name     = "${var.project_name}-rds-monitoring-role-eu"
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = "monitoring.rds.amazonaws.com"
        }
      }
    ]
  })
}

resource "aws_iam_role_policy_attachment" "rds_monitoring_eu" {
  provider   = aws.eu_west
  role       = aws_iam_role.rds_monitoring_eu.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonRDSEnhancedMonitoringRole"
}

# CloudWatch alarm for cross-region replica lag
resource "aws_cloudwatch_metric_alarm" "cross_region_replica_lag" {
  provider = aws.eu_west
  
  alarm_name          = "${var.project_name}-replica-eu-lag"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "2"
  metric_name         = "ReplicaLag"
  namespace           = "AWS/RDS"
  period              = "60"
  statistic           = "Average"
  threshold           = "10000" # 10 seconds (higher for cross-region)
  alarm_description   = "Cross-region replica lag is too high"
  
  dimensions = {
    DBInstanceIdentifier = aws_db_instance.cross_region_replica.id
  }
}

# Output
output "cross_region_replica_endpoint" {
  description = "Cross-region replica endpoint"
  value       = aws_db_instance.cross_region_replica.endpoint
}
```

READ REPLICA BEST PRACTICES:

✓ Use replicas for read-heavy workloads
✓ Monitor replication lag
✓ Use multiple replicas for high availability
✓ Route reads to replicas, writes to primary
✓ Handle replication lag in application
✓ Use cross-region replicas for DR
✓ Consider read-after-write consistency
✓ Load balance across replicas
✗ Don't expect zero lag
✗ Don't read from replica immediately after write
✗ Don't use for write scaling
```

### Database Sharding

```
┌────────────────────────────────────────────────────────────────┐
│              DATABASE SHARDING                                  │
└────────────────────────────────────────────────────────────────┘

Sharding = Split data across multiple databases

ARCHITECTURE:

         ┌─────────────────────┐
         │    APPLICATION      │
         └──────────┬──────────┘
                    │
         ┌──────────▼──────────┐
         │   SHARD ROUTER      │
         │  (determine shard)  │
         └──────────┬──────────┘
                    │
        ┌───────────┼───────────┐
        │           │           │
    ┌───▼───┐   ┌──▼───┐   ┌──▼───┐
    │SHARD 0│   │SHARD1│   │SHARD2│
    │Users  │   │Users │   │Users │
    │0-1000 │   │1001- │   │2001- │
    │       │   │2000  │   │3000  │
    └───────┘   └──────┘   └──────┘

SHARDING STRATEGIES:

1. HASH-BASED (modulo)
   shard = hash(key) % num_shards
   
   Pros: Even distribution
   Cons: Hard to rebalance

2. RANGE-BASED
   shard = key range (0-1000, 1001-2000, ...)
   
   Pros: Easy range queries
   Cons: Uneven distribution

3. GEOGRAPHIC
   shard = user's region
   
   Pros: Low latency
   Cons: Uneven distribution

4. DIRECTORY-BASED
   Lookup table: key → shard
   
   Pros: Flexible
   Cons: Extra lookup

SHARDING KEY SELECTION:

Good shard keys:
✓ High cardinality (many unique values)
✓ Even distribution
✓ Frequently used in queries
✓ Immutable

Bad shard keys:
✗ Low cardinality (few values)
✗ Uneven distribution
✗ Not used in queries
✗ Changes frequently

Examples:
✓ user_id (good)
✓ tenant_id (good for multi-tenant)
✗ country (bad - uneven)
✗ status (bad - low cardinality)

```javascript
// Shard manager
class ShardManager {
    constructor(shards) {
        this.shards = shards; // Array of database pools
        this.numShards = shards.length;
    }
    
    // Hash-based sharding
    getShardByHash(key) {
        const hash = this.hashCode(key);
        const shardIndex = Math.abs(hash) % this.numShards;
        return this.shards[shardIndex];
    }
    
    // Simple hash function
    hashCode(str) {
        let hash = 0;
        for (let i = 0; i < str.length; i++) {
            const char = str.charCodeAt(i);
            hash = ((hash << 5) - hash) + char;
            hash = hash & hash; // Convert to 32bit integer
        }
        return hash;
    }
    
    // Range-based sharding
    getShardByRange(id) {
        const rangeSize = 1000;
        const shardIndex = Math.floor(id / rangeSize) % this.numShards;
        return this.shards[shardIndex];
    }
    
    // Query single shard
    async query(shardKey, sql, params) {
        const shard = this.getShardByHash(shardKey);
        return await shard.query(sql, params);
    }
    
    // Query all shards (scatter-gather)
    async queryAll(sql, params) {
        const promises = this.shards.map(shard => 
            shard.query(sql, params)
        );
        const results = await Promise.all(promises);
        
        // Combine results from all shards
        return results.flatMap(result => result.rows);
    }
}

// Setup shards
const shard0 = new Pool({
    host: 'shard0.db.amazonaws.com',
    database: 'myapp_shard0',
    user: 'postgres',
    password: 'password'
});

const shard1 = new Pool({
    host: 'shard1.db.amazonaws.com',
    database: 'myapp_shard1',
    user: 'postgres',
    password: 'password'
});

const shard2 = new Pool({
    host: 'shard2.db.amazonaws.com',
    database: 'myapp_shard2',
    user: 'postgres',
    password: 'password'
});

const shardManager = new ShardManager([shard0, shard1, shard2]);

// Application usage
app.get('/users/:id', async (req, res) => {
    const userId = req.params.id;
    
    // Query correct shard
    const result = await shardManager.query(
        userId,
        'SELECT * FROM users WHERE id = $1',
        [userId]
    );
    
    res.json(result.rows[0]);
});

app.post('/users', async (req, res) => {
    const { id, name, email } = req.body;
    
    // Insert into correct shard
    const result = await shardManager.query(
        id,
        'INSERT INTO users (id, name, email) VALUES ($1, $2, $3) RETURNING *',
        [id, name, email]
    );
    
    res.json(result.rows[0]);
});

// Global query (expensive!)
app.get('/users/search', async (req, res) => {
    const { name } = req.query;
    
    // Query all shards
    const users = await shardManager.queryAll(
        'SELECT * FROM users WHERE name ILIKE $1 LIMIT 10',
        [`%${name}%`]
    );
    
    // Sort and limit globally
    users.sort((a, b) => b.created_at - a.created_at);
    const limited = users.slice(0, 10);
    
    res.json(limited);
});
```

CONSISTENT HASHING:

```javascript
// Consistent hashing for better rebalancing
class ConsistentHashing {
    constructor(shards, virtualNodes = 150) {
        this.ring = new Map();
        this.shards = shards;
        this.virtualNodes = virtualNodes;
        
        // Add shards to ring
        shards.forEach((shard, index) => {
            this.addShard(shard, index);
        });
        
        // Sort ring by hash value
        this.sortedKeys = Array.from(this.ring.keys()).sort((a, b) => a - b);
    }
    
    addShard(shard, index) {
        // Add virtual nodes for better distribution
        for (let i = 0; i < this.virtualNodes; i++) {
            const key = `shard${index}-vnode${i}`;
            const hash = this.hashCode(key);
            this.ring.set(hash, shard);
        }
    }
    
    hashCode(str) {
        let hash = 0;
        for (let i = 0; i < str.length; i++) {
            const char = str.charCodeAt(i);
            hash = ((hash << 5) - hash) + char;
            hash = hash & hash;
        }
        return hash;
    }
    
    getShard(key) {
        if (this.ring.size === 0) {
            throw new Error('No shards available');
        }
        
        const hash = this.hashCode(key);
        
        // Find first node >= hash (clockwise on ring)
        for (const nodeHash of this.sortedKeys) {
            if (nodeHash >= hash) {
                return this.ring.get(nodeHash);
            }
        }
        
        // Wrap around to first node
        return this.ring.get(this.sortedKeys[0]);
    }
    
    async query(shardKey, sql, params) {
        const shard = this.getShard(shardKey);
        return await shard.query(sql, params);
    }
}

const consistentHash = new ConsistentHashing([shard0, shard1, shard2]);

// Usage
app.get('/users/:id', async (req, res) => {
    const userId = req.params.id;
    const result = await consistentHash.query(
        userId,
        'SELECT * FROM users WHERE id = $1',
        [userId]
    );
    res.json(result.rows[0]);
});
```

CROSS-SHARD QUERIES:

```javascript
// Handling joins across shards
class CrossShardQuery {
    constructor(shardManager) {
        this.shardManager = shardManager;
    }
    
    // Get user with their posts (different shards)
    async getUserWithPosts(userId) {
        // Get user from user shard
        const userResult = await this.shardManager.query(
            userId,
            'SELECT * FROM users WHERE id = $1',
            [userId]
        );
        const user = userResult.rows[0];
        
        if (!user) {
            return null;
        }
        
        // Get posts from all shards (posts might be anywhere)
        const postResults = await this.shardManager.queryAll(
            'SELECT * FROM posts WHERE user_id = $1',
            [userId]
        );
        
        // Combine
        user.posts = postResults;
        return user;
    }
    
    // Denormalize to avoid cross-shard queries
    async createPost(userId, title, content) {
        // Store post in same shard as user
        const result = await this.shardManager.query(
            userId,
            `INSERT INTO posts (user_id, title, content, user_name) 
             VALUES ($1, $2, $3, (SELECT name FROM users WHERE id = $1))
             RETURNING *`,
            [userId, title, content]
        );
        
        return result.rows[0];
    }
}
```

SHARD REBALANCING:

```javascript
// Add new shard and rebalance
async function addShardAndRebalance(newShard) {
    console.log('Adding new shard...');
    
    // Add new shard
    const oldNumShards = shardManager.numShards;
    shardManager.shards.push(newShard);
    shardManager.numShards += 1;
    
    // Migrate data
    for (let i = 0; i < oldNumShards; i++) {
        const oldShard = shardManager.shards[i];
        
        // Get all users from old shard
        const result = await oldShard.query('SELECT * FROM users', []);
        const users = result.rows;
        
        for (const user of users) {
            // Calculate new shard
            const newShardIndex = shardManager.getShardByHash(user.id);
            const newShardPool = shardManager.shards[newShardIndex];
            
            // If moved to different shard
            if (newShardPool !== oldShard) {
                // Insert into new shard
                await newShardPool.query(
                    'INSERT INTO users (id, name, email) VALUES ($1, $2, $3)',
                    [user.id, user.name, user.email]
                );
                
                // Delete from old shard
                await oldShard.query(
                    'DELETE FROM users WHERE id = $1',
                    [user.id]
                );
                
                console.log(`Migrated user ${user.id} to new shard`);
            }
        }
    }
    
    console.log('Rebalancing complete!');
}
```

SHARDING BEST PRACTICES:

✓ Choose shard key carefully (immutable, high cardinality)
✓ Use consistent hashing for easier rebalancing
✓ Denormalize to avoid cross-shard queries
✓ Keep shard mapping in cache
✓ Monitor shard distribution
✓ Plan for rebalancing
✓ Use transactions within single shard
✗ Don't shard too early (adds complexity)
✗ Don't use changing values as shard key
✗ Don't rely on cross-shard joins
✗ Don't use distributed transactions across shards
```

### Table Partitioning

```
┌────────────────────────────────────────────────────────────────┐
│              TABLE PARTITIONING                                 │
└────────────────────────────────────────────────────────────────┘

Partitioning = Split single table into smaller pieces

DIFFERENCE FROM SHARDING:

SHARDING:
├─ Multiple databases
├─ Scale horizontally
└─ Application-level routing

PARTITIONING:
├─ Single database
├─ Improve query performance
└─ Database-level routing

PARTITIONING TYPES:

1. RANGE PARTITIONING
   Partition by range (dates, IDs)

2. LIST PARTITIONING
   Partition by discrete values (regions, categories)

3. HASH PARTITIONING
   Partition by hash function

```sql
-- RANGE PARTITIONING (PostgreSQL)

-- Create partitioned table
CREATE TABLE orders (
    id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    total DECIMAL(10, 2),
    created_at TIMESTAMP NOT NULL
) PARTITION BY RANGE (created_at);

-- Create partitions
CREATE TABLE orders_2023_q1 PARTITION OF orders
    FOR VALUES FROM ('2023-01-01') TO ('2023-04-01');

CREATE TABLE orders_2023_q2 PARTITION OF orders
    FOR VALUES FROM ('2023-04-01') TO ('2023-07-01');

CREATE TABLE orders_2023_q3 PARTITION OF orders
    FOR VALUES FROM ('2023-07-01') TO ('2023-10-01');

CREATE TABLE orders_2023_q4 PARTITION OF orders
    FOR VALUES FROM ('2023-10-01') TO ('2024-01-01');

-- Create indexes on partitions
CREATE INDEX ON orders_2023_q1 (user_id);
CREATE INDEX ON orders_2023_q2 (user_id);
CREATE INDEX ON orders_2023_q3 (user_id);
CREATE INDEX ON orders_2023_q4 (user_id);

-- Query automatically uses correct partition
SELECT * FROM orders 
WHERE created_at >= '2023-07-01' AND created_at < '2023-10-01';
-- Only scans orders_2023_q3 partition!

-- Insert goes to correct partition
INSERT INTO orders (id, user_id, total, created_at)
VALUES (1, 100, 99.99, '2023-08-15');
-- Automatically inserted into orders_2023_q3

-- LIST PARTITIONING

CREATE TABLE users (
    id BIGINT NOT NULL,
    name VARCHAR(100),
    region VARCHAR(10) NOT NULL,
    created_at TIMESTAMP
) PARTITION BY LIST (region);

-- Create partitions by region
CREATE TABLE users_us PARTITION OF users
    FOR VALUES IN ('US', 'CA');

CREATE TABLE users_eu PARTITION OF users
    FOR VALUES IN ('UK', 'DE', 'FR');

CREATE TABLE users_asia PARTITION OF users
    FOR VALUES IN ('JP', 'CN', 'IN');

CREATE TABLE users_other PARTITION OF users
    DEFAULT; -- Catch all other regions

-- HASH PARTITIONING

CREATE TABLE logs (
    id BIGINT NOT NULL,
    message TEXT,
    created_at TIMESTAMP
) PARTITION BY HASH (id);

-- Create hash partitions
CREATE TABLE logs_p0 PARTITION OF logs
    FOR VALUES WITH (MODULUS 4, REMAINDER 0);

CREATE TABLE logs_p1 PARTITION OF logs
    FOR VALUES WITH (MODULUS 4, REMAINDER 1);

CREATE TABLE logs_p2 PARTITION OF logs
    FOR VALUES WITH (MODULUS 4, REMAINDER 2);

CREATE TABLE logs_p3 PARTITION OF logs
    FOR VALUES WITH (MODULUS 4, REMAINDER 3);
```

AUTO-CREATE PARTITIONS:

```javascript
// Automatically create partitions as needed
async function ensurePartitionExists(pool, tableName, date) {
    const year = date.getFullYear();
    const month = String(date.getMonth() + 1).padStart(2, '0');
    const partitionName = `${tableName}_${year}_${month}`;
    
    // Check if partition exists
    const checkSql = `
        SELECT 1 FROM pg_class 
        WHERE relname = $1
    `;
    const result = await pool.query(checkSql, [partitionName]);
    
    if (result.rows.length > 0) {
        return; // Partition already exists
    }
    
    // Calculate date range
    const startDate = new Date(year, date.getMonth(), 1);
    const endDate = new Date(year, date.getMonth() + 1, 1);
    
    // Create partition
    const createSql = `
        CREATE TABLE ${partitionName} PARTITION OF ${tableName}
        FOR VALUES FROM ('${startDate.toISOString()}') 
                    TO ('${endDate.toISOString()}')
    `;
    
    await pool.query(createSql);
    
    // Create indexes
    await pool.query(`
        CREATE INDEX ON ${partitionName} (user_id);
        CREATE INDEX ON ${partitionName} (created_at);
    `);
    
    console.log(`Created partition: ${partitionName}`);
}

// Usage
app.post('/orders', async (req, res) => {
    const { user_id, total } = req.body;
    const created_at = new Date();
    
    // Ensure partition exists for this month
    await ensurePartitionExists(pool, 'orders', created_at);
    
    // Insert order
    const result = await pool.query(
        'INSERT INTO orders (user_id, total, created_at) VALUES ($1, $2, $3) RETURNING *',
        [user_id, total, created_at]
    );
    
    res.json(result.rows[0]);
});
```

DROP OLD PARTITIONS:

```javascript
// Archive and drop old partitions
async function archiveOldPartitions(pool, tableName, olderThanMonths) {
    const cutoffDate = new Date();
    cutoffDate.setMonth(cutoffDate.getMonth() - olderThanMonths);
    
    // Get all partitions
    const partitionsSql = `
        SELECT 
            child.relname as partition_name
        FROM pg_inherits
        JOIN pg_class parent ON pg_inherits.inhparent = parent.oid
        JOIN pg_class child ON pg_inherits.inhrelid = child.oid
        WHERE parent.relname = $1
    `;
    
    const result = await pool.query(partitionsSql, [tableName]);
    
    for (const row of result.rows) {
        const partitionName = row.partition_name;
        
        // Parse date from partition name (orders_2023_01)
        const match = partitionName.match(/_(\d{4})_(\d{2})$/);
        if (!match) continue;
        
        const year = parseInt(match[1]);
        const month = parseInt(match[2]);
        const partitionDate = new Date(year, month - 1, 1);
        
        if (partitionDate < cutoffDate) {
            console.log(`Archiving partition: ${partitionName}`);
            
            // Export to S3 or archive table
            await pool.query(`
                COPY ${partitionName} TO PROGRAM 
                'aws s3 cp - s3://my-bucket/archives/${partitionName}.csv'
                WITH CSV HEADER
            `);
            
            // Detach partition
            await pool.query(`
                ALTER TABLE ${tableName} DETACH PARTITION ${partitionName}
            `);
            
            // Drop partition
            await pool.query(`DROP TABLE ${partitionName}`);
            
            console.log(`Dropped partition: ${partitionName}`);
        }
    }
}

// Run monthly
setInterval(async () => {
    await archiveOldPartitions(pool, 'orders', 12); // Archive >12 months old
}, 30 * 24 * 60 * 60 * 1000); // Every 30 days
```

PARTITION PRUNING:

```sql
-- Query with partition pruning
EXPLAIN SELECT * FROM orders 
WHERE created_at >= '2023-07-01' 
  AND created_at < '2023-08-01';

/*
Output shows only scanning orders_2023_q3:
Seq Scan on orders_2023_q3
  Filter: (created_at >= '2023-07-01' AND created_at < '2023-08-01')
*/

-- Query without partition pruning (scans all)
EXPLAIN SELECT * FROM orders 
WHERE total > 100;

/*
Output shows scanning all partitions:
Append
  -> Seq Scan on orders_2023_q1
  -> Seq Scan on orders_2023_q2
  -> Seq Scan on orders_2023_q3
  -> Seq Scan on orders_2023_q4
*/
```

PARTITIONING BEST PRACTICES:

✓ Use for large tables (100M+ rows)
✓ Partition on commonly queried columns
✓ Use range partitioning for time-series
✓ Create indexes on partitions
✓ Monitor partition sizes
✓ Archive old partitions
✓ Use partition pruning in queries
✓ Auto-create future partitions
✗ Don't over-partition (too many partitions)
✗ Don't partition small tables
✗ Don't forget to include partition key in queries
```

### Connection Pooling

```
┌────────────────────────────────────────────────────────────────┐
│              CONNECTION POOLING                                 │
└────────────────────────────────────────────────────────────────┘

Connection Pool = Reuse database connections

WITHOUT POOLING:
Request 1: Open connection → Query → Close connection
Request 2: Open connection → Query → Close connection (slow!)
Request 3: Open connection → Query → Close connection

WITH POOLING:
┌─────────────────┐
│ Connection Pool │
│  [C1] [C2] [C3] │ ◄─── Reused
└─────────────────┘

Request 1: Get C1 → Query → Return C1
Request 2: Get C2 → Query → Return C2 (fast!)
Request 3: Get C1 → Query → Return C1

```javascript
const { Pool } = require('pg');

// Create connection pool
const pool = new Pool({
    host: 'localhost',
    port: 5432,
    database: 'myapp',
    user: 'postgres',
    password: 'password',
    
    // Pool configuration
    min: 5,          // Minimum connections
    max: 20,         // Maximum connections
    idleTimeoutMillis: 30000, // Close idle connections after 30s
    connectionTimeoutMillis: 2000, // Wait 2s for connection
    maxUses: 7500    // Recreate connection after X uses
});

// Pool events
pool.on('connect', (client) => {
    console.log('New client connected');
});

pool.on('acquire', (client) => {
    console.log('Client acquired from pool');
});

pool.on('error', (err, client) => {
    console.error('Unexpected error on idle client', err);
});

pool.on('remove', (client) => {
    console.log('Client removed from pool');
});

// Using pool
async function getUser(userId) {
    // Pool automatically manages connection
    const result = await pool.query(
        'SELECT * FROM users WHERE id = $1',
        [userId]
    );
    return result.rows[0];
}

// Manual connection management
async function complexQuery() {
    const client = await pool.connect(); // Get connection
    
    try {
        await client.query('BEGIN');
        
        const result1 = await client.query('SELECT * FROM users WHERE id = $1', [1]);
        const result2 = await client.query('INSERT INTO logs (message) VALUES ($1)', ['test']);
        
        await client.query('COMMIT');
        
        return result1.rows[0];
    } catch (error) {
        await client.query('ROLLBACK');
        throw error;
    } finally {
        client.release(); // Return to pool
    }
}

// Graceful shutdown
async function shutdown() {
    console.log('Closing database pool...');
    await pool.end();
    console.log('Pool closed');
}

process.on('SIGTERM', shutdown);
process.on('SIGINT', shutdown);
```

ADVANCED POOL CONFIGURATION:

```javascript
// Dynamic pool sizing
class DynamicPool {
    constructor(config) {
        this.basePool = new Pool({
            ...config,
            min: 5,
            max: 20
        });
        
        this.monitoring();
    }
    
    async monitoring() {
        setInterval(() => {
            const totalCount = this.basePool.totalCount;
            const idleCount = this.basePool.idleCount;
            const waitingCount = this.basePool.waitingCount;
            
            console.log(`Pool stats: total=${totalCount}, idle=${idleCount}, waiting=${waitingCount}`);
            
            // Alert if waiting
            if (waitingCount > 5) {
                console.warn('⚠️  Many connections waiting! Consider increasing pool size.');
            }
            
            // Alert if too many idle
            if (idleCount > totalCount * 0.8) {
                console.warn('⚠️  Many idle connections! Consider decreasing pool size.');
            }
        }, 10000); // Every 10 seconds
    }
    
    async query(sql, params) {
        const start = Date.now();
        try {
            const result = await this.basePool.query(sql, params);
            const duration = Date.now() - start;
            
            if (duration > 1000) {
                console.warn(`Slow query (${duration}ms): ${sql}`);
            }
            
            return result;
        } catch (error) {
            console.error('Query error:', error);
            throw error;
        }
    }
    
    async end() {
        await this.basePool.end();
    }
}

const dynamicPool = new DynamicPool({
    host: 'localhost',
    database: 'myapp',
    user: 'postgres',
    password: 'password'
});
```

PGBOUNCER (CONNECTION POOLER):

```
┌────────────────────────────────────────────────────────────────┐
│              PGBOUNCER                                          │
└────────────────────────────────────────────────────────────────┘

PgBouncer = External connection pooler for PostgreSQL

Application → PgBouncer → PostgreSQL
  (1000 conns)  (20 conns)

POOLING MODES:

1. SESSION POOLING
   Connection assigned for session
   Most compatible

2. TRANSACTION POOLING
   Connection assigned for transaction
   More efficient

3. STATEMENT POOLING
   Connection assigned for statement
   Most efficient, least compatible

```bash
# Install PgBouncer
sudo apt-get install pgbouncer

# Configure /etc/pgbouncer/pgbouncer.ini
[databases]
myapp = host=localhost port=5432 dbname=myapp

[pgbouncer]
listen_addr = 0.0.0.0
listen_port = 6432
auth_type = md5
auth_file = /etc/pgbouncer/userlist.txt
pool_mode = transaction
max_client_conn = 1000
default_pool_size = 20
min_pool_size = 5
reserve_pool_size = 5
reserve_pool_timeout = 5
max_db_connections = 50
max_user_connections = 50

# Start PgBouncer
sudo systemctl start pgbouncer

# Connect through PgBouncer
psql -h localhost -p 6432 -U postgres -d myapp
```

```javascript
// Connect to PgBouncer instead of PostgreSQL directly
const pool = new Pool({
    host: 'localhost',
    port: 6432, // PgBouncer port
    database: 'myapp',
    user: 'postgres',
    password: 'password',
    max: 100 // Can have more app connections
});
```

AWS RDS PROXY (Infrastructure as Code):

```hcl
# terraform/rds-proxy.tf

# Data source for RDS instance
data "aws_db_instance" "primary" {
  db_instance_identifier = var.primary_db_identifier
}

# Data source for VPC subnets
data "aws_subnets" "database" {
  filter {
    name   = "vpc-id"
    values = [var.vpc_id]
  }
  
  filter {
    name   = "tag:Tier"
    values = ["database"]
  }
}

# Secrets Manager secret for database credentials
resource "aws_secretsmanager_secret" "db_password" {
  name        = "${var.project_name}-db-password"
  description = "Database password for RDS Proxy"
  
  recovery_window_in_days = 7
}

resource "aws_secretsmanager_secret_version" "db_password" {
  secret_id = aws_secretsmanager_secret.db_password.id
  secret_string = jsonencode({
    username = var.db_username
    password = var.db_password
  })
}

# IAM role for RDS Proxy
resource "aws_iam_role" "rds_proxy" {
  name = "${var.project_name}-rds-proxy-role"
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = "rds.amazonaws.com"
        }
      }
    ]
  })
  
  tags = {
    Name        = "${var.project_name}-rds-proxy-role"
    Environment = var.environment
  }
}

# IAM policy for RDS Proxy to access Secrets Manager
resource "aws_iam_role_policy" "rds_proxy_secrets" {
  name = "${var.project_name}-rds-proxy-secrets-policy"
  role = aws_iam_role.rds_proxy.id
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "secretsmanager:GetSecretValue",
          "secretsmanager:DescribeSecret"
        ]
        Resource = aws_secretsmanager_secret.db_password.arn
      },
      {
        Effect = "Allow"
        Action = [
          "kms:Decrypt"
        ]
        Resource = data.aws_kms_key.rds.arn
      }
    ]
  })
}

# Security group for RDS Proxy
resource "aws_security_group" "rds_proxy" {
  name        = "${var.project_name}-rds-proxy-sg"
  description = "Security group for RDS Proxy"
  vpc_id      = var.vpc_id
  
  ingress {
    description     = "PostgreSQL from application"
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [var.app_security_group_id]
  }
  
  egress {
    description = "All outbound traffic"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  tags = {
    Name        = "${var.project_name}-rds-proxy-sg"
    Environment = var.environment
  }
}

# RDS Proxy
resource "aws_db_proxy" "main" {
  name                   = "${var.project_name}-rds-proxy"
  debug_logging          = var.environment == "dev" ? true : false
  engine_family          = "POSTGRESQL"
  auth {
    auth_scheme = "SECRETS"
    secret_arn  = aws_secretsmanager_secret.db_password.arn
    iam_auth    = "DISABLED"
  }
  
  role_arn               = aws_iam_role.rds_proxy.arn
  vpc_subnet_ids         = data.aws_subnets.database.ids
  vpc_security_group_ids = [aws_security_group.rds_proxy.id]
  
  require_tls            = true
  idle_client_timeout    = 1800 # 30 minutes
  
  tags = {
    Name        = "${var.project_name}-rds-proxy"
    Environment = var.environment
  }
}

# RDS Proxy target group
resource "aws_db_proxy_default_target_group" "main" {
  db_proxy_name = aws_db_proxy.main.name
  
  connection_pool_config {
    max_connections_percent      = 100
    max_idle_connections_percent = 50
    connection_borrow_timeout    = 120
    session_pinning_filters      = ["EXCLUDE_VARIABLE_SETS"]
  }
}

# Register RDS instance as target
resource "aws_db_proxy_target" "main" {
  db_proxy_name          = aws_db_proxy.main.name
  target_arn             = data.aws_db_instance.primary.arn
  db_instance_identifier = data.aws_db_instance.primary.id
}

# CloudWatch log group for RDS Proxy
resource "aws_cloudwatch_log_group" "rds_proxy" {
  name              = "/aws/rds/proxy/${aws_db_proxy.main.name}"
  retention_in_days = 7
  
  tags = {
    Name        = "${var.project_name}-rds-proxy-logs"
    Environment = var.environment
  }
}

# CloudWatch alarms for RDS Proxy
resource "aws_cloudwatch_metric_alarm" "proxy_connections" {
  alarm_name          = "${var.project_name}-rds-proxy-connections"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "2"
  metric_name         = "DatabaseConnectionsCurrentlyInUse"
  namespace           = "AWS/RDS"
  period              = "300"
  statistic           = "Average"
  threshold           = var.max_connections * 0.8
  alarm_description   = "RDS Proxy connection usage is high"
  alarm_actions       = [aws_sns_topic.rds_alerts.arn]
  
  dimensions = {
    DBProxyName = aws_db_proxy.main.name
  }
}

resource "aws_cloudwatch_metric_alarm" "proxy_errors" {
  alarm_name          = "${var.project_name}-rds-proxy-errors"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "1"
  metric_name         = "ClientConnectionsClosed"
  namespace           = "AWS/RDS"
  period              = "300"
  statistic           = "Sum"
  threshold           = "10"
  alarm_description   = "RDS Proxy has high error rate"
  alarm_actions       = [aws_sns_topic.rds_alerts.arn]
  
  dimensions = {
    DBProxyName = aws_db_proxy.main.name
  }
}

# Additional variables for RDS Proxy
variable "db_username" {
  description = "Database username"
  type        = string
  sensitive   = true
}

variable "db_password" {
  description = "Database password"
  type        = string
  sensitive   = true
}

variable "app_security_group_id" {
  description = "Application security group ID"
  type        = string
}

variable "max_connections" {
  description = "Maximum database connections"
  type        = number
  default     = 100
}

# Outputs
output "proxy_endpoint" {
  description = "RDS Proxy endpoint"
  value       = aws_db_proxy.main.endpoint
}

output "proxy_arn" {
  description = "RDS Proxy ARN"
  value       = aws_db_proxy.main.arn
}

output "proxy_id" {
  description = "RDS Proxy ID"
  value       = aws_db_proxy.main.id
}
```

APPLICATION CODE (Connection through RDS Proxy):

```javascript
// database/proxy-connection.js
const { Pool } = require('pg');

// Connect to RDS Proxy endpoint
const pool = new Pool({
    host: process.env.RDS_PROXY_ENDPOINT, // From Terraform output
    port: 5432,
    database: process.env.DB_NAME,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    
    // Pool configuration (proxy handles actual DB connections)
    min: 5,
    max: 100, // Can be higher since proxy manages actual DB connections
    idleTimeoutMillis: 30000,
    connectionTimeoutMillis: 2000
});

module.exports = pool;
```

CONNECTION POOLING BEST PRACTICES:

✓ Always use connection pooling
✓ Set appropriate min/max connections
✓ Monitor pool metrics
✓ Use transaction pooling when possible
✓ Return connections to pool (use finally)
✓ Handle connection errors
✓ Set connection timeout
✓ Use PgBouncer/RDS Proxy for many app servers
✗ Don't open/close connections per request
✗ Don't set max too high (DB limit)
✗ Don't forget to release connections
✗ Don't hold connections during async operations
```

---

**Part 4 Summary:**

✅ **Read Replicas** - Routing, replication lag, consistency strategies  
✅ **Sharding** - Hash/range/consistent hashing, cross-shard queries  
✅ **Partitioning** - Range/list/hash partitioning, auto-management  
✅ **Connection Pooling** - Pool configuration, PgBouncer, RDS Proxy

**Chapter 8 Complete!** Next: Chapter 9 - Reliability
