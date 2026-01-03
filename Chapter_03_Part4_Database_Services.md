# Chapter 3.5: Database Services

## Amazon RDS and MySQL Database Setup

### What is Amazon RDS?

```
RDS = Relational Database Service
    = Managed database service

┌────────────────────────────────────────────────────────────────┐
│              SELF-MANAGED VS RDS COMPARISON                     │
└────────────────────────────────────────────────────────────────┘

SELF-MANAGED DATABASE (EC2):

You handle:
├─ Install database software
├─ Configure replication
├─ Set up backups
├─ Apply security patches
├─ Monitor performance
├─ Scale storage manually
├─ Handle failover
└─ 24/7 on-call for issues

Time: 20+ hours/week managing database
Cost: EC2 + your time

AWS RDS (MANAGED):

AWS handles:
├─ ✅ Installation and setup
├─ ✅ Automatic backups
├─ ✅ Security patches
├─ ✅ Monitoring dashboard
├─ ✅ Automatic failover (Multi-AZ)
├─ ✅ Read replicas
└─ ✅ Point-in-time recovery

Time: 2 hours/week (just app development)
Cost: Slightly higher, but saves massive time

REAL-WORLD ANALOGY:
Self-managed = Owning a car (maintenance, insurance, repairs)
RDS = Uber (just pay per ride, no maintenance)
```

### Supported Database Engines

```
┌────────────────────────────────────────────────────────────────┐
│                  RDS SUPPORTED ENGINES                          │
└────────────────────────────────────────────────────────────────┘

ENGINE          TYPE        USE CASE           POPULARITY
──────          ────        ────────           ──────────

MySQL           Open Source Web apps           ⭐⭐⭐⭐⭐
                           WordPress, Drupal   

PostgreSQL      Open Source Advanced features  ⭐⭐⭐⭐⭐
                           GIS, JSON support   

MariaDB         Open Source MySQL fork         ⭐⭐⭐⭐
                           Modern alternative  

Oracle          Commercial  Enterprise apps    ⭐⭐⭐
                           Legacy systems      

SQL Server      Commercial  .NET applications  ⭐⭐⭐⭐
                           Microsoft stack     

Aurora          AWS Native  High performance   ⭐⭐⭐⭐⭐
(MySQL/PG)                 Cloud-optimized    

CHOOSING ENGINE:

Choose MySQL if:
├─ Running WordPress, Drupal, Joomla
├─ Team familiar with MySQL
├─ Need wide community support
└─ Want free and open source

Choose PostgreSQL if:
├─ Need advanced features (JSON, GIS)
├─ Complex queries and transactions
├─ Need full ACID compliance
└─ Want extensibility

Choose Aurora if:
├─ Need maximum performance
├─ Want automatic scaling
├─ Need global database
└─ Budget allows (2-3x cost of MySQL/PG)

Choose SQL Server if:
├─ .NET application stack
├─ Existing SQL Server codebase
├─ Need Windows authentication
└─ Microsoft ecosystem

Choose Oracle if:
├─ Legacy enterprise apps
├─ Complex PL/SQL code
├─ Bring-your-own-license
└─ No other option (migrate away if possible!)
```

### Creating Your First RDS Instance

```
STEP 1: Navigate to RDS Console
    AWS Console → Search "RDS" → Click "RDS"

STEP 2: Create Database
    Click: "Create database"

STEP 3: Choose Creation Method
    ○ Standard create (full control)
    ○ Easy create (AWS defaults)
    
    Select: Standard create (to learn all options)

STEP 4: Engine Options
    Engine type: MySQL
    Edition: MySQL Community
    Version: MySQL 8.0.35 (latest stable)
    
    ⚠️ In production, test new versions before upgrading

STEP 5: Templates
    ○ Production (Multi-AZ, optimized)
    ○ Dev/Test (Single AZ, less expensive)
    ○ Free tier (db.t2.micro, 20GB)
    
    Choose: Free tier (for learning)

STEP 6: Settings
    DB instance identifier: my-mysql-db
    (This is the name, not the database name)
    
    Master username: admin
    (Avoid "root" - security best practice)
    
    Master password: YourSecurePassword123!
    ☑ Auto generate password (recommended)
    
    ⚠️ Save credentials securely!

STEP 7: Instance Configuration
    DB instance class:
    ├─ Standard classes (m6i, m5)
    ├─ Memory optimized (r6i, r5)
    └─ Burstable classes (t3, t2) ← Free tier
    
    Choose: db.t3.micro (or db.t2.micro for free tier)
    ├─ vCPU: 2
    ├─ RAM: 1 GB
    └─ Cost: Free tier or ~$15/month

STEP 8: Storage
    Storage type: General Purpose SSD (gp3)
    Allocated storage: 20 GB (free tier max)
    
    ☑ Enable storage autoscaling
    Maximum storage threshold: 100 GB
    
    (Database will automatically grow if needed)

STEP 9: Availability & Durability
    Multi-AZ deployment:
    ○ Create a standby instance (recommended production)
    ○ Do not create a standby instance (free tier)
    
    Choose: No standby (free tier)
    
    Multi-AZ Explained:
    ┌────────────────────────────────────────┐
    │ Primary DB (us-east-1a)                │
    │         ↓ Synchronous replication      │
    │ Standby DB (us-east-1b)                │
    │                                        │
    │ If primary fails → automatic failover  │
    │ Downtime: 60-120 seconds              │
    └────────────────────────────────────────┘

STEP 10: Connectivity
    VPC: Default VPC
    
    Public access:
    ○ Yes (accessible from internet) ← For learning
    ○ No (VPC only) ← Production best practice
    
    Choose: Yes (but restrict via security group)
    
    VPC security group:
    ○ Create new
    ○ Choose existing
    
    Create new:
    Name: rds-mysql-sg
    
    Existing VPC security groups:
    ☑ default
    ☑ rds-mysql-sg

STEP 11: Database Authentication
    ○ Password authentication
    ○ Password and IAM database authentication
    ○ Password and Kerberos authentication
    
    Choose: Password authentication

STEP 12: Additional Configuration
    Initial database name: myappdb
    (This creates the first database)
    
    DB parameter group: default.mysql8.0
    
    ☑ Enable automated backups
    Backup retention period: 7 days
    Backup window: No preference
    
    ☑ Enable encryption
    Master key: (default) aws/rds
    
    ☑ Enable Enhanced Monitoring
    Granularity: 60 seconds
    
    Maintenance window: No preference
    ☑ Enable auto minor version upgrade

STEP 13: Review & Create
    Estimated monthly cost: $0 (free tier) or ~$15
    
    Click: "Create database"
    
    Status: Creating → Available (5-10 minutes)

STEP 14: Get Connection Details
    Click on: my-mysql-db
    
    Endpoint: my-mysql-db.abc123.us-east-1.rds.amazonaws.com
    Port: 3306
    
    Save these for connecting!
```

### Configuring Security Group

```
CRITICAL: By default, RDS is not accessible!

STEP 1: Find Security Group
    RDS Console → my-mysql-db → Connectivity & security
    Security group: rds-mysql-sg (click it)

STEP 2: Add Inbound Rule
    Security Groups → rds-mysql-sg → Inbound rules → Edit
    
    Click: Add rule
    
    Type: MYSQL/Aurora
    Protocol: TCP
    Port: 3306
    Source: 
    ├─ My IP (recommended for learning)
    │  └─ Auto-fills your current IP
    └─ Custom: 0.0.0.0/0 (NOT RECOMMENDED - anyone can try to connect!)
    
    Description: MySQL access from my computer
    
    Save rules

PRODUCTION BEST PRACTICE:
Only allow connections from your application servers:

Source: sg-app-servers (security group of EC2 instances)
Description: MySQL access from application tier

This ensures database only accessible from your apps,
not directly from internet!
```

### Connecting to RDS MySQL

```
METHOD 1: From Your Computer (MySQL Client)

# Install MySQL client
# Mac:
brew install mysql-client

# Ubuntu/Debian:
sudo apt install mysql-client

# Amazon Linux:
sudo yum install mysql

# Connect
mysql -h my-mysql-db.abc123.us-east-1.rds.amazonaws.com \
      -P 3306 \
      -u admin \
      -p

Enter password: [your password]

mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| myappdb            |
| mysql              |
| performance_schema |
+--------------------+

mysql> USE myappdb;
Database changed

mysql> CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
Query OK, 0 rows affected

mysql> INSERT INTO users (username, email) 
       VALUES ('john_doe', 'john@example.com');
Query OK, 1 row affected

mysql> SELECT * FROM users;
+----+----------+-------------------+---------------------+
| id | username | email             | created_at          |
+----+----------+-------------------+---------------------+
|  1 | john_doe | john@example.com  | 2026-01-03 10:30:00 |
+----+----------+-------------------+---------------------+

✅ Database working!

METHOD 2: From EC2 Instance

# SSH to EC2 instance
ssh -i my-key.pem ec2-user@ec2-ip

# Install MySQL client
sudo yum install mysql -y

# Connect (same command as above)
mysql -h my-mysql-db.abc123.us-east-1.rds.amazonaws.com -u admin -p

METHOD 3: From Application (Node.js Example)

const mysql = require('mysql2');

const connection = mysql.createConnection({
  host: 'my-mysql-db.abc123.us-east-1.rds.amazonaws.com',
  port: 3306,
  user: 'admin',
  password: process.env.DB_PASSWORD, // Store securely!
  database: 'myappdb'
});

connection.connect((err) => {
  if (err) {
    console.error('Error connecting:', err);
    return;
  }
  console.log('Connected to RDS MySQL!');
});

connection.query('SELECT * FROM users', (err, results) => {
  if (err) throw err;
  console.log(results);
});

connection.end();

⚠️ SECURITY: Never hardcode passwords!
Use environment variables or AWS Secrets Manager
```

### RDS Pricing Estimation

```
┌────────────────────────────────────────────────────────────────┐
│                  RDS COST BREAKDOWN                             │
└────────────────────────────────────────────────────────────────┘

PRICING COMPONENTS:

1. INSTANCE HOURS
   └─ Charged per hour the instance runs

2. STORAGE
   ├─ GB-month for allocated storage
   └─ IOPS if using Provisioned IOPS

3. BACKUP STORAGE
   ├─ Free: Up to 100% of database size
   └─ Paid: Backups beyond database size

4. DATA TRANSFER
   ├─ Free: Within same AZ
   ├─ Paid: Cross-AZ, Cross-region, Internet
   └─ $0.01-0.02/GB typically

EXAMPLE 1: Small App (Free Tier)
├─ Instance: db.t2.micro
├─ Storage: 20 GB SSD
├─ Multi-AZ: No
├─ Hours: 750/month (free tier limit)
└─ Cost: $0/month (first 12 months)

After free tier expires: ~$15/month

EXAMPLE 2: Production App
├─ Instance: db.t3.medium (2 vCPU, 4 GB RAM)
├─ Storage: 100 GB gp3
├─ Multi-AZ: Yes (for HA)
├─ Backups: 7 days (free)
├─ Hours: 730/month (24/7)
└─ Cost: ~$122/month

Breakdown:
├─ Instance: $60/month × 2 (Multi-AZ) = $120
├─ Storage: 100 GB × $0.115 = $11.50 × 2 = $23
├─ Backup: Free (within 100GB)
└─ Total: ~$143/month

EXAMPLE 3: Large App
├─ Instance: db.m5.xlarge (4 vCPU, 16 GB RAM)
├─ Storage: 500 GB gp3 + 5,000 IOPS
├─ Multi-AZ: Yes
├─ Read Replicas: 2 (for scaling reads)
├─ Hours: 730/month
└─ Cost: ~$850/month

Breakdown:
├─ Primary: $280 × 2 (Multi-AZ) = $560
├─ Read Replicas: $280 × 2 = $560
├─ Storage: 500 GB × $0.115 × 4 instances = $230
├─ IOPS: 5,000 × $0.20 = $1,000 (if using io1/io2)
└─ Total: ~$850/month (using gp3, much less with io)

COST OPTIMIZATION TIPS:

1. USE RESERVED INSTANCES
   ├─ 1-year: 30-40% discount
   └─ 3-year: 50-60% discount
   
   Example:
   db.t3.medium On-Demand: $122/month
   db.t3.medium Reserved (3-year): $65/month
   Savings: $684/year

2. RIGHT-SIZE YOUR INSTANCE
   ├─ Monitor CPU/memory usage
   ├─ Start small, scale up if needed
   └─ Use Performance Insights (free)

3. USE AURORA SERVERLESS V2
   ├─ For unpredictable workloads
   ├─ Auto-scales capacity
   └─ Pay per ACU-second

4. OPTIMIZE STORAGE
   ├─ Use gp3 instead of gp2 (20% cheaper)
   ├─ Don't over-provision
   └─ Enable storage autoscaling

5. MANAGE BACKUPS
   ├─ Keep only necessary backup retention
   ├─ Delete old snapshots
   └─ Use lifecycle policies

6. USE GRAVITON INSTANCES
   ├─ ARM-based processors
   ├─ 35% better price/performance
   └─ Example: db.t4g.medium vs db.t3.medium
```

### Amazon Aurora Overview

```
┌────────────────────────────────────────────────────────────────┐
│               AURORA: AWS'S PREMIUM DATABASE                    │
└────────────────────────────────────────────────────────────────┘

WHAT IS AURORA?
AWS's custom-built, cloud-native relational database

COMPATIBILITY:
├─ Aurora MySQL (compatible with MySQL 5.7, 8.0)
└─ Aurora PostgreSQL (compatible with PostgreSQL 11, 12, 13, 14, 15)

Why "compatible"? Not exact MySQL/PostgreSQL, but:
✅ Same SQL syntax
✅ Same drivers work
✅ Can migrate with minimal changes
✅ 3-5x better performance

AURORA VS STANDARD RDS:

ASPECT              STANDARD RDS       AURORA
──────              ────────────       ──────

Performance         1x                 3-5x faster
Replication         Manual setup       Automatic (6 copies)
Failover time       60-120 seconds     10-30 seconds
Read replicas       Max 5              Max 15
Storage scaling     Manual             Automatic (10GB → 128TB)
Backups            Point-in-time       Continuous, no impact
Cost               $                   $$ (2-3x)
Availability       99.9%               99.99%

ARCHITECTURE VISUALIZATION:

Standard RDS:
    ┌─────────────┐
    │   Primary   │
    │     DB      │
    └─────────────┘
         ↓ Replication
    ┌─────────────┐
    │   Standby   │ (Multi-AZ)
    │     DB      │
    └─────────────┘

Aurora:
    ┌─────────────┐
    │   Primary   │ ← Writes
    │   Instance  │
    └─────────────┘
         ↓ Writes to shared storage
    ┌─────────────────────────────────┐
    │   Shared Storage Layer          │
    │   ┌───┐ ┌───┐ ┌───┐            │
    │   │AZ1│ │AZ2│ │AZ3│            │
    │   │ 2 │ │ 2 │ │ 2 │ = 6 copies │
    │   └───┘ └───┘ └───┘            │
    └─────────────────────────────────┘
         ↑ Reads from shared storage
    ┌─────────────┐
    │  Read       │ ← Reads
    │  Replica 1  │
    └─────────────┘
    ┌─────────────┐
    │  Read       │ ← Reads
    │  Replica 2  │
    └─────────────┘

BENEFITS:

1. AUTOMATIC FAILOVER
   Primary fails → Read replica promoted in 30 seconds
   
2. STORAGE AUTO-SCALING
   Starts at 10GB, grows to 128TB automatically
   No downtime, no manual intervention
   
3. SELF-HEALING STORAGE
   Continuous backup to S3
   Data blocks continuously scanned and repaired
   
4. BACKTRACK (Time Travel!)
   Rewind database to any point in last 72 hours
   Without restore from backup
   
5. GLOBAL DATABASE
   Single database spans multiple regions
   < 1 second replication lag
   Disaster recovery + low latency reads

WHEN TO USE AURORA:

✅ USE AURORA IF:
├─ Need maximum performance
├─ High traffic (1000+ TPS)
├─ Need automatic scaling
├─ Want minimal failover time
├─ Budget allows (2-3x cost)
└─ Running critical production workloads

❌ USE STANDARD RDS IF:
├─ Low traffic (< 100 TPS)
├─ Development/testing
├─ Cost is primary concern
├─ Simple use case
└─ Don't need extra features
```

### Creating Aurora Cluster

```
STEP 1: RDS Console → Create Database

STEP 2: Engine Options
    Engine type: Amazon Aurora
    Edition:
    ○ Aurora MySQL-Compatible
    ○ Aurora PostgreSQL-Compatible
    
    Choose: Aurora MySQL-Compatible
    Version: Aurora MySQL 3.04.0 (MySQL 8.0.28 compatible)

STEP 3: Templates
    ○ Production
    ○ Dev/Test
    
    Choose: Dev/Test (cheaper)

STEP 4: Settings
    DB cluster identifier: my-aurora-cluster
    Master username: admin
    Master password: [auto-generate or set]

STEP 5: Instance Configuration
    DB instance class:
    ├─ Memory optimized (best for Aurora)
    ├─ Burstable classes (dev/test)
    
    Choose: db.t3.medium
    └─ 2 vCPU, 4 GB RAM, ~$58/month

STEP 6: Availability & Durability
    ☑ Create an Aurora Replica/Reader node
    (Creates read replica in different AZ)
    
    Result: 2 instances (writer + reader)

STEP 7: Connectivity
    VPC: Default VPC
    Public access: No (production best practice)
    
    VPC security group: aurora-sg

STEP 8: Additional Configuration
    Initial database name: myapp
    
    DB cluster parameter group: default.aurora-mysql8.0
    DB parameter group: default.aurora-mysql8.0
    
    Backup retention: 7 days
    
    ☑ Enable Backtrack
    Target backtrack window: 24 hours
    
    ☑ Enable Enhanced Monitoring

STEP 9: Create Database
    Estimated cost: ~$116/month (2 instances)
    
    Status: Creating (10-15 minutes)
    
    Result:
    ┌──────────────────────────────────────┐
    │ Cluster: my-aurora-cluster           │
    ├──────────────────────────────────────┤
    │ Writer:                              │
    │ my-aurora-cluster-instance-1         │
    │ Endpoint: xxx.cluster-xxx.region... │
    │                                      │
    │ Reader:                              │
    │ my-aurora-cluster-instance-2         │
    │ Endpoint: xxx.cluster-ro-xxx.region │
    └──────────────────────────────────────┘

STEP 10: Connect to Aurora
    # Write endpoint (for INSERT, UPDATE, DELETE)
    mysql -h my-aurora-cluster.cluster-xxx.us-east-1.rds.amazonaws.com \
          -u admin -p
    
    # Read endpoint (for SELECT)
    mysql -h my-aurora-cluster.cluster-ro-xxx.us-east-1.rds.amazonaws.com \
          -u admin -p
```

### Aurora Serverless V2

```
┌────────────────────────────────────────────────────────────────┐
│              AURORA SERVERLESS V2                               │
└────────────────────────────────────────────────────────────────┘

WHAT: Database that auto-scales capacity based on load

TRADITIONAL AURORA:
    You choose: db.t3.medium (fixed capacity)
    Problem: 
    ├─ Over-provisioned during low traffic (waste money)
    └─ Under-provisioned during spikes (slow)

AURORA SERVERLESS V2:
    You set: Min 0.5 ACU, Max 4 ACU
    Aurora auto-scales between min and max
    
    ACU = Aurora Capacity Unit (2 GB RAM + CPU)

EXAMPLE: E-Commerce Site
    Normal hours: 0.5 ACU ($43/month)
    Sale event:   4 ACU ($344/month)
    
    Aurora automatically scales up during sale,
    scales down after. You pay only for usage!

COST:
├─ $0.12/ACU-hour (MySQL)
├─ $0.16/ACU-hour (PostgreSQL)
└─ Billed per second (60-second minimum)

WHEN TO USE:
✅ Unpredictable workloads
✅ Intermittent traffic
✅ Dev/test databases (scale to 0 overnight)
✅ Multi-tenant apps (traffic varies by customer)

CREATING SERVERLESS V2:

STEP 1: Create Database → Aurora → Serverless v2

STEP 2: Capacity Settings
    Minimum ACUs: 0.5 (1 GB RAM)
    Maximum ACUs: 4 (8 GB RAM)
    
    Scaling increments: 0.5 ACU
    Scaling is instantaneous!

COST EXAMPLE:
If scaled to 2 ACU for 10 hours:
2 ACU × 10 hours × $0.12 = $2.40

If scaled to 0.5 ACU for rest of month:
0.5 ACU × 710 hours × $0.12 = $42.60

Total: $45/month

vs Fixed db.t3.medium: $58/month

Savings depend on traffic pattern!
```

### Amazon DynamoDB Overview and Table Creation

```
┌────────────────────────────────────────────────────────────────┐
│              DYNAMODB: NOSQL DATABASE                           │
└────────────────────────────────────────────────────────────────┘

WHAT IS DYNAMODB?
Fully managed NoSQL database (key-value and document)

RELATIONAL DB (RDS)      vs      NOSQL (DYNAMODB)
────────────────────              ────────────────

Tables with schemas                Flexible schema
Rows and columns                   Items and attributes
SQL queries                        Key-based lookups
ACID transactions                  Eventually consistent (default)
Vertical scaling                   Horizontal scaling (infinite)
Relations with JOINs               Denormalized data

WHEN TO USE EACH:

USE RDS (SQL) WHEN:
├─ Need complex queries with JOINs
├─ Need strict consistency
├─ Reporting and analytics
├─ Known access patterns
└─ Team knows SQL

USE DYNAMODB WHEN:
├─ Need massive scale (millions TPS)
├─ Need single-digit millisecond latency
├─ Simple key-value lookups
├─ Gaming, IoT, mobile apps
└─ Unpredictable traffic patterns

REAL-WORLD EXAMPLES:

GOOD FOR DYNAMODB:
├─ User sessions (fast key-value lookup)
├─ Shopping carts
├─ IoT sensor data (time series)
├─ Gaming leaderboards
└─ Mobile app data sync

GOOD FOR RDS:
├─ Financial transactions (ACID required)
├─ Complex reporting
├─ Multi-table queries
├─ Traditional apps (WordPress, etc.)
└─ Strong consistency requirements
```

### DynamoDB Core Concepts

```
┌────────────────────────────────────────────────────────────────┐
│              DYNAMODB TERMINOLOGY                               │
└────────────────────────────────────────────────────────────────┘

TABLE = Collection of items
    Example: Users table

ITEM = Single record (like a row)
    Example: One user

ATTRIBUTE = Field in item (like a column)
    Example: username, email, age

PRIMARY KEY = Unique identifier for item
    Two types:
    1. Partition Key only (simple)
    2. Partition Key + Sort Key (composite)

PARTITION KEY (PK):
    Determines which partition stores the item
    Must be unique if no sort key
    Example: userID

SORT KEY (SK):
    Optional, allows multiple items with same PK
    Items with same PK sorted by SK
    Example: timestamp

SECONDARY INDEX:
    Alternate key for queries
    Two types: GSI and LSI
```

### DynamoDB Data Model Example

```
TABLE: Users
┌──────────┬──────────┬──────────┬──────────┬──────────┐
│ userID   │ username │ email    │ age      │ country  │
│ (PK)     │          │          │          │          │
├──────────┼──────────┼──────────┼──────────┼──────────┤
│ U001     │ john     │ j@e.com  │ 25       │ US       │
│ U002     │ sarah    │ s@e.com  │ 30       │ UK       │
│ U003     │ mike     │ m@e.com  │ 22       │ US       │
└──────────┴──────────┴──────────┴──────────┴──────────┘

Query by userID: GetItem (fast, single-digit ms)

TABLE: Orders (Composite Key)
┌──────────┬───────────┬───────────┬────────┬────────┐
│ userID   │ orderDate │ productID │ qty    │ total  │
│ (PK)     │ (SK)      │           │        │        │
├──────────┼───────────┼───────────┼────────┼────────┤
│ U001     │ 2026-01-01│ P123      │ 2      │ $50    │
│ U001     │ 2026-01-02│ P456      │ 1      │ $30    │
│ U001     │ 2026-01-03│ P789      │ 3      │ $90    │
│ U002     │ 2026-01-01│ P123      │ 1      │ $25    │
└──────────┴───────────┴───────────┴────────┴────────┘

Query: "Get all orders for U001"
Result: All 3 orders (sorted by orderDate)

Query: "Get U001's orders in January 2026"
Result: Filtered by date range
```

### Creating DynamoDB Table

```
STEP 1: DynamoDB Console → Tables → Create table

STEP 2: Table Details
    Table name: Users
    
    Partition key: userID (String)
    Sort key: None (leave empty for simple key)
    
    Alternative with sort key:
    ├─ Table name: Orders
    ├─ Partition key: userID (String)
    └─ Sort key: orderDate (String)

STEP 3: Table Settings
    ○ Customize settings
    ○ Default settings
    
    Choose: Customize settings

STEP 4: Table Class
    ○ DynamoDB Standard (frequent access)
    ○ DynamoDB Standard-IA (infrequent access, 50% cheaper)
    
    Choose: Standard

STEP 5: Capacity Settings
    ○ On-demand (pay per request)
    ○ Provisioned (pre-allocated capacity)
    
    ON-DEMAND:
    ├─ No capacity planning
    ├─ Auto-scales
    ├─ Pay per request: $1.25/million reads, $6.25/million writes
    └─ Use: Unpredictable traffic
    
    PROVISIONED:
    ├─ Set RCU (Read Capacity Units) and WCU (Write Capacity Units)
    ├─ 1 RCU = 1 strongly consistent read/sec (4KB item)
    ├─ 1 WCU = 1 write/sec (1KB item)
    ├─ Cost: $0.00013/WCU-hour, $0.00013/RCU-hour
    └─ Use: Predictable traffic (cheaper)
    
    Choose: On-demand (simpler for learning)

STEP 6: Encryption
    ○ Owned by Amazon DynamoDB (free)
    ○ AWS managed key (free)
    ○ Customer managed key (KMS charges apply)
    
    Choose: Owned by Amazon DynamoDB

STEP 7: Create Table
    Click: Create table
    
    Status: Creating → Active (few seconds)
    
    ✅ Table ready to use!

STEP 8: Insert Item (Console)
    Tables → Users → Explore table items → Create item
    
    JSON view:
    {
      "userID": "U001",
      "username": "john_doe",
      "email": "john@example.com",
      "age": 25,
      "country": "US"
    }
    
    Click: Create item
    
    ✅ Item added!

STEP 9: Query Items
    Scan: Get all items (expensive, avoid in production)
    Query: Get items by partition key (fast)
    
    Query for userID = "U001":
    └─ Returns that specific user instantly
```

### Working with DynamoDB (Code Examples)

```javascript
// AWS SDK v3 for JavaScript
const { DynamoDBClient } = require("@aws-sdk/client-dynamodb");
const { 
  PutCommand, 
  GetCommand, 
  QueryCommand,
  ScanCommand,
  UpdateCommand,
  DeleteCommand,
  DynamoDBDocumentClient 
} = require("@aws-sdk/lib-dynamodb");

// Create client
const client = new DynamoDBClient({ region: "us-east-1" });
const docClient = DynamoDBDocumentClient.from(client);

// 1. PUT ITEM (Create/Update)
async function createUser() {
  const command = new PutCommand({
    TableName: "Users",
    Item: {
      userID: "U001",
      username: "john_doe",
      email: "john@example.com",
      age: 25,
      country: "US",
      createdAt: new Date().toISOString()
    }
  });
  
  const response = await docClient.send(command);
  console.log("User created:", response);
}

// 2. GET ITEM (Read by primary key)
async function getUser(userID) {
  const command = new GetCommand({
    TableName: "Users",
    Key: { userID }
  });
  
  const response = await docClient.send(command);
  console.log("User:", response.Item);
}

// 3. QUERY (Find by partition key)
async function getUserOrders(userID) {
  const command = new QueryCommand({
    TableName: "Orders",
    KeyConditionExpression: "userID = :uid",
    ExpressionAttributeValues: {
      ":uid": userID
    }
  });
  
  const response = await docClient.send(command);
  console.log("Orders:", response.Items);
}

// 4. QUERY with Sort Key Condition
async function getRecentOrders(userID, fromDate) {
  const command = new QueryCommand({
    TableName: "Orders",
    KeyConditionExpression: "userID = :uid AND orderDate >= :date",
    ExpressionAttributeValues: {
      ":uid": userID,
      ":date": fromDate
    }
  });
  
  const response = await docClient.send(command);
  console.log("Recent orders:", response.Items);
}

// 5. UPDATE ITEM
async function updateUserEmail(userID, newEmail) {
  const command = new UpdateCommand({
    TableName: "Users",
    Key: { userID },
    UpdateExpression: "SET email = :email",
    ExpressionAttributeValues: {
      ":email": newEmail
    },
    ReturnValues: "ALL_NEW"
  });
  
  const response = await docClient.send(command);
  console.log("Updated user:", response.Attributes);
}

// 6. DELETE ITEM
async function deleteUser(userID) {
  const command = new DeleteCommand({
    TableName: "Users",
    Key: { userID }
  });
  
  await docClient.send(command);
  console.log("User deleted");
}

// 7. SCAN (Get all items - use sparingly!)
async function getAllUsers() {
  const command = new ScanCommand({
    TableName: "Users"
  });
  
  const response = await docClient.send(command);
  console.log("All users:", response.Items);
  console.log("Count:", response.Count);
}

// ⚠️ SCAN is expensive! Use Query when possible
// Scan reads entire table, charges for all items scanned
```

### DynamoDB Best Practices

```
1. DESIGN FOR QUERY PATTERNS
   ❌ Don't: Design schema first, then query
   ✅ Do: Know queries first, design schema to support them
   
   Example:
   Need: "Get user's orders from last month"
   Schema: PK = userID, SK = orderDate
   Query: KeyCondition userID = X AND orderDate >= Y

2. USE COMPOSITE KEYS
   Enables range queries on sort key
   
   Example: PK = userID, SK = orderDate
   └─ Query all orders for user in date range

3. AVOID SCANS
   Scan reads entire table (expensive!)
   Always use Query or GetItem

4. DENORMALIZE DATA
   No JOINs in DynamoDB!
   Store related data together
   
   ❌ Normalized:
      Users table, Orders table (separate)
      
   ✅ Denormalized:
      Orders table includes user info
      {
        orderID: "O123",
        userID: "U001",
        userName: "John", ← Duplicated
        productID: "P456"
      }

5. USE GLOBAL SECONDARY INDEXES (GSI)
   Query on non-primary-key attributes
   
   Example:
   Table: Users (PK: userID)
   GSI: email-index (PK: email)
   
   Now can query by email!

6. ENABLE POINT-IN-TIME RECOVERY
   Backup without performance impact
   Restore to any point in last 35 days

7. USE ON-DEMAND FOR UNPREDICTABLE TRAFFIC
   No capacity planning needed
   Automatically scales

8. USE PROVISIONED FOR PREDICTABLE TRAFFIC
   Cheaper if you can estimate capacity
   Set auto-scaling if traffic varies
```

### DynamoDB vs RDS Decision Tree

```
┌────────────────────────────────────────────────────────────────┐
│           CHOOSING BETWEEN DYNAMODB AND RDS                     │
└────────────────────────────────────────────────────────────────┘

START:
│
├─ Need complex queries with JOINs? ──Yes──> Use RDS
│                                     
└─No
   │
   ├─ Need ACID transactions? ──Yes──> Use RDS (or DynamoDB Transactions)
   │
   └─No
      │
      ├─ Need massive scale (millions TPS)? ──Yes──> Use DynamoDB
      │
      └─No
         │
         ├─ Need sub-10ms latency? ──Yes──> Use DynamoDB
         │
         └─No
            │
            ├─ Team knows SQL well? ──Yes──> Use RDS
            │
            └─No
               │
               └──> Either works! Consider:
                    ├─ Cost (DynamoDB on-demand can be pricey)
                    ├─ Operational overhead (DynamoDB = zero)
                    ├─ Future scale requirements
                    └─ Developer experience

HYBRID APPROACH:
Many apps use BOTH:
├─ DynamoDB: User sessions, carts, real-time data
└─ RDS: Orders, inventory, analytics
```

---

## Chapter 3.5 Summary

**Key Takeaways:**

1. **RDS** provides managed relational databases (MySQL, PostgreSQL, SQL Server, Oracle)

2. **Aurora** is AWS's premium database, offering 3-5x better performance than standard RDS

3. **Aurora Serverless V2** automatically scales capacity based on load

4. **DynamoDB** is a NoSQL database for massive scale and single-digit millisecond latency

5. **Choosing database**: RDS for complex queries/JOINs, DynamoDB for scale/performance

6. **Cost**: RDS from $15/month, Aurora from $58/month, DynamoDB pay-per-request

7. **Best Practices**: Multi-AZ for production, automated backups, proper security groups

---

**What's Next:** Section 3.6 covers Serverless Computing (AWS Lambda and API Gateway)
