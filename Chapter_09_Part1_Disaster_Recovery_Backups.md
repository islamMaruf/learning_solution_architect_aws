# Chapter 9: Reliability
## Part 1: Disaster Recovery & Backups

### Introduction to Reliability

```
┌────────────────────────────────────────────────────────────────┐
│                    RELIABILITY                                  │
└────────────────────────────────────────────────────────────────┘

RELIABILITY = System continues working despite failures

REAL-WORLD ANALOGY:

Airplane Safety:
├─ Multiple engines (redundancy)
├─ Backup systems (failover)
├─ Regular maintenance (monitoring)
├─ Pilot training (runbooks)
└─ Black box (logging)

WHY RELIABILITY MATTERS:

1. BUSINESS IMPACT
   Downtime = Lost revenue
   
   Example: $10k/hour revenue
   1 hour downtime = $10k lost
   99.9% uptime = 8.7 hours/year downtime = $87k lost

2. USER TRUST
   Unreliable systems → Users leave

3. REPUTATION
   Downtime incidents damage brand

4. COMPLIANCE
   SLAs require uptime guarantees

AVAILABILITY TIERS:

Availability | Downtime/Year | Downtime/Month | Use Case
-------------|---------------|----------------|----------
99%          | 3.65 days     | 7.2 hours      | Internal tools
99.9%        | 8.7 hours     | 43 minutes     | Standard apps
99.95%       | 4.4 hours     | 22 minutes     | Business apps
99.99%       | 52 minutes    | 4.3 minutes    | Critical apps
99.999%      | 5.3 minutes   | 26 seconds     | Mission critical

"Five nines" = 99.999% = 5 minutes downtime per year

RELIABILITY PILLARS:

1. REDUNDANCY
   No single point of failure

2. FAULT TOLERANCE
   System continues despite failures

3. DISASTER RECOVERY
   Recover from catastrophic failures

4. MONITORING
   Detect problems early

5. INCIDENT RESPONSE
   React quickly to issues

6. TESTING
   Test failure scenarios

FAILURE TYPES:

1. HARDWARE FAILURE
   Disk crash, network outage

2. SOFTWARE FAILURE
   Bugs, memory leaks, crashes

3. HUMAN ERROR
   Bad deployment, config error

4. NATURAL DISASTER
   Earthquake, flood, fire

5. SECURITY INCIDENT
   Breach, DDoS attack

6. DEPENDENCY FAILURE
   Third-party service down

DESIGNING FOR RELIABILITY:

✓ Assume everything fails
✓ Build redundancy
✓ Automate recovery
✓ Monitor everything
✓ Test failures regularly
✓ Have runbooks
✓ Plan for disasters
✓ Learn from incidents

BLAST RADIUS:

Blast Radius = Impact scope of failure

Small blast radius (good):
├─ Single server fails
├─ Traffic reroutes
└─ No user impact

Large blast radius (bad):
├─ Database fails
├─ All services down
└─ All users affected

Strategies to reduce blast radius:
├─ Microservices (vs monolith)
├─ Multiple regions
├─ Cell-based architecture
└─ Circuit breakers
```

### Disaster Recovery Fundamentals

```
┌────────────────────────────────────────────────────────────────┐
│              DISASTER RECOVERY (DR)                             │
└────────────────────────────────────────────────────────────────┘

Disaster Recovery = Plan to recover from catastrophic failure

KEY METRICS:

1. RTO (Recovery Time Objective)
   How long to recover?
   
   Example: RTO = 4 hours
   System must be back online within 4 hours

2. RPO (Recovery Point Objective)
   How much data loss acceptable?
   
   Example: RPO = 1 hour
   Can lose up to 1 hour of data

RELATIONSHIP:

        Data Loss
            ▲
            │
    RPO ────┤        ╱
            │      ╱
            │    ╱
            │  ╱
            │╱
            └────────────────► Recovery Time
                     RTO

Lower RTO/RPO = More expensive

RTO/RPO EXAMPLES:

Application Type | RTO | RPO | Strategy
-----------------|-----|-----|----------
Internal wiki    | 24h | 24h | Daily backups
E-commerce       | 1h  | 5m  | Multi-AZ, frequent backups
Banking          | 5m  | 0s  | Active-active, sync replication
Stock trading    | 0s  | 0s  | Active-active, distributed

DR STRATEGIES:

1. BACKUP & RESTORE (Lowest cost, highest RTO/RPO)
   
   RTO: Hours to days
   RPO: Hours
   
   ┌──────────┐      Disaster!      ┌──────────┐
   │ Primary  │  ─────────X────────► │ Backup   │
   │ Region   │                      │ Storage  │
   └──────────┘                      └────┬─────┘
                                          │
                    Restore (slow)        │
                                          ▼
                                    ┌──────────┐
                                    │   New    │
                                    │ Region   │
                                    └──────────┘

2. PILOT LIGHT (Low cost, medium RTO/RPO)
   
   RTO: Minutes to hours
   RPO: Minutes
   
   ┌──────────┐                      ┌──────────┐
   │ Primary  │  ────Replication────►│  Pilot   │
   │ (Active) │                      │  Light   │
   │          │      Disaster!       │ (Minimal)│
   └──────────┘  ─────────X          └────┬─────┘
                                          │
                    Scale up (medium)     │
                                          ▼
                                    ┌──────────┐
                                    │  Scaled  │
                                    │    DR    │
                                    └──────────┘

3. WARM STANDBY (Medium cost, low RTO/RPO)
   
   RTO: Minutes
   RPO: Seconds
   
   ┌──────────┐                      ┌──────────┐
   │ Primary  │  ────Replication────►│   Warm   │
   │ (Active) │                      │ Standby  │
   │  100%    │      Disaster!       │   50%    │
   └──────────┘  ─────────X          └────┬─────┘
                                          │
                    Scale to 100% (fast)  │
                                          ▼
                                    ┌──────────┐
                                    │  Active  │
                                    │    DR    │
                                    └──────────┘

4. ACTIVE-ACTIVE (Highest cost, lowest RTO/RPO)
   
   RTO: Seconds
   RPO: Zero
   
   ┌──────────┐                      ┌──────────┐
   │ Region 1 │ ◄────Replication────►│ Region 2 │
   │ (Active) │                      │ (Active) │
   │  100%    │      Disaster!       │  100%    │
   └────┬─────┘  ─────────X          └────┬─────┘
        │                                  │
        └─────── Both serve traffic ──────┘

CHOOSING DR STRATEGY:

Business Impact | RTO | RPO | Strategy
----------------|-----|-----|----------
Low             | 24h | 24h | Backup & Restore
Medium          | 4h  | 1h  | Pilot Light
High            | 1h  | 5m  | Warm Standby
Critical        | 1m  | 0   | Active-Active

Cost increases dramatically with lower RTO/RPO!
```

### Backup Strategies

```
┌────────────────────────────────────────────────────────────────┐
│              BACKUP STRATEGIES                                  │
└────────────────────────────────────────────────────────────────┘

BACKUP TYPES:

1. FULL BACKUP
   Complete copy of all data
   
   Pros: Simple restore
   Cons: Slow, large storage

2. INCREMENTAL BACKUP
   Only changed data since last backup
   
   Pros: Fast, small storage
   Cons: Complex restore (need all increments)

3. DIFFERENTIAL BACKUP
   Changed data since last full backup
   
   Pros: Faster restore than incremental
   Cons: Larger than incremental

BACKUP SCHEDULE:

Day      | Type          | Size | Restore Needs
---------|---------------|------|---------------
Sunday   | Full          | 100G | Sunday only
Monday   | Incremental   | 5G   | Sun + Mon
Tuesday  | Incremental   | 5G   | Sun + Mon + Tue
Wednesday| Incremental   | 5G   | Sun + Mon + Tue + Wed
Thursday | Incremental   | 5G   | Sun + Mon + Tue + Wed + Thu
Friday   | Incremental   | 5G   | Sun + Mon + Tue + Wed + Thu + Fri
Saturday | Differential  | 30G  | Sun + Sat

BACKUP RETENTION:

3-2-1 RULE:
├─ 3 copies of data
├─ 2 different media types
└─ 1 offsite copy

Example:
├─ Production database (1st copy)
├─ Local backup (2nd copy, same site)
└─ S3 backup (3rd copy, offsite)

RETENTION POLICY:

Frequency | Keep For | Purpose
----------|----------|----------
Hourly    | 24h      | Recent recovery
Daily     | 7 days   | Recent changes
Weekly    | 4 weeks  | Monthly recovery
Monthly   | 1 year   | Compliance
Yearly    | 7 years  | Legal requirements

```javascript
const AWS = require('aws-sdk');
const s3 = new AWS.S3({ region: 'us-east-1' });
const { exec } = require('child_process');
const { promisify } = require('util');
const execAsync = promisify(exec);

// Database backup to S3
async function backupDatabase(dbConfig, bucketName) {
    const timestamp = new Date().toISOString().replace(/[:.]/g, '-');
    const backupFile = `backup-${timestamp}.sql`;
    const s3Key = `database-backups/${backupFile}`;
    
    console.log('Starting database backup...');
    
    // Create PostgreSQL dump
    const dumpCommand = `pg_dump -h ${dbConfig.host} -U ${dbConfig.user} -d ${dbConfig.database} -F c -f /tmp/${backupFile}`;
    
    try {
        await execAsync(dumpCommand, {
            env: { ...process.env, PGPASSWORD: dbConfig.password }
        });
        
        console.log('Database dump completed');
        
        // Upload to S3
        const fs = require('fs');
        const fileStream = fs.createReadStream(`/tmp/${backupFile}`);
        
        await s3.upload({
            Bucket: bucketName,
            Key: s3Key,
            Body: fileStream,
            StorageClass: 'STANDARD_IA', // Infrequent Access (cheaper)
            ServerSideEncryption: 'AES256'
        }).promise();
        
        console.log(`Backup uploaded to s3://${bucketName}/${s3Key}`);
        
        // Clean up local file
        fs.unlinkSync(`/tmp/${backupFile}`);
        
        return s3Key;
    } catch (error) {
        console.error('Backup failed:', error);
        throw error;
    }
}

// Restore database from S3
async function restoreDatabase(bucketName, s3Key, dbConfig) {
    console.log('Starting database restore...');
    
    const localFile = '/tmp/restore.sql';
    
    try {
        // Download from S3
        const data = await s3.getObject({
            Bucket: bucketName,
            Key: s3Key
        }).promise();
        
        const fs = require('fs');
        fs.writeFileSync(localFile, data.Body);
        
        console.log('Backup downloaded from S3');
        
        // Restore to database
        const restoreCommand = `pg_restore -h ${dbConfig.host} -U ${dbConfig.user} -d ${dbConfig.database} -c ${localFile}`;
        
        await execAsync(restoreCommand, {
            env: { ...process.env, PGPASSWORD: dbConfig.password }
        });
        
        console.log('Database restored successfully');
        
        // Clean up
        fs.unlinkSync(localFile);
    } catch (error) {
        console.error('Restore failed:', error);
        throw error;
    }
}

// Automated backup schedule
async function scheduleBackups(dbConfig, bucketName) {
    const cron = require('node-cron');
    
    // Full backup daily at 2 AM
    cron.schedule('0 2 * * *', async () => {
        console.log('Running daily full backup...');
        await backupDatabase(dbConfig, bucketName);
        await cleanOldBackups(bucketName, 7); // Keep 7 days
    });
    
    // Incremental backup every 6 hours
    cron.schedule('0 */6 * * *', async () => {
        console.log('Running incremental backup...');
        await incrementalBackup(dbConfig, bucketName);
    });
    
    console.log('Backup schedules configured');
}

// Clean old backups
async function cleanOldBackups(bucketName, retentionDays) {
    const cutoffDate = new Date();
    cutoffDate.setDate(cutoffDate.getDate() - retentionDays);
    
    // List all backups
    const objects = await s3.listObjectsV2({
        Bucket: bucketName,
        Prefix: 'database-backups/'
    }).promise();
    
    // Delete old backups
    const toDelete = objects.Contents.filter(obj => 
        new Date(obj.LastModified) < cutoffDate
    );
    
    if (toDelete.length > 0) {
        await s3.deleteObjects({
            Bucket: bucketName,
            Delete: {
                Objects: toDelete.map(obj => ({ Key: obj.Key }))
            }
        }).promise();
        
        console.log(`Deleted ${toDelete.length} old backups`);
    }
}

// Incremental backup (using Write-Ahead Log)
async function incrementalBackup(dbConfig, bucketName) {
    const timestamp = new Date().toISOString().replace(/[:.]/g, '-');
    const walFile = `wal-${timestamp}.tar.gz`;
    
    // Archive WAL files
    const archiveCommand = `pg_receivewal -h ${dbConfig.host} -U ${dbConfig.user} -D /tmp/wal`;
    
    await execAsync(archiveCommand, {
        env: { ...process.env, PGPASSWORD: dbConfig.password }
    });
    
    // Compress and upload
    await execAsync(`tar -czf /tmp/${walFile} /tmp/wal`);
    
    const fs = require('fs');
    const fileStream = fs.createReadStream(`/tmp/${walFile}`);
    
    await s3.upload({
        Bucket: bucketName,
        Key: `wal-backups/${walFile}`,
        Body: fileStream,
        StorageClass: 'STANDARD_IA'
    }).promise();
    
    console.log(`WAL backup uploaded: ${walFile}`);
}

// Usage
const dbConfig = {
    host: 'localhost',
    user: 'postgres',
    password: 'password',
    database: 'myapp'
};

(async () => {
    // One-time backup
    await backupDatabase(dbConfig, 'my-backups-bucket');
    
    // Restore from backup
    // await restoreDatabase('my-backups-bucket', 'database-backups/backup-2024-01-01.sql', dbConfig);
    
    // Schedule automated backups
    await scheduleBackups(dbConfig, 'my-backups-bucket');
})();
```

POINT-IN-TIME RECOVERY (PITR):

```javascript
// Enable continuous backup with WAL archiving
async function enableContinuousBackup(dbConfig) {
    // PostgreSQL configuration for PITR
    const config = `
        # Enable WAL archiving
        wal_level = replica
        archive_mode = on
        archive_command = 'aws s3 cp %p s3://my-backups-bucket/wal-archive/%f'
        
        # Keep enough WAL for recovery
        wal_keep_size = 1GB
        max_wal_senders = 3
    `;
    
    console.log('Configure postgresql.conf with:');
    console.log(config);
    
    // Take base backup
    const timestamp = new Date().toISOString().replace(/[:.]/g, '-');
    const baseBackupCommand = `pg_basebackup -h ${dbConfig.host} -U ${dbConfig.user} -D /tmp/basebackup -F tar -z -P`;
    
    await execAsync(baseBackupCommand, {
        env: { ...process.env, PGPASSWORD: dbConfig.password }
    });
    
    // Upload base backup
    await execAsync(`aws s3 cp /tmp/basebackup s3://my-backups-bucket/base-backups/base-${timestamp}.tar.gz`);
    
    console.log('Base backup created and uploaded');
}

// Restore to specific point in time
async function restoreToPointInTime(targetTime, bucketName, dbConfig) {
    console.log(`Restoring to ${targetTime}...`);
    
    // 1. Restore base backup
    const latestBase = await getLatestBaseBackup(bucketName);
    await execAsync(`aws s3 cp ${latestBase} /tmp/base.tar.gz`);
    await execAsync('tar -xzf /tmp/base.tar.gz -C /var/lib/postgresql/data');
    
    // 2. Create recovery configuration
    const recoveryConfig = `
        restore_command = 'aws s3 cp s3://${bucketName}/wal-archive/%f %p'
        recovery_target_time = '${targetTime}'
        recovery_target_action = 'promote'
    `;
    
    const fs = require('fs');
    fs.writeFileSync('/var/lib/postgresql/data/recovery.signal', '');
    fs.appendFileSync('/var/lib/postgresql/data/postgresql.conf', recoveryConfig);
    
    // 3. Start PostgreSQL (it will replay WAL up to target time)
    await execAsync('pg_ctl start -D /var/lib/postgresql/data');
    
    console.log('Point-in-time recovery completed');
}
```

S3 BACKUP INFRASTRUCTURE (Infrastructure as Code):

```hcl
# terraform/backup-infrastructure.tf

# S3 bucket for database backups
resource "aws_s3_bucket" "backups" {
  bucket = "${var.project_name}-backups-${var.environment}"
  
  tags = {
    Name        = "${var.project_name}-backups"
    Environment = var.environment
    Purpose     = "Database and file backups"
  }
}

# Enable versioning for backup history
resource "aws_s3_bucket_versioning" "backups" {
  bucket = aws_s3_bucket.backups.id
  
  versioning_configuration {
    status = "Enabled"
  }
}

# Server-side encryption
resource "aws_s3_bucket_server_side_encryption_configuration" "backups" {
  bucket = aws_s3_bucket.backups.id
  
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

# Block public access
resource "aws_s3_bucket_public_access_block" "backups" {
  bucket = aws_s3_bucket.backups.id
  
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

# Lifecycle policy for automatic retention management
resource "aws_s3_bucket_lifecycle_configuration" "backups" {
  bucket = aws_s3_bucket.backups.id
  
  rule {
    id     = "transition-database-backups"
    status = "Enabled"
    
    filter {
      prefix = "database-backups/"
    }
    
    transition {
      days          = 30
      storage_class = "STANDARD_IA"
    }
    
    transition {
      days          = 90
      storage_class = "GLACIER"
    }
    
    expiration {
      days = 365
    }
    
    noncurrent_version_expiration {
      noncurrent_days = 90
    }
  }
  
  rule {
    id     = "delete-old-wal"
    status = "Enabled"
    
    filter {
      prefix = "wal-archive/"
    }
    
    expiration {
      days = 7
    }
  }
  
  rule {
    id     = "transition-base-backups"
    status = "Enabled"
    
    filter {
      prefix = "base-backups/"
    }
    
    transition {
      days          = 7
      storage_class = "GLACIER"
    }
    
    expiration {
      days = 90
    }
  }
}

# Cross-region replication bucket (DR)
resource "aws_s3_bucket" "backups_dr" {
  provider = aws.dr_region
  
  bucket = "${var.project_name}-backups-dr-${var.environment}"
  
  tags = {
    Name        = "${var.project_name}-backups-dr"
    Environment = var.environment
    Purpose     = "Disaster recovery backups"
  }
}

# Enable versioning on DR bucket
resource "aws_s3_bucket_versioning" "backups_dr" {
  provider = aws.dr_region
  bucket   = aws_s3_bucket.backups_dr.id
  
  versioning_configuration {
    status = "Enabled"
  }
}

# Encryption for DR bucket
resource "aws_s3_bucket_server_side_encryption_configuration" "backups_dr" {
  provider = aws.dr_region
  bucket   = aws_s3_bucket.backups_dr.id
  
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

# IAM role for S3 replication
resource "aws_iam_role" "replication" {
  name = "${var.project_name}-s3-replication-role"
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = "s3.amazonaws.com"
        }
      }
    ]
  })
}

# IAM policy for replication
resource "aws_iam_role_policy" "replication" {
  name = "${var.project_name}-s3-replication-policy"
  role = aws_iam_role.replication.id
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "s3:GetReplicationConfiguration",
          "s3:ListBucket"
        ]
        Resource = aws_s3_bucket.backups.arn
      },
      {
        Effect = "Allow"
        Action = [
          "s3:GetObjectVersionForReplication",
          "s3:GetObjectVersionAcl"
        ]
        Resource = "${aws_s3_bucket.backups.arn}/*"
      },
      {
        Effect = "Allow"
        Action = [
          "s3:ReplicateObject",
          "s3:ReplicateDelete"
        ]
        Resource = "${aws_s3_bucket.backups_dr.arn}/*"
      }
    ]
  })
}

# Configure replication from primary to DR bucket
resource "aws_s3_bucket_replication_configuration" "backups" {
  bucket = aws_s3_bucket.backups.id
  role   = aws_iam_role.replication.arn
  
  rule {
    id     = "replicate-all-backups"
    status = "Enabled"
    
    filter {
      prefix = ""
    }
    
    destination {
      bucket        = aws_s3_bucket.backups_dr.arn
      storage_class = "STANDARD_IA"
      
      replication_time {
        status = "Enabled"
        time {
          minutes = 15
        }
      }
      
      metrics {
        status = "Enabled"
        event_threshold {
          minutes = 15
        }
      }
    }
    
    delete_marker_replication {
      status = "Enabled"
    }
  }
}

# CloudWatch alarm for failed replication
resource "aws_cloudwatch_metric_alarm" "replication_failure" {
  alarm_name          = "${var.project_name}-backup-replication-failure"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "1"
  metric_name         = "OperationFailedReplication"
  namespace           = "AWS/S3"
  period              = "300"
  statistic           = "Sum"
  threshold           = "0"
  alarm_description   = "S3 backup replication has failures"
  alarm_actions       = [aws_sns_topic.backup_alerts.arn]
  
  dimensions = {
    SourceBucket      = aws_s3_bucket.backups.id
    DestinationBucket = aws_s3_bucket.backups_dr.id
  }
}

# SNS topic for backup alerts
resource "aws_sns_topic" "backup_alerts" {
  name = "${var.project_name}-backup-alerts"
}

resource "aws_sns_topic_subscription" "backup_alerts_email" {
  topic_arn = aws_sns_topic.backup_alerts.arn
  protocol  = "email"
  endpoint  = var.alert_email
}

# Provider for DR region
provider "aws" {
  alias  = "dr_region"
  region = var.dr_region
}

# Variables
variable "project_name" {
  description = "Project name for resource naming"
  type        = string
}

variable "environment" {
  description = "Environment (dev, staging, prod)"
  type        = string
}

variable "dr_region" {
  description = "Disaster recovery region"
  type        = string
  default     = "us-west-2"
}

variable "alert_email" {
  description = "Email for backup alerts"
  type        = string
}

# Outputs
output "backup_bucket_name" {
  description = "Primary backup bucket name"
  value       = aws_s3_bucket.backups.id
}

output "backup_bucket_arn" {
  description = "Primary backup bucket ARN"
  value       = aws_s3_bucket.backups.arn
}

output "dr_bucket_name" {
  description = "DR backup bucket name"
  value       = aws_s3_bucket.backups_dr.id
}

output "dr_bucket_arn" {
  description = "DR backup bucket ARN"
  value       = aws_s3_bucket.backups_dr.arn
}
```

BACKUP TESTING:

```javascript
// Test backup integrity
async function testBackup(bucketName, s3Key) {
    console.log('Testing backup integrity...');
    
    const testDbConfig = {
        host: 'test-db.example.com',
        user: 'postgres',
        password: 'password',
        database: 'test_restore'
    };
    
    try {
        // Restore to test database
        await restoreDatabase(bucketName, s3Key, testDbConfig);
        
        // Verify data
        const { Pool } = require('pg');
        const pool = new Pool(testDbConfig);
        
        // Check table counts
        const result = await pool.query(`
            SELECT schemaname, tablename, 
                   (SELECT COUNT(*) FROM pg_tables WHERE schemaname = t.schemaname) as table_count
            FROM pg_tables t
            WHERE schemaname NOT IN ('pg_catalog', 'information_schema')
            LIMIT 1
        `);
        
        console.log('Backup test results:', result.rows);
        
        // Run sample queries
        const userCount = await pool.query('SELECT COUNT(*) FROM users');
        console.log(`User count: ${userCount.rows[0].count}`);
        
        await pool.end();
        
        console.log('✓ Backup test passed');
        return true;
    } catch (error) {
        console.error('✗ Backup test failed:', error);
        return false;
    }
}

// Schedule regular backup testing
const cron = require('node-cron');

cron.schedule('0 3 * * 0', async () => {
    console.log('Running weekly backup test...');
    
    // Test latest backup
    const latestBackup = await getLatestBackup('my-backups-bucket');
    await testBackup('my-backups-bucket', latestBackup);
});
```

BACKUP BEST PRACTICES:

✓ Automate backups (don't rely on manual)
✓ Test restores regularly
✓ Encrypt backups
✓ Store backups offsite
✓ Use 3-2-1 rule
✓ Monitor backup success/failure
✓ Document restore procedures
✓ Set retention policies
✓ Use incremental backups
✓ Verify backup integrity
✗ Don't store backups in same region only
✗ Don't forget to test restores
✗ Don't keep backups forever (cost)
✗ Don't skip encryption
```

### AWS RDS Automated Backups

```
┌────────────────────────────────────────────────────────────────┐
│              AWS RDS BACKUPS                                    │
└────────────────────────────────────────────────────────────────┘

RDS provides automated backups and snapshots

AUTOMATED BACKUPS:
├─ Daily full backup
├─ Transaction logs every 5 minutes
├─ Point-in-time recovery
├─ Retention: 0-35 days
└─ Automatic (no management needed)

SNAPSHOTS:
├─ Manual backups
├─ Kept until deleted
├─ Can share/copy across regions
└─ Use for long-term backup

RDS BACKUP INFRASTRUCTURE (Infrastructure as Code):

```hcl
# terraform/rds-backup.tf

# Data source for existing RDS instance
data "aws_db_instance" "primary" {
  db_instance_identifier = var.db_instance_identifier
}

# Configure automated backups (part of RDS instance)
resource "aws_db_instance" "main" {
  identifier = var.db_instance_identifier
  
  # ... other instance configuration ...
  
  # Backup configuration
  backup_retention_period   = var.backup_retention_days
  backup_window            = "03:00-04:00" # 3-4 AM UTC
  delete_automated_backups = false
  
  # Enable PITR
  enabled_cloudwatch_logs_exports = ["postgresql", "upgrade"]
  
  # Snapshot configuration
  copy_tags_to_snapshot = true
  skip_final_snapshot   = false
  final_snapshot_identifier = "${var.db_instance_identifier}-final-snapshot"
  
  tags = {
    Name        = var.db_instance_identifier
    Environment = var.environment
  }
}

# EventBridge rule for automated snapshot creation
resource "aws_cloudwatch_event_rule" "weekly_snapshot" {
  name                = "${var.project_name}-weekly-db-snapshot"
  description         = "Create weekly RDS snapshot"
  schedule_expression = "cron(0 2 ? * SUN *)" # Sunday at 2 AM
  
  tags = {
    Name        = "${var.project_name}-weekly-snapshot-rule"
    Environment = var.environment
  }
}

resource "aws_cloudwatch_event_target" "weekly_snapshot" {
  rule      = aws_cloudwatch_event_rule.weekly_snapshot.name
  target_id = "CreateDBSnapshot"
  arn       = "arn:aws:rds:${var.aws_region}:${data.aws_caller_identity.current.account_id}:cluster:*"
  role_arn  = aws_iam_role.snapshot_automation.arn
  
  input = jsonencode({
    DBInstanceIdentifier = var.db_instance_identifier
    DBSnapshotIdentifier = "${var.db_instance_identifier}-weekly-$${aws:timestamp}"
  })
}

# IAM role for snapshot automation
resource "aws_iam_role" "snapshot_automation" {
  name = "${var.project_name}-snapshot-automation-role"
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = "events.amazonaws.com"
        }
      }
    ]
  })
}

resource "aws_iam_role_policy" "snapshot_automation" {
  name = "${var.project_name}-snapshot-automation-policy"
  role = aws_iam_role.snapshot_automation.id
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "rds:CreateDBSnapshot",
          "rds:DescribeDBSnapshots",
          "rds:AddTagsToResource"
        ]
        Resource = "*"
      }
    ]
  })
}

# KMS key for snapshot encryption in DR region
resource "aws_kms_key" "rds_dr" {
  provider    = aws.dr_region
  description = "KMS key for RDS snapshots in DR region"
  
  tags = {
    Name        = "${var.project_name}-rds-snapshot-key-dr"
    Environment = var.environment
  }
}

resource "aws_kms_alias" "rds_dr" {
  provider      = aws.dr_region
  name          = "alias/${var.project_name}-rds-snapshot-dr"
  target_key_id = aws_kms_key.rds_dr.key_id
}

# CloudWatch alarms for backup monitoring
resource "aws_cloudwatch_metric_alarm" "backup_failure" {
  alarm_name          = "${var.project_name}-rds-backup-failure"
  comparison_operator = "LessThanThreshold"
  evaluation_periods  = "1"
  metric_name         = "BackupRetentionPeriodStorageUsed"
  namespace           = "AWS/RDS"
  period              = "86400" # 24 hours
  statistic           = "Average"
  threshold           = "1"
  alarm_description   = "RDS automated backup has failed"
  alarm_actions       = [aws_sns_topic.backup_alerts.arn]
  
  dimensions = {
    DBInstanceIdentifier = var.db_instance_identifier
  }
}

resource "aws_cloudwatch_metric_alarm" "snapshot_age" {
  alarm_name          = "${var.project_name}-rds-snapshot-too-old"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "1"
  metric_name         = "OldestBackupAge"
  namespace           = "CustomBackup"
  period              = "86400"
  statistic           = "Maximum"
  threshold           = "7" # 7 days
  alarm_description   = "Latest RDS snapshot is too old"
  alarm_actions       = [aws_sns_topic.backup_alerts.arn]
}

# Data source for AWS account ID
data "aws_caller_identity" "current" {}

# Variables
variable "db_instance_identifier" {
  description = "RDS instance identifier"
  type        = string
}

variable "backup_retention_days" {
  description = "Number of days to retain automated backups"
  type        = number
  default     = 7
}

variable "aws_region" {
  description = "AWS region"
  type        = string
  default     = "us-east-1"
}

# Outputs
output "db_instance_endpoint" {
  description = "RDS instance endpoint"
  value       = aws_db_instance.main.endpoint
}

output "latest_restorable_time" {
  description = "Latest point-in-time restorable time"
  value       = aws_db_instance.main.latest_restorable_time
}

output "backup_retention_period" {
  description = "Backup retention period in days"
  value       = aws_db_instance.main.backup_retention_period
}
```

RDS SNAPSHOT OPERATIONS (Application Code):

```javascript
const AWS = require('aws-sdk');
const rds = new AWS.RDS({ region: 'us-east-1' });

// Create manual snapshot
async function createSnapshot(dbInstanceId, snapshotId) {
    const params = {
        DBInstanceIdentifier: dbInstanceId,
        DBSnapshotIdentifier: snapshotId,
        Tags: [
            { Key: 'Type', Value: 'Manual' },
            { Key: 'Created', Value: new Date().toISOString() }
        ]
    };
    
    const result = await rds.createDBSnapshot(params).promise();
    console.log('Creating snapshot:', result.DBSnapshot.DBSnapshotIdentifier);
    
    // Wait for completion
    await rds.waitFor('dBSnapshotAvailable', {
        DBSnapshotIdentifier: snapshotId
    }).promise();
    
    console.log('Snapshot created successfully');
    return result.DBSnapshot;
}

// Restore from snapshot
async function restoreFromSnapshot(snapshotId, newInstanceId, vpcSecurityGroupIds, dbSubnetGroupName) {
    const params = {
        DBInstanceIdentifier: newInstanceId,
        DBSnapshotIdentifier: snapshotId,
        DBInstanceClass: 'db.t3.medium',
        MultiAZ: true,
        PubliclyAccessible: false,
        VpcSecurityGroupIds: vpcSecurityGroupIds,
        DBSubnetGroupName: dbSubnetGroupName
    };
    
    const result = await rds.restoreDBInstanceFromDBSnapshot(params).promise();
    console.log('Restoring from snapshot:', result.DBInstance.DBInstanceIdentifier);
    
    // Wait for availability
    await rds.waitFor('dBInstanceAvailable', {
        DBInstanceIdentifier: newInstanceId
    }).promise();
    
    console.log('Restore completed');
    return result.DBInstance;
}

// Point-in-time restore
async function pointInTimeRestore(sourceInstanceId, targetInstanceId, restoreTime) {
    const params = {
        SourceDBInstanceIdentifier: sourceInstanceId,
        TargetDBInstanceIdentifier: targetInstanceId,
        RestoreTime: restoreTime, // ISO 8601 format
        UseLatestRestorableTime: !restoreTime, // Or restore to latest
        DBInstanceClass: 'db.t3.medium',
        MultiAZ: true,
        PubliclyAccessible: false
    };
    
    const result = await rds.restoreDBInstanceToPointInTime(params).promise();
    console.log(`Restoring to ${restoreTime || 'latest'}...`);
    
    await rds.waitFor('dBInstanceAvailable', {
        DBInstanceIdentifier: targetInstanceId
    }).promise();
    
    console.log('Point-in-time restore completed');
    return result.DBInstance;
}

// Copy snapshot to another region (DR)
async function copySnapshotToRegion(snapshotId, sourceRegion, targetRegion, kmsKeyId) {
    const targetRds = new AWS.RDS({ region: targetRegion });
    const sourceSnapshotArn = `arn:aws:rds:${sourceRegion}:${await getAccountId()}:snapshot:${snapshotId}`;
    
    const params = {
        SourceDBSnapshotIdentifier: sourceSnapshotArn,
        TargetDBSnapshotIdentifier: `${snapshotId}-${targetRegion}`,
        KmsKeyId: kmsKeyId,
        CopyTags: true
    };
    
    const result = await targetRds.copyDBSnapshot(params).promise();
    console.log(`Copying snapshot to ${targetRegion}...`);
    
    await targetRds.waitFor('dBSnapshotAvailable', {
        DBSnapshotIdentifier: `${snapshotId}-${targetRegion}`
    }).promise();
    
    console.log('Snapshot copied to', targetRegion);
    return result.DBSnapshot;
}

// Get AWS account ID
async function getAccountId() {
    const sts = new AWS.STS();
    const identity = await sts.getCallerIdentity().promise();
    return identity.Account;
}

// Automated snapshot management
async function manageSnapshots(dbInstanceId) {
    // Create weekly snapshot
    const timestamp = new Date().toISOString().split('T')[0];
    const snapshotId = `${dbInstanceId}-weekly-${timestamp}`;
    
    await createSnapshot(dbInstanceId, snapshotId);
    
    // Copy to DR region
    await copySnapshotToRegion(snapshotId, 'us-east-1', 'eu-west-1', process.env.DR_KMS_KEY_ID);
    
    // Clean old snapshots (keep 4 weeks)
    const snapshots = await rds.describeDBSnapshots({
        DBInstanceIdentifier: dbInstanceId,
        SnapshotType: 'manual'
    }).promise();
    
    const cutoffDate = new Date();
    cutoffDate.setDate(cutoffDate.getDate() - 28);
    
    for (const snapshot of snapshots.DBSnapshots) {
        const snapshotDate = new Date(snapshot.SnapshotCreateTime);
        
        if (snapshotDate < cutoffDate) {
            await rds.deleteDBSnapshot({
                DBSnapshotIdentifier: snapshot.DBSnapshotIdentifier
            }).promise();
            
            console.log('Deleted old snapshot:', snapshot.DBSnapshotIdentifier);
        }
    }
}

// Get latest restorable time
async function getLatestRestorableTime(dbInstanceId) {
    const result = await rds.describeDBInstances({
        DBInstanceIdentifier: dbInstanceId
    }).promise();
    
    const instance = result.DBInstances[0];
    console.log('Latest restorable time:', instance.LatestRestorableTime);
    console.log('Automated backup retention:', instance.BackupRetentionPeriod, 'days');
    
    return instance.LatestRestorableTime;
}

// Schedule automated snapshot management
const cron = require('node-cron');

// Weekly snapshots on Sunday at 2 AM
cron.schedule('0 2 * * 0', async () => {
    console.log('Creating weekly snapshot...');
    await manageSnapshots('mydb-production');
});

// Usage
(async () => {
    // Create manual snapshot
    await createSnapshot('mydb-production', 'mydb-before-migration');
    
    // Restore from snapshot (use actual VPC security groups and subnet group)
    // await restoreFromSnapshot('mydb-before-migration', 'mydb-restored', 
    //     ['sg-0123456789'], 'my-db-subnet-group');
    
    // Point-in-time restore
    // await pointInTimeRestore('mydb-production', 'mydb-pitr', '2024-01-01T10:30:00Z');
    
    // Check latest restorable time
    await getLatestRestorableTime('mydb-production');
})();
```

RDS BACKUP BEST PRACTICES:

✓ Enable automated backups
✓ Set retention period (at least 7 days)
✓ Create snapshots before major changes
✓ Copy snapshots to another region
✓ Test restores regularly
✓ Use Multi-AZ for HA
✓ Monitor backup status
✓ Encrypt snapshots
✗ Don't disable automated backups
✗ Don't forget cross-region copies
✗ Don't skip testing restores
```

### File Backups with S3

```
┌────────────────────────────────────────────────────────────────┐
│              S3 FILE BACKUPS                                    │
└────────────────────────────────────────────────────────────────┘

```javascript
const AWS = require('aws-sdk');
const s3 = new AWS.S3({ region: 'us-east-1' });
const fs = require('fs');
const path = require('path');
const { promisify } = require('util');
const readdir = promisify(fs.readdir);
const stat = promisify(fs.stat);

// Backup directory to S3
async function backupDirectory(localPath, bucketName, s3Prefix) {
    console.log(`Backing up ${localPath} to s3://${bucketName}/${s3Prefix}`);
    
    async function uploadDir(dirPath, s3Path) {
        const files = await readdir(dirPath);
        
        for (const file of files) {
            const filePath = path.join(dirPath, file);
            const s3Key = path.join(s3Path, file);
            const fileStat = await stat(filePath);
            
            if (fileStat.isDirectory()) {
                // Recursively upload subdirectory
                await uploadDir(filePath, s3Key);
            } else {
                // Upload file
                const fileStream = fs.createReadStream(filePath);
                
                await s3.upload({
                    Bucket: bucketName,
                    Key: s3Key,
                    Body: fileStream,
                    ServerSideEncryption: 'AES256',
                    StorageClass: 'STANDARD_IA'
                }).promise();
                
                console.log(`Uploaded: ${s3Key}`);
            }
        }
    }
    
    await uploadDir(localPath, s3Prefix);
    console.log('Backup completed');
}

// Restore directory from S3
async function restoreDirectory(bucketName, s3Prefix, localPath) {
    console.log(`Restoring s3://${bucketName}/${s3Prefix} to ${localPath}`);
    
    // List all objects
    let continuationToken;
    
    do {
        const params = {
            Bucket: bucketName,
            Prefix: s3Prefix,
            ContinuationToken: continuationToken
        };
        
        const result = await s3.listObjectsV2(params).promise();
        
        for (const object of result.Contents) {
            const s3Key = object.Key;
            const relativePath = s3Key.substring(s3Prefix.length);
            const localFile = path.join(localPath, relativePath);
            
            // Create directory if needed
            const localDir = path.dirname(localFile);
            if (!fs.existsSync(localDir)) {
                fs.mkdirSync(localDir, { recursive: true });
            }
            
            // Download file
            const data = await s3.getObject({
                Bucket: bucketName,
                Key: s3Key
            }).promise();
            
            fs.writeFileSync(localFile, data.Body);
            console.log(`Restored: ${localFile}`);
        }
        
        continuationToken = result.NextContinuationToken;
    } while (continuationToken);
    
    console.log('Restore completed');
}

// Usage
(async () => {
    // Backup application files
    await backupDirectory('/var/app/uploads', process.env.BACKUP_BUCKET, 'app-backups/uploads');
    
    // Restore files
    // await restoreDirectory(process.env.BACKUP_BUCKET, 'app-backups/uploads', '/var/app/restored');
})();
```

---

**Part 1 Summary:**

✅ **Reliability Fundamentals** - RTO/RPO, availability tiers, DR strategies  
✅ **Disaster Recovery** - Backup & restore, pilot light, warm standby, active-active  
✅ **Backup Strategies** - Full/incremental/differential, PITR, testing  
✅ **RDS Backups** - Automated backups, snapshots, cross-region copies  
✅ **S3 Backups** - File backups, versioning, cross-region replication

**Next:** Chapter 9 Part 2 - Monitoring & Observability
