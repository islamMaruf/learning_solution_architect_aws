# Chapter 7: Security
## Part 4: Network Security

### Introduction to Network Security

```
┌────────────────────────────────────────────────────────────────┐
│              NETWORK SECURITY                                   │
└────────────────────────────────────────────────────────────────┘

Network Security = Protect network infrastructure and traffic

REAL-WORLD ANALOGY:

Office Building Security:
├─ Perimeter fence (Firewall)
├─ Security checkpoint at entrance (WAF)
├─ Visitor badges (Network ACLs)
├─ Floor access control (Security Groups)
├─ Security cameras (Monitoring)
└─ Guard against unauthorized entry (DDoS protection)

NETWORK SECURITY LAYERS:

1. PERIMETER SECURITY
   ├─ Firewall
   ├─ WAF (Web Application Firewall)
   └─ DDoS protection

2. NETWORK SEGMENTATION
   ├─ VPC (Virtual Private Cloud)
   ├─ Subnets (public/private)
   └─ Network isolation

3. ACCESS CONTROL
   ├─ Security Groups
   ├─ Network ACLs
   └─ VPN/Direct Connect

4. TRAFFIC INSPECTION
   ├─ IDS/IPS (Intrusion Detection/Prevention)
   ├─ Network monitoring
   └─ Traffic analysis

5. DATA PROTECTION
   ├─ Encryption in transit
   ├─ VPN tunnels
   └─ Private endpoints

DEFENSE IN DEPTH:

Layer 1: Firewall (block bad traffic)
Layer 2: WAF (block application attacks)
Layer 3: Security Groups (allow only needed ports)
Layer 4: Network ACLs (subnet-level filtering)
Layer 5: Application security (authentication, authorization)
Layer 6: Encryption (protect data in transit)
Layer 7: Monitoring (detect anomalies)

If one layer fails, others still protect
```

### AWS VPC (Virtual Private Cloud)

```
┌────────────────────────────────────────────────────────────────┐
│              AWS VPC                                            │
└────────────────────────────────────────────────────────────────┘

VPC = Your own isolated network in AWS

REAL-WORLD ANALOGY:

Private Campus:
├─ Own network (VPC)
├─ Buildings (Subnets)
├─ Public parking (Public subnet)
├─ Private offices (Private subnet)
├─ Security gates (Internet Gateway, NAT Gateway)
└─ Internal roads (Route Tables)

VPC COMPONENTS:

1. CIDR BLOCK
   IP address range for VPC
   Example: 10.0.0.0/16 (65,536 IPs)

2. SUBNETS
   Subdivisions of VPC
   ├─ Public subnet (internet access)
   └─ Private subnet (no direct internet)

3. ROUTE TABLES
   Control traffic routing
   Where should traffic go?

4. INTERNET GATEWAY
   Connect VPC to internet
   For public subnets

5. NAT GATEWAY
   Allow private subnets to access internet
   One-way traffic (outbound only)

6. VPC ENDPOINTS
   Connect to AWS services privately
   No internet required

VPC ARCHITECTURE:

```
┌─────────────────────────────────────────────────────────────────┐
│                       AWS CLOUD                                  │
│                                                                  │
│  ┌────────────────── VPC (10.0.0.0/16) ──────────────────┐     │
│  │                                                         │     │
│  │  ┌──────── Public Subnet (10.0.1.0/24) ──────┐        │     │
│  │  │                                             │        │     │
│  │  │  ┌─────────────┐      ┌─────────────┐    │        │     │
│  │  │  │   Web       │      │     NAT     │    │        │     │
│  │  │  │  Servers    │      │   Gateway   │    │        │     │
│  │  │  └─────────────┘      └─────────────┘    │        │     │
│  │  │         ↑                     ↑            │        │     │
│  │  └─────────┼─────────────────────┼───────────┘        │     │
│  │            │                     │                     │     │
│  │     ┌──────┴─────────────────────┴──────┐            │     │
│  │     │    Internet Gateway (IGW)         │            │     │
│  │     └───────────────┬───────────────────┘            │     │
│  │                     │                                 │     │
│  │  ┌──────── Private Subnet (10.0.2.0/24) ─────┐      │     │
│  │  │                                             │      │     │
│  │  │  ┌─────────────┐      ┌─────────────┐    │      │     │
│  │  │  │   App       │      │  Database   │    │      │     │
│  │  │  │  Servers    │      │   Servers   │    │      │     │
│  │  │  └─────────────┘      └─────────────┘    │      │     │
│  │  │                                             │      │     │
│  │  └─────────────────────────────────────────────┘      │     │
│  │                                                         │     │
│  └─────────────────────────────────────────────────────────┘     │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
                              ↑
                          Internet
```

CREATING VPC WITH TERRAFORM:

```hcl
# terraform/vpc.tf

# Variables
variable "vpc_cidr" {
  description = "CIDR block for VPC"
  type        = string
  default     = "10.0.0.0/16"
}

variable "vpc_name" {
  description = "Name of the VPC"
  type        = string
  default     = "my-vpc"
}

variable "availability_zones" {
  description = "Availability zones for subnets"
  type        = list(string)
  default     = ["us-east-1a", "us-east-1b"]
}

# VPC
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true
  
  tags = {
    Name = var.vpc_name
  }
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  
  tags = {
    Name = "${var.vpc_name}-igw"
  }
}

# Public Subnets
resource "aws_subnet" "public" {
  count                   = length(var.availability_zones)
  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet(var.vpc_cidr, 8, count.index)
  availability_zone       = var.availability_zones[count.index]
  map_public_ip_on_launch = true
  
  tags = {
    Name = "${var.vpc_name}-public-subnet-${count.index + 1}"
    Type = "Public"
  }
}

# Private Subnets
resource "aws_subnet" "private" {
  count             = length(var.availability_zones)
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(var.vpc_cidr, 8, count.index + 10)
  availability_zone = var.availability_zones[count.index]
  
  tags = {
    Name = "${var.vpc_name}-private-subnet-${count.index + 1}"
    Type = "Private"
  }
}

# Elastic IPs for NAT Gateways
resource "aws_eip" "nat" {
  count  = length(var.availability_zones)
  domain = "vpc"
  
  tags = {
    Name = "${var.vpc_name}-nat-eip-${count.index + 1}"
  }
  
  depends_on = [aws_internet_gateway.main]
}

# NAT Gateways
resource "aws_nat_gateway" "main" {
  count         = length(var.availability_zones)
  allocation_id = aws_eip.nat[count.index].id
  subnet_id     = aws_subnet.public[count.index].id
  
  tags = {
    Name = "${var.vpc_name}-nat-${count.index + 1}"
  }
  
  depends_on = [aws_internet_gateway.main]
}

# Public Route Table
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }
  
  tags = {
    Name = "${var.vpc_name}-public-rt"
    Type = "Public"
  }
}

# Public Route Table Association
resource "aws_route_table_association" "public" {
  count          = length(var.availability_zones)
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

# Private Route Tables
resource "aws_route_table" "private" {
  count  = length(var.availability_zones)
  vpc_id = aws_vpc.main.id
  
  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.main[count.index].id
  }
  
  tags = {
    Name = "${var.vpc_name}-private-rt-${count.index + 1}"
    Type = "Private"
  }
}

# Private Route Table Association
resource "aws_route_table_association" "private" {
  count          = length(var.availability_zones)
  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private[count.index].id
}

# VPC Endpoints

# S3 Gateway Endpoint
resource "aws_vpc_endpoint" "s3" {
  vpc_id            = aws_vpc.main.id
  service_name      = "com.amazonaws.us-east-1.s3"
  vpc_endpoint_type = "Gateway"
  route_table_ids   = concat([aws_route_table.public.id], aws_route_table.private[*].id)
  
  tags = {
    Name = "${var.vpc_name}-s3-endpoint"
  }
}

# DynamoDB Gateway Endpoint
resource "aws_vpc_endpoint" "dynamodb" {
  vpc_id            = aws_vpc.main.id
  service_name      = "com.amazonaws.us-east-1.dynamodb"
  vpc_endpoint_type = "Gateway"
  route_table_ids   = concat([aws_route_table.public.id], aws_route_table.private[*].id)
  
  tags = {
    Name = "${var.vpc_name}-dynamodb-endpoint"
  }
}

# Secrets Manager Interface Endpoint
resource "aws_vpc_endpoint" "secretsmanager" {
  vpc_id              = aws_vpc.main.id
  service_name        = "com.amazonaws.us-east-1.secretsmanager"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = aws_subnet.private[*].id
  security_group_ids  = [aws_security_group.vpc_endpoints.id]
  private_dns_enabled = true
  
  tags = {
    Name = "${var.vpc_name}-secretsmanager-endpoint"
  }
}

# Security group for VPC endpoints
resource "aws_security_group" "vpc_endpoints" {
  name        = "${var.vpc_name}-vpc-endpoints-sg"
  description = "Security group for VPC endpoints"
  vpc_id      = aws_vpc.main.id
  
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = [var.vpc_cidr]
    description = "HTTPS from VPC"
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  tags = {
    Name = "${var.vpc_name}-vpc-endpoints-sg"
  }
}

# VPC Peering (example for cross-VPC communication)
resource "aws_vpc_peering_connection" "peer" {
  count       = var.enable_vpc_peering ? 1 : 0
  vpc_id      = aws_vpc.main.id
  peer_vpc_id = var.peer_vpc_id
  peer_region = var.peer_region
  auto_accept = false
  
  tags = {
    Name = "${var.vpc_name}-peering"
  }
}

# Accept VPC peering (in peer account/region)
resource "aws_vpc_peering_connection_accepter" "peer" {
  count                     = var.enable_vpc_peering && var.accept_peering ? 1 : 0
  vpc_peering_connection_id = aws_vpc_peering_connection.peer[0].id
  auto_accept               = true
  
  tags = {
    Name = "${var.vpc_name}-peering-accepter"
  }
}

# Route for VPC peering (in requester VPC)
resource "aws_route" "peering_route" {
  count                     = var.enable_vpc_peering ? length(aws_route_table.private) : 0
  route_table_id            = aws_route_table.private[count.index].id
  destination_cidr_block    = var.peer_vpc_cidr
  vpc_peering_connection_id = aws_vpc_peering_connection.peer[0].id
}

# Variables for peering
variable "enable_vpc_peering" {
  description = "Enable VPC peering"
  type        = bool
  default     = false
}

variable "accept_peering" {
  description = "Accept VPC peering connection"
  type        = bool
  default     = false
}

variable "peer_vpc_id" {
  description = "Peer VPC ID for peering"
  type        = string
  default     = ""
}

variable "peer_vpc_cidr" {
  description = "Peer VPC CIDR block"
  type        = string
  default     = ""
}

variable "peer_region" {
  description = "Peer VPC region"
  type        = string
  default     = "us-east-1"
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

output "internet_gateway_id" {
  description = "Internet Gateway ID"
  value       = aws_internet_gateway.main.id
}

output "nat_gateway_ids" {
  description = "NAT Gateway IDs"
  value       = aws_nat_gateway.main[*].id
}
```

VPC BEST PRACTICES:

✓ Use multiple Availability Zones for high availability
✓ Separate public and private subnets
✓ Use NAT Gateway for private subnet internet access
✓ Enable VPC Flow Logs for monitoring
✓ Use VPC endpoints to avoid internet traffic
✓ Plan CIDR blocks carefully (avoid overlaps)
✓ Use route tables to control traffic flow
✓ Implement proper tagging for resources
✓ Use VPC peering for cross-VPC communication
✓ Regular review of VPC architecture
```

### Security Groups and Network ACLs

```
┌────────────────────────────────────────────────────────────────┐
│         SECURITY GROUPS & NETWORK ACLs                          │
└────────────────────────────────────────────────────────────────┘

Two layers of network access control in AWS:

1. SECURITY GROUPS (Instance level)
   Stateful firewall

2. NETWORK ACLs (Subnet level)
   Stateless firewall

REAL-WORLD ANALOGY:

Building Security:
├─ Network ACL = Gate guard (checks everyone)
└─ Security Group = Office door (specific access)

SECURITY GROUPS:

Characteristics:
├─ Stateful (return traffic automatically allowed)
├─ Applied to instances (ENI)
├─ Only ALLOW rules (no DENY)
├─ Evaluate all rules
└─ Default: Deny all inbound, allow all outbound

NETWORK ACLs:

Characteristics:
├─ Stateless (must allow both directions)
├─ Applied to subnets
├─ Both ALLOW and DENY rules
├─ Rules evaluated in order (lowest number first)
└─ Default: Allow all inbound and outbound

COMPARISON:

┌─────────────────┬──────────────────┬──────────────────┐
│    Feature      │ Security Group   │  Network ACL     │
├─────────────────┼──────────────────┼──────────────────┤
│ Level           │ Instance         │ Subnet           │
│ State           │ Stateful         │ Stateless        │
│ Rules           │ ALLOW only       │ ALLOW and DENY   │
│ Evaluation      │ All rules        │ Order matters    │
│ Default         │ Deny inbound     │ Allow all        │
│ Return traffic  │ Auto allowed     │ Must allow       │
└─────────────────┴──────────────────┴──────────────────┘

SECURITY GROUP EXAMPLE:

Web Server Security Group:
Inbound Rules:
├─ Port 80 (HTTP) from 0.0.0.0/0
├─ Port 443 (HTTPS) from 0.0.0.0/0
└─ Port 22 (SSH) from 203.0.113.0/24 (admin IP)

Outbound Rules:
└─ All traffic to 0.0.0.0/0 (default)

CREATING SECURITY GROUPS WITH TERRAFORM:

```hcl
# terraform/security-groups.tf

# ALB Security Group
resource "aws_security_group" "alb" {
  name        = "alb-sg"
  description = "Security group for Application Load Balancer"
  vpc_id      = aws_vpc.main.id
  
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    description = "HTTP from internet"
  }
  
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    description = "HTTPS from internet"
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  tags = {
    Name = "alb-sg"
  }
}

# Web Server Security Group
resource "aws_security_group" "web" {
  name        = "web-sg"
  description = "Security group for web servers"
  vpc_id      = aws_vpc.main.id
  
  ingress {
    from_port       = 80
    to_port         = 80
    protocol        = "tcp"
    security_groups = [aws_security_group.alb.id]
    description     = "HTTP from ALB"
  }
  
  ingress {
    from_port       = 443
    to_port         = 443
    protocol        = "tcp"
    security_groups = [aws_security_group.alb.id]
    description     = "HTTPS from ALB"
  }
  
  ingress {
    from_port       = 22
    to_port         = 22
    protocol        = "tcp"
    security_groups = [aws_security_group.bastion.id]
    description     = "SSH from bastion"
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  tags = {
    Name = "web-sg"
  }
}

# Bastion Host Security Group
resource "aws_security_group" "bastion" {
  name        = "bastion-sg"
  description = "Security group for bastion host"
  vpc_id      = aws_vpc.main.id
  
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["203.0.113.0/24"]
    description = "SSH from office"
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  tags = {
    Name = "bastion-sg"
  }
}

# Database Security Group
resource "aws_security_group" "database" {
  name        = "db-sg"
  description = "Security group for database"
  vpc_id      = aws_vpc.main.id
  
  ingress {
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [aws_security_group.web.id]
    description     = "PostgreSQL from web servers"
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  tags = {
    Name = "db-sg"
  }
}

# Outputs
output "alb_security_group_id" {
  description = "ALB security group ID"
  value       = aws_security_group.alb.id
}

output "web_security_group_id" {
  description = "Web security group ID"
  value       = aws_security_group.web.id
}

output "bastion_security_group_id" {
  description = "Bastion security group ID"
  value       = aws_security_group.bastion.id
}

output "database_security_group_id" {
  description = "Database security group ID"
  value       = aws_security_group.database.id
}
```

NETWORK ACL WITH TERRAFORM:

```hcl
# terraform/network-acls.tf

# Custom Network ACL
resource "aws_network_acl" "custom" {
  vpc_id     = aws_vpc.main.id
  subnet_ids = aws_subnet.public[*].id
  
  # Inbound rules
  ingress {
    rule_no    = 100
    protocol   = "tcp"
    from_port  = 80
    to_port    = 80
    cidr_block = "0.0.0.0/0"
    action     = "allow"
  }
  
  ingress {
    rule_no    = 110
    protocol   = "tcp"
    from_port  = 443
    to_port    = 443
    cidr_block = "0.0.0.0/0"
    action     = "allow"
  }
  
  ingress {
    rule_no    = 120
    protocol   = "tcp"
    from_port  = 22
    to_port    = 22
    cidr_block = "203.0.113.0/24"
    action     = "allow"
  }
  
  ingress {
    rule_no    = 130
    protocol   = "tcp"
    from_port  = 1024
    to_port    = 65535
    cidr_block = "0.0.0.0/0"
    action     = "allow"
  }
  
  ingress {
    rule_no    = 32767
    protocol   = "-1"
    from_port  = 0
    to_port    = 0
    cidr_block = "0.0.0.0/0"
    action     = "deny"
  }
  
  # Outbound rules
  egress {
    rule_no    = 100
    protocol   = "tcp"
    from_port  = 80
    to_port    = 80
    cidr_block = "0.0.0.0/0"
    action     = "allow"
  }
  
  egress {
    rule_no    = 110
    protocol   = "tcp"
    from_port  = 443
    to_port    = 443
    cidr_block = "0.0.0.0/0"
    action     = "allow"
  }
  
  egress {
    rule_no    = 120
    protocol   = "tcp"
    from_port  = 1024
    to_port    = 65535
    cidr_block = "0.0.0.0/0"
    action     = "allow"
  }
  
  egress {
    rule_no    = 32767
    protocol   = "-1"
    from_port  = 0
    to_port    = 0
    cidr_block = "0.0.0.0/0"
    action     = "deny"
  }
  
  tags = {
    Name = "${var.vpc_name}-custom-nacl"
  }
}
```

SECURITY GROUP BEST PRACTICES:

✓ Least privilege (minimum required access)
✓ Use security group references instead of IPs
✓ Separate security groups by tier (web, app, db)
✓ No SSH/RDP from 0.0.0.0/0 (use bastion)
✓ Regular security group audits
✓ Document all rules
✓ Use descriptive names and tags
✓ Remove unused security groups
✓ Use security group rules, not CIDR blocks where possible
✓ Log security group changes (CloudTrail)

NETWORK ACL BEST PRACTICES:

✓ Use as additional layer (not replacement for SG)
✓ Keep rules simple and documented
✓ Remember ephemeral port ranges (1024-65535)
✓ Lower rule numbers = higher priority
✓ Test thoroughly (stateless can be tricky)
✓ Use DENY rules sparingly
✓ Monitor for denied traffic
✓ Regular review of ACL rules
✓ Use default ACL for most subnets
✓ Custom ACL only when needed
```

### AWS WAF (Web Application Firewall)

```
┌────────────────────────────────────────────────────────────────┐
│              AWS WAF                                            │
└────────────────────────────────────────────────────────────────┘

WAF = Protects web applications from common attacks

REAL-WORLD ANALOGY:

Bouncer at Club:
├─ Checks ID (authentication)
├─ Dress code (valid requests)
├─ Known troublemakers (block bad IPs)
├─ Behavior monitoring (rate limiting)
└─ Kicks out misbehaving guests (block attacks)

WAF PROTECTS AGAINST:

1. SQL INJECTION
   Attempts to inject SQL code
   Example: ' OR '1'='1

2. CROSS-SITE SCRIPTING (XSS)
   Inject malicious scripts
   Example: <script>alert('hack')</script>

3. DDoS ATTACKS
   Overwhelming with traffic
   Rate limiting helps

4. BOT TRAFFIC
   Automated bad bots
   Challenge with CAPTCHA

5. GEO-BLOCKING
   Block specific countries

6. IP REPUTATION
   Block known bad IPs

WAF CONCEPTS:

Web ACL (Access Control List):
├─ Contains rules
├─ Applied to resources (ALB, CloudFront, API Gateway)
└─ Default action (allow or block)

Rules:
├─ Conditions to match
├─ Action (allow, block, count)
└─ Priority order

Rule Groups:
├─ AWS Managed Rules
├─ Third-party rules
└─ Custom rules

IMPLEMENTING AWS WAF WITH TERRAFORM:

```hcl
# terraform/waf.tf

# IP Set for blocking specific IPs
resource "aws_wafv2_ip_set" "blocked_ips" {
  name               = "blocked-ips"
  description        = "Blocked IP addresses"
  scope              = "REGIONAL"
  ip_address_version = "IPV4"
  
  addresses = [
    "192.0.2.44/32",
    "198.51.100.0/24"
  ]
  
  tags = {
    Name = "blocked-ips"
  }
}

# Web ACL
resource "aws_wafv2_web_acl" "main" {
  name        = "my-web-acl"
  description = "Web ACL for application protection"
  scope       = "REGIONAL"
  
  default_action {
    allow {}
  }
  
  # AWS Managed Rules - Common Rule Set
  rule {
    name     = "AWS-AWSManagedRulesCommonRuleSet"
    priority = 1
    
    override_action {
      none {}
    }
    
    statement {
      managed_rule_group_statement {
        vendor_name = "AWS"
        name        = "AWSManagedRulesCommonRuleSet"
      }
    }
    
    visibility_config {
      sampled_requests_enabled   = true
      cloudwatch_metrics_enabled = true
      metric_name                = "CommonRuleSet"
    }
  }
  
  # AWS Managed Rules - Known Bad Inputs
  rule {
    name     = "AWS-AWSManagedRulesKnownBadInputsRuleSet"
    priority = 2
    
    override_action {
      none {}
    }
    
    statement {
      managed_rule_group_statement {
        vendor_name = "AWS"
        name        = "AWSManagedRulesKnownBadInputsRuleSet"
      }
    }
    
    visibility_config {
      sampled_requests_enabled   = true
      cloudwatch_metrics_enabled = true
      metric_name                = "KnownBadInputs"
    }
  }
  
  # Rate Limiting Rule
  rule {
    name     = "RateLimitRule"
    priority = 3
    
    action {
      block {}
    }
    
    statement {
      rate_based_statement {
        limit              = 2000
        aggregate_key_type = "IP"
      }
    }
    
    visibility_config {
      sampled_requests_enabled   = true
      cloudwatch_metrics_enabled = true
      metric_name                = "RateLimitRule"
    }
  }
  
  # Block Bad IPs Rule
  rule {
    name     = "BlockBadIPs"
    priority = 4
    
    action {
      block {}
    }
    
    statement {
      ip_set_reference_statement {
        arn = aws_wafv2_ip_set.blocked_ips.arn
      }
    }
    
    visibility_config {
      sampled_requests_enabled   = true
      cloudwatch_metrics_enabled = true
      metric_name                = "BlockBadIPs"
    }
  }
  
  # Geo-blocking Rule
  rule {
    name     = "GeoBlock"
    priority = 5
    
    action {
      block {}
    }
    
    statement {
      geo_match_statement {
        country_codes = ["CN", "RU"]
      }
    }
    
    visibility_config {
      sampled_requests_enabled   = true
      cloudwatch_metrics_enabled = true
      metric_name                = "GeoBlock"
    }
  }
  
  # SQL Injection Rule
  rule {
    name     = "BlockSQLi"
    priority = 6
    
    action {
      block {}
    }
    
    statement {
      sqli_match_statement {
        field_to_match {
          all_query_arguments {}
        }
        
        text_transformation {
          priority = 0
          type     = "URL_DECODE"
        }
        
        text_transformation {
          priority = 1
          type     = "HTML_ENTITY_DECODE"
        }
      }
    }
    
    visibility_config {
      sampled_requests_enabled   = true
      cloudwatch_metrics_enabled = true
      metric_name                = "SQLi"
    }
  }
  
  # XSS Rule
  rule {
    name     = "BlockXSS"
    priority = 7
    
    action {
      block {}
    }
    
    statement {
      xss_match_statement {
        field_to_match {
          body {}
        }
        
        text_transformation {
          priority = 0
          type     = "URL_DECODE"
        }
        
        text_transformation {
          priority = 1
          type     = "HTML_ENTITY_DECODE"
        }
      }
    }
    
    visibility_config {
      sampled_requests_enabled   = true
      cloudwatch_metrics_enabled = true
      metric_name                = "XSS"
    }
  }
  
  visibility_config {
    sampled_requests_enabled   = true
    cloudwatch_metrics_enabled = true
    metric_name                = "WebACL"
  }
  
  tags = {
    Name        = "my-web-acl"
    Environment = "production"
  }
}

# Associate Web ACL with ALB
resource "aws_wafv2_web_acl_association" "alb" {
  resource_arn = aws_lb.main.arn
  web_acl_arn  = aws_wafv2_web_acl.main.arn
}

# CloudWatch Log Group for WAF
resource "aws_cloudwatch_log_group" "waf" {
  name              = "aws-waf-logs-my-web-acl"
  retention_in_days = 30
  
  tags = {
    Name = "waf-logs"
  }
}

# WAF Logging Configuration
resource "aws_wafv2_web_acl_logging_configuration" "main" {
  resource_arn            = aws_wafv2_web_acl.main.arn
  log_destination_configs = [aws_cloudwatch_log_group.waf.arn]
  
  redacted_fields {
    single_header {
      name = "authorization"
    }
  }
}

# Outputs
output "web_acl_arn" {
  description = "Web ACL ARN"
  value       = aws_wafv2_web_acl.main.arn
}

output "web_acl_id" {
  description = "Web ACL ID"
  value       = aws_wafv2_web_acl.main.id
}

output "ip_set_arn" {
  description = "IP Set ARN"
  value       = aws_wafv2_ip_set.blocked_ips.arn
}
```

Application code for monitoring WAF:

```javascript
const AWS = require('aws-sdk');
const cloudwatch = new AWS.CloudWatch({ region: 'us-east-1' });

// Get Web ACL metrics
async function getWAFMetrics(webACLId, metricName) {
    const params = {
        MetricName: metricName,
        Namespace: 'AWS/WAFV2',
        Dimensions: [
            {
                Name: 'WebACL',
                Value: webACLId
            },
            {
                Name: 'Rule',
                Value: 'ALL'
            }
        ],
        StartTime: new Date(Date.now() - 3600000), // Last hour
        EndTime: new Date(),
        Period: 300, // 5 minutes
        Statistics: ['Sum']
    };
    
    const result = await cloudwatch.getMetricStatistics(params).promise();
    console.log('WAF Metrics:', result.Datapoints);
    return result.Datapoints;
}

// Usage
(async () => {
    await getWAFMetrics('my-web-acl', 'BlockedRequests');
})();
```

WAF MANAGED RULES:

AWS provides managed rule groups:

1. Core Rule Set
   ├─ SQL injection
   ├─ XSS
   ├─ Local File Inclusion (LFI)
   └─ Remote File Inclusion (RFI)

2. Known Bad Inputs
   ├─ Known malicious patterns
   └─ Exploit attempts

3. IP Reputation List
   ├─ Known malicious IPs
   └─ Bot networks

4. Anonymous IP List
   ├─ Tor exit nodes
   ├─ Anonymous proxies
   └─ VPNs

5. Linux/Windows/PHP/WordPress
   ├─ Platform-specific protections
   └─ CMS-specific rules

WAF BEST PRACTICES:

✓ Start with AWS Managed Rules
✓ Use rate limiting
✓ Monitor blocked requests (CloudWatch)
✓ Test rules in Count mode first
✓ Use geo-blocking for irrelevant countries
✓ Create IP block list for repeat offenders
✓ Regular review of WAF logs
✓ Use CAPTCHA for suspicious traffic
✓ Combine with AWS Shield for DDoS
✓ Custom rules for application-specific threats
```

### DDoS Protection with AWS Shield

```
┌────────────────────────────────────────────────────────────────┐
│              AWS SHIELD                                         │
└────────────────────────────────────────────────────────────────┘

AWS Shield = DDoS protection service

DDoS = Distributed Denial of Service
Overwhelm with traffic to make unavailable

REAL-WORLD ANALOGY:

Restaurant Attack:
├─ Normal: Customers come, order, eat
├─ DDoS: 1000 fake customers block entrance
├─ Legitimate customers can't enter
└─ Restaurant can't serve anyone

AWS SHIELD TIERS:

1. SHIELD STANDARD (Free)
   ├─ Automatic protection
   ├─ Network layer (Layer 3/4)
   ├─ Enabled for all AWS customers
   └─ Protects ALB, CloudFront, Route 53

2. SHIELD ADVANCED ($3,000/month)
   ├─ Enhanced protection
   ├─ Application layer (Layer 7)
   ├─ 24/7 DDoS Response Team (DRT)
   ├─ Cost protection (waive scaling costs during attack)
   └─ Advanced metrics and reports

COMMON DDoS ATTACKS:

1. VOLUMETRIC ATTACKS
   Overwhelm bandwidth
   ├─ UDP floods
   ├─ ICMP floods
   └─ DNS amplification

2. PROTOCOL ATTACKS
   Exhaust server resources
   ├─ SYN flood
   ├─ Ping of death
   └─ Smurf attack

3. APPLICATION LAYER ATTACKS
   Target web application
   ├─ HTTP flood
   ├─ Slowloris
   └─ DNS query flood

IMPLEMENTING DDOS PROTECTION WITH TERRAFORM:

```hcl
# terraform/shield.tf

# Shield Advanced Protection (requires Shield Advanced subscription)
resource "aws_shield_protection" "alb" {
  name         = "alb-shield-protection"
  resource_arn = aws_lb.main.arn
  
  tags = {
    Name = "alb-shield-protection"
  }
}

resource "aws_shield_protection" "eip" {
  count        = length(aws_eip.nat)
  name         = "nat-eip-shield-protection-${count.index}"
  resource_arn = aws_eip.nat[count.index].id
  
  tags = {
    Name = "nat-eip-shield-${count.index}"
  }
}

# DRT (DDoS Response Team) IAM Role
resource "aws_iam_role" "drt" {
  name = "shield-drt-role"
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "drt.shield.amazonaws.com"
      }
    }]
  })
  
  tags = {
    Name = "shield-drt-role"
  }
}

resource "aws_iam_role_policy_attachment" "drt_waf" {
  role       = aws_iam_role.drt.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSShieldDRTAccessPolicy"
}

# Shield DRT Access
resource "aws_shield_drt_access_role_arn_association" "main" {
  role_arn = aws_iam_role.drt.arn
}

resource "aws_shield_drt_access_log_bucket_association" "main" {
  log_bucket = aws_s3_bucket.waf_logs.id
  role_arn   = aws_iam_role.drt.arn
}

# S3 bucket for WAF logs (for DRT access)
resource "aws_s3_bucket" "waf_logs" {
  bucket = "waf-logs-${data.aws_caller_identity.current.account_id}"
  
  tags = {
    Name = "waf-logs"
  }
}

# CloudFront Distribution for DDoS resilience
resource "aws_cloudfront_distribution" "main" {
  enabled             = true
  comment             = "DDoS resilient distribution"
  price_class         = "PriceClass_100"
  web_acl_id          = aws_wafv2_web_acl.cloudfront.arn
  
  origin {
    domain_name = aws_lb.main.dns_name
    origin_id   = "alb-origin"
    
    custom_origin_config {
      http_port              = 80
      https_port             = 443
      origin_protocol_policy = "https-only"
      origin_ssl_protocols   = ["TLSv1.2"]
    }
  }
  
  default_cache_behavior {
    target_origin_id       = "alb-origin"
    viewer_protocol_policy = "redirect-to-https"
    allowed_methods        = ["GET", "HEAD", "OPTIONS", "PUT", "POST", "PATCH", "DELETE"]
    cached_methods         = ["GET", "HEAD"]
    compress               = true
    
    forwarded_values {
      query_string = true
      headers      = ["Host"]
      
      cookies {
        forward = "all"
      }
    }
    
    min_ttl     = 0
    default_ttl = 86400
    max_ttl     = 31536000
  }
  
  viewer_certificate {
    cloudfront_default_certificate = true
  }
  
  restrictions {
    geo_restriction {
      restriction_type = "none"
    }
  }
  
  tags = {
    Name = "ddos-resilient-distribution"
  }
}

# Auto Scaling Policy for DDoS
resource "aws_autoscaling_policy" "cpu_scaling" {
  name                   = "ddos-cpu-scaling"
  autoscaling_group_name = aws_autoscaling_group.web.name
  policy_type            = "TargetTrackingScaling"
  
  target_tracking_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ASGAverageCPUUtilization"
    }
    target_value = 50.0
  }
}

resource "aws_autoscaling_policy" "request_count_scaling" {
  name                   = "ddos-request-count-scaling"
  autoscaling_group_name = aws_autoscaling_group.web.name
  policy_type            = "TargetTrackingScaling"
  
  target_tracking_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ALBRequestCountPerTarget"
      resource_label         = "${aws_lb.main.arn_suffix}/${aws_lb_target_group.web.arn_suffix}"
    }
    target_value = 1000.0
  }
}

# CloudWatch Alarm for DDoS Detection
resource "aws_cloudwatch_metric_alarm" "ddos_detection" {
  alarm_name          = "ddos-detection-alarm"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "2"
  metric_name         = "RequestCount"
  namespace           = "AWS/ApplicationELB"
  period              = "60"
  statistic           = "Sum"
  threshold           = "3000"
  alarm_description   = "Detects potential DDoS attack"
  alarm_actions       = [aws_sns_topic.ddos_alerts.arn]
  
  dimensions = {
    LoadBalancer = aws_lb.main.arn_suffix
  }
}

# SNS Topic for DDoS Alerts
resource "aws_sns_topic" "ddos_alerts" {
  name = "ddos-alerts"
  
  tags = {
    Name = "ddos-alerts"
  }
}

resource "aws_sns_topic_subscription" "ddos_email" {
  topic_arn = aws_sns_topic.ddos_alerts.arn
  protocol  = "email"
  endpoint  = "security-team@example.com"
}

# Data sources
data "aws_caller_identity" "current" {}

# Outputs
output "cloudfront_domain_name" {
  description = "CloudFront distribution domain name"
  value       = aws_cloudfront_distribution.main.domain_name
}

output "shield_protection_ids" {
  description = "Shield protection IDs"
  value = concat(
    [aws_shield_protection.alb.id],
    aws_shield_protection.eip[*].id
  )
}
```

Application code for DDoS monitoring and response:

```javascript
const AWS = require('aws-sdk');
const shield = new AWS.Shield({ region: 'us-east-1' });

// List protections
async function listProtections() {
    const result = await shield.listProtections().promise();
    console.log('Active protections:', result.Protections);
    return result.Protections;
}

// Describe attack
async function describeAttack(attackId) {
    const params = {
        AttackId: attackId
    };
    
    const result = await shield.describeAttack(params).promise();
    console.log('Attack details:', result.Attack);
    return result.Attack;
}
```

DDOS MITIGATION ARCHITECTURE:

```
┌─────────────────────────────────────────────────────────────┐
│              DDOS MITIGATION ARCHITECTURE                    │
└─────────────────────────────────────────────────────────────┘

Internet
   │
   ├─── Route 53 (DNS)
   │    ├─ Shield Standard (automatic)
   │    └─ Health checks
   │
   ├─── CloudFront (CDN)
   │    ├─ Shield Standard (automatic)
   │    ├─ WAF (application layer)
   │    ├─ Geo-blocking
   │    └─ Cache (reduce origin load)
   │
   ├─── Application Load Balancer
   │    ├─ Shield Standard (automatic)
   │    ├─ Shield Advanced (optional)
   │    ├─ WAF (rate limiting)
   │    └─ Auto Scaling
   │
   └─── EC2 Instances (private subnet)
        ├─ Auto Scaling (absorb traffic)
        └─ No public IPs

LAYERS OF PROTECTION:

1. DNS Layer (Route 53)
   ├─ Anycast network
   ├─ Automatic DDoS mitigation
   └─ Health-based routing

2. CDN Layer (CloudFront)
   ├─ Absorbs traffic globally
   ├─ Caches content
   └─ Reduces origin load

3. Load Balancer Layer
   ├─ Distributes traffic
   ├─ Auto Scaling integration
   └─ Health checks

4. Application Layer
   ├─ WAF rules
   ├─ Rate limiting
   └─ IP blocking
```

DDOS RESPONSE PLAN:

```javascript
// DDoS Detection and Response
class DDoSResponseSystem {
    constructor() {
        this.cloudwatch = new AWS.CloudWatch();
        this.sns = new AWS.SNS();
        this.wafv2 = new AWS.WAFV2();
    }
    
    // Monitor for DDoS indicators
    async monitorDDoSMetrics() {
        // Check request count spike
        const requestMetrics = await this.cloudwatch.getMetricStatistics({
            Namespace: 'AWS/ApplicationELB',
            MetricName: 'RequestCount',
            Dimensions: [{ Name: 'LoadBalancer', Value: 'app/my-alb/abc123' }],
            StartTime: new Date(Date.now() - 300000), // 5 minutes
            EndTime: new Date(),
            Period: 60,
            Statistics: ['Sum']
        }).promise();
        
        // Calculate average
        const datapoints = requestMetrics.Datapoints;
        const avgRequests = datapoints.reduce((sum, dp) => sum + dp.Sum, 0) / datapoints.length;
        
        // Check for spike (>3x normal)
        const normalThreshold = 1000;
        if (avgRequests > normalThreshold * 3) {
            console.log('Potential DDoS detected!');
            await this.respondToDDoS();
        }
    }
    
    // Automated response
    async respondToDDoS() {
        console.log('Initiating DDoS response...');
        
        // 1. Enable aggressive rate limiting
        await this.enableAggressiveRateLimiting();
        
        // 2. Notify team
        await this.notifyTeam('DDoS attack detected');
        
        // 3. Scale up resources
        await this.scaleUpResources();
        
        // 4. Analyze top source IPs
        const topIPs = await this.analyzeSourceIPs();
        
        // 5. Block malicious IPs
        await this.blockMaliciousIPs(topIPs);
    }
    
    async enableAggressiveRateLimiting() {
        // Reduce rate limit temporarily
        // Update WAF rule
        console.log('Enabled aggressive rate limiting');
    }
    
    async notifyTeam(message) {
        await this.sns.publish({
            TopicArn: process.env.SNS_TOPIC_ARN,
            Subject: 'DDoS Alert',
            Message: message
        }).promise();
        
        console.log('Notified team');
    }
    
    async scaleUpResources() {
        const autoscaling = new AWS.AutoScaling();
        
        await autoscaling.setDesiredCapacity({
            AutoScalingGroupName: 'my-asg',
            DesiredCapacity: 20 // Scale up
        }).promise();
        
        console.log('Scaled up resources');
    }
    
    async analyzeSourceIPs() {
        // Analyze WAF logs to find top source IPs
        // This would use CloudWatch Logs Insights
        const topIPs = ['192.0.2.1', '198.51.100.5'];
        return topIPs;
    }
    
    async blockMaliciousIPs(ips) {
        // Add IPs to WAF IP set
        console.log('Blocked malicious IPs:', ips);
    }
}

// Usage
const ddosResponse = new DDoSResponseSystem();
setInterval(() => ddosResponse.monitorDDoSMetrics(), 60000); // Check every minute
```

DDOS PROTECTION BEST PRACTICES:

✓ Use CloudFront in front of origin
✓ Enable AWS Shield Standard (automatic)
✓ Consider Shield Advanced for critical apps
✓ Implement WAF rate limiting
✓ Use Auto Scaling
✓ Distribute across multiple AZs
✓ Use Route 53 for DNS (built-in protection)
✓ Hide origin servers (private subnets)
✓ Monitor CloudWatch metrics
✓ Have incident response plan
✓ Regular DDoS drills
✓ Document architecture
```

---

**Part 4 Summary:**

✅ **VPC** - Network isolation, subnets, routing, endpoints  
✅ **Security Groups & NACLs** - Instance and subnet-level firewall  
✅ **AWS WAF** - Web application firewall, managed rules, rate limiting  
✅ **DDoS Protection** - AWS Shield, resilient architecture, response plan

**Chapter 7 Complete!** All security fundamentals covered.

**Next:** Chapter 8 - Scalability (Auto-scaling, Caching, CDN)
