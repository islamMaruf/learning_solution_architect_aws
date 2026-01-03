# Chapter 3: AWS Fundamentals and Cloud Infrastructure Basics (Part 2)

## 3.3 Storage Services

### Amazon Elastic Block Store (EBS)

**What is EBS?**

EBS = Virtual hard drives for EC2 instances

```
┌────────────────────────────────────────────────────────────────┐
│                    EBS: BLOCK STORAGE                           │
└────────────────────────────────────────────────────────────────┘

REAL-WORLD ANALOGY:
EBS = External hard drive for your computer
├─ Plugs into EC2 instance
├─ Persistent (data survives instance termination)
├─ Can be detached and attached to different instances
└─ Available in different sizes and speeds

EXAMPLE:
    ┌──────────────┐
    │ EC2 Instance │
    │              │
    │ (compute)    │
    └──────────────┘
           │
           │ attached
           │
           ▼
    ┌──────────────┐
    │ EBS Volume   │
    │ 100 GB       │
    │ (storage)    │
    └──────────────┘
```

**EBS Volume Types:**

```
┌────────────────────────────────────────────────────────────────┐
│                  EBS VOLUME TYPES                               │
└────────────────────────────────────────────────────────────────┘

TYPE         NAME               USE CASE            SPEED    COST
────         ────               ────────            ─────    ────

gp3          General Purpose    Most workloads      Good     💰
             SSD (Latest)       Boot volumes        

gp2          General Purpose    Legacy              Good     💰
             SSD (Previous)     (use gp3 instead)   

io2          Provisioned IOPS   Databases          Fast     💰💰💰
             SSD                Critical apps       

st1          Throughput         Big data           Medium   💰
             Optimized HDD      Log processing      

sc1          Cold HDD           Infrequent access  Slow     💰
                               Archives            

DETAILED COMPARISON:

GP3 (General Purpose SSD) - RECOMMENDED FOR MOST USES
├─ Size: 1 GB - 16 TB
├─ IOPS: 3,000-16,000 (configurable)
├─ Throughput: 125-1,000 MB/s
├─ Cost: $0.08/GB-month
└─ Use: Boot volumes, dev/test, apps

IO2 (Provisioned IOPS SSD) - HIGH PERFORMANCE
├─ Size: 4 GB - 16 TB
├─ IOPS: Up to 64,000 (!)
├─ Throughput: Up to 1,000 MB/s
├─ Cost: $0.125/GB-month + $0.065/IOPS
├─ Use: Databases (MySQL, Oracle, SQL Server)
└─ When: Need consistent low latency

ST1 (Throughput Optimized HDD) - BIG DATA
├─ Size: 125 GB - 16 TB
├─ Throughput: Up to 500 MB/s
├─ Cost: $0.045/GB-month
├─ Use: Big data, log processing, Kafka
└─ When: Sequential reads, not random access

SC1 (Cold HDD) - ARCHIVES
├─ Size: 125 GB - 16 TB
├─ Throughput: Up to 250 MB/s
├─ Cost: $0.015/GB-month (cheapest!)
├─ Use: Infrequent access, cold data
└─ When: Cost is priority, performance isn't
```

**Understanding IOPS:**

```
IOPS = Input/Output Operations Per Second

ANALOGY: Restaurant
├─ IOPS = Number of customers served/hour
├─ Throughput = Amount of food delivered/hour
└─ Low IOPS + High Throughput = Buffet (feed many slowly)
    High IOPS + Low Throughput = Fast food (serve many quickly)

DATABASE NEEDS:
├─ High IOPS (many small reads/writes)
├─ Example: 10,000 transactions/second
└─ Use: io2 volumes

BIG DATA NEEDS:
├─ High Throughput (large sequential reads)
├─ Example: Read 500 MB/s from log files
└─ Use: st1 volumes

TYPICAL APP:
├─ Moderate IOPS (3,000)
├─ Moderate Throughput (125 MB/s)
└─ Use: gp3 volumes
```

**Creating and Attaching EBS Volumes:**

```
STEP 1: Create EBS Volume
    EC2 Console → Volumes → Create Volume
    
    Settings:
    ├─ Type: gp3
    ├─ Size: 10 GB
    ├─ Availability Zone: us-east-1a (MUST match EC2!)
    ├─ Snapshot: None (new volume)
    └─ Encryption: Enable (recommended)

STEP 2: Attach to EC2 Instance
    Right-click volume → Attach Volume
    ├─ Instance: Select your EC2 instance
    ├─ Device: /dev/sdf (Linux) or xvdf
    └─ Click "Attach"

STEP 3: Format and Mount (From inside EC2)
    # Check if volume is attached
    lsblk
    
    Output:
    NAME    MAJ:MIN RM SIZE RO TYPE MOUNTPOINT
    xvda    202:0    0   8G  0 disk 
    └─xvda1 202:1    0   8G  0 part /
    xvdf    202:80   0  10G  0 disk     ← New volume
    
    # Create filesystem
    sudo mkfs -t ext4 /dev/xvdf
    
    # Create mount point
    sudo mkdir /data
    
    # Mount volume
    sudo mount /dev/xvdf /data
    
    # Verify
    df -h
    /dev/xvdf        10G   24M  9.5G   1% /data
    
    # Auto-mount on reboot (add to /etc/fstab)
    echo '/dev/xvdf /data ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab

STEP 4: Use Your New Storage
    cd /data
    echo "Hello from EBS!" > test.txt
    
    ✅ Data persists even if EC2 instance stops!
```

**EBS Snapshots:**

```
┌────────────────────────────────────────────────────────────────┐
│                    EBS SNAPSHOTS                                │
└────────────────────────────────────────────────────────────────┘

WHAT: Backup of EBS volume stored in S3

FEATURES:
├─ Incremental (only changed blocks)
├─ Regional (available across all AZs in region)
├─ Can create volumes from snapshots
└─ Can copy between regions

USE CASES:
1. Disaster Recovery
   "Database volume corrupted → restore from snapshot"
   
2. Migration
   "Move volume from us-east-1 to eu-west-1"
   
3. Scaling
   "Create 10 identical volumes from one snapshot"

CREATING SNAPSHOT:
    EC2 Console → Volumes → Select volume
    Actions → Create Snapshot
    ├─ Description: "DB backup before migration"
    └─ Tags: Name=production-db-backup
    
    Status: Pending → Completed (few minutes)

RESTORING FROM SNAPSHOT:
    EC2 Console → Snapshots → Select snapshot
    Actions → Create Volume
    ├─ Volume type: gp3
    ├─ Size: 10 GB (or larger)
    ├─ Availability Zone: us-east-1a
    └─ Create Volume
    
    Then attach to EC2 instance

COST:
├─ $0.05/GB-month (incremental)
├─ Example: 100 GB snapshot = $5/month
└─ Much cheaper than keeping unused volumes!

SNAPSHOT LIFECYCLE:
    Day 1: Full snapshot (100 GB) → Stored
    Day 2: Changed 5 GB → Store only 5 GB delta
    Day 3: Changed 3 GB → Store only 3 GB delta
    
    Total stored: 108 GB (not 300 GB!)
```

### Amazon S3: Buckets, Objects, Features, Storage Classes, and Cost

**What is Amazon S3?**

```
S3 = Simple Storage Service
   = Object storage for files

┌────────────────────────────────────────────────────────────────┐
│                    S3 VS EBS COMPARISON                         │
└────────────────────────────────────────────────────────────────┘

EBS (Block Storage)               S3 (Object Storage)
───────────────────               ───────────────────

Attached to ONE EC2               Accessible from anywhere
Like: External hard drive         Like: Google Drive

Performance: Fast                 Performance: Medium
Latency: <1ms                     Latency: 10-100ms

Use: Databases, boot volumes      Use: Files, backups, media
Example: MySQL data directory     Example: User photos

Capacity: 16 TB max               Capacity: Unlimited
Cost: $0.08/GB-month              Cost: $0.023/GB-month

Access: File system (mount)       Access: HTTP API
Protocol: Block-level             Protocol: RESTful API

ANALOGY:
EBS = Laptop hard drive           S3 = Cloud storage (Dropbox)
```

**S3 Core Concepts:**

```
BUCKET = Container for objects (like a folder, but global)
    ├─ Name must be globally unique across ALL AWS
    ├─ Example: my-app-photos-2026-bucket
    └─ Lives in a region, but name is universal

OBJECT = File stored in bucket
    ├─ Can be any file type
    ├─ Size: 0 bytes to 5 TB
    ├─ Has metadata and unique key (filename/path)
    └─ Example: photos/2026/january/vacation.jpg

KEY = Object's full path/name
    ├─ Example: photos/2026/january/vacation.jpg
    ├─ No real folders (S3 fakes it with prefixes)
    └─ Key can be up to 1,024 characters

STRUCTURE:
┌─────────────────────────────────┐
│ Bucket: my-website-assets       │
├─────────────────────────────────┤
│ ├─ images/                      │
│ │  ├─ logo.png        (object)  │
│ │  └─ header.jpg      (object)  │
│ ├─ css/                         │
│ │  └─ styles.css      (object)  │
│ └─ videos/                      │
│    └─ intro.mp4       (object)  │
└─────────────────────────────────┘
```

**Creating Your First S3 Bucket:**

```
STEP 1: Navigate to S3 Console
    AWS Console → Search "S3" → Click "S3"

STEP 2: Click "Create bucket"

STEP 3: Bucket Configuration
    Name: my-learning-bucket-2026-unique
          ⚠️ Must be globally unique!
          ⚠️ Must be lowercase, no spaces
          ⚠️ Use your name/number for uniqueness
    
    Region: US East (N. Virginia) us-east-1
            (Closer region = faster access)

STEP 4: Object Ownership
    Select: "ACLs disabled (recommended)"
    (Simplifies permissions)

STEP 5: Block Public Access
    ☑ Block all public access (recommended)
    
    ⚠️ IMPORTANT: Don't make buckets public unless necessary!
    Most S3 breaches happen from public buckets

STEP 6: Versioning
    Choose: Disable (for learning)
    
    (Versioning = Keep multiple versions of objects)
    (Useful for: Backups, accidental delete protection)

STEP 7: Encryption
    Select: "Server-side encryption with Amazon S3 managed keys (SSE-S3)"
    ✅ Free encryption at rest

STEP 8: Create Bucket
    Click "Create bucket"
    ✅ Bucket created!

STEP 9: Upload Files
    Click on bucket name
    → Click "Upload"
    → Click "Add files"
    → Select file from computer
    → Click "Upload"
    
    ✅ File now in S3!
```

**S3 Storage Classes:**

```
┌────────────────────────────────────────────────────────────────┐
│                  S3 STORAGE CLASSES                             │
└────────────────────────────────────────────────────────────────┘

CLASS            AVAILABILITY  COST        USE CASE
─────            ────────────  ────        ────────

S3 Standard      99.99%        💰💰💰      Frequently accessed
                                          Active data

S3 Intelligent-  99.9%         💰💰        Unknown access pattern
Tiering                                   Auto-optimization

S3 Standard-IA   99.9%         💰          Infrequent access
(Infrequent)                              Backups, DR

S3 One Zone-IA   99.5%         💰          Infrequent, non-critical
                                          Reproducible data

S3 Glacier       99.99%        💰          Archive (minutes-hours)
Instant Retrieval                         Quarterly access

S3 Glacier       99.99%        💰          Archive (hours)
Flexible                                  Yearly access

S3 Glacier       99.99%        💰          Deep archive (12+ hours)
Deep Archive                              7-10 year retention

DETAILED BREAKDOWN:

S3 STANDARD
├─ Cost: $0.023/GB-month
├─ Retrieval: Free, instant
├─ Min storage: None
├─ Use: Active website content, streaming, analytics
└─ Example: Product images on e-commerce site

S3 INTELLIGENT-TIERING
├─ Cost: $0.0025-$0.023/GB (varies by tier)
├─ Monitoring: $0.0025/1000 objects
├─ Auto-moves: Frequent ↔ Infrequent ↔ Archive
├─ Use: Unpredictable access patterns
└─ Example: User uploads (some accessed daily, some never)

S3 STANDARD-IA (Infrequent Access)
├─ Cost: $0.0125/GB-month (46% cheaper!)
├─ Retrieval: $0.01/GB retrieved
├─ Min storage: 30 days
├─ Min size: 128 KB
├─ Use: Backups, disaster recovery
└─ Example: Weekly database backups

S3 GLACIER INSTANT RETRIEVAL
├─ Cost: $0.004/GB-month (83% cheaper!)
├─ Retrieval: $0.03/GB (milliseconds)
├─ Min storage: 90 days
├─ Use: Medical images, news archives
└─ Example: Last year's customer data (occasional access)

S3 GLACIER FLEXIBLE RETRIEVAL
├─ Cost: $0.0036/GB-month (84% cheaper!)
├─ Retrieval: 
│  ├─ Expedited: 1-5 min ($0.03/GB)
│  ├─ Standard: 3-5 hours ($0.01/GB)
│  └─ Bulk: 5-12 hours ($0.0025/GB)
├─ Min storage: 90 days
├─ Use: Regulatory archives
└─ Example: Tax records, compliance data

S3 GLACIER DEEP ARCHIVE
├─ Cost: $0.00099/GB-month (96% cheaper!)
├─ Retrieval: 12-48 hours
├─ Min storage: 180 days
├─ Use: Long-term archives (7-10+ years)
└─ Example: Financial records, legal documents

COST COMPARISON (1 TB for 1 year):

S3 Standard:         $276/year
S3 Standard-IA:      $150/year + retrieval costs
S3 Glacier Instant:  $48/year + retrieval costs
S3 Glacier Flexible: $43/year + retrieval costs
S3 Glacier Deep:     $12/year + retrieval costs

Savings: 96% by using Deep Archive! 
```

**S3 Lifecycle Policies:**

```
┌────────────────────────────────────────────────────────────────┐
│              S3 LIFECYCLE TRANSITIONS                           │
└────────────────────────────────────────────────────────────────┘

PROBLEM: Manually managing storage classes is tedious

SOLUTION: Lifecycle policies automate transitions

EXAMPLE POLICY: Log Files

Rule: "Transition log files to save costs"
├─ Day 0-30:     S3 Standard (active logs)
├─ Day 31-90:    S3 Standard-IA (recent history)
├─ Day 91-365:   Glacier Flexible (compliance)
├─ Day 365+:     Delete (no longer needed)

VISUAL:
Upload
  │
  ▼
┌─────────────┐  30 days   ┌─────────────┐
│ S3 Standard │  ────────> │ Standard-IA │
└─────────────┘            └─────────────┘
                                  │
                           90 days│
                                  ▼
                           ┌─────────────┐
                           │   Glacier   │
                           └─────────────┘
                                  │
                          365 days│
                                  ▼
                              [Deleted]

CREATING LIFECYCLE POLICY:
    S3 Console → Bucket → Management tab
    → Create lifecycle rule
    
    Rule name: "Auto-archive-logs"
    
    Scope: 
    ├─ Apply to all objects
    └─ Or: Prefix = logs/
    
    Actions:
    ☑ Transition current versions:
       ├─ After 30 days: S3 Standard-IA
       ├─ After 90 days: Glacier Flexible
       
    ☑ Expire current versions:
       └─ After 365 days
    
    Create Rule
    
    ✅ AWS automatically manages transitions!

COST SAVINGS EXAMPLE:
Without lifecycle:
├─ 1 TB logs/month × 12 months = 12 TB
├─ 12 TB × $0.023/GB = $276/month average
└─ Annual cost: $3,312

With lifecycle:
├─ Month 1: 1 TB Standard = $23
├─ Month 2: 1 TB Std + 1 TB IA = $35.25
├─ Month 3: 1 TB Std + 2 TB IA = $47.50
├─ Month 4: 1 TB Std + 2 TB IA + 1 TB Glacier = $51.10
└─ Month 12 average: ~$70/month
    Annual cost: $840

SAVINGS: $2,472/year (75% reduction!)
```

**S3 Versioning:**

```
┌────────────────────────────────────────────────────────────────┐
│                    S3 VERSIONING                                │
└────────────────────────────────────────────────────────────────┘

WHAT: Keep multiple versions of objects

WHY:
├─ Protect against accidental deletes
├─ Recover from application errors
├─ Maintain history of changes
└─ Meet compliance requirements

HOW IT WORKS:
Upload "document.pdf" → Version 1 created
Edit and upload again  → Version 2 created (V1 still exists)
Delete "document.pdf"  → Delete marker added (V1, V2 still exist)

EXAMPLE:
    my-bucket/document.pdf
    ├─ Version 3 (Current) - 100 KB
    ├─ Version 2 (Old)     - 95 KB
    └─ Version 1 (Old)     - 90 KB
    
    Total storage: 285 KB (all versions charged!)

ENABLING VERSIONING:
    S3 Console → Bucket → Properties
    → Versioning → Edit → Enable
    
    ⚠️ Once enabled, cannot be disabled (only suspended)

COST IMPACT:
Without versioning:
├─ 1 file × 1 GB = $0.023/month

With versioning (update daily):
├─ 30 versions × 1 GB = $0.69/month
└─ Use lifecycle policies to delete old versions!

LIFECYCLE RULE FOR VERSIONS:
    Rule: "Delete old versions"
    ├─ Transition noncurrent versions to IA after 30 days
    └─ Delete noncurrent versions after 90 days

REAL-WORLD USE:
"Our app accidentally deleted 1,000 customer photos.
 With versioning enabled, we restored all photos in 5 minutes!"
```

### Amazon Elastic File System (EFS) and Multi-EC2 Mounting

**What is EFS?**

```
EFS = Elastic File System
    = Shared file system for multiple EC2 instances

┌────────────────────────────────────────────────────────────────┐
│              EBS VS EFS COMPARISON                              │
└────────────────────────────────────────────────────────────────┘

EBS                             EFS
───                             ───

One EC2 at a time               Multiple EC2 simultaneously
Zone-specific                   Regional (all AZs)
Fixed size                      Auto-scales (elastic)
Like: External hard drive       Like: Network drive (NAS)

Example:                        Example:
    EC2 ─── EBS                     EC2 ──┐
                                    EC2 ──┼── EFS
                                    EC2 ──┘

Use: Database storage           Use: Shared content, home dirs
Cost: $0.08/GB-month            Cost: $0.30/GB-month
```

**When to Use EFS:**

```
✅ USE EFS WHEN:
├─ Multiple EC2 instances need same files
├─ Need auto-scaling storage
├─ Running containers (ECS, EKS)
├─ Content management systems
└─ Development/testing environments

❌ DON'T USE EFS WHEN:
├─ Single EC2 instance (use EBS—cheaper)
├─ Need highest performance (use EBS io2)
├─ Windows workloads (EFS is Linux only)
└─ Cost is primary concern (EFS is pricey)

REAL-WORLD EXAMPLES:

Example 1: Web Server Farm
    Problem: 10 web servers need same WordPress files
    Solution: Mount EFS on all servers
    ┌──────┐  ┌──────┐  ┌──────┐
    │ EC2  │  │ EC2  │  │ EC2  │
    │ #1   │  │ #2   │  │ #10  │
    └───┬──┘  └───┬──┘  └───┬──┘
        │         │         │
        └─────────┼─────────┘
                  │
            ┌─────▼─────┐
            │    EFS    │
            │ /var/www  │
            └───────────┘
    
    Benefit: Update code once, all servers see it

Example 2: Container Storage
    Problem: Kubernetes pods need shared config
    Solution: EFS mounted to all pods
    
Example 3: Machine Learning
    Problem: Multiple training jobs need same dataset
    Solution: Store data in EFS, all jobs access it
```

**EFS Performance Modes:**

```
┌────────────────────────────────────────────────────────────────┐
│              EFS PERFORMANCE MODES                              │
└────────────────────────────────────────────────────────────────┘

GENERAL PURPOSE (Default)
├─ Latency: Low (single-digit milliseconds)
├─ Operations: Up to 7,000/second per file system
├─ Use: Most workloads
└─ Cost: $0.30/GB-month

MAX I/O
├─ Latency: Higher
├─ Operations: 500,000+/second
├─ Use: Big data, parallel processing
└─ Cost: $0.30/GB-month

THROUGHPUT MODES:

BURSTING (Default)
├─ Throughput: Scales with storage size
├─ 1 TB = 50 MB/s baseline, burst to 100 MB/s
├─ Works like T-family EC2 (credit system)
└─ Cost: Included

PROVISIONED
├─ Throughput: Set independently of storage
├─ Example: 10 GB storage, 100 MB/s throughput
├─ Use: Small but high-throughput workloads
└─ Cost: $0.30/GB + $6.00/MB/s-month

ELASTIC (Newest)
├─ Throughput: Automatically scales
├─ No capacity planning needed
└─ Cost: Pay for throughput used
```

**Creating EFS:**

```
STEP 1: EFS Console → Create file system

STEP 2: Quick Create vs Customize
    Choose: Customize (to learn all options)

STEP 3: File System Settings
    Name: my-shared-filesystem
    Storage class:
    ├─ Standard (multi-AZ) ← Recommended
    └─ One Zone (single AZ, 47% cheaper)
    
    Automatic backups: ☑ Enable (recommended)

STEP 4: Network Settings
    VPC: Default VPC
    Mount targets: Create in each AZ
    ├─ us-east-1a: subnet-xxx, sg-xxx
    ├─ us-east-1b: subnet-yyy, sg-yyy
    └─ us-east-1c: subnet-zzz, sg-zzz
    
    Security group: Create new
    ├─ Inbound rule: NFS (port 2049)
    └─ Source: VPC CIDR (allows EC2 in VPC)

STEP 5: File System Policy (Optional)
    Skip for now (advanced)

STEP 6: Review and Create
    ✅ File system created!
    Status: Creating → Available (few minutes)

STEP 7: Mount on EC2 Instances
    # Install NFS client
    sudo yum install -y amazon-efs-utils
    
    # Create mount point
    sudo mkdir /mnt/efs
    
    # Mount EFS
    sudo mount -t efs fs-12345abc:/ /mnt/efs
    
    # Verify
    df -h | grep efs
    fs-12345abc.efs.us-east-1.amazonaws.com:/ 8.0E /mnt/efs
    
    # Test
    echo "Hello from EFS!" | sudo tee /mnt/efs/test.txt
    
    # Auto-mount on reboot (add to /etc/fstab)
    echo "fs-12345abc:/ /mnt/efs efs defaults,_netdev 0 0" | sudo tee -a /etc/fstab

STEP 8: Test from Multiple EC2 Instances
    On EC2 Instance #1:
    $ echo "Written from EC2-1" > /mnt/efs/shared.txt
    
    On EC2 Instance #2:
    $ cat /mnt/efs/shared.txt
    Written from EC2-1
    
    ✅ File immediately visible on all instances!
```

**EFS Cost Optimization:**

```
STRATEGY 1: Use Lifecycle Management
    Problem: All files in Standard storage
    Cost: $0.30/GB-month
    
    Solution: Move infrequent files to IA
    ├─ Lifecycle policy: Move after 30 days
    ├─ EFS IA cost: $0.025/GB-month (92% cheaper!)
    └─ Access fee: $0.01/GB when accessed
    
    Example:
    100 GB EFS, 80 GB not accessed in 30 days
    
    Without IA: 100 GB × $0.30 = $30/month
    With IA: 20 GB × $0.30 + 80 GB × $0.025 = $8/month
    Savings: $22/month (73%)

STRATEGY 2: Use One Zone EFS
    Standard (Multi-AZ): $0.30/GB-month
    One Zone: $0.16/GB-month (47% cheaper!)
    
    Trade-off: Less durability (single AZ failure)
    Use for: Dev/test, reproducible data

STRATEGY 3: Use Provisioned Throughput Only When Needed
    Bursting: Free
    Provisioned: $6.00/MB/s-month
    
    Example: Need 100 MB/s for 8 hours/day (batch job)
    
    Wrong: Provisioned 100 MB/s 24/7 = $600/month
    Right: Use Elastic or scale provisioned throughput
           Only provision when needed

STRATEGY 4: Regular Cleanup
    EFS scales automatically, but you pay for all data
    Schedule: Weekly cleanup of temp files
    
    Example script:
    find /mnt/efs/temp -type f -mtime +7 -delete
    (Delete files older than 7 days)
```

---

## 3.4 Networking Fundamentals

### Availability Zones, VPCs, and Subnets

**Understanding AWS Global Infrastructure:**

```
┌────────────────────────────────────────────────────────────────┐
│              AWS GLOBAL INFRASTRUCTURE                          │
└────────────────────────────────────────────────────────────────┘

REGION
├─ Geographic area
├─ Example: US East (N. Virginia), EU (Ireland)
├─ Fully independent
├─ Choose based on: Latency, compliance, cost
└─ 33+ regions worldwide

    REGION: us-east-1 (N. Virginia)
    │
    ├─ Availability Zone: us-east-1a
    │  ├─ Data Center 1
    │  ├─ Data Center 2
    │  └─ Data Center 3
    │
    ├─ Availability Zone: us-east-1b
    │  ├─ Data Center 4
    │  └─ Data Center 5
    │
    └─ Availability Zone: us-east-1c
       ├─ Data Center 6
       └─ Data Center 7

AVAILABILITY ZONE (AZ)
├─ One or more discrete data centers
├─ Isolated from failures in other AZs
├─ Connected with high-speed, low-latency networking
├─ 2-6 AZs per region
└─ Deploy across multiple AZs for high availability

EDGE LOCATION
├─ CDN endpoint (CloudFront)
├─ 400+ edge locations globally
└─ Closer to end users than regions
```

**Real-World Analogy:**

```
AWS INFRASTRUCTURE = Global Bank Chain

REGION = Country
├─ US East = Bank locations in USA
├─ EU West = Bank locations in Europe
└─ Regulations differ per region

AVAILABILITY ZONE = City Branch
├─ us-east-1a = Manhattan branch
├─ us-east-1b = Brooklyn branch
├─ us-east-1c = Queens branch
└─ If Manhattan floods, Brooklyn still works

EDGE LOCATION = ATM
├─ Everywhere
├─ Quick access to common operations
└─ Connected to main branches
```

**What is a VPC?**

```
VPC = Virtual Private Cloud
    = Your own private network in AWS

┌────────────────────────────────────────────────────────────────┐
│                    VPC CONCEPT                                  │
└────────────────────────────────────────────────────────────────┘

ANALOGY: VPC = Your Own Office Building in AWS City

AWS = Entire city
VPC = Your building with:
├─ Private network (10.0.0.0/16)
├─ Security at entrance (Security Groups)
├─ Departments on different floors (Subnets)
└─ Controlled access to internet (Internet Gateway)

DEFAULT VPC:
├─ Created automatically in each region
├─ CIDR: 172.31.0.0/16
├─ Subnets in each AZ
├─ Internet access enabled
└─ Good for learning, not production

CUSTOM VPC:
├─ You design from scratch
├─ Full control over IP ranges
├─ Advanced networking features
└─ Production workloads
```

**Understanding CIDR Notation:**

```
┌────────────────────────────────────────────────────────────────┐
│              CIDR NOTATION EXPLAINED                            │
└────────────────────────────────────────────────────────────────┘

CIDR = Classless Inter-Domain Routing

FORMAT: 10.0.0.0/16
├─ 10.0.0.0 = Network address
└─ /16 = Subnet mask (how many IPs available)

/16 MEANS:
├─ First 16 bits are network
├─ Last 16 bits are hosts
├─ 2^16 = 65,536 IP addresses
└─ Range: 10.0.0.0 to 10.0.255.255

COMMON SIZES:

/32 = 1 IP (specific host)
    Example: 10.0.0.5/32 = Only 10.0.0.5

/24 = 256 IPs
    Example: 10.0.0.0/24 = 10.0.0.0 to 10.0.0.255
    (Minus 5 AWS reserved = 251 usable)

/16 = 65,536 IPs
    Example: 10.0.0.0/16 = 10.0.0.0 to 10.0.255.255

/8 = 16,777,216 IPs
    Example: 10.0.0.0/8 = 10.0.0.0 to 10.255.255.255

PRIVATE IP RANGES (RFC 1918):
├─ 10.0.0.0/8        (10.0.0.0 - 10.255.255.255)
├─ 172.16.0.0/12     (172.16.0.0 - 172.31.255.255)
└─ 192.168.0.0/16    (192.168.0.0 - 192.168.255.255)

VPC SIZING RECOMMENDATIONS:
├─ Small project: /24 (256 IPs)
├─ Medium project: /20 (4,096 IPs)
├─ Large project: /16 (65,536 IPs)
└─ Never: /8 (too large for VPC max /16)
```

**Subnets:**

```
┌────────────────────────────────────────────────────────────────┐
│                    SUBNETS EXPLAINED                            │
└────────────────────────────────────────────────────────────────┘

SUBNET = Subdivision of VPC

PURPOSE:
├─ Organize resources
├─ Implement security layers
├─ Distribute across AZs
└─ Separate public and private resources

ANALOGY: Office Building Floors

VPC = Building (10.0.0.0/16)
├─ 1st Floor (Subnet): Public reception (10.0.1.0/24)
├─ 2nd Floor (Subnet): Private offices (10.0.2.0/24)
└─ 3rd Floor (Subnet): Server room (10.0.3.0/24)

EXAMPLE ARCHITECTURE:

VPC: 10.0.0.0/16 (65,536 IPs)
│
├─ us-east-1a
│  ├─ Public Subnet:  10.0.1.0/24 (256 IPs)
│  └─ Private Subnet: 10.0.2.0/24 (256 IPs)
│
├─ us-east-1b
│  ├─ Public Subnet:  10.0.3.0/24 (256 IPs)
│  └─ Private Subnet: 10.0.4.0/24 (256 IPs)
│
└─ us-east-1c
   ├─ Public Subnet:  10.0.5.0/24 (256 IPs)
   └─ Private Subnet: 10.0.6.0/24 (256 IPs)

AWS RESERVED IPs (per subnet):
Every subnet loses 5 IPs:
├─ .0   = Network address
├─ .1   = VPC router
├─ .2   = DNS server
├─ .3   = Future use
└─ .255 = Broadcast (not supported but reserved)

Example: 10.0.1.0/24
├─ Total: 256 IPs
├─ Reserved: 5 IPs
└─ Usable: 251 IPs for EC2/RDS/etc.
```

### Subnet Types and Internet Gateways

**Public vs Private Subnets:**

```
┌────────────────────────────────────────────────────────────────┐
│            PUBLIC VS PRIVATE SUBNETS                            │
└────────────────────────────────────────────────────────────────┘

PUBLIC SUBNET
├─ Has route to Internet Gateway
├─ Resources get public IPs
├─ Accessible from internet (if security allows)
└─ Use: Web servers, load balancers, bastion hosts

PRIVATE SUBNET
├─ No direct internet access
├─ Only private IPs
├─ Access internet via NAT Gateway (one-way)
└─ Use: Databases, application servers, internal APIs

VISUAL:

    Internet
        ↕
┌──────────────────────────────────────┐
│ Internet Gateway                     │
└──────────────────────────────────────┘
        ↕
┌──────────────────────────────────────┐
│ PUBLIC SUBNET  (10.0.1.0/24)        │
│ ┌────────┐  ┌────────┐              │
│ │  Web   │  │  Load  │              │
│ │ Server │  │Balancer│              │
│ └────────┘  └────────┘              │
│       ↕                              │
└───────┼──────────────────────────────┘
        ↕
┌───────┼──────────────────────────────┐
│ PRIVATE SUBNET (10.0.2.0/24)        │
│ ┌────────┐  ┌────────┐              │
│ │  App   │  │Database│              │
│ │ Server │  │  (RDS) │              │
│ └────────┘  └────────┘              │
│ NO INTERNET ACCESS                   │
└──────────────────────────────────────┘

ROUTING TABLES:

Public Subnet Route Table:
├─ 10.0.0.0/16   → local (VPC traffic)
└─ 0.0.0.0/0     → igw-xxx (internet via IGW)

Private Subnet Route Table:
├─ 10.0.0.0/16   → local (VPC traffic)
└─ No internet route (isolated)
```

**Internet Gateway:**

```
┌────────────────────────────────────────────────────────────────┐
│                    INTERNET GATEWAY                             │
└────────────────────────────────────────────────────────────────┘

WHAT: Door to the internet for your VPC

CHARACTERISTICS:
├─ One IGW per VPC
├─ Horizontally scaled (AWS managed)
├─ No bandwidth constraints
├─ Free (only pay for data transfer)
└─ Highly available

ANALOGY: Building's Main Entrance
├─ Only one main entrance per building (VPC)
├─ Staff (AWS) manages the door
├─ Everyone entering/exiting uses this door
└─ No wait times (auto-scales)

CREATING INTERNET GATEWAY:

STEP 1: VPC Console → Internet Gateways → Create

STEP 2: Name: my-igw

STEP 3: Attach to VPC
    Actions → Attach to VPC
    Select: my-vpc
    
    Status: Detached → Attached

STEP 4: Update Route Table
    VPC Console → Route Tables
    Select: public-subnet-rt
    Routes tab → Edit routes → Add route
    ├─ Destination: 0.0.0.0/0
    ├─ Target: Internet Gateway → my-igw
    └─ Save
    
    ✅ Subnet now has internet access!

TROUBLESHOOTING: "EC2 can't reach internet"
Check:
☐ Internet Gateway attached to VPC?
☐ Route table has 0.0.0.0/0 → IGW?
☐ EC2 in public subnet?
☐ EC2 has public IP or Elastic IP?
☐ Security Group allows outbound traffic?
☐ NACL allows outbound traffic?
```

[Continuing in next part due to length...]
