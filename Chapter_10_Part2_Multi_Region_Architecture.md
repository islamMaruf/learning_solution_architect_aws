# Chapter 10: High Availability
## Part 2: Multi-Region Architecture

> **Industry Best Practice**: All AWS infrastructure is managed using Terraform (Infrastructure as Code).  
> JavaScript is used ONLY for application logic, monitoring, and runtime operations - NOT for provisioning infrastructure.

### Introduction to Multi-Region Deployments

```
┌────────────────────────────────────────────────────────────────┐
│                    MULTI-REGION ARCHITECTURE                    │
└────────────────────────────────────────────────────────────────┘

Multi-Region = Deploy application across multiple geographic regions

REAL-WORLD ANALOGY:

International Company:
├─ Offices in multiple countries
├─ Each office serves local customers
├─ Share data between offices
├─ If one office closes, others continue
└─ Customers go to nearest office

SINGLE REGION RISKS:
├─ Entire region fails (rare but happens)
├─ Natural disasters
├─ Power grid failures
├─ Network outages
└─ All customers affected

MULTI-REGION BENEFITS:
├─ Survive entire region failure
├─ Serve users from nearest region (lower latency)
├─ Comply with data residency laws
├─ 99.999%+ availability
└─ Disaster recovery

MULTI-REGION PATTERNS:

1. ACTIVE-PASSIVE (Disaster Recovery)
   Primary Region (100% traffic)
   Secondary Region (standby)
   Cost: Lower | RTO: Minutes | Complexity: Low

2. ACTIVE-ACTIVE (Global Application)
   All regions serve traffic
   Cost: Higher | RTO: Seconds | Complexity: High

3. ACTIVE-READ (Hybrid)
   Primary Region (writes + reads)
   Secondary Region (reads only)
   Cost: Medium | RTO: Minutes | Complexity: Medium
```

---

## Complete Infrastructure (Terraform)

**Production-Grade Infrastructure as Code**

Save this as `multi-region-infrastructure.tf`:

```terraform
# ============================================================================
# Multi-Region Infrastructure - All-in-One Terraform Configuration
# ============================================================================
# Sections:
#   1. Route 53 DNS and Health Checks
#   2. S3 Cross-Region Replication
#   3. DynamoDB Global Tables
#   4. VPC and Networking (per region)
#   5. Application Load Balancers
#   6. Auto Scaling Groups
#   7. CloudWatch Monitoring
# ============================================================================

variable "domain_name" {
  type    = string
  default = "example.com"
}

variable "regions" {
  type    = list(string)
  default = ["us-east-1", "eu-west-1", "ap-southeast-1"]
}

variable "app_name" {
  type    = string
  default = "multi-region-app"
}

variable "bucket_prefix" {
  type    = string
  default = "data"
}

variable "global_table_name" {
  type    = string
  default = "users"
}

variable "instance_type" {
  type    = string
  default = "t3.micro"
}

variable "min_size" {
  type    = number
  default = 2
}

variable "max_size" {
  type    = number
  default = 6
}

# ============================================================================
# SECTION 1: ROUTE 53 DNS AND HEALTH CHECKS
# ============================================================================

resource "aws_route53_zone" "main" {
  name = var.domain_name
  tags = { Name = "multi-region-zone", ManagedBy = "terraform" }
}

resource "aws_sns_topic" "health_alerts" {
  name = "route53-health-alerts"
}

resource "aws_route53_health_check" "endpoint" {
  for_each = toset(var.regions)

  fqdn              = "alb-${each.value}.${var.domain_name}"
  port              = 80
  type              = "HTTP"
  resource_path     = "/health"
  failure_threshold = 3
  request_interval  = 30
  measure_latency   = true

  tags = { Name = "health-${each.value}", Region = each.value }
}

resource "aws_cloudwatch_metric_alarm" "health_check" {
  for_each = aws_route53_health_check.endpoint

  alarm_name          = "health-check-${each.key}"
  comparison_operator = "LessThanThreshold"
  evaluation_periods  = 2
  metric_name         = "HealthCheckStatus"
  namespace           = "AWS/Route53"
  period              = 60
  statistic           = "Minimum"
  threshold           = 1
  alarm_actions       = [aws_sns_topic.health_alerts.arn]

  dimensions = { HealthCheckId = each.value.id }
}

# Latency-Based Routing
resource "aws_route53_record" "latency" {
  for_each = toset(var.regions)

  zone_id        = aws_route53_zone.main.zone_id
  name           = "api.${var.domain_name}"
  type           = "CNAME"
  ttl            = 60
  records        = [aws_lb.main[each.value].dns_name]
  set_identifier = "latency-${each.value}"

  latency_routing_policy { region = each.value }
  health_check_id = aws_route53_health_check.endpoint[each.value].id
}

# Geolocation Routing
resource "aws_route53_record" "geo" {
  for_each = { "us-east-1" = "NA", "eu-west-1" = "EU", "ap-southeast-1" = "AS" }

  zone_id        = aws_route53_zone.main.zone_id
  name           = "geo.${var.domain_name}"
  type           = "CNAME"
  ttl            = 60
  records        = [aws_lb.main[each.key].dns_name]
  set_identifier = "geo-${each.key}"

  geolocation_routing_policy { continent = each.value }
  health_check_id = aws_route53_health_check.endpoint[each.key].id
}

# Weighted Routing
resource "aws_route53_record" "weighted" {
  for_each = { "us-east-1" = 70, "eu-west-1" = 20, "ap-southeast-1" = 10 }

  zone_id        = aws_route53_zone.main.zone_id
  name           = "weighted.${var.domain_name}"
  type           = "CNAME"
  ttl            = 60
  records        = [aws_lb.main[each.key].dns_name]
  set_identifier = "weighted-${each.key}"

  weighted_routing_policy { weight = each.value }
  health_check_id = aws_route53_health_check.endpoint[each.key].id
}

# Failover Routing
resource "aws_route53_record" "failover_primary" {
  zone_id        = aws_route53_zone.main.zone_id
  name           = "failover.${var.domain_name}"
  type           = "CNAME"
  ttl            = 60
  records        = [aws_lb.main["us-east-1"].dns_name]
  set_identifier = "primary"

  failover_routing_policy { type = "PRIMARY" }
  health_check_id = aws_route53_health_check.endpoint["us-east-1"].id
}

resource "aws_route53_record" "failover_secondary" {
  zone_id        = aws_route53_zone.main.zone_id
  name           = "failover.${var.domain_name}"
  type           = "CNAME"
  ttl            = 60
  records        = [aws_lb.main["eu-west-1"].dns_name]
  set_identifier = "secondary"

  failover_routing_policy { type = "SECONDARY" }
  health_check_id = aws_route53_health_check.endpoint["eu-west-1"].id
}

# ============================================================================
# SECTION 2: S3 CROSS-REGION REPLICATION
# ============================================================================

resource "aws_s3_bucket" "source" {
  bucket = "${var.bucket_prefix}-${var.regions[0]}"
  tags   = { Type = "source", Replication = "enabled" }
}

resource "aws_s3_bucket_versioning" "source" {
  bucket = aws_s3_bucket.source.id
  versioning_configuration { status = "Enabled" }
}

resource "aws_s3_bucket" "destination" {
  for_each = toset(slice(var.regions, 1, length(var.regions)))
  provider = aws.region
  bucket   = "${var.bucket_prefix}-${each.value}"
  tags     = { Type = "destination" }
}

resource "aws_s3_bucket_versioning" "destination" {
  for_each = aws_s3_bucket.destination
  provider = aws.region
  bucket   = each.value.id
  versioning_configuration { status = "Enabled" }
}

resource "aws_iam_role" "s3_replication" {
  name = "s3-replication-role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{ Effect = "Allow", Principal = { Service = "s3.amazonaws.com" }, Action = "sts:AssumeRole" }]
  })
}

resource "aws_iam_role_policy" "s3_replication" {
  role = aws_iam_role.s3_replication.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = ["s3:GetReplicationConfiguration", "s3:ListBucket"]
        Resource = aws_s3_bucket.source.arn
      },
      {
        Effect   = "Allow"
        Action   = ["s3:GetObjectVersionForReplication", "s3:GetObjectVersionAcl"]
        Resource = "${aws_s3_bucket.source.arn}/*"
      },
      {
        Effect   = "Allow"
        Action   = ["s3:ReplicateObject", "s3:ReplicateDelete"]
        Resource = [for b in aws_s3_bucket.destination : "${b.arn}/*"]
      }
    ]
  })
}

resource "aws_s3_bucket_replication_configuration" "source" {
  bucket = aws_s3_bucket.source.id
  role   = aws_iam_role.s3_replication.arn

  dynamic "rule" {
    for_each = slice(var.regions, 1, length(var.regions))
    content {
      id       = "replicate-to-${rule.value}"
      status   = "Enabled"
      priority = index(slice(var.regions, 1, length(var.regions)), rule.value) + 1
      filter {}
      destination {
        bucket        = aws_s3_bucket.destination[rule.value].arn
        storage_class = "STANDARD"
      }
      delete_marker_replication { status = "Enabled" }
    }
  }

  depends_on = [aws_s3_bucket_versioning.source, aws_s3_bucket_versioning.destination]
}

# ============================================================================
# SECTION 3: DYNAMODB GLOBAL TABLES
# ============================================================================

resource "aws_kms_key" "dynamodb" {
  for_each            = toset(var.regions)
  provider            = aws.region
  description         = "DynamoDB key for ${each.value}"
  enable_key_rotation = true
}

resource "aws_dynamodb_table" "global" {
  name             = var.global_table_name
  billing_mode     = "PAY_PER_REQUEST"
  hash_key         = "id"
  stream_enabled   = true
  stream_view_type = "NEW_AND_OLD_IMAGES"

  attribute { name = "id", type = "S" }
  attribute { name = "email", type = "S" }

  global_secondary_index {
    name            = "email-index"
    hash_key        = "email"
    projection_type = "ALL"
  }

  point_in_time_recovery { enabled = true }

  server_side_encryption {
    enabled     = true
    kms_key_arn = aws_kms_key.dynamodb[var.regions[0]].arn
  }

  dynamic "replica" {
    for_each = slice(var.regions, 1, length(var.regions))
    content {
      region_name            = replica.value
      kms_key_arn            = aws_kms_key.dynamodb[replica.value].arn
      point_in_time_recovery = true
    }
  }

  ttl { enabled = true, attribute_name = "ttl" }
  lifecycle { ignore_changes = [replica] }
  tags = { Type = "global-table" }
}

# ============================================================================
# SECTION 4: VPC AND NETWORKING
# ============================================================================

data "aws_availability_zones" "available" {
  for_each = toset(var.regions)
  provider = aws.region
  state    = "available"
}

resource "aws_vpc" "main" {
  for_each             = toset(var.regions)
  provider             = aws.region
  cidr_block           = "10.${index(var.regions, each.value)}.0.0/16"
  enable_dns_hostnames = true
  tags                 = { Name = "${var.app_name}-vpc-${each.value}" }
}

resource "aws_internet_gateway" "main" {
  for_each = aws_vpc.main
  provider = aws.region
  vpc_id   = each.value.id
}

resource "aws_subnet" "public" {
  for_each = {
    for idx in range(0, length(var.regions) * 2) :
    "${var.regions[floor(idx / 2)]}-${idx % 2}" => {
      region = var.regions[floor(idx / 2)]
      az_idx = idx % 2
      cidr   = "10.${floor(idx / 2)}.${idx % 2}.0/24"
    }
  }

  provider                = aws.region
  vpc_id                  = aws_vpc.main[each.value.region].id
  cidr_block              = each.value.cidr
  availability_zone       = data.aws_availability_zones.available[each.value.region].names[each.value.az_idx]
  map_public_ip_on_launch = true
}

resource "aws_route_table" "public" {
  for_each = aws_vpc.main
  provider = aws.region
  vpc_id   = each.value.id
  route { cidr_block = "0.0.0.0/0", gateway_id = aws_internet_gateway.main[each.key].id }
}

resource "aws_route_table_association" "public" {
  for_each       = aws_subnet.public
  provider       = aws.region
  subnet_id      = each.value.id
  route_table_id = aws_route_table.public[split("-", each.key)[0]].id
}

resource "aws_security_group" "alb" {
  for_each = aws_vpc.main
  provider = aws.region
  name     = "${var.app_name}-alb-sg"
  vpc_id   = each.value.id

  ingress { from_port = 80, to_port = 80, protocol = "tcp", cidr_blocks = ["0.0.0.0/0"] }
  ingress { from_port = 443, to_port = 443, protocol = "tcp", cidr_blocks = ["0.0.0.0/0"] }
  egress { from_port = 0, to_port = 0, protocol = "-1", cidr_blocks = ["0.0.0.0/0"] }
}

resource "aws_security_group" "instances" {
  for_each = aws_vpc.main
  provider = aws.region
  name     = "${var.app_name}-instances-sg"
  vpc_id   = each.value.id

  ingress { from_port = 3000, to_port = 3000, protocol = "tcp", security_groups = [aws_security_group.alb[each.key].id] }
  egress { from_port = 0, to_port = 0, protocol = "-1", cidr_blocks = ["0.0.0.0/0"] }
}

# ============================================================================
# SECTION 5: APPLICATION LOAD BALANCERS
# ============================================================================

resource "aws_lb" "main" {
  for_each           = toset(var.regions)
  provider           = aws.region
  name               = "${var.app_name}-alb"
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb[each.value].id]
  subnets            = [for s in aws_subnet.public : s.id if startswith(s.tags["Name"], "${var.app_name}-public-${each.value}")]
}

resource "aws_lb_target_group" "main" {
  for_each = toset(var.regions)
  provider = aws.region
  name     = "${var.app_name}-tg"
  port     = 3000
  protocol = "HTTP"
  vpc_id   = aws_vpc.main[each.value].id

  health_check {
    path                = "/health"
    interval            = 30
    timeout             = 5
    healthy_threshold   = 2
    unhealthy_threshold = 3
  }
}

resource "aws_lb_listener" "http" {
  for_each          = aws_lb.main
  provider          = aws.region
  load_balancer_arn = each.value.arn
  port              = 80
  protocol          = "HTTP"
  default_action { type = "forward", target_group_arn = aws_lb_target_group.main[each.key].arn }
}

# ============================================================================
# SECTION 6: AUTO SCALING GROUPS
# ============================================================================

data "aws_ami" "amazon_linux" {
  for_each    = toset(var.regions)
  provider    = aws.region
  most_recent = true
  owners      = ["amazon"]
  filter { name = "name", values = ["amzn2-ami-hvm-*-x86_64-gp2"] }
}

resource "aws_iam_role" "instance" {
  name               = "${var.app_name}-instance-role"
  assume_role_policy = jsonencode({ Version = "2012-10-17", Statement = [{ Effect = "Allow", Principal = { Service = "ec2.amazonaws.com" }, Action = "sts:AssumeRole" }] })
}

resource "aws_iam_role_policy_attachment" "ssm" {
  role       = aws_iam_role.instance.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_instance_profile" "main" {
  name = "${var.app_name}-profile"
  role = aws_iam_role.instance.name
}

resource "aws_launch_template" "main" {
  for_each      = toset(var.regions)
  provider      = aws.region
  name          = "${var.app_name}-lt"
  image_id      = data.aws_ami.amazon_linux[each.value].id
  instance_type = var.instance_type

  iam_instance_profile { name = aws_iam_instance_profile.main.name }
  vpc_security_group_ids = [aws_security_group.instances[each.value].id]

  user_data = base64encode(<<-EOF
    #!/bin/bash
    yum update -y
    curl -sL https://rpm.nodesource.com/setup_18.x | bash -
    yum install -y nodejs
  EOF
  )

  metadata_options { http_tokens = "required" }
}

resource "aws_autoscaling_group" "main" {
  for_each                  = toset(var.regions)
  provider                  = aws.region
  name                      = "${var.app_name}-asg"
  vpc_zone_identifier       = [for s in aws_subnet.public : s.id if startswith(s.tags["Name"], "${var.app_name}-public-${each.value}")]
  target_group_arns         = [aws_lb_target_group.main[each.value].arn]
  health_check_type         = "ELB"
  health_check_grace_period = 300
  min_size                  = var.min_size
  max_size                  = var.max_size
  desired_capacity          = 2

  launch_template { id = aws_launch_template.main[each.value].id, version = "$Latest" }
  tag { key = "Name", value = "${var.app_name}-${each.value}", propagate_at_launch = true }
}

resource "aws_autoscaling_policy" "cpu" {
  for_each               = aws_autoscaling_group.main
  provider               = aws.region
  name                   = "cpu-scaling"
  autoscaling_group_name = each.value.name
  policy_type            = "TargetTrackingScaling"

  target_tracking_configuration {
    predefined_metric_specification { predefined_metric_type = "ASGAverageCPUUtilization" }
    target_value = 50.0
  }
}

# ============================================================================
# OUTPUTS
# ============================================================================

output "hosted_zone_id" {
  value = aws_route53_zone.main.zone_id
}

output "alb_dns_names" {
  value = { for r, alb in aws_lb.main : r => alb.dns_name }
}

output "asg_names" {
  value = { for r, asg in aws_autoscaling_group.main : r => asg.name }
}

output "dynamodb_table" {
  value = aws_dynamodb_table.global.name
}

output "s3_buckets" {
  value = { source = aws_s3_bucket.source.id, destinations = { for r, b in aws_s3_bucket.destination : r => b.id } }
}
```

**Deploy:**

```bash
terraform init
terraform plan
terraform apply

# Get configuration for application
terraform output hosted_zone_id
terraform output alb_dns_names
terraform output dynamodb_table
```

---

## Application Code (JavaScript)

**Production applications use JavaScript ONLY for runtime operations - not infrastructure provisioning.**

### Health Check Monitoring

```javascript
const AWS = require('aws-sdk');
const route53 = new AWS.Route53();

// Get from Terraform output
const HOSTED_ZONE_ID = process.env.HOSTED_ZONE_ID;

async function monitorHealthChecks() {
    const healthChecks = await route53.listHealthChecks().promise();
    
    console.log('\n=== Health Check Status ===\n');
    
    for (const hc of healthChecks.HealthChecks) {
        const status = await route53.getHealthCheckStatus({
            HealthCheckId: hc.Id
        }).promise();
        
        const checkers = status.HealthCheckObservations;
        const healthyCount = checkers.filter(c => 
            c.StatusReport?.Status === 'Success'
        ).length;
        
        console.log(`${hc.Id}: ${healthyCount}/${checkers.length} healthy`);
    }
}

setInterval(monitorHealthChecks, 60000);
```

### Regional Application

```javascript
const express = require('express');
const { Pool } = require('pg');
const Redis = require('ioredis');

const app = express();
const REGION = process.env.AWS_REGION || 'us-east-1';

// Regional database
const dbPool = new Pool({
    host: process.env.DB_HOST,
    database: 'myapp',
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    max: 20
});

// Regional cache
const redis = new Redis({
    host: process.env.CACHE_HOST,
    port: 6379
});

app.get('/health', async (req, res) => {
    try {
        await dbPool.query('SELECT 1');
        await redis.ping();
        
        res.json({
            status: 'healthy',
            region: REGION,
            timestamp: new Date().toISOString()
        });
    } catch (error) {
        res.status(503).json({
            status: 'unhealthy',
            region: REGION,
            error: error.message
        });
    }
});

app.get('/users/:id', async (req, res) => {
    const userId = req.params.id;
    res.setHeader('X-Served-By', REGION);
    
    try {
        // Check cache
        const cached = await redis.get(`user:${userId}`);
        if (cached) {
            return res.json({ ...JSON.parse(cached), source: 'cache', region: REGION });
        }
        
        // Query database
        const result = await dbPool.query('SELECT * FROM users WHERE id = $1', [userId]);
        
        if (result.rows.length === 0) {
            return res.status(404).json({ error: 'User not found' });
        }
        
        const user = result.rows[0];
        await redis.setex(`user:${userId}`, 300, JSON.stringify(user));
        
        res.json({ ...user, source: 'database', region: REGION });
    } catch (error) {
        res.status(500).json({ error: 'Internal server error' });
    }
});

app.listen(3000, () => {
    console.log(`Server running in ${REGION} on port 3000`);
});
```

### Multi-Region Data Synchronization

```javascript
class MultiRegionDataSync {
    constructor(regions) {
        this.regions = regions;
        this.pools = {};
        
        // Create pool for each region
        for (const region of regions) {
            this.pools[region] = new Pool({
                host: process.env[`DB_HOST_${region.toUpperCase().replace(/-/g, '_')}`],
                database: 'myapp',
                user: process.env.DB_USER,
                password: process.env.DB_PASSWORD
            });
        }
    }
    
    // Write to primary region
    async write(data) {
        const primaryRegion = this.regions[0];
        
        const result = await this.pools[primaryRegion].query(
            'INSERT INTO users (name, email) VALUES ($1, $2) RETURNING *',
            [data.name, data.email]
        );
        
        const user = result.rows[0];
        
        // Async replication to secondary regions
        this.replicateToSecondary(user).catch(console.error);
        
        return user;
    }
    
    async replicateToSecondary(data) {
        const secondaryRegions = this.regions.slice(1);
        
        await Promise.all(secondaryRegions.map(region =>
            this.pools[region].query(
                'INSERT INTO users (id, name, email) VALUES ($1, $2, $3) ON CONFLICT (id) DO UPDATE SET name = $2, email = $3',
                [data.id, data.name, data.email]
            ).catch(error => console.error(`Failed to replicate to ${region}:`, error))
        ));
    }
    
    // Read from nearest region
    async read(userId, preferredRegion) {
        const region = preferredRegion || this.regions[0];
        
        const result = await this.pools[region].query(
            'SELECT * FROM users WHERE id = $1',
            [userId]
        );
        
        if (result.rows.length > 0) {
            return result.rows[0];
        }
        
        // Try other regions
        for (const otherRegion of this.regions) {
            if (otherRegion === region) continue;
            
            const otherResult = await this.pools[otherRegion].query(
                'SELECT * FROM users WHERE id = $1',
                [userId]
            );
            
            if (otherResult.rows.length > 0) {
                return otherResult.rows[0];
            }
        }
        
        return null;
    }
}

// Usage
const dataSync = new MultiRegionDataSync(['us-east-1', 'eu-west-1', 'ap-southeast-1']);

app.post('/users', async (req, res) => {
    try {
        const user = await dataSync.write(req.body);
        res.status(201).json(user);
    } catch (error) {
        res.status(500).json({ error: 'Failed to create user' });
    }
});
```

---

## Summary

### Infrastructure (Terraform) 
✓ Route 53 hosted zones, health checks, 5 routing policies  
✓ S3 cross-region replication with versioning  
✓ DynamoDB Global Tables with replication  
✓ VPC, subnets, security groups (per region)  
✓ Application Load Balancers  
✓ Auto Scaling Groups with CPU policies  
✓ CloudWatch alarms and monitoring

### Application (JavaScript)
✓ Health check status monitoring  
✓ DNS failover testing  
✓ Regional web server (Express.js)  
✓ Database connection pooling  
✓ Redis caching with regional failover  
✓ Multi-region data synchronization  
✓ Application-level replication logic

**Industry Standard**: Terraform manages infrastructure provisioning. JavaScript handles application logic, monitoring, and runtime operations.

---

**Next:** Chapter 10 Part 3 - Zero-Downtime Deployments
