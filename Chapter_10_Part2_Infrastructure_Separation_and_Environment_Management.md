# Chapter 10 Part 2 - Multi-Region Architecture

## Infrastructure vs Application Code Separation

### Infrastructure (Terraform)
All AWS resource provisioning has been moved to Terraform files in the `terraform/` directory:

1. **route53-multi-region.tf**
   - Hosted zones
   - Health checks with CloudWatch alarms
   - Routing policies (latency, geolocation, weighted, failover, multi-value)
   - Route 53 monitoring dashboard

2. **s3-replication.tf**
   - S3 buckets with cross-region replication
   - KMS keys for encryption
   - IAM roles and policies for replication
   - Replication monitoring with CloudWatch alarms
   - Lifecycle policies

3. **dynamodb-global-tables.tf**
   - DynamoDB Global Tables across multiple regions
   - KMS keys for encryption
   - Point-in-time recovery configuration
   - Global secondary indexes
   - Replication monitoring
   - IAM policies for application access

4. **multi-region-deployment.tf**
   - VPC infrastructure in multiple regions
   - Application Load Balancers
   - Auto Scaling Groups
   - Launch templates with user data
   - Security groups
   - CloudWatch alarms
   - IAM roles and instance profiles

5. **user-data.sh**
   - EC2 instance bootstrap script
   - Node.js installation
   - CloudWatch agent setup
   - Application service configuration

### Application Code (JavaScript)
The following runtime operations remain in JavaScript:

1. **Monitoring Functions**
   - `monitorHealthChecks()` - Query Route 53 health check status
   - `testFailover()` - Test DNS failover scenarios
   - Health check status reporting
   - CloudWatch metrics collection

2. **Regional Application**
   - Express.js server with regional awareness
   - Database connection pooling (PostgreSQL)
   - Redis caching with regional endpoints
   - Health check endpoint (`/health`)
   - API endpoints with region headers
   - Error handling and failover logic

3. **Multi-Region Data Sync**
   - `MultiRegionDataSync` class for application-level replication
   - Write operations to primary region
   - Asynchronous replication to secondary regions
   - Read operations from nearest region
   - Conflict resolution logic
   - Cross-region consistency monitoring

4. **Active-Active Orchestration**
   - `ActiveActiveMultiRegion` class for runtime coordination
   - Deployment status monitoring
   - Data replication verification
   - Load balancing monitoring
   - Health check aggregation

## Usage Instructions

### 1. Deploy Infrastructure
```bash
cd terraform/

# Initialize Terraform
terraform init

# Review the plan
terraform plan

# Apply the infrastructure
terraform apply

# Get outputs for application configuration
terraform output
```

### 2. Configure Application
Set environment variables from Terraform outputs:

```bash
# Route 53
export HOSTED_ZONE_ID=$(terraform output -raw hosted_zone_id)
export LATENCY_RECORD_FQDN=$(terraform output -raw latency_based_record_fqdn)

# S3 Replication
export SOURCE_BUCKET=$(terraform output -raw source_bucket_name)
export DEST_BUCKETS=$(terraform output -json destination_bucket_names)

# DynamoDB
export DYNAMODB_TABLE=$(terraform output -raw table_name)

# Multi-Region Endpoints
export ALB_DNS_NAMES=$(terraform output -json alb_dns_names)
export ASG_NAMES=$(terraform output -json asg_names)

# Regional Database/Cache Endpoints
export DB_HOST_US_EAST_1="rds-us-east-1.amazonaws.com"
export DB_HOST_EU_WEST_1="rds-eu-west-1.amazonaws.com"
export CACHE_HOST_US_EAST_1="redis-us-east-1.amazonaws.com"
export CACHE_HOST_EU_WEST_1="redis-eu-west-1.amazonaws.com"
```

### 3. Run Application
```bash
# Install dependencies
npm install

# Start the application
npm start

# Run monitoring
node monitor-health-checks.js
```

### 4. Monitor Multi-Region Setup
```bash
# Test failover scenarios
node test-failover.js

# View CloudWatch dashboards
# - Route 53 health checks dashboard
# - DynamoDB Global Tables dashboard
# - Multi-region application metrics
```

## Key Changes Summary

### Removed (Now in Terraform)
- ❌ `createHostedZone()` - Hosted zone creation
- ❌ `createLatencyBasedRouting()` - DNS routing configuration
- ❌ `createGeolocationRouting()` - Geolocation routing setup
- ❌ `createWeightedRouting()` - Weighted routing setup
- ❌ `createFailoverRouting()` - Failover routing configuration
- ❌ `createMultiValueRouting()` - Multi-value routing setup
- ❌ `createHealthCheck()` - Health check creation
- ❌ `setupS3Replication()` - S3 replication setup
- ❌ `setupDynamoDBGlobalTable()` - Global table creation
- ❌ `setupRDSCrossRegionReplica()` - RDS replica creation
- ❌ `deployToRegion()` - Regional infrastructure deployment
- ❌ `deployMultiRegion()` - Multi-region deployment orchestration

### Retained (Application Logic in JavaScript)
- ✅ `monitorHealthChecks()` - Runtime health check monitoring
- ✅ `testFailover()` - Failover testing and validation
- ✅ Regional Express.js application with `/health` endpoint
- ✅ Database connection pooling with regional endpoints
- ✅ Redis caching with regional failover
- ✅ `MultiRegionDataSync` class - Application-level data synchronization
- ✅ `ActiveActiveMultiRegion` class - Runtime orchestration
- ✅ Cross-region latency measurement
- ✅ Data consistency monitoring
- ✅ Application-level conflict resolution

## Benefits of This Separation

1. **Infrastructure as Code**
   - Version controlled infrastructure
   - Reproducible deployments
   - Automated provisioning
   - Drift detection

2. **Clear Separation of Concerns**
   - Infrastructure team manages Terraform
   - Application team manages Node.js code
   - No SDK permissions needed for infrastructure

3. **Better Security**
   - Least privilege for application
   - Infrastructure changes require review
   - Audit trail for infrastructure changes

4. **Easier Testing**
   - Test infrastructure with `terraform plan`
   - Test application logic independently
   - No infrastructure mocking needed

5. **Documentation**
   - Infrastructure defined in `.tf` files
   - Self-documenting with Terraform
   - Clear outputs for application use

## Multi-Region Architecture Patterns

The chapter still covers the same concepts, but now properly separated:

1. **Active-Passive** - Terraform creates infrastructure in both regions, JavaScript monitors failover
2. **Active-Active** - Terraform deploys full stack to all regions, JavaScript handles routing logic
3. **Active-Read** - Terraform configures read replicas, JavaScript manages read/write routing

## Testing Multi-Region Setup

```bash
# Test Route 53 health checks
node test-health-checks.js

# Test S3 replication
node test-s3-replication.js

# Test DynamoDB Global Tables
node test-dynamodb-replication.js

# Test cross-region failover
node test-multi-region-failover.js

# Load test from multiple regions
node load-test-multi-region.js
```

## Monitoring and Observability

All monitoring infrastructure (CloudWatch alarms, dashboards) is created by Terraform:
- Route 53 health check alarms
- S3 replication latency alarms
- DynamoDB replication lag alarms
- ALB target response time alarms
- ASG scaling event logs

Application code queries and displays this monitoring data in real-time.
