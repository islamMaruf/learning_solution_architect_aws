# Chapter 10: High Availability
## Part 1: Multi-AZ High Availability

### Introduction to High Availability

```
┌────────────────────────────────────────────────────────────────┐
│                    HIGH AVAILABILITY                            │
└────────────────────────────────────────────────────────────────┘

High Availability (HA) = System stays running despite failures

REAL-WORLD ANALOGY:

Hospital Emergency Room:
├─ Multiple doctors (redundancy)
├─ Backup generators (failover)
├─ Multiple entrances (no single point of failure)
├─ 24/7 operation (continuous availability)
└─ Procedures for disasters (disaster recovery)

WITHOUT HIGH AVAILABILITY:
├─ Single server failure = complete outage
├─ Maintenance = downtime
├─ Hardware failure = data loss
└─ Lost revenue and reputation

WITH HIGH AVAILABILITY:
├─ Failures are transparent to users
├─ Zero-downtime maintenance
├─ Automatic recovery
└─ 99.99%+ uptime

AVAILABILITY TIERS (REVISITED):

99% (Two Nines):
├─ Downtime: 3.65 days/year
├─ Use case: Internal tools
└─ Cost: Low

99.9% (Three Nines):
├─ Downtime: 8.76 hours/year
├─ Use case: Small businesses
└─ Cost: Medium

99.95% (Three Nines Five):
├─ Downtime: 4.38 hours/year
├─ Use case: Growing startups
└─ Cost: Medium-High

99.99% (Four Nines):
├─ Downtime: 52.56 minutes/year
├─ Use case: E-commerce, SaaS
└─ Cost: High

99.999% (Five Nines):
├─ Downtime: 5.26 minutes/year
├─ Use case: Financial, Healthcare
└─ Cost: Very High

CALCULATING AVAILABILITY:

Availability = (Total Time - Downtime) / Total Time

Example:
├─ Total time: 1 year = 525,600 minutes
├─ Downtime: 52.56 minutes
├─ Availability: (525,600 - 52.56) / 525,600 = 0.9999 = 99.99%

SERIAL VS PARALLEL AVAILABILITY:

SERIAL (Components in sequence):
Total Availability = Component1 × Component2 × Component3

Example:
├─ Load Balancer: 99.99%
├─ App Server: 99.9%
├─ Database: 99.95%
├─ Total: 0.9999 × 0.999 × 0.9995 = 99.84%

PARALLEL (Redundant components):
Total Availability = 1 - (1 - Component1) × (1 - Component2)

Example (two servers):
├─ Server A: 99.9%
├─ Server B: 99.9%
├─ Total: 1 - (1 - 0.999) × (1 - 0.999) = 99.9999%

HA PRINCIPLES:

1. ELIMINATE SINGLE POINTS OF FAILURE
   Every component must be redundant

2. DETECT FAILURES QUICKLY
   Health checks and monitoring

3. RECOVER AUTOMATICALLY
   No manual intervention needed

4. MAINTAIN DATA CONSISTENCY
   Replicate data reliably

5. PLAN FOR FAILURES
   Assume everything will fail

HIGH AVAILABILITY COMPONENTS:

1. REDUNDANCY
   ├─ Multiple instances
   ├─ Multiple availability zones
   └─ Multiple regions

2. LOAD BALANCING
   ├─ Distribute traffic
   ├─ Health checks
   └─ Automatic failover

3. AUTO SCALING
   ├─ Handle load spikes
   ├─ Replace failed instances
   └─ Maintain capacity

4. DATA REPLICATION
   ├─ Synchronous replication
   ├─ Asynchronous replication
   └─ Multi-AZ databases

5. MONITORING & ALERTING
   ├─ Detect issues immediately
   ├─ Automated response
   └─ Human escalation

6. DISASTER RECOVERY
   ├─ Regular backups
   ├─ Tested recovery procedures
   └─ Documented runbooks
```

### AWS Availability Zones

```
┌────────────────────────────────────────────────────────────────┐
│              AWS AVAILABILITY ZONES                             │
└────────────────────────────────────────────────────────────────┘

Availability Zone (AZ) = Isolated data center within a region

AWS REGION STRUCTURE:

Region (e.g., us-east-1)
├─ AZ-A (us-east-1a): Data Center(s)
├─ AZ-B (us-east-1b): Data Center(s)
├─ AZ-C (us-east-1c): Data Center(s)
└─ AZ-D (us-east-1d): Data Center(s)

CHARACTERISTICS:

1. ISOLATED
   ├─ Separate buildings
   ├─ Independent power
   ├─ Independent cooling
   └─ Independent networking

2. CONNECTED
   ├─ High-bandwidth links
   ├─ Low latency (<2ms)
   └─ Private network

3. REDUNDANT
   ├─ Multiple data centers per AZ
   ├─ Redundant power and networking
   └─ Physical security

WHY MULTIPLE AZS?

Single AZ risks:
├─ Power outage
├─ Network failure
├─ Natural disaster
├─ Hardware failure
└─ Human error

Multi-AZ benefits:
├─ Survive AZ failure
├─ Zero-downtime maintenance
├─ Better performance
└─ Higher availability

MULTI-AZ ARCHITECTURE:

           [Internet]
               |
               ↓
     [Application Load Balancer]
      (spans multiple AZs)
         /           \
        /             \
       ↓               ↓
   [AZ-A]          [AZ-B]
   EC2 Instances   EC2 Instances
   Auto Scaling    Auto Scaling
        \             /
         \           /
          ↓         ↓
      [RDS Multi-AZ Database]
      Primary (AZ-A)
      Standby (AZ-B)
```

### Multi-AZ EC2 Deployment

```terraform
# multi-az-infrastructure.tf

# Variables
variable "environment" {
  description = "Environment name"
  type        = string
  default     = "production"
}

variable "vpc_cidr" {
  description = "CIDR block for VPC"
  type        = string
  default     = "10.0.0.0/16"
}

variable "availability_zones" {
  description = "List of availability zones to use"
  type        = list(string)
  default     = ["us-east-1a", "us-east-1b", "us-east-1c"]
}

variable "ami_id" {
  description = "AMI ID for EC2 instances"
  type        = string
}

# Data Sources
data "aws_availability_zones" "available" {
  state = "available"
}

# VPC
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name        = "multi-az-vpc"
    Environment = var.environment
  }
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name        = "multi-az-igw"
    Environment = var.environment
  }
}

# Public Subnets (one per AZ)
resource "aws_subnet" "public" {
  count             = length(var.availability_zones)
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(var.vpc_cidr, 8, count.index)
  availability_zone = var.availability_zones[count.index]

  map_public_ip_on_launch = true

  tags = {
    Name        = "public-subnet-${var.availability_zones[count.index]}"
    Type        = "public"
    Environment = var.environment
  }
}

# Private Subnets (one per AZ)
resource "aws_subnet" "private" {
  count             = length(var.availability_zones)
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(var.vpc_cidr, 8, count.index + 10)
  availability_zone = var.availability_zones[count.index]

  tags = {
    Name        = "private-subnet-${var.availability_zones[count.index]}"
    Type        = "private"
    Environment = var.environment
  }
}

# Public Route Table
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }

  tags = {
    Name        = "public-route-table"
    Environment = var.environment
  }
}

# Associate Public Subnets with Public Route Table
resource "aws_route_table_association" "public" {
  count          = length(aws_subnet.public)
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

# Security Group for ALB
resource "aws_security_group" "alb" {
  name        = "alb-security-group"
  description = "Security group for Application Load Balancer"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    description = "Allow HTTP"
  }

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    description = "Allow HTTPS"
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name        = "alb-security-group"
    Environment = var.environment
  }
}

# Security Group for EC2 Instances
resource "aws_security_group" "instances" {
  name        = "instance-security-group"
  description = "Security group for EC2 instances"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port       = 3000
    to_port         = 3000
    protocol        = "tcp"
    security_groups = [aws_security_group.alb.id]
    description     = "Allow traffic from ALB"
  }

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    description = "Allow SSH"
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name        = "instance-security-group"
    Environment = var.environment
  }
}

# Application Load Balancer
resource "aws_lb" "main" {
  name               = "multi-az-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = aws_subnet.public[*].id

  enable_deletion_protection = false
  enable_http2              = true
  enable_cross_zone_load_balancing = true

  tags = {
    Name        = "multi-az-alb"
    Environment = var.environment
  }
}

# Target Group
resource "aws_lb_target_group" "app" {
  name     = "api-targets"
  port     = 3000
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id

  health_check {
    enabled             = true
    path                = "/health"
    protocol            = "HTTP"
    interval            = 30
    timeout             = 5
    healthy_threshold   = 2
    unhealthy_threshold = 3
    matcher             = "200"
  }

  deregistration_delay = 30

  tags = {
    Name        = "api-targets"
    Environment = var.environment
  }
}

# Listener
resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.main.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}

# Launch Template
resource "aws_launch_template" "app" {
  name_prefix   = "multi-az-"
  image_id      = var.ami_id
  instance_type = "t3.micro"

  vpc_security_group_ids = [aws_security_group.instances.id]

  user_data = base64encode(<<-EOF
    #!/bin/bash
    # Update system
    yum update -y

    # Install Node.js
    curl -sL https://rpm.nodesource.com/setup_18.x | bash -
    yum install -y nodejs

    # Create application directory
    mkdir -p /app
    cd /app

    # Create simple API
    cat > server.js << 'EOFJS'
    const express = require('express');
    const os = require('os');
    const app = express();

    const instanceId = process.env.INSTANCE_ID || os.hostname();
    const az = process.env.AZ || 'unknown';

    app.get('/health', (req, res) => {
        res.json({ status: 'healthy', instanceId, az });
    });

    app.get('/', (req, res) => {
        res.json({
            message: 'Hello from Multi-AZ deployment',
            instanceId,
            availabilityZone: az,
            hostname: os.hostname(),
            uptime: process.uptime()
        });
    });

    app.listen(3000, () => {
        console.log('Server running on port 3000');
    });
    EOFJS

    # Install dependencies
    npm init -y
    npm install express

    # Get instance metadata
    export INSTANCE_ID=$(ec2-metadata --instance-id | cut -d ' ' -f 2)
    export AZ=$(ec2-metadata --availability-zone | cut -d ' ' -f 2)

    # Start application
    node server.js &
  EOF
  )

  tag_specifications {
    resource_type = "instance"
    tags = {
      Name        = "multi-az-instance"
      Environment = var.environment
    }
  }
}

# Auto Scaling Group
resource "aws_autoscaling_group" "app" {
  name                = "multi-az-asg"
  vpc_zone_identifier = aws_subnet.public[*].id
  target_group_arns   = [aws_lb_target_group.app.arn]
  health_check_type   = "ELB"
  health_check_grace_period = 300

  min_size         = 2
  max_size         = 6
  desired_capacity = 2

  launch_template {
    id      = aws_launch_template.app.id
    version = "$Latest"
  }

  tag {
    key                 = "Name"
    value               = "multi-az-instance"
    propagate_at_launch = true
  }

  tag {
    key                 = "Environment"
    value               = var.environment
    propagate_at_launch = true
  }
}

# Auto Scaling Policy - Target Tracking
resource "aws_autoscaling_policy" "target_tracking" {
  name                   = "scale-on-cpu"
  autoscaling_group_name = aws_autoscaling_group.app.name
  policy_type            = "TargetTrackingScaling"

  target_tracking_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ASGAverageCPUUtilization"
    }
    target_value = 50.0
  }
}

# Outputs
output "vpc_id" {
  description = "VPC ID"
  value       = aws_vpc.main.id
}

output "public_subnet_ids" {
  description = "Public subnet IDs"
  value       = aws_subnet.public[*].id
}

output "private_subnet_ids" {
  description = "Private subnet IDs"
  value       = aws_subnet.private[*].id
}

output "alb_dns_name" {
  description = "DNS name of the Application Load Balancer"
  value       = aws_lb.main.dns_name
}

output "alb_arn" {
  description = "ARN of the Application Load Balancer"
  value       = aws_lb.main.arn
}

output "target_group_arn" {
  description = "ARN of the target group"
  value       = aws_lb_target_group.app.arn
}

output "autoscaling_group_name" {
  description = "Name of the Auto Scaling group"
  value       = aws_autoscaling_group.app.name
}
```

```javascript
const AWS = require('aws-sdk');
const autoscaling = new AWS.AutoScaling({ region: 'us-east-1' });
const ec2 = new AWS.EC2({ region: 'us-east-1' });

// Monitor Multi-AZ deployment
async function monitorMultiAZDeployment(asgName) {
    const result = await autoscaling.describeAutoScalingGroups({
        AutoScalingGroupNames: [asgName]
    }).promise();
    
    const asg = result.AutoScalingGroups[0];
    
    console.log('\nAuto Scaling Group Status:');
    console.log(`  Name: ${asg.AutoScalingGroupName}`);
    console.log(`  Desired: ${asg.DesiredCapacity}`);
    console.log(`  Min: ${asg.MinSize}, Max: ${asg.MaxSize}`);
    console.log(`  Current: ${asg.Instances.length} instances`);
    
    // Group instances by AZ
    const instancesByAZ = {};
    for (const instance of asg.Instances) {
        const az = instance.AvailabilityZone;
        if (!instancesByAZ[az]) {
            instancesByAZ[az] = [];
        }
        instancesByAZ[az].push({
            instanceId: instance.InstanceId,
            state: instance.LifecycleState,
            health: instance.HealthStatus
        });
    }
    
    console.log('\nInstances by Availability Zone:');
    for (const [az, instances] of Object.entries(instancesByAZ)) {
        console.log(`  ${az}:`);
        for (const instance of instances) {
            console.log(`    - ${instance.instanceId} (${instance.state}, ${instance.health})`);
        }
    }
    
    return instancesByAZ;
}

// Test Multi-AZ failover
async function testMultiAZFailover(asgName) {
    console.log('\nTesting Multi-AZ Failover...\n');
    
    // Get current instances
    const before = await monitorMultiAZDeployment(asgName);
    
    // Pick an AZ with instances
    const targetAZ = Object.keys(before)[0];
    const instancesInAZ = before[targetAZ];
    
    console.log(`\nTerminating all instances in ${targetAZ}...`);
    
    // Terminate all instances in one AZ
    for (const instance of instancesInAZ) {
        await ec2.terminateInstances({
            InstanceIds: [instance.instanceId]
        }).promise();
        
        console.log(`  Terminated: ${instance.instanceId}`);
    }
    
    console.log('\nWaiting for Auto Scaling to recover...');
    
    // Wait and monitor recovery
    for (let i = 0; i < 12; i++) {
        await new Promise(resolve => setTimeout(resolve, 30000)); // Wait 30 seconds
        
        console.log(`\nCheck ${i + 1}:`);
        const current = await monitorMultiAZDeployment(asgName);
        
        // Check if recovered
        const totalHealthy = Object.values(current)
            .flat()
            .filter(inst => inst.health === 'Healthy').length;
        
        if (totalHealthy >= 2) {
            console.log('\n✓ Auto Scaling has recovered!');
            break;
        }
    }
}

// Usage with Terraform-managed infrastructure
// Export Terraform outputs as environment variables:
// export ASG_NAME=$(terraform output -raw autoscaling_group_name)
// export ALB_DNS=$(terraform output -raw alb_dns_name)
// export TARGET_GROUP_ARN=$(terraform output -raw target_group_arn)

(async () => {
    // Get Auto Scaling Group name from Terraform output
    const asgName = process.env.ASG_NAME || 'multi-az-asg';
    
    // Wait for instances to be healthy
    console.log('\nWaiting for instances to be healthy...');
    await new Promise(resolve => setTimeout(resolve, 60000)); // 1 minute
    
    // Monitor deployment
    console.log('\n=== Monitoring Multi-AZ Deployment ===');
    await monitorMultiAZDeployment(asgName);
    
    // Optional: Test failover (uncomment to run)
    // console.log('\n=== Testing Multi-AZ Failover ===');
    // await testMultiAZFailover(asgName);
})();
```

MULTI-AZ BEST PRACTICES:

✓ Spread resources across at least 2 AZs
✓ Use 3+ AZs for critical workloads
✓ Balance capacity across AZs
✓ Use cross-zone load balancing
✓ Test AZ failures regularly
✓ Monitor AZ distribution
✓ Set minimum instances per AZ
✗ Don't put all resources in one AZ
✗ Don't forget about network costs between AZs
✗ Don't assume AZs are perfectly balanced
```

### Multi-AZ RDS Database

```
┌────────────────────────────────────────────────────────────────┐
│              MULTI-AZ RDS DATABASE                              │
└────────────────────────────────────────────────────────────────┘

Multi-AZ RDS = Automatic failover database

ARCHITECTURE:

Primary Database (AZ-A)
├─ Handles all read/write
├─ Synchronous replication to standby
└─ DNS name stays same

Standby Database (AZ-B)
├─ Receives replicated data
├─ No read traffic
└─ Automatic promotion on failure

HOW FAILOVER WORKS:

1. Primary fails (hardware, network, AZ issue)
2. RDS detects failure (60-120 seconds)
3. DNS switches to standby automatically
4. Standby becomes primary
5. New standby created in different AZ
6. Application reconnects (same endpoint)

FAILOVER TIME: 1-2 minutes

```terraform
# multi-az-rds.tf

variable "db_username" {
  description = "Master username for RDS"
  type        = string
  default     = "dbadmin"
  sensitive   = true
}

variable "db_password" {
  description = "Master password for RDS"
  type        = string
  sensitive   = true
}

# Security Group for RDS
resource "aws_security_group" "rds" {
  name        = "rds-security-group"
  description = "Security group for RDS database"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port   = 5432
    to_port     = 5432
    protocol    = "tcp"
    cidr_blocks = [var.vpc_cidr]
    description = "Allow PostgreSQL from VPC"
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name        = "rds-security-group"
    Environment = var.environment
  }
}

# DB Subnet Group
resource "aws_db_subnet_group" "main" {
  name       = "multi-az-subnet-group"
  subnet_ids = aws_subnet.private[*].id

  tags = {
    Name        = "multi-az-subnet-group"
    Environment = var.environment
  }
}

# Multi-AZ RDS Instance
resource "aws_db_instance" "main" {
  identifier     = "multi-az-postgres"
  engine         = "postgres"
  engine_version = "15.3"
  instance_class = "db.t3.micro"

  allocated_storage     = 20
  storage_type          = "gp3"
  storage_encrypted     = true

  db_name  = "myapp"
  username = var.db_username
  password = var.db_password

  multi_az               = true
  db_subnet_group_name   = aws_db_subnet_group.main.name
  vpc_security_group_ids = [aws_security_group.rds.id]
  publicly_accessible    = false

  backup_retention_period   = 7
  backup_window             = "03:00-04:00"
  maintenance_window        = "sun:04:00-sun:05:00"
  enabled_cloudwatch_logs_exports = ["postgresql"]

  deletion_protection = true
  skip_final_snapshot = false
  final_snapshot_identifier = "multi-az-postgres-final"

  tags = {
    Name        = "multi-az-postgres"
    Environment = var.environment
  }
}

# Outputs
output "rds_endpoint" {
  description = "RDS instance endpoint"
  value       = aws_db_instance.main.endpoint
}

output "rds_address" {
  description = "RDS instance address"
  value       = aws_db_instance.main.address
}

output "rds_port" {
  description = "RDS instance port"
  value       = aws_db_instance.main.port
}

output "rds_availability_zone" {
  description = "RDS primary availability zone"
  value       = aws_db_instance.main.availability_zone
}
```

```javascript
const AWS = require('aws-sdk');
const rds = new AWS.RDS({ region: 'us-east-1' });
const { Pool } = require('pg');

// Connection pool with automatic failover handling
class MultiAZDatabasePool {
    constructor(config) {
        this.config = config;
        this.pool = null;
        this.reconnecting = false;
        this.initialize();
    }
    
    initialize() {
        this.pool = new Pool({
            host: this.config.host,
            port: this.config.port || 5432,
            database: this.config.database,
            user: this.config.user,
            password: this.config.password,
            max: 20,
            idleTimeoutMillis: 30000,
            connectionTimeoutMillis: 5000,
            // Important: Enable connection retry
            keepAlive: true,
            keepAliveInitialDelayMillis: 10000
        });
        
        // Handle connection errors
        this.pool.on('error', async (err) => {
            console.error('Database pool error:', err);
            
            if (this.shouldReconnect(err)) {
                await this.reconnect();
            }
        });
        
        // Handle client errors
        this.pool.on('connect', (client) => {
            client.on('error', async (err) => {
                console.error('Database client error:', err);
                
                if (this.shouldReconnect(err)) {
                    await this.reconnect();
                }
            });
        });
    }
    
    shouldReconnect(err) {
        // Reconnect on connection errors
        const reconnectErrors = [
            'ECONNREFUSED',
            'ECONNRESET',
            'ETIMEDOUT',
            'EHOSTUNREACH',
            'ENOTFOUND'
        ];
        
        return reconnectErrors.includes(err.code) ||
               err.message.includes('Connection terminated') ||
               err.message.includes('server closed the connection');
    }
    
    async reconnect() {
        if (this.reconnecting) {
            return;
        }
        
        this.reconnecting = true;
        console.log('Reconnecting to database...');
        
        try {
            // Close old pool
            await this.pool.end();
            
            // Wait for DNS to propagate (RDS failover)
            await new Promise(resolve => setTimeout(resolve, 5000));
            
            // Create new pool
            this.initialize();
            
            // Test connection
            const client = await this.pool.connect();
            await client.query('SELECT 1');
            client.release();
            
            console.log('✓ Reconnected to database');
        } catch (error) {
            console.error('Failed to reconnect:', error);
            
            // Retry after delay
            setTimeout(() => {
                this.reconnecting = false;
                this.reconnect();
            }, 5000);
        } finally {
            this.reconnecting = false;
        }
    }
    
    async query(sql, params) {
        const maxRetries = 3;
        let lastError;
        
        for (let attempt = 1; attempt <= maxRetries; attempt++) {
            try {
                const result = await this.pool.query(sql, params);
                return result;
            } catch (error) {
                lastError = error;
                console.error(`Query attempt ${attempt} failed:`, error.message);
                
                if (this.shouldReconnect(error)) {
                    await this.reconnect();
                    
                    if (attempt < maxRetries) {
                        await new Promise(resolve => 
                            setTimeout(resolve, 1000 * attempt)
                        );
                        continue;
                    }
                }
                
                throw error;
            }
        }
        
        throw lastError;
    }
    
    async end() {
        await this.pool.end();
    }
}

// Usage
const dbPool = new MultiAZDatabasePool({
    host: 'multi-az-postgres.abc123.us-east-1.rds.amazonaws.com',
    database: 'myapp',
    user: 'dbadmin',
    password: 'YourSecurePassword123!'
});

// Express API with failover handling
const express = require('express');
const app = express();

app.get('/users', async (req, res) => {
    try {
        const result = await dbPool.query('SELECT * FROM users LIMIT 10');
        res.json(result.rows);
    } catch (error) {
        console.error('Database query failed:', error);
        res.status(503).json({ 
            error: 'Database temporarily unavailable',
            message: 'Please try again'
        });
    }
});

app.post('/users', async (req, res) => {
    try {
        const { name, email } = req.body;
        
        const result = await dbPool.query(
            'INSERT INTO users (name, email) VALUES ($1, $2) RETURNING *',
            [name, email]
        );
        
        res.status(201).json(result.rows[0]);
    } catch (error) {
        console.error('Failed to create user:', error);
        res.status(500).json({ error: 'Internal server error' });
    }
});

// Health check that tests database
app.get('/health', async (req, res) => {
    try {
        await dbPool.query('SELECT 1');
        res.json({ status: 'healthy', database: 'connected' });
    } catch (error) {
        res.status(503).json({ 
            status: 'unhealthy', 
            database: 'disconnected',
            error: error.message
        });
    }
});

app.listen(3000, () => {
    console.log('Server running on port 3000');
});
```

MONITORING RDS MULTI-AZ:

```javascript
// Monitor RDS instance
async function monitorRDSInstance(dbInstanceId) {
    const result = await rds.describeDBInstances({
        DBInstanceIdentifier: dbInstanceId
    }).promise();
    
    const db = result.DBInstances[0];
    
    console.log('\nRDS Instance Status:');
    console.log(`  Identifier: ${db.DBInstanceIdentifier}`);
    console.log(`  Status: ${db.DBInstanceStatus}`);
    console.log(`  Multi-AZ: ${db.MultiAZ}`);
    console.log(`  Engine: ${db.Engine} ${db.EngineVersion}`);
    console.log(`  Endpoint: ${db.Endpoint?.Address}:${db.Endpoint?.Port}`);
    console.log(`  Availability Zone: ${db.AvailabilityZone}`);
    console.log(`  Secondary AZ: ${db.SecondaryAvailabilityZone || 'N/A'}`);
    console.log(`  Storage: ${db.AllocatedStorage}GB`);
    console.log(`  IOPS: ${db.Iops || 'Auto'}`);
    
    return db;
}

// Test RDS failover
async function testRDSFailover(dbInstanceId) {
    console.log('\nInitiating RDS failover test...');
    
    const start = Date.now();
    
    // Trigger failover
    await rds.rebootDBInstance({
        DBInstanceIdentifier: dbInstanceId,
        ForceFailover: true
    }).promise();
    
    console.log('Failover initiated');
    
    // Monitor until available
    let status = 'rebooting';
    while (status !== 'available') {
        await new Promise(resolve => setTimeout(resolve, 10000));
        
        const result = await rds.describeDBInstances({
            DBInstanceIdentifier: dbInstanceId
        }).promise();
        
        status = result.DBInstances[0].DBInstanceStatus;
        const az = result.DBInstances[0].AvailabilityZone;
        
        console.log(`  Status: ${status}, AZ: ${az}`);
    }
    
    const duration = (Date.now() - start) / 1000;
    console.log(`\n✓ Failover completed in ${duration}s`);
}

// Get RDS metrics
async function getRDSMetrics(dbInstanceId) {
    const cloudwatch = new AWS.CloudWatch({ region: 'us-east-1' });
    
    const metrics = [
        'CPUUtilization',
        'DatabaseConnections',
        'ReadLatency',
        'WriteLatency',
        'ReadThroughput',
        'WriteThroughput',
        'FreeableMemory',
        'FreeStorageSpace'
    ];
    
    console.log('\nRDS Metrics (last 5 minutes):');
    
    for (const metricName of metrics) {
        const result = await cloudwatch.getMetricStatistics({
            Namespace: 'AWS/RDS',
            MetricName: metricName,
            Dimensions: [
                {
                    Name: 'DBInstanceIdentifier',
                    Value: dbInstanceId
                }
            ],
            StartTime: new Date(Date.now() - 300000),
            EndTime: new Date(),
            Period: 300,
            Statistics: ['Average', 'Maximum']
        }).promise();
        
        if (result.Datapoints.length > 0) {
            const dp = result.Datapoints[0];
            console.log(`  ${metricName}: avg=${dp.Average?.toFixed(2)}, max=${dp.Maximum?.toFixed(2)}`);
        }
    }
}
```

RDS MULTI-AZ BEST PRACTICES:

✓ Always enable Multi-AZ for production
✓ Use connection pooling
✓ Implement retry logic
✓ Monitor replication lag (should be ~0)
✓ Test failover regularly
✓ Use read replicas for read scaling
✓ Enable automated backups
✓ Set maintenance windows
✗ Don't disable Multi-AZ for cost savings in production
✗ Don't use standby for read traffic
✗ Don't forget connection timeout settings
✗ Don't ignore CloudWatch alarms
```

### Multi-AZ ElastiCache

```terraform
# multi-az-elasticache.tf

# Security Group for ElastiCache
resource "aws_security_group" "redis" {
  name        = "redis-security-group"
  description = "Security group for Redis"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port   = 6379
    to_port     = 6379
    protocol    = "tcp"
    cidr_blocks = [var.vpc_cidr]
    description = "Allow Redis from VPC"
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name        = "redis-security-group"
    Environment = var.environment
  }
}

# ElastiCache Subnet Group
resource "aws_elasticache_subnet_group" "main" {
  name       = "redis-subnet-group"
  subnet_ids = aws_subnet.private[*].id

  tags = {
    Name        = "redis-subnet-group"
    Environment = var.environment
  }
}

# Multi-AZ Redis Replication Group
resource "aws_elasticache_replication_group" "main" {
  replication_group_id       = "multi-az-redis"
  replication_group_description = "Multi-AZ Redis cluster"

  engine               = "redis"
  engine_version       = "7.0"
  node_type            = "cache.t3.micro"
  number_cache_clusters = 3

  automatic_failover_enabled = true
  multi_az_enabled           = true

  subnet_group_name  = aws_elasticache_subnet_group.main.name
  security_group_ids = [aws_security_group.redis.id]

  at_rest_encryption_enabled = true
  transit_encryption_enabled = true
  auth_token_enabled         = true

  port = 6379

  snapshot_retention_limit = 5
  snapshot_window          = "03:00-05:00"
  maintenance_window       = "sun:05:00-sun:07:00"

  log_delivery_configuration {
    destination      = "cloudwatch-logs"
    destination_type = "cloudwatch-logs"
    log_format       = "json"
    log_type         = "slow-log"
  }

  tags = {
    Name        = "multi-az-redis"
    Environment = var.environment
  }
}

# Outputs
output "redis_endpoint" {
  description = "Redis primary endpoint"
  value       = aws_elasticache_replication_group.main.primary_endpoint_address
}

output "redis_reader_endpoint" {
  description = "Redis reader endpoint"
  value       = aws_elasticache_replication_group.main.reader_endpoint_address
}

output "redis_port" {
  description = "Redis port"
  value       = aws_elasticache_replication_group.main.port
}
```

```javascript
const Redis = require('ioredis');

const redis = new Redis.Cluster([
    {
        host: 'multi-az-redis.abc123.0001.use1.cache.amazonaws.com',
        port: 6379
    }
], {
    redisOptions: {
        tls: {},
        password: 'your-auth-token'
    },
    enableReadyCheck: true,
    retryDelayOnFailover: 100,
    retryDelayOnClusterDown: 300,
    maxRetriesPerRequest: 3
});

// Handle reconnection
redis.on('error', (err) => {
    console.error('Redis error:', err);
});

redis.on('reconnecting', () => {
    console.log('Redis reconnecting...');
});

redis.on('ready', () => {
    console.log('Redis connected');
});

// Usage with automatic failover
async function cacheGet(key) {
    try {
        const value = await redis.get(key);
        return value ? JSON.parse(value) : null;
    } catch (error) {
        console.error('Cache get failed:', error);
        return null; // Fail gracefully
    }
}

async function cacheSet(key, value, ttl = 3600) {
    try {
        await redis.setex(key, ttl, JSON.stringify(value));
        return true;
    } catch (error) {
        console.error('Cache set failed:', error);
        return false;
    }
}
```

---

**Part 1 Summary:**

✅ **High Availability Fundamentals** - Availability tiers, HA principles, serial vs parallel availability calculations  
✅ **AWS Availability Zones** - AZ architecture, isolation, redundancy, multi-AZ benefits  
✅ **Multi-AZ EC2 Deployment** - VPC setup, Application Load Balancer spanning AZs, Auto Scaling across zones  
✅ **Multi-AZ RDS Database** - Automatic failover, connection pooling with reconnection logic, failover testing  
✅ **Multi-AZ ElastiCache** - Redis replication groups, automatic failover, cluster mode

**Next:** Chapter 10 Part 2 - Multi-Region Architecture
