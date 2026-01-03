# Chapter 10: High Availability
## Part 3: Zero-Downtime Deployments

> **Industry Best Practice**: Infrastructure for zero-downtime deployments (Blue-Green, Canary environments) is provisioned with Terraform.  
> JavaScript is used ONLY for deployment orchestration, health monitoring, and traffic management - NOT for infrastructure provisioning.

### Introduction to Zero-Downtime Deployments

```
┌────────────────────────────────────────────────────────────────┐
│              ZERO-DOWNTIME DEPLOYMENTS                          │
└────────────────────────────────────────────────────────────────┘

Zero-Downtime = Deploy new version without any service interruption

REAL-WORLD ANALOGY:

Airplane Mid-Flight Refueling:
├─ Plane keeps flying (no landing)
├─ Fuel added gradually
├─ Passengers don't notice
└─ Continuous operation

TRADITIONAL DEPLOYMENT:
1. Stop application
2. Deploy new version
3. Start application
Result: Downtime (minutes to hours)

ZERO-DOWNTIME DEPLOYMENT:
1. Keep old version running
2. Start new version alongside
3. Switch traffic to new version
4. Stop old version
Result: No downtime

DEPLOYMENT STRATEGIES:

1. BLUE-GREEN
   Two identical environments
   Instant switch between them
   
2. CANARY
   Gradual rollout to subset of users
   Monitor before full deployment
   
3. ROLLING
   Update instances one at a time
   Always have some running
   
4. FEATURE FLAGS
   Deploy code but control features
   Enable/disable without redeployment

BENEFITS:
✓ No user impact
✓ Easy rollback
✓ Test in production safely
✓ Deploy anytime (even peak hours)
✓ Faster iterations

CHALLENGES:
✗ More complex setup
✗ Need duplicate resources temporarily
✗ Database migrations tricky
✗ Requires good monitoring
```

---

## Infrastructure (Terraform)

**Production-Grade Zero-Downtime Deployment Infrastructure**

Save this as `zero-downtime-deployment-infrastructure.tf`:

```terraform
# ============================================================================
# Zero-Downtime Deployment Infrastructure
# ============================================================================
# Supports:
#   - Blue-Green deployments (separate environments)
#   - Canary deployments (stable + canary target groups)
#   - Rolling deployments (single ASG with instance refresh)
# ============================================================================

variable "app_name" {
  type    = string
  default = "myapp"
}

variable "vpc_cidr" {
  type    = string
  default = "10.0.0.0/16"
}

variable "region" {
  type    = string
  default = "us-east-1"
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
# SECTION 1: NETWORKING
# ============================================================================

data "aws_availability_zones" "available" {
  state = "available"
}

resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true
  tags                 = { Name = "${var.app_name}-vpc" }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  tags   = { Name = "${var.app_name}-igw" }
}

resource "aws_subnet" "public" {
  count                   = 2
  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet(var.vpc_cidr, 8, count.index)
  availability_zone       = data.aws_availability_zones.available.names[count.index]
  map_public_ip_on_launch = true
  tags                    = { Name = "${var.app_name}-public-${count.index + 1}" }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }
  tags = { Name = "${var.app_name}-public-rt" }
}

resource "aws_route_table_association" "public" {
  count          = length(aws_subnet.public)
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

resource "aws_security_group" "alb" {
  name        = "${var.app_name}-alb-sg"
  description = "Security group for ALB"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = { Name = "${var.app_name}-alb-sg" }
}

resource "aws_security_group" "instances" {
  name        = "${var.app_name}-instances-sg"
  description = "Security group for application instances"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port       = 3000
    to_port         = 3000
    protocol        = "tcp"
    security_groups = [aws_security_group.alb.id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = { Name = "${var.app_name}-instances-sg" }
}

# ============================================================================
# SECTION 2: BLUE-GREEN DEPLOYMENT INFRASTRUCTURE
# ============================================================================

# Application Load Balancer (shared)
resource "aws_lb" "main" {
  name               = "${var.app_name}-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = aws_subnet.public[*].id

  enable_deletion_protection = false
  enable_http2              = true

  tags = { Name = "${var.app_name}-alb" }
}

# Blue Target Group
resource "aws_lb_target_group" "blue" {
  name     = "${var.app_name}-blue-tg"
  port     = 3000
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id

  health_check {
    enabled             = true
    path                = "/health"
    port                = "traffic-port"
    protocol            = "HTTP"
    interval            = 30
    timeout             = 5
    healthy_threshold   = 2
    unhealthy_threshold = 3
    matcher             = "200"
  }

  deregistration_delay = 30

  tags = { Name = "${var.app_name}-blue-tg", Environment = "blue" }
}

# Green Target Group
resource "aws_lb_target_group" "green" {
  name     = "${var.app_name}-green-tg"
  port     = 3000
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id

  health_check {
    enabled             = true
    path                = "/health"
    port                = "traffic-port"
    protocol            = "HTTP"
    interval            = 30
    timeout             = 5
    healthy_threshold   = 2
    unhealthy_threshold = 3
    matcher             = "200"
  }

  deregistration_delay = 30

  tags = { Name = "${var.app_name}-green-tg", Environment = "green" }
}

# ALB Listener (initially routes to blue)
resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.main.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.blue.arn
  }
}

# IAM Role for EC2 instances
resource "aws_iam_role" "instance" {
  name = "${var.app_name}-instance-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Principal = {
          Service = "ec2.amazonaws.com"
        }
        Action = "sts:AssumeRole"
      }
    ]
  })
}

resource "aws_iam_role_policy_attachment" "ssm" {
  role       = aws_iam_role.instance.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_role_policy_attachment" "cloudwatch" {
  role       = aws_iam_role.instance.name
  policy_arn = "arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy"
}

resource "aws_iam_instance_profile" "main" {
  name = "${var.app_name}-instance-profile"
  role = aws_iam_role.instance.name
}

# Latest Amazon Linux 2 AMI
data "aws_ami" "amazon_linux_2" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

# Blue Launch Template
resource "aws_launch_template" "blue" {
  name_prefix   = "${var.app_name}-blue-"
  image_id      = data.aws_ami.amazon_linux_2.id
  instance_type = var.instance_type

  iam_instance_profile {
    name = aws_iam_instance_profile.main.name
  }

  vpc_security_group_ids = [aws_security_group.instances.id]

  user_data = base64encode(<<-EOF
    #!/bin/bash
    yum update -y
    curl -sL https://rpm.nodesource.com/setup_18.x | bash -
    yum install -y nodejs git
    
    # Clone and setup application
    cd /home/ec2-user
    git clone https://github.com/yourusername/yourapp.git app
    cd app
    npm install
    npm install -g pm2
    
    # Start application
    pm2 start server.js
    pm2 startup
    pm2 save
  EOF
  )

  metadata_options {
    http_endpoint               = "enabled"
    http_tokens                 = "required"
    http_put_response_hop_limit = 1
  }

  tag_specifications {
    resource_type = "instance"
    tags = {
      Name        = "${var.app_name}-blue"
      Environment = "blue"
    }
  }
}

# Green Launch Template
resource "aws_launch_template" "green" {
  name_prefix   = "${var.app_name}-green-"
  image_id      = data.aws_ami.amazon_linux_2.id
  instance_type = var.instance_type

  iam_instance_profile {
    name = aws_iam_instance_profile.main.name
  }

  vpc_security_group_ids = [aws_security_group.instances.id]

  user_data = base64encode(<<-EOF
    #!/bin/bash
    yum update -y
    curl -sL https://rpm.nodesource.com/setup_18.x | bash -
    yum install -y nodejs git
    
    # Clone and setup application
    cd /home/ec2-user
    git clone https://github.com/yourusername/yourapp.git app
    cd app
    npm install
    npm install -g pm2
    
    # Start application
    pm2 start server.js
    pm2 startup
    pm2 save
  EOF
  )

  metadata_options {
    http_endpoint               = "enabled"
    http_tokens                 = "required"
    http_put_response_hop_limit = 1
  }

  tag_specifications {
    resource_type = "instance"
    tags = {
      Name        = "${var.app_name}-green"
      Environment = "green"
    }
  }
}

# Blue Auto Scaling Group
resource "aws_autoscaling_group" "blue" {
  name                = "${var.app_name}-blue-asg"
  vpc_zone_identifier = aws_subnet.public[*].id
  target_group_arns   = [aws_lb_target_group.blue.arn]
  min_size            = var.min_size
  max_size            = var.max_size
  desired_capacity    = var.min_size

  health_check_type         = "ELB"
  health_check_grace_period = 300

  launch_template {
    id      = aws_launch_template.blue.id
    version = "$Latest"
  }

  tag {
    key                 = "Name"
    value               = "${var.app_name}-blue"
    propagate_at_launch = true
  }

  tag {
    key                 = "Environment"
    value               = "blue"
    propagate_at_launch = true
  }
}

# Green Auto Scaling Group (initially 0 capacity)
resource "aws_autoscaling_group" "green" {
  name                = "${var.app_name}-green-asg"
  vpc_zone_identifier = aws_subnet.public[*].id
  target_group_arns   = [aws_lb_target_group.green.arn]
  min_size            = 0
  max_size            = var.max_size
  desired_capacity    = 0

  health_check_type         = "ELB"
  health_check_grace_period = 300

  launch_template {
    id      = aws_launch_template.green.id
    version = "$Latest"
  }

  tag {
    key                 = "Name"
    value               = "${var.app_name}-green"
    propagate_at_launch = true
  }

  tag {
    key                 = "Environment"
    value               = "green"
    propagate_at_launch = true
  }
}

# ============================================================================
# SECTION 3: CANARY DEPLOYMENT INFRASTRUCTURE
# ============================================================================

# Stable Target Group (for canary deployments)
resource "aws_lb_target_group" "stable" {
  name     = "${var.app_name}-stable-tg"
  port     = 3000
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id

  health_check {
    enabled             = true
    path                = "/health"
    interval            = 30
    timeout             = 5
    healthy_threshold   = 2
    unhealthy_threshold = 3
  }

  tags = { Name = "${var.app_name}-stable-tg", Type = "stable" }
}

# Canary Target Group
resource "aws_lb_target_group" "canary" {
  name     = "${var.app_name}-canary-tg"
  port     = 3000
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id

  health_check {
    enabled             = true
    path                = "/health"
    interval            = 30
    timeout             = 5
    healthy_threshold   = 2
    unhealthy_threshold = 3
  }

  tags = { Name = "${var.app_name}-canary-tg", Type = "canary" }
}

# Canary ASG
resource "aws_autoscaling_group" "canary" {
  name                = "${var.app_name}-canary-asg"
  vpc_zone_identifier = aws_subnet.public[*].id
  target_group_arns   = [aws_lb_target_group.canary.arn]
  min_size            = 0
  max_size            = 4
  desired_capacity    = 0

  health_check_type         = "ELB"
  health_check_grace_period = 300

  launch_template {
    id      = aws_launch_template.blue.id
    version = "$Latest"
  }

  tag {
    key                 = "Name"
    value               = "${var.app_name}-canary"
    propagate_at_launch = true
  }
}

# ============================================================================
# SECTION 4: ROLLING DEPLOYMENT INFRASTRUCTURE
# ============================================================================

# Rolling deployment uses a single ASG with instance refresh
resource "aws_launch_template" "rolling" {
  name_prefix   = "${var.app_name}-rolling-"
  image_id      = data.aws_ami.amazon_linux_2.id
  instance_type = var.instance_type

  iam_instance_profile {
    name = aws_iam_instance_profile.main.name
  }

  vpc_security_group_ids = [aws_security_group.instances.id]

  user_data = base64encode(<<-EOF
    #!/bin/bash
    yum update -y
    curl -sL https://rpm.nodesource.com/setup_18.x | bash -
    yum install -y nodejs git
    
    cd /home/ec2-user
    git clone https://github.com/yourusername/yourapp.git app
    cd app
    npm install
    npm install -g pm2
    pm2 start server.js
    pm2 startup
    pm2 save
  EOF
  )

  metadata_options {
    http_endpoint               = "enabled"
    http_tokens                 = "required"
    http_put_response_hop_limit = 1
  }

  tag_specifications {
    resource_type = "instance"
    tags = {
      Name = "${var.app_name}-rolling"
    }
  }
}

resource "aws_lb_target_group" "rolling" {
  name     = "${var.app_name}-rolling-tg"
  port     = 3000
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id

  health_check {
    enabled             = true
    path                = "/health"
    interval            = 30
    timeout             = 5
    healthy_threshold   = 2
    unhealthy_threshold = 3
  }

  tags = { Name = "${var.app_name}-rolling-tg" }
}

resource "aws_autoscaling_group" "rolling" {
  name                = "${var.app_name}-rolling-asg"
  vpc_zone_identifier = aws_subnet.public[*].id
  target_group_arns   = [aws_lb_target_group.rolling.arn]
  min_size            = var.min_size
  max_size            = var.max_size
  desired_capacity    = var.min_size

  health_check_type         = "ELB"
  health_check_grace_period = 300

  launch_template {
    id      = aws_launch_template.rolling.id
    version = "$Latest"
  }

  # Instance refresh configuration
  instance_refresh {
    strategy = "Rolling"
    preferences {
      min_healthy_percentage = 50
      instance_warmup        = 60
    }
  }

  tag {
    key                 = "Name"
    value               = "${var.app_name}-rolling"
    propagate_at_launch = true
  }
}

# ============================================================================
# SECTION 5: CLOUDWATCH MONITORING
# ============================================================================

resource "aws_sns_topic" "deployment_alerts" {
  name = "${var.app_name}-deployment-alerts"
}

resource "aws_cloudwatch_metric_alarm" "high_5xx_errors" {
  alarm_name          = "${var.app_name}-high-5xx-errors"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "HTTPCode_Target_5XX_Count"
  namespace           = "AWS/ApplicationELB"
  period              = 60
  statistic           = "Sum"
  threshold           = 10
  alarm_description   = "Alert when 5XX errors exceed threshold"
  alarm_actions       = [aws_sns_topic.deployment_alerts.arn]

  dimensions = {
    LoadBalancer = aws_lb.main.arn_suffix
  }
}

resource "aws_cloudwatch_metric_alarm" "high_response_time" {
  alarm_name          = "${var.app_name}-high-response-time"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "TargetResponseTime"
  namespace           = "AWS/ApplicationELB"
  period              = 60
  statistic           = "Average"
  threshold           = 1.0
  alarm_description   = "Alert when response time exceeds 1 second"
  alarm_actions       = [aws_sns_topic.deployment_alerts.arn]

  dimensions = {
    LoadBalancer = aws_lb.main.arn_suffix
  }
}

# ============================================================================
# OUTPUTS
# ============================================================================

output "alb_dns_name" {
  value       = aws_lb.main.dns_name
  description = "Application Load Balancer DNS name"
}

output "blue_target_group_arn" {
  value = aws_lb_target_group.blue.arn
}

output "green_target_group_arn" {
  value = aws_lb_target_group.green.arn
}

output "stable_target_group_arn" {
  value = aws_lb_target_group.stable.arn
}

output "canary_target_group_arn" {
  value = aws_lb_target_group.canary.arn
}

output "listener_arn" {
  value = aws_lb_listener.http.arn
}

output "blue_asg_name" {
  value = aws_autoscaling_group.blue.name
}

output "green_asg_name" {
  value = aws_autoscaling_group.green.name
}

output "canary_asg_name" {
  value = aws_autoscaling_group.canary.name
}

output "rolling_asg_name" {
  value = aws_autoscaling_group.rolling.name
}
```

**Deploy:**

```bash
terraform init
terraform plan
terraform apply

# Get configuration
terraform output alb_dns_name
terraform output listener_arn
terraform output blue_target_group_arn
terraform output green_target_group_arn
```

---

## Deployment Orchestration (JavaScript)

**JavaScript is used ONLY for orchestrating deployments and monitoring - NOT for creating infrastructure.**

### Blue-Green Deployment Orchestrator

```javascript
const AWS = require('aws-sdk');
const elbv2 = new AWS.ELBv2({ region: 'us-east-1' });
const autoscaling = new AWS.AutoScaling({ region: 'us-east-1' });

// Get from Terraform outputs
const CONFIG = {
    targetGroupBlue: process.env.BLUE_TARGET_GROUP_ARN,
    targetGroupGreen: process.env.GREEN_TARGET_GROUP_ARN,
    listenerArn: process.env.LISTENER_ARN,
    asgBlue: process.env.BLUE_ASG_NAME,
    asgGreen: process.env.GREEN_ASG_NAME
};

class BlueGreenDeployment {
    constructor(config) {
        this.targetGroupBlue = config.targetGroupBlue;
        this.targetGroupGreen = config.targetGroupGreen;
        this.listenerArn = config.listenerArn;
        this.asgBlue = config.asgBlue;
        this.asgGreen = config.asgGreen;
    }
    
    async deploy(newVersion) {
        console.log('Starting Blue-Green Deployment\n');
        console.log(`New Version: ${newVersion}`);
        
        // Step 1: Identify current active environment
        const current = await this.getCurrentEnvironment();
        const target = current === 'blue' ? 'green' : 'blue';
        
        console.log(`Current: ${current}, Target: ${target}\n`);
        
        // Step 2: Scale up target environment
        console.log(`Scaling up ${target} environment...`);
        await this.scaleUp(target);
        console.log(`✓ ${target} scaled up\n`);
        
        // Step 3: Wait for healthy
        console.log('Waiting for health checks...');
        const healthy = await this.waitForHealthy(target);
        
        if (!healthy) {
            console.log('✗ Health checks failed, aborting');
            await this.scaleDown(target);
            throw new Error('Deployment failed health checks');
        }
        console.log('✓ Health checks passed\n');
        
        // Step 4: Run smoke tests
        console.log('Running smoke tests...');
        const testsPass = await this.runSmokeTests(target);
        
        if (!testsPass) {
            console.log('✗ Smoke tests failed, aborting');
            await this.scaleDown(target);
            throw new Error('Smoke tests failed');
        }
        console.log('✓ Smoke tests passed\n');
        
        // Step 5: Switch traffic
        console.log('Switching traffic...');
        await this.switchTraffic(target);
        console.log(`✓ Traffic switched to ${target}\n`);
        
        // Step 6: Monitor
        console.log('Monitoring for 5 minutes...');
        const stable = await this.monitorDeployment(300);
        
        if (!stable) {
            console.log('✗ Issues detected, rolling back');
            await this.switchTraffic(current);
            throw new Error('Deployment unstable, rolled back');
        }
        console.log('✓ Deployment stable\n');
        
        // Step 7: Scale down old environment
        console.log(`Scaling down ${current}...`);
        await this.scaleDown(current);
        console.log(`✓ Scaled down ${current}\n`);
        
        console.log('Blue-Green Deployment Complete!');
    }
    
    async getCurrentEnvironment() {
        const listener = await elbv2.describeListeners({
            ListenerArns: [this.listenerArn]
        }).promise();
        
        const targetGroupArn = listener.Listeners[0].DefaultActions[0].TargetGroupArn;
        return targetGroupArn === this.targetGroupBlue ? 'blue' : 'green';
    }
    
    async scaleUp(env) {
        const asgName = env === 'blue' ? this.asgBlue : this.asgGreen;
        
        await autoscaling.setDesiredCapacity({
            AutoScalingGroupName: asgName,
            DesiredCapacity: 2
        }).promise();
    }
    
    async scaleDown(env) {
        const asgName = env === 'blue' ? this.asgBlue : this.asgGreen;
        
        await autoscaling.setDesiredCapacity({
            AutoScalingGroupName: asgName,
            DesiredCapacity: 0
        }).promise();
    }
    
    async waitForHealthy(env) {
        const targetGroupArn = env === 'blue' ? this.targetGroupBlue : this.targetGroupGreen;
        const maxAttempts = 30;
        
        for (let i = 0; i < maxAttempts; i++) {
            const health = await elbv2.describeTargetHealth({
                TargetGroupArn: targetGroupArn
            }).promise();
            
            const healthyCount = health.TargetHealthDescriptions
                .filter(t => t.TargetHealth.State === 'healthy').length;
            
            console.log(`  ${healthyCount}/2 targets healthy`);
            
            if (healthyCount >= 2) return true;
            
            await new Promise(resolve => setTimeout(resolve, 10000));
        }
        
        return false;
    }
    
    async runSmokeTests(env) {
        const targetGroupArn = env === 'blue' ? this.targetGroupBlue : this.targetGroupGreen;
        
        const health = await elbv2.describeTargetHealth({
            TargetGroupArn: targetGroupArn
        }).promise();
        
        const targets = health.TargetHealthDescriptions
            .filter(t => t.TargetHealth.State === 'healthy');
        
        if (targets.length === 0) return false;
        
        const axios = require('axios');
        
        for (const target of targets) {
            try {
                const healthResponse = await axios.get(
                    `http://${target.Target.Id}:3000/health`,
                    { timeout: 5000 }
                );
                
                if (healthResponse.status !== 200) return false;
                
                const apiResponse = await axios.get(
                    `http://${target.Target.Id}:3000/api/test`,
                    { timeout: 5000 }
                );
                
                if (apiResponse.status !== 200) return false;
            } catch (error) {
                console.error(`Smoke test failed: ${error.message}`);
                return false;
            }
        }
        
        return true;
    }
    
    async switchTraffic(targetEnv) {
        const targetGroupArn = targetEnv === 'blue' ? 
            this.targetGroupBlue : this.targetGroupGreen;
        
        await elbv2.modifyListener({
            ListenerArn: this.listenerArn,
            DefaultActions: [{
                Type: 'forward',
                TargetGroupArn: targetGroupArn
            }]
        }).promise();
    }
    
    async monitorDeployment(durationSeconds) {
        const cloudwatch = new AWS.CloudWatch({ region: 'us-east-1' });
        const endTime = Date.now() + (durationSeconds * 1000);
        
        while (Date.now() < endTime) {
            const errors = await cloudwatch.getMetricStatistics({
                Namespace: 'AWS/ApplicationELB',
                MetricName: 'HTTPCode_Target_5XX_Count',
                StartTime: new Date(Date.now() - 60000),
                EndTime: new Date(),
                Period: 60,
                Statistics: ['Sum']
            }).promise();
            
            const errorCount = errors.Datapoints[0]?.Sum || 0;
            
            if (errorCount > 10) {
                console.log(`  High error rate: ${errorCount}`);
                return false;
            }
            
            console.log(`  Monitoring... ${Math.round((endTime - Date.now()) / 1000)}s remaining`);
            await new Promise(resolve => setTimeout(resolve, 30000));
        }
        
        return true;
    }
}

// Usage
const deployment = new BlueGreenDeployment(CONFIG);

(async () => {
    try {
        await deployment.deploy('v2.0.0');
    } catch (error) {
        console.error('Deployment failed:', error);
        process.exit(1);
    }
})();
```

### Canary Deployment Orchestrator

```javascript
// Get from Terraform outputs
const CANARY_CONFIG = {
    targetGroupStable: process.env.STABLE_TARGET_GROUP_ARN,
    targetGroupCanary: process.env.CANARY_TARGET_GROUP_ARN,
    listenerArn: process.env.LISTENER_ARN,
    asgCanary: process.env.CANARY_ASG_NAME
};

class CanaryDeployment {
    constructor(config) {
        this.targetGroupStable = config.targetGroupStable;
        this.targetGroupCanary = config.targetGroupCanary;
        this.listenerArn = config.listenerArn;
        this.asgCanary = config.asgCanary;
    }
    
    async deploy(newVersion) {
        console.log('Starting Canary Deployment\n');
        
        // Step 1: Deploy canary
        console.log('Deploying canary...');
        await this.deployCanary();
        console.log('✓ Canary deployed\n');
        
        // Step 2-6: Gradual rollout
        const weights = [5, 10, 25, 50, 75, 100];
        
        for (const weight of weights) {
            console.log(`Shifting ${weight}% traffic to canary...`);
            await this.setTrafficWeight(weight);
            
            console.log(`Monitoring at ${weight}%...`);
            const healthy = await this.monitorCanary(180);
            
            if (!healthy) {
                console.log(`✗ Issues at ${weight}%, rolling back`);
                await this.rollback();
                throw new Error('Canary failed');
            }
            
            console.log(`✓ Stable at ${weight}%\n`);
        }
        
        console.log('Canary Deployment Complete!');
    }
    
    async deployCanary() {
        await autoscaling.setDesiredCapacity({
            AutoScalingGroupName: this.asgCanary,
            DesiredCapacity: 2
        }).promise();
        
        await this.waitForHealthy(this.targetGroupCanary, 2);
    }
    
    async setTrafficWeight(canaryPercent) {
        const stablePercent = 100 - canaryPercent;
        
        await elbv2.modifyListener({
            ListenerArn: this.listenerArn,
            DefaultActions: [{
                Type: 'forward',
                ForwardConfig: {
                    TargetGroups: [
                        {
                            TargetGroupArn: this.targetGroupStable,
                            Weight: stablePercent
                        },
                        {
                            TargetGroupArn: this.targetGroupCanary,
                            Weight: canaryPercent
                        }
                    ]
                }
            }]
        }).promise();
        
        console.log(`  Traffic: ${stablePercent}% stable, ${canaryPercent}% canary`);
    }
    
    async monitorCanary(durationSeconds) {
        const cloudwatch = new AWS.CloudWatch({ region: 'us-east-1' });
        const endTime = Date.now() + (durationSeconds * 1000);
        
        while (Date.now() < endTime) {
            const metrics = await this.compareMetrics();
            
            console.log(`  Stable: ${metrics.stable.errorRate}% errors, ${metrics.stable.latency}ms`);
            console.log(`  Canary: ${metrics.canary.errorRate}% errors, ${metrics.canary.latency}ms`);
            
            if (metrics.canary.errorRate > metrics.stable.errorRate * 1.5) {
                return false;
            }
            
            if (metrics.canary.latency > metrics.stable.latency * 1.5) {
                return false;
            }
            
            await new Promise(resolve => setTimeout(resolve, 30000));
        }
        
        return true;
    }
    
    async compareMetrics() {
        const cloudwatch = new AWS.CloudWatch({ region: 'us-east-1' });
        
        const getMetric = async (targetGroupArn, metricName) => {
            const result = await cloudwatch.getMetricStatistics({
                Namespace: 'AWS/ApplicationELB',
                MetricName: metricName,
                Dimensions: [{
                    Name: 'TargetGroup',
                    Value: targetGroupArn.split(':').pop()
                }],
                StartTime: new Date(Date.now() - 60000),
                EndTime: new Date(),
                Period: 60,
                Statistics: ['Average', 'Sum']
            }).promise();
            
            return result.Datapoints[0];
        };
        
        const stableErrors = await getMetric(this.targetGroupStable, 'HTTPCode_Target_5XX_Count');
        const canaryErrors = await getMetric(this.targetGroupCanary, 'HTTPCode_Target_5XX_Count');
        
        const stableLatency = await getMetric(this.targetGroupStable, 'TargetResponseTime');
        const canaryLatency = await getMetric(this.targetGroupCanary, 'TargetResponseTime');
        
        return {
            stable: {
                errorRate: stableErrors?.Sum || 0,
                latency: stableLatency?.Average || 0
            },
            canary: {
                errorRate: canaryErrors?.Sum || 0,
                latency: canaryLatency?.Average || 0
            }
        };
    }
    
    async rollback() {
        await this.setTrafficWeight(0);
        await autoscaling.setDesiredCapacity({
            AutoScalingGroupName: this.asgCanary,
            DesiredCapacity: 0
        }).promise();
    }
    
    async waitForHealthy(targetGroupArn, minHealthy) {
        for (let i = 0; i < 30; i++) {
            const health = await elbv2.describeTargetHealth({
                TargetGroupArn: targetGroupArn
            }).promise();
            
            const healthyCount = health.TargetHealthDescriptions
                .filter(t => t.TargetHealth.State === 'healthy').length;
            
            if (healthyCount >= minHealthy) return true;
            
            await new Promise(resolve => setTimeout(resolve, 10000));
        }
        
        throw new Error('Targets did not become healthy');
    }
}

const canary = new CanaryDeployment(CANARY_CONFIG);
```

### Rolling Deployment Orchestrator

```javascript
// Get from Terraform output
const ROLLING_ASG_NAME = process.env.ROLLING_ASG_NAME;

class RollingDeployment {
    constructor(asgName) {
        this.asgName = asgName;
    }
    
    async deploy(newVersion) {
        console.log('Starting Rolling Deployment\n');
        
        // Update launch template
        const ec2 = new AWS.EC2({ region: 'us-east-1' });
        await ec2.createLaunchTemplateVersion({
            LaunchTemplateName: 'myapp-rolling',
            SourceVersion: '$Latest',
            LaunchTemplateData: {
                UserData: Buffer.from(`#!/bin/bash
cd /home/ec2-user/app
git fetch
git checkout ${newVersion}
npm install
pm2 restart all
`).toString('base64')
            }
        }).promise();
        
        // Start instance refresh
        console.log('Starting instance refresh...');
        const refresh = await autoscaling.startInstanceRefresh({
            AutoScalingGroupName: this.asgName,
            Strategy: 'Rolling',
            Preferences: {
                MinHealthyPercentage: 50,
                InstanceWarmup: 60
            }
        }).promise();
        
        console.log('Monitoring instance refresh...');
        await this.waitForRefresh(refresh.InstanceRefreshId);
        
        console.log('Rolling Deployment Complete!');
    }
    
    async waitForRefresh(refreshId) {
        while (true) {
            const result = await autoscaling.describeInstanceRefreshes({
                AutoScalingGroupName: this.asgName,
                InstanceRefreshIds: [refreshId]
            }).promise();
            
            const refresh = result.InstanceRefreshes[0];
            const status = refresh.Status;
            
            console.log(`  Status: ${status} (${refresh.PercentageComplete}%)`);
            
            if (status === 'Successful') {
                return true;
            }
            
            if (status === 'Failed' || status === 'Cancelled') {
                throw new Error(`Instance refresh ${status}`);
            }
            
            await new Promise(resolve => setTimeout(resolve, 30000));
        }
    }
}

const rolling = new RollingDeployment(ROLLING_ASG_NAME);
```

### Database Migrations (Application Logic)

```javascript
// Zero-downtime database migrations
class ZeroDowntimeMigration {
    constructor(dbPool) {
        this.pool = dbPool;
    }
    
    // Expand-Contract pattern
    async expandContractMigration() {
        console.log('Expand-Contract Migration\n');
        
        // Phase 1: Add new column
        console.log('Phase 1: Adding new column...');
        await this.pool.query(`
            ALTER TABLE users 
            ADD COLUMN full_name VARCHAR(255)
        `);
        
        // Phase 2: Deploy app with dual write
        console.log('Phase 2: Deploy app with dual write');
        console.log('(Application writes to both columns)');
        
        // Phase 3: Backfill data
        console.log('Phase 3: Backfilling...');
        await this.pool.query(`
            UPDATE users 
            SET full_name = CONCAT(first_name, ' ', last_name)
            WHERE full_name IS NULL
        `);
        
        // Phase 4: Deploy app to read from new column
        console.log('Phase 4: Deploy app to read from new column');
        
        // Phase 5: Remove old columns
        console.log('Phase 5: Removing old columns...');
        await this.pool.query(`
            ALTER TABLE users 
            DROP COLUMN first_name,
            DROP COLUMN last_name
        `);
        
        console.log('Migration complete!');
    }
    
    // Dual-write support in application
    async createUser(firstName, lastName) {
        const fullName = `${firstName} ${lastName}`;
        
        await this.pool.query(`
            INSERT INTO users (first_name, last_name, full_name)
            VALUES ($1, $2, $3)
        `, [firstName, lastName, fullName]);
    }
    
    async getUser(id) {
        const result = await this.pool.query(`
            SELECT 
                id,
                COALESCE(full_name, CONCAT(first_name, ' ', last_name)) as name
            FROM users
            WHERE id = $1
        `, [id]);
        
        return result.rows[0];
    }
}
```

---

## Summary

### Infrastructure (Terraform)
✓ VPC and networking (subnets, security groups)  
✓ Application Load Balancer with multiple listeners  
✓ Blue-Green: Two complete environments (blue/green ASGs + target groups)  
✓ Canary: Stable + canary target groups with weighted routing  
✓ Rolling: Single ASG with instance refresh configuration  
✓ IAM roles and instance profiles  
✓ CloudWatch alarms for error rates and latency  
✓ SNS topics for deployment alerts

### Deployment Orchestration (JavaScript)
✓ Blue-Green: Traffic switching, health checks, smoke tests, monitoring, rollback  
✓ Canary: Gradual traffic shift (5% → 100%), metric comparison, automatic rollback  
✓ Rolling: Instance refresh orchestration, status monitoring  
✓ Database migrations: Expand-contract pattern, dual-write logic  
✓ Health monitoring and stability checks  
✓ Automated rollback on failures

**Industry Standard**: Terraform provisions deployment infrastructure. JavaScript orchestrates deployment workflows, monitors health, and manages traffic.

---

**End of Chapter 10: High Availability** 🎉
