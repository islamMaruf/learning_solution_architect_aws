# Chapter 8: Scalability
## Part 1: Auto-Scaling Fundamentals

### Introduction to Scalability

```
┌────────────────────────────────────────────────────────────────┐
│                    SCALABILITY                                  │
└────────────────────────────────────────────────────────────────┘

SCALABILITY = Ability to handle increased load

REAL-WORLD ANALOGY:

Restaurant Scalability:

Low demand (10 customers):
├─ 1 chef, 2 waiters
├─ Small kitchen
└─ Few tables

High demand (100 customers):
├─ Vertical Scaling: Bigger kitchen, faster chef
├─ Horizontal Scaling: More chefs, more waiters, more tables
└─ Better approach: Horizontal (add more of the same)

TWO TYPES OF SCALING:

1. VERTICAL SCALING (Scale Up)
   Increase resources of single machine
   
   Pros:
   ✓ Simple (no code changes)
   ✓ No distributed system complexity
   
   Cons:
   ✗ Limited (hardware has limits)
   ✗ Downtime required
   ✗ Single point of failure
   ✗ Expensive

2. HORIZONTAL SCALING (Scale Out)
   Add more machines
   
   Pros:
   ✓ Nearly unlimited scaling
   ✓ No downtime
   ✓ Fault tolerant
   ✓ Cost effective
   
   Cons:
   ✗ More complex
   ✗ Requires load balancer
   ✗ Need to handle distributed state
   ✗ Data consistency challenges

COMPARISON:

Vertical Scaling:
┌─────────────┐         ┌─────────────┐
│   2 CPU     │  ──>    │   16 CPU    │
│   4 GB RAM  │         │   64 GB RAM │
│  Instance   │         │  Instance   │
└─────────────┘         └─────────────┘
    t3.small              m5.4xlarge

Horizontal Scaling:
┌─────────────┐         ┌─────────────┐  ┌─────────────┐
│   2 CPU     │  ──>    │   2 CPU     │  │   2 CPU     │
│   4 GB RAM  │         │   4 GB RAM  │  │   4 GB RAM  │
│  Instance   │         │  Instance   │  │  Instance   │
└─────────────┘         └─────────────┘  └─────────────┘
    1 x t3.small            3 x t3.small

SCALABILITY METRICS:

1. Throughput
   Requests per second (RPS)

2. Latency
   Response time

3. Resource Utilization
   CPU, Memory, Network

4. Cost per Request
   Efficiency

SCALABILITY PATTERNS:

1. AUTO SCALING
   Automatically add/remove instances

2. LOAD BALANCING
   Distribute traffic across instances

3. STATELESS DESIGN
   No session data in instances

4. CACHING
   Reduce database load

5. ASYNC PROCESSING
   Queue heavy tasks

6. DATABASE SCALING
   Read replicas, sharding

7. CDN
   Cache static content globally

WHEN TO SCALE:

Scale UP when:
├─ CPU > 70%
├─ Memory > 80%
├─ Request queue building up
├─ Response time increasing
└─ Error rate increasing

Scale DOWN when:
├─ CPU < 30%
├─ Memory < 40%
├─ Low traffic
└─ Save costs
```

### Auto Scaling Fundamentals

```
┌────────────────────────────────────────────────────────────────┐
│              AUTO SCALING                                       │
└────────────────────────────────────────────────────────────────┘

AUTO SCALING = Automatically adjust capacity

REAL-WORLD ANALOGY:

Uber Drivers:
├─ Friday night (high demand) → More drivers online
├─ Tuesday morning (low demand) → Fewer drivers
├─ System automatically adjusts
└─ Efficient use of resources

AUTO SCALING COMPONENTS:

1. LAUNCH TEMPLATE/CONFIGURATION
   What to launch (AMI, instance type, security groups)

2. AUTO SCALING GROUP (ASG)
   How many instances (min, max, desired)

3. SCALING POLICIES
   When to scale (rules and triggers)

4. HEALTH CHECKS
   Replace unhealthy instances

AUTO SCALING GROUP:

┌────────────────────────────────────────────────────────────┐
│              Auto Scaling Group                             │
│                                                             │
│  Min: 2  │  Desired: 4  │  Max: 10                        │
│                                                             │
│  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐                  │
│  │ EC2  │  │ EC2  │  │ EC2  │  │ EC2  │                  │
│  │  1   │  │  2   │  │  3   │  │  4   │                  │
│  └──────┘  └──────┘  └──────┘  └──────┘                  │
│                                                             │
│  Load increased → Add instances (up to max)                │
│  Load decreased → Remove instances (down to min)           │
│                                                             │
└────────────────────────────────────────────────────────────┘

SCALING POLICIES:

1. TARGET TRACKING
   Maintain metric at target value
   Example: Keep CPU at 50%

2. STEP SCALING
   Scale by different amounts based on alarm size
   Example: +1 instance if CPU > 70%, +3 if CPU > 90%

3. SIMPLE SCALING
   Add/remove fixed number
   Example: +1 instance when alarm triggers

4. SCHEDULED SCALING
   Scale at specific times
   Example: Scale up weekdays 9am-5pm

5. PREDICTIVE SCALING
   Use ML to forecast demand
   Example: Scale up before predicted traffic spike

SCALING COOLDOWN:

Cooldown Period = Wait time after scaling
├─ Prevents rapid scaling (thrashing)
├─ Let new instances stabilize
└─ Default: 300 seconds

Example:
Time 10:00 - CPU 80% → Scale up (+2 instances)
Time 10:01 - CPU still high → WAIT (cooldown)
Time 10:05 - CPU still high → Can scale again
```

### EC2 Auto Scaling

```
┌────────────────────────────────────────────────────────────────┐
│              EC2 AUTO SCALING                                   │
└────────────────────────────────────────────────────────────────┘

NOTE: Infrastructure (Launch Template, Auto Scaling Group, Scaling Policies) 
defined using Terraform. Application code handles monitoring and lifecycle hooks.

INFRASTRUCTURE SETUP (Terraform):

```hcl
# terraform/autoscaling.tf

# Data source for latest AMI
data "aws_ami" "amazon_linux_2" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }
}

# IAM role for EC2 instances
resource "aws_iam_role" "ec2_autoscaling_role" {
  name = "ec2-autoscaling-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "ec2.amazonaws.com"
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "ec2_cloudwatch" {
  role       = aws_iam_role.ec2_autoscaling_role.name
  policy_arn = "arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy"
}

resource "aws_iam_instance_profile" "ec2_profile" {
  name = "ec2-autoscaling-profile"
  role = aws_iam_role.ec2_autoscaling_role.name
}

# User data script for instance initialization
locals {
  user_data = <<-EOF
    #!/bin/bash
    yum update -y
    yum install -y nodejs npm git

    # Install application
    cd /home/ec2-user
    git clone https://github.com/myapp/api.git
    cd api
    npm install

    # Start application
    npm start
  EOF
}

# Launch Template
resource "aws_launch_template" "web_server" {
  name_prefix   = "web-server-"
  image_id      = data.aws_ami.amazon_linux_2.id
  instance_type = "t3.medium"

  vpc_security_group_ids = [aws_security_group.web_server.id]

  iam_instance_profile {
    arn = aws_iam_instance_profile.ec2_profile.arn
  }

  user_data = base64encode(local.user_data)

  monitoring {
    enabled = true
  }

  tag_specifications {
    resource_type = "instance"
    tags = {
      Name        = "web-server"
      Environment = "production"
      ManagedBy   = "Terraform"
    }
  }

  lifecycle {
    create_before_destroy = true
  }
}

# Auto Scaling Group
resource "aws_autoscaling_group" "web_servers" {
  name                      = "web-servers-asg"
  min_size                  = 2
  max_size                  = 10
  desired_capacity          = 4
  default_cooldown          = 300
  health_check_type         = "ELB"
  health_check_grace_period = 300
  vpc_zone_identifier       = var.private_subnet_ids
  target_group_arns         = [aws_lb_target_group.web.arn]

  launch_template {
    id      = aws_launch_template.web_server.id
    version = "$Latest"
  }

  enabled_metrics = [
    "GroupDesiredCapacity",
    "GroupInServiceInstances",
    "GroupMaxSize",
    "GroupMinSize",
    "GroupPendingInstances",
    "GroupStandbyInstances",
    "GroupTerminatingInstances",
    "GroupTotalInstances"
  ]

  tag {
    key                 = "Name"
    value               = "web-servers-asg"
    propagate_at_launch = true
  }

  tag {
    key                 = "ManagedBy"
    value               = "Terraform"
    propagate_at_launch = true
  }

  lifecycle {
    create_before_destroy = true
  }
}

# Target Tracking Scaling Policy - CPU
resource "aws_autoscaling_policy" "cpu_target_tracking" {
  name                   = "target-tracking-cpu"
  autoscaling_group_name = aws_autoscaling_group.web_servers.name
  policy_type            = "TargetTrackingScaling"

  target_tracking_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ASGAverageCPUUtilization"
    }
    target_value     = 50.0
    scale_in_cooldown  = 300
    scale_out_cooldown = 60
  }
}

# Target Tracking Scaling Policy - ALB Request Count
resource "aws_autoscaling_policy" "request_count_target_tracking" {
  name                   = "target-tracking-requests"
  autoscaling_group_name = aws_autoscaling_group.web_servers.name
  policy_type            = "TargetTrackingScaling"

  target_tracking_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ALBRequestCountPerTarget"
      resource_label         = "${aws_lb.main.arn_suffix}/${aws_lb_target_group.web.arn_suffix}"
    }
    target_value       = 1000.0
    scale_in_cooldown  = 300
    scale_out_cooldown = 60
  }
}

# Step Scaling Policy (Scale Out)
resource "aws_autoscaling_policy" "step_scaling_out" {
  name                   = "step-scaling-cpu-out"
  autoscaling_group_name = aws_autoscaling_group.web_servers.name
  policy_type            = "StepScaling"
  adjustment_type        = "ChangeInCapacity"
  metric_aggregation_type = "Average"

  step_adjustment {
    metric_interval_lower_bound = 0
    metric_interval_upper_bound = 10
    scaling_adjustment          = 1
  }

  step_adjustment {
    metric_interval_lower_bound = 10
    metric_interval_upper_bound = 20
    scaling_adjustment          = 2
  }

  step_adjustment {
    metric_interval_lower_bound = 20
    scaling_adjustment          = 3
  }
}

# CloudWatch Alarm for Step Scaling
resource "aws_cloudwatch_metric_alarm" "cpu_high" {
  alarm_name          = "web-servers-asg-high-cpu"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = 60
  statistic           = "Average"
  threshold           = 70

  dimensions = {
    AutoScalingGroupName = aws_autoscaling_group.web_servers.name
  }

  alarm_actions = [aws_autoscaling_policy.step_scaling_out.arn]
}

# Scheduled Scaling - Scale up morning
resource "aws_autoscaling_schedule" "scale_up_morning" {
  scheduled_action_name  = "scale-up-morning"
  autoscaling_group_name = aws_autoscaling_group.web_servers.name
  recurrence             = "0 8 * * MON-FRI"
  min_size               = 4
  max_size               = 10
  desired_capacity       = 6
}

# Scheduled Scaling - Scale down evening
resource "aws_autoscaling_schedule" "scale_down_evening" {
  scheduled_action_name  = "scale-down-evening"
  autoscaling_group_name = aws_autoscaling_group.web_servers.name
  recurrence             = "0 20 * * MON-FRI"
  min_size               = 2
  max_size               = 10
  desired_capacity       = 2
}

# Scheduled Scaling - Scale down weekend
resource "aws_autoscaling_schedule" "scale_down_weekend" {
  scheduled_action_name  = "scale-down-weekend"
  autoscaling_group_name = aws_autoscaling_group.web_servers.name
  recurrence             = "0 0 * * SAT"
  min_size               = 1
  max_size               = 4
  desired_capacity       = 1
}

# Predictive Scaling Policy
resource "aws_autoscaling_policy" "predictive_scaling" {
  name                   = "predictive-scaling"
  autoscaling_group_name = aws_autoscaling_group.web_servers.name
  policy_type            = "PredictiveScaling"

  predictive_scaling_configuration {
    metric_specification {
      target_value = 50.0
      predefined_metric_pair_specification {
        predefined_metric_type = "ASGCPUUtilization"
      }
    }
    mode                   = "ForecastAndScale"
    scheduling_buffer_time = 600
  }
}

# SNS Topic for notifications
resource "aws_sns_topic" "autoscaling_alerts" {
  name = "autoscaling-alerts"
}

resource "aws_sns_topic_subscription" "email" {
  topic_arn = aws_sns_topic.autoscaling_alerts.arn
  protocol  = "email"
  endpoint  = var.alert_email
}

# Auto Scaling Notifications
resource "aws_autoscaling_notification" "notifications" {
  group_names = [aws_autoscaling_group.web_servers.name]

  notifications = [
    "autoscaling:EC2_INSTANCE_LAUNCH",
    "autoscaling:EC2_INSTANCE_TERMINATE",
    "autoscaling:EC2_INSTANCE_LAUNCH_ERROR",
    "autoscaling:EC2_INSTANCE_TERMINATE_ERROR"
  ]

  topic_arn = aws_sns_topic.autoscaling_alerts.arn
}

# Outputs
output "autoscaling_group_name" {
  value       = aws_autoscaling_group.web_servers.name
  description = "Name of the Auto Scaling Group"
}

output "autoscaling_group_arn" {
  value       = aws_autoscaling_group.web_servers.arn
  description = "ARN of the Auto Scaling Group"
}

output "launch_template_id" {
  value       = aws_launch_template.web_server.id
  description = "ID of the Launch Template"
}
```

LIFECYCLE HOOKS (Terraform):

```hcl
# terraform/lifecycle-hooks.tf

# IAM role for lifecycle hook notifications
resource "aws_iam_role" "lifecycle_hook_role" {
  name = "autoscaling-lifecycle-hook-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "autoscaling.amazonaws.com"
      }
    }]
  })
}

resource "aws_iam_role_policy" "lifecycle_hook_policy" {
  name = "lifecycle-hook-policy"
  role = aws_iam_role.lifecycle_hook_role.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "sns:Publish"
        ]
        Resource = aws_sns_topic.lifecycle_notifications.arn
      }
    ]
  })
}

# SNS Topic for lifecycle notifications
resource "aws_sns_topic" "lifecycle_notifications" {
  name = "asg-lifecycle-notifications"
}

# Lambda function for lifecycle hook processing
resource "aws_lambda_function" "lifecycle_handler" {
  filename      = "lambda/lifecycle-handler.zip"
  function_name = "asg-lifecycle-handler"
  role          = aws_iam_role.lambda_lifecycle_role.arn
  handler       = "index.handler"
  runtime       = "nodejs18.x"
  timeout       = 300

  environment {
    variables = {
      ASG_NAME = aws_autoscaling_group.web_servers.name
    }
  }
}

# SNS subscription to Lambda
resource "aws_sns_topic_subscription" "lifecycle_lambda" {
  topic_arn = aws_sns_topic.lifecycle_notifications.arn
  protocol  = "lambda"
  endpoint  = aws_lambda_function.lifecycle_handler.arn
}

resource "aws_lambda_permission" "sns_invoke" {
  statement_id  = "AllowExecutionFromSNS"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.lifecycle_handler.function_name
  principal     = "sns.amazonaws.com"
  source_arn    = aws_sns_topic.lifecycle_notifications.arn
}

# Lifecycle Hook - Instance Launching
resource "aws_autoscaling_lifecycle_hook" "launching" {
  name                   = "instance-launching-hook"
  autoscaling_group_name = aws_autoscaling_group.web_servers.name
  lifecycle_transition   = "autoscaling:EC2_INSTANCE_LAUNCHING"
  default_result         = "CONTINUE"
  heartbeat_timeout      = 300

  notification_target_arn = aws_sns_topic.lifecycle_notifications.arn
  role_arn                = aws_iam_role.lifecycle_hook_role.arn
}

# Lifecycle Hook - Instance Terminating
resource "aws_autoscaling_lifecycle_hook" "terminating" {
  name                   = "instance-terminating-hook"
  autoscaling_group_name = aws_autoscaling_group.web_servers.name
  lifecycle_transition   = "autoscaling:EC2_INSTANCE_TERMINATING"
  default_result         = "CONTINUE"
  heartbeat_timeout      = 300

  notification_target_arn = aws_sns_topic.lifecycle_notifications.arn
  role_arn                = aws_iam_role.lifecycle_hook_role.arn
}
```

APPLICATION CODE - Lambda Lifecycle Hook Handler (JavaScript):

```javascript
// lambda/lifecycle-handler/index.js
const AWS = require('aws-sdk');
const autoscaling = new AWS.AutoScaling();
const ec2 = new AWS.EC2();

// Lambda handler for lifecycle hooks
exports.handler = async (event) => {
    const message = JSON.parse(event.Records[0].Sns.Message);
    const instanceId = message.EC2InstanceId;
    const lifecycleHookName = message.LifecycleHookName;
    const asgName = message.AutoScalingGroupName;
    const transition = message.LifecycleTransition;
    
    console.log(`Processing ${lifecycleHookName} for instance ${instanceId}`);
    
    try {
        if (transition === 'autoscaling:EC2_INSTANCE_LAUNCHING') {
            // Wait for instance to be ready
            await waitForInstanceReady(instanceId);
            
            // Run custom initialization
            await initializeInstance(instanceId);
            
            console.log('Instance launch preparation complete');
        }
        
        if (transition === 'autoscaling:EC2_INSTANCE_TERMINATING') {
            // Deregister from service discovery
            await deregisterInstance(instanceId);
            
            // Drain connections
            await drainConnections(instanceId);
            
            console.log('Instance termination preparation complete');
        }
        
        // Complete lifecycle action
        await autoscaling.completeLifecycleAction({
            AutoScalingGroupName: asgName,
            LifecycleHookName: lifecycleHookName,
            LifecycleActionResult: 'CONTINUE',
            InstanceId: instanceId
        }).promise();
        
        console.log('Completed lifecycle action successfully');
        
        return {
            statusCode: 200,
            body: JSON.stringify({ message: 'Lifecycle action completed' })
        };
        
    } catch (error) {
        console.error('Error processing lifecycle hook:', error);
        
        // Abandon lifecycle action on error
        await autoscaling.completeLifecycleAction({
            AutoScalingGroupName: asgName,
            LifecycleHookName: lifecycleHookName,
            LifecycleActionResult: 'ABANDON',
            InstanceId: instanceId
        }).promise();
        
        throw error;
    }
};

// Wait for instance to be running and pass status checks
async function waitForInstanceReady(instanceId) {
    console.log(`Waiting for instance ${instanceId} to be ready...`);
    
    const maxAttempts = 30;
    const delaySeconds = 10;
    
    for (let i = 0; i < maxAttempts; i++) {
        const params = { InstanceIds: [instanceId] };
        const result = await ec2.describeInstanceStatus(params).promise();
        
        if (result.InstanceStatuses.length > 0) {
            const status = result.InstanceStatuses[0];
            
            if (status.InstanceState.Name === 'running' &&
                status.InstanceStatus.Status === 'ok' &&
                status.SystemStatus.Status === 'ok') {
                console.log('Instance is ready');
                return;
            }
        }
        
        console.log(`Attempt ${i + 1}/${maxAttempts}: Instance not ready yet`);
        await new Promise(resolve => setTimeout(resolve, delaySeconds * 1000));
    }
    
    throw new Error('Instance did not become ready in time');
}

// Custom initialization logic
async function initializeInstance(instanceId) {
    console.log(`Running custom initialization for ${instanceId}`);
    
    // Example: Register with external service discovery
    // Example: Configure monitoring agents
    // Example: Warm up caches
    
    // Simulate initialization
    await new Promise(resolve => setTimeout(resolve, 5000));
    
    console.log('Initialization complete');
}

// Deregister from service discovery
async function deregisterInstance(instanceId) {
    console.log(`Deregistering instance ${instanceId} from service discovery`);
    
    // Example: Remove from Consul, etcd, etc.
    // Example: Update DNS records
    
    await new Promise(resolve => setTimeout(resolve, 2000));
    
    console.log('Deregistration complete');
}

// Drain active connections
async function drainConnections(instanceId) {
    console.log(`Draining connections for instance ${instanceId}`);
    
    // Example: Wait for active connections to finish
    // Example: Notify load balancer to stop sending traffic
    // Example: Wait for background jobs to complete
    
    const maxWaitSeconds = 120;
    const checkIntervalSeconds = 5;
    const maxChecks = maxWaitSeconds / checkIntervalSeconds;
    
    for (let i = 0; i < maxChecks; i++) {
        const activeConnections = await checkActiveConnections(instanceId);
        
        if (activeConnections === 0) {
            console.log('All connections drained');
            return;
        }
        
        console.log(`${activeConnections} connections still active, waiting...`);
        await new Promise(resolve => setTimeout(resolve, checkIntervalSeconds * 1000));
    }
    
    console.log('Drain timeout reached, proceeding with termination');
}

async function checkActiveConnections(instanceId) {
    // Implement your connection checking logic
    // Could query application metrics, load balancer, etc.
    return 0;
}
```

MONITORING AUTO SCALING (Terraform):

```hcl
# terraform/monitoring.tf

# CloudWatch alarm for low instance count
resource "aws_cloudwatch_metric_alarm" "low_instance_count" {
  alarm_name          = "${aws_autoscaling_group.web_servers.name}-low-instances"
  comparison_operator = "LessThanThreshold"
  evaluation_periods  = 2
  metric_name         = "GroupInServiceInstances"
  namespace           = "AWS/AutoScaling"
  period              = 300
  statistic           = "Average"
  threshold           = 2

  dimensions = {
    AutoScalingGroupName = aws_autoscaling_group.web_servers.name
  }

  alarm_description = "Alert when instances drop below minimum"
  alarm_actions     = [aws_sns_topic.autoscaling_alerts.arn]
}

# CloudWatch alarm for failed scaling
resource "aws_cloudwatch_metric_alarm" "scaling_failed" {
  alarm_name          = "${aws_autoscaling_group.web_servers.name}-scaling-failed"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 1
  metric_name         = "GroupTerminatingInstances"
  namespace           = "AWS/AutoScaling"
  period              = 60
  statistic           = "Sum"
  threshold           = 3

  dimensions = {
    AutoScalingGroupName = aws_autoscaling_group.web_servers.name
  }

  alarm_description = "Alert when multiple instances terminate rapidly"
  alarm_actions     = [aws_sns_topic.autoscaling_alerts.arn]
}

# CloudWatch Dashboard
resource "aws_cloudwatch_dashboard" "autoscaling" {
  dashboard_name = "autoscaling-dashboard"

  dashboard_body = jsonencode({
    widgets = [
      {
        type = "metric"
        properties = {
          metrics = [
            ["AWS/AutoScaling", "GroupDesiredCapacity", { stat = "Average", label = "Desired" }],
            [".", "GroupInServiceInstances", { stat = "Average", label = "In Service" }],
            [".", "GroupMinSize", { stat = "Average", label = "Min" }],
            [".", "GroupMaxSize", { stat = "Average", label = "Max" }]
          ]
          period = 300
          stat   = "Average"
          region = var.aws_region
          title  = "Auto Scaling Group Capacity"
          dimensions = {
            AutoScalingGroupName = aws_autoscaling_group.web_servers.name
          }
        }
      },
      {
        type = "metric"
        properties = {
          metrics = [
            ["AWS/EC2", "CPUUtilization", { stat = "Average" }]
          ]
          period = 300
          stat   = "Average"
          region = var.aws_region
          title  = "Average CPU Utilization"
          dimensions = {
            AutoScalingGroupName = aws_autoscaling_group.web_servers.name
          }
        }
      }
    ]
  })
}
```

APPLICATION CODE - Monitoring and Metrics (JavaScript):

```javascript
// monitoring/asg-monitor.js
const AWS = require('aws-sdk');
const autoscaling = new AWS.AutoScaling({ region: 'us-east-1' });
const cloudwatch = new AWS.CloudWatch({ region: 'us-east-1' });

// Get Auto Scaling activities
async function getScalingActivities(asgName) {
    const params = {
        AutoScalingGroupName: asgName,
        MaxRecords: 20
    };
    
    const result = await autoscaling.describeScalingActivities(params).promise();
    
    result.Activities.forEach(activity => {
        console.log(`${activity.StartTime}: ${activity.Description}`);
        console.log(`Status: ${activity.StatusCode}`);
        if (activity.StatusMessage) {
            console.log(`Message: ${activity.StatusMessage}`);
        }
        console.log('---');
    });
    
    return result.Activities;
}

// Get Auto Scaling Group metrics
async function getASGMetrics(asgName) {
    const metrics = ['GroupDesiredCapacity', 'GroupInServiceInstances', 'GroupMinSize', 'GroupMaxSize'];
    
    for (const metricName of metrics) {
        const params = {
            Namespace: 'AWS/AutoScaling',
            MetricName: metricName,
            Dimensions: [
                {
                    Name: 'AutoScalingGroupName',
                    Value: asgName
                }
            ],
            StartTime: new Date(Date.now() - 3600000), // Last hour
            EndTime: new Date(),
            Period: 300,
            Statistics: ['Average', 'Maximum', 'Minimum']
        };
        
        const result = await cloudwatch.getMetricStatistics(params).promise();
        console.log(`${metricName}:`, result.Datapoints);
    }
}

// Get current ASG status
async function getASGStatus(asgName) {
    const params = {
        AutoScalingGroupNames: [asgName]
    };
    
    const result = await autoscaling.describeAutoScalingGroups(params).promise();
    
    if (result.AutoScalingGroups.length === 0) {
        throw new Error(`Auto Scaling Group ${asgName} not found`);
    }
    
    const asg = result.AutoScalingGroups[0];
    
    return {
        name: asg.AutoScalingGroupName,
        minSize: asg.MinSize,
        maxSize: asg.MaxSize,
        desiredCapacity: asg.DesiredCapacity,
        instanceCount: asg.Instances.length,
        instances: asg.Instances.map(i => ({
            id: i.InstanceId,
            az: i.AvailabilityZone,
            healthStatus: i.HealthStatus,
            lifecycleState: i.LifecycleState
        })),
        healthCheckType: asg.HealthCheckType,
        healthCheckGracePeriod: asg.HealthCheckGracePeriod
    };
}

// Monitor scaling events in real-time
async function monitorScalingEvents(asgName, durationMinutes = 60) {
    console.log(`Monitoring scaling events for ${asgName} for ${durationMinutes} minutes...`);
    
    const endTime = Date.now() + (durationMinutes * 60 * 1000);
    let lastActivityId = null;
    
    while (Date.now() < endTime) {
        const params = {
            AutoScalingGroupName: asgName,
            MaxRecords: 5
        };
        
        const result = await autoscaling.describeScalingActivities(params).promise();
        
        const newActivities = result.Activities.filter(a => 
            !lastActivityId || a.ActivityId !== lastActivityId
        );
        
        if (newActivities.length > 0) {
            newActivities.forEach(activity => {
                console.log(`\n[${new Date(activity.StartTime).toISOString()}]`);
                console.log(`Event: ${activity.Description}`);
                console.log(`Status: ${activity.StatusCode}`);
                console.log(`Cause: ${activity.Cause}`);
            });
            
            lastActivityId = result.Activities[0].ActivityId;
        }
        
        // Wait 30 seconds before checking again
        await new Promise(resolve => setTimeout(resolve, 30000));
    }
    
    console.log('Monitoring complete');
}

// Publish custom metrics for scaling decisions
async function publishCustomMetrics(asgName, metricData) {
    const params = {
        Namespace: 'CustomApp/AutoScaling',
        MetricData: [
            {
                MetricName: 'QueueDepth',
                Value: metricData.queueDepth,
                Unit: 'Count',
                Timestamp: new Date(),
                Dimensions: [
                    {
                        Name: 'AutoScalingGroupName',
                        Value: asgName
                    }
                ]
            },
            {
                MetricName: 'ActiveConnections',
                Value: metricData.activeConnections,
                Unit: 'Count',
                Timestamp: new Date(),
                Dimensions: [
                    {
                        Name: 'AutoScalingGroupName',
                        Value: asgName
                    }
                ]
            }
        ]
    };
    
    await cloudwatch.putMetricData(params).promise();
    console.log('Published custom metrics');
}

// Usage example
(async () => {
    const asgName = 'web-servers-asg';
    
    // Get recent activities
    console.log('Recent scaling activities:');
    await getScalingActivities(asgName);
    
    // Get current status
    console.log('\nCurrent ASG status:');
    const status = await getASGStatus(asgName);
    console.log(JSON.stringify(status, null, 2));
    
    // Get metrics
    console.log('\nASG metrics:');
    await getASGMetrics(asgName);
    
    // Publish custom metrics
    await publishCustomMetrics(asgName, {
        queueDepth: 150,
        activeConnections: 2500
    });
})();
```

AUTO SCALING BEST PRACTICES:

✓ Use target tracking (simplest and most effective)
✓ Set appropriate min/max/desired capacity
✓ Use multiple scaling policies (CPU + requests)
✓ Configure health checks properly
✓ Set reasonable cooldown periods
✓ Use lifecycle hooks for graceful startup/shutdown
✓ Monitor scaling activities
✓ Test scaling policies under load
✓ Use scheduled scaling for predictable patterns
✓ Enable detailed monitoring
✓ Spread across multiple AZs
✓ Use latest generation instance types
✓ Regular review of scaling metrics
```

### Container Auto Scaling (ECS)

```
┌────────────────────────────────────────────────────────────────┐
│              ECS AUTO SCALING                                   │
└────────────────────────────────────────────────────────────────┘

ECS Auto Scaling = Scale containerized applications

NOTE: ECS Service/Cluster infrastructure defined using Terraform.
Application code handles monitoring and custom metrics.

TWO LEVELS OF SCALING:

1. SERVICE AUTO SCALING
   Scale number of tasks (containers)

2. CLUSTER AUTO SCALING  
   Scale underlying EC2 instances

INFRASTRUCTURE SETUP (Terraform):

```hcl
# terraform/ecs-autoscaling.tf

# IAM role for ECS Auto Scaling
resource "aws_iam_role" "ecs_autoscale_role" {
  name = "ecs-autoscale-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "application-autoscaling.amazonaws.com"
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "ecs_autoscale_policy" {
  role       = aws_iam_role.ecs_autoscale_role.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonEC2ContainerServiceAutoscaleRole"
}

# Register ECS service as scalable target
resource "aws_appautoscaling_target" "ecs_service" {
  service_namespace  = "ecs"
  resource_id        = "service/${var.ecs_cluster_name}/${var.ecs_service_name}"
  scalable_dimension = "ecs:service:DesiredCount"
  min_capacity       = 2
  max_capacity       = 10
  role_arn           = aws_iam_role.ecs_autoscale_role.arn
}

# Target Tracking Scaling Policy - CPU
resource "aws_appautoscaling_policy" "ecs_cpu_scaling" {
  name               = "ecs-cpu-scaling"
  service_namespace  = aws_appautoscaling_target.ecs_service.service_namespace
  resource_id        = aws_appautoscaling_target.ecs_service.resource_id
  scalable_dimension = aws_appautoscaling_target.ecs_service.scalable_dimension
  policy_type        = "TargetTrackingScaling"

  target_tracking_scaling_policy_configuration {
    target_value       = 70.0
    scale_in_cooldown  = 300
    scale_out_cooldown = 60

    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageCPUUtilization"
    }
  }
}

# Target Tracking Scaling Policy - Memory
resource "aws_appautoscaling_policy" "ecs_memory_scaling" {
  name               = "ecs-memory-scaling"
  service_namespace  = aws_appautoscaling_target.ecs_service.service_namespace
  resource_id        = aws_appautoscaling_target.ecs_service.resource_id
  scalable_dimension = aws_appautoscaling_target.ecs_service.scalable_dimension
  policy_type        = "TargetTrackingScaling"

  target_tracking_scaling_policy_configuration {
    target_value       = 80.0
    scale_in_cooldown  = 300
    scale_out_cooldown = 60

    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageMemoryUtilization"
    }
  }
}

# Target Tracking Scaling Policy - ALB Request Count
resource "aws_appautoscaling_policy" "ecs_request_scaling" {
  name               = "ecs-request-scaling"
  service_namespace  = aws_appautoscaling_target.ecs_service.service_namespace
  resource_id        = aws_appautoscaling_target.ecs_service.resource_id
  scalable_dimension = aws_appautoscaling_target.ecs_service.scalable_dimension
  policy_type        = "TargetTrackingScaling"

  target_tracking_scaling_policy_configuration {
    target_value       = 1000.0
    scale_in_cooldown  = 300
    scale_out_cooldown = 60

    predefined_metric_specification {
      predefined_metric_type = "ALBRequestCountPerTarget"
      resource_label         = "${var.alb_arn_suffix}/${var.target_group_arn_suffix}"
    }
  }
}

# Custom Metric Scaling Policy
resource "aws_appautoscaling_policy" "ecs_custom_metric" {
  name               = "ecs-custom-metric-scaling"
  service_namespace  = aws_appautoscaling_target.ecs_service.service_namespace
  resource_id        = aws_appautoscaling_target.ecs_service.resource_id
  scalable_dimension = aws_appautoscaling_target.ecs_service.scalable_dimension
  policy_type        = "TargetTrackingScaling"

  target_tracking_scaling_policy_configuration {
    target_value       = 100.0
    scale_in_cooldown  = 300
    scale_out_cooldown = 60

    customized_metric_specification {
      metric_name = "QueueDepth"
      namespace   = "MyApp"
      statistic   = "Average"
      unit        = "Count"

      dimensions {
        name  = "QueueName"
        value = "processing-queue"
      }
    }
  }
}

# ECS Capacity Provider for Cluster Auto Scaling
resource "aws_ecs_capacity_provider" "main" {
  name = "capacity-provider"

  auto_scaling_group_provider {
    auto_scaling_group_arn         = aws_autoscaling_group.ecs_cluster.arn
    managed_termination_protection = "ENABLED"

    managed_scaling {
      status                    = "ENABLED"
      target_capacity           = 80
      minimum_scaling_step_size = 1
      maximum_scaling_step_size = 10
    }
  }
}

# Associate capacity provider with cluster
resource "aws_ecs_cluster_capacity_providers" "main" {
  cluster_name = var.ecs_cluster_name

  capacity_providers = [aws_ecs_capacity_provider.main.name]

  default_capacity_provider_strategy {
    capacity_provider = aws_ecs_capacity_provider.main.name
    weight            = 1
    base              = 2
  }
}

# Outputs
output "ecs_service_scalable_target_id" {
  value       = aws_appautoscaling_target.ecs_service.id
  description = "ID of the ECS scalable target"
}

output "capacity_provider_name" {
  value       = aws_ecs_capacity_provider.main.name
  description = "Name of the capacity provider"
}
```

APPLICATION CODE - ECS Monitoring (JavaScript):

```javascript
// monitoring/ecs-monitor.js
const AWS = require('aws-sdk');
const ecs = new AWS.ECS({ region: 'us-east-1' });
const appscaling = new AWS.ApplicationAutoScaling({ region: 'us-east-1' });
const cloudwatch = new AWS.CloudWatch({ region: 'us-east-1' });

// Get ECS service status
async function getECSServiceStatus(clusterName, serviceName) {
    const params = {
        cluster: clusterName,
        services: [serviceName]
    };
    
    const result = await ecs.describeServices(params).promise();
    
    if (result.services.length === 0) {
        throw new Error(`Service ${serviceName} not found in cluster ${clusterName}`);
    }
    
    const service = result.services[0];
    
    return {
        serviceName: service.serviceName,
        status: service.status,
        desiredCount: service.desiredCount,
        runningCount: service.runningCount,
        pendingCount: service.pendingCount,
        launchType: service.launchType,
        deployments: service.deployments.map(d => ({
            status: d.status,
            desiredCount: d.desiredCount,
            runningCount: d.runningCount,
            createdAt: d.createdAt
        }))
    };
}

// Get ECS task metrics
async function getECSTaskMetrics(clusterName, serviceName) {
    const metrics = [
        'CPUUtilization',
        'MemoryUtilization'
    ];
    
    for (const metricName of metrics) {
        const params = {
            Namespace: 'AWS/ECS',
            MetricName: metricName,
            Dimensions: [
                {
                    Name: 'ClusterName',
                    Value: clusterName
                },
                {
                    Name: 'ServiceName',
                    Value: serviceName
                }
            ],
            StartTime: new Date(Date.now() - 3600000),
            EndTime: new Date(),
            Period: 300,
            Statistics: ['Average', 'Maximum']
        };
        
        const result = await cloudwatch.getMetricStatistics(params).promise();
        console.log(`${metricName}:`, result.Datapoints);
    }
}

// Publish custom metrics for ECS scaling
async function publishECSCustomMetrics(clusterName, serviceName, metricData) {
    const params = {
        Namespace: 'MyApp',
        MetricData: [
            {
                MetricName: 'QueueDepth',
                Value: metricData.queueDepth,
                Unit: 'Count',
                Timestamp: new Date(),
                Dimensions: [
                    {
                        Name: 'ClusterName',
                        Value: clusterName
                    },
                    {
                        Name: 'ServiceName',
                        Value: serviceName
                    }
                ]
            }
        ]
    };
    
    await cloudwatch.putMetricData(params).promise();
    console.log('Published custom ECS metrics');
}

// Get scaling activities
async function getECSScalingActivities(clusterName, serviceName) {
    const resourceId = `service/${clusterName}/${serviceName}`;
    
    const params = {
        ServiceNamespace: 'ecs',
        ResourceId: resourceId,
        ScalableDimension: 'ecs:service:DesiredCount',
        MaxResults: 20
    };
    
    const result = await appscaling.describeScalingActivities(params).promise();
    
    result.ScalingActivities.forEach(activity => {
        console.log(`${activity.StartTime}: ${activity.Description}`);
        console.log(`Status: ${activity.StatusCode}`);
        console.log(`Cause: ${activity.Cause}`);
        console.log('---');
    });
    
    return result.ScalingActivities;
}

// Monitor ECS service scaling
async function monitorECSScaling(clusterName, serviceName, durationMinutes = 60) {
    console.log(`Monitoring ECS service scaling for ${durationMinutes} minutes...`);
    
    const endTime = Date.now() + (durationMinutes * 60 * 1000);
    
    while (Date.now() < endTime) {
        const status = await getECSServiceStatus(clusterName, serviceName);
        
        console.log(`\n[${new Date().toISOString()}]`);
        console.log(`Desired: ${status.desiredCount}, Running: ${status.runningCount}, Pending: ${status.pendingCount}`);
        
        if (status.deployments.length > 1) {
            console.log('Deployment in progress:');
            status.deployments.forEach(d => {
                console.log(`  ${d.status}: ${d.runningCount}/${d.desiredCount}`);
            });
        }
        
        await new Promise(resolve => setTimeout(resolve, 30000));
    }
    
    console.log('Monitoring complete');
}

// Usage example
(async () => {
    const clusterName = 'production-cluster';
    const serviceName = 'api-service';
    
    // Get service status
    console.log('ECS Service Status:');
    const status = await getECSServiceStatus(clusterName, serviceName);
    console.log(JSON.stringify(status, null, 2));
    
    // Get metrics
    console.log('\nECS Service Metrics:');
    await getECSTaskMetrics(clusterName, serviceName);
    
    // Get scaling activities
    console.log('\nScaling Activities:');
    await getECSScalingActivities(clusterName, serviceName);
    
    // Publish custom metrics
    await publishECSCustomMetrics(clusterName, serviceName, {
        queueDepth: 150
    });
})();
```

ECS FARGATE AUTO SCALING (Terraform):

Fargate is serverless, only need to scale tasks (no EC2 management)

```hcl
# terraform/ecs-fargate-autoscaling.tf

# Register Fargate service as scalable target
resource "aws_appautoscaling_target" "fargate_service" {
  service_namespace  = "ecs"
  resource_id        = "service/${var.ecs_cluster_name}/${var.fargate_service_name}"
  scalable_dimension = "ecs:service:DesiredCount"
  min_capacity       = 2
  max_capacity       = 20
}

# CPU Scaling
resource "aws_appautoscaling_policy" "fargate_cpu" {
  name               = "fargate-cpu-scaling"
  service_namespace  = aws_appautoscaling_target.fargate_service.service_namespace
  resource_id        = aws_appautoscaling_target.fargate_service.resource_id
  scalable_dimension = aws_appautoscaling_target.fargate_service.scalable_dimension
  policy_type        = "TargetTrackingScaling"

  target_tracking_scaling_policy_configuration {
    target_value = 70.0

    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageCPUUtilization"
    }
  }
}

# Memory Scaling
resource "aws_appautoscaling_policy" "fargate_memory" {
  name               = "fargate-memory-scaling"
  service_namespace  = aws_appautoscaling_target.fargate_service.service_namespace
  resource_id        = aws_appautoscaling_target.fargate_service.resource_id
  scalable_dimension = aws_appautoscaling_target.fargate_service.scalable_dimension
  policy_type        = "TargetTrackingScaling"

  target_tracking_scaling_policy_configuration {
    target_value = 80.0

    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageMemoryUtilization"
    }
  }
}

# Request Count Scaling
resource "aws_appautoscaling_policy" "fargate_requests" {
  name               = "fargate-request-scaling"
  service_namespace  = aws_appautoscaling_target.fargate_service.service_namespace
  resource_id        = aws_appautoscaling_target.fargate_service.resource_id
  scalable_dimension = aws_appautoscaling_target.fargate_service.scalable_dimension
  policy_type        = "TargetTrackingScaling"

  target_tracking_scaling_policy_configuration {
    target_value = 1000.0

    predefined_metric_specification {
      predefined_metric_type = "ALBRequestCountPerTarget"
      resource_label         = "${var.alb_arn_suffix}/${var.target_group_arn_suffix}"
    }
  }
}
```

ECS AUTO SCALING BEST PRACTICES:

✓ Use Fargate for simplicity (no EC2 management)
✓ Scale on multiple metrics (CPU, memory, requests)
✓ Set appropriate task resource limits
✓ Use capacity providers for EC2-based clusters
✓ Monitor task placement
✓ Use service discovery for dynamic endpoints
✓ Implement graceful shutdown
✓ Use health checks
✓ Test under load
✓ Monitor scaling activities
```

### Lambda Auto Scaling

```
┌────────────────────────────────────────────────────────────────┐
│              LAMBDA AUTO SCALING                                │
└────────────────────────────────────────────────────────────────┘

Lambda Auto Scaling = Automatic and transparent

NOTE: Lambda concurrency configuration defined using Terraform.
Application code handles monitoring and metrics.

KEY CONCEPTS:

1. CONCURRENCY
   Number of function instances running simultaneously

2. RESERVED CONCURRENCY
   Guaranteed capacity for function

3. PROVISIONED CONCURRENCY
   Pre-warmed instances (avoid cold starts)

Lambda automatically scales:
├─ Default: 1000 concurrent executions per region
├─ Can request increase
├─ Scales instantly
└─ No configuration needed

CONCURRENCY TYPES:

Unreserved (Default):
├─ Share account concurrency pool
├─ Best effort
└─ May be throttled if pool exhausted

Reserved:
├─ Dedicated concurrency
├─ Guarantees availability
└─ Prevents other functions from using

Provisioned:
├─ Pre-initialized instances
├─ No cold starts
├─ Auto scales provisioned capacity
└─ More expensive

INFRASTRUCTURE SETUP (Terraform):

```hcl
# terraform/lambda-autoscaling.tf

# Lambda function with reserved concurrency
resource "aws_lambda_function" "api_function" {
  filename      = "lambda/api-function.zip"
  function_name = "api-function"
  role          = aws_iam_role.lambda_role.arn
  handler       = "index.handler"
  runtime       = "nodejs18.x"
  timeout       = 30
  memory_size   = 512

  reserved_concurrent_executions = 100

  environment {
    variables = {
      ENV = "production"
    }
  }
}

# Lambda alias for versioning
resource "aws_lambda_alias" "prod" {
  name             = "prod"
  function_name    = aws_lambda_function.api_function.function_name
  function_version = aws_lambda_function.api_function.version
}

# Provisioned concurrency for alias
resource "aws_lambda_provisioned_concurrency_config" "prod" {
  function_name                     = aws_lambda_function.api_function.function_name
  qualifier                         = aws_lambda_alias.prod.name
  provisioned_concurrent_executions = 10
}

# IAM role for Lambda Auto Scaling
resource "aws_iam_role" "lambda_autoscale_role" {
  name = "lambda-autoscale-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "application-autoscaling.amazonaws.com"
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "lambda_autoscale_policy" {
  role       = aws_iam_role.lambda_autoscale_role.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSLambdaRole"
}

# Register Lambda as scalable target
resource "aws_appautoscaling_target" "lambda_provisioned_concurrency" {
  service_namespace  = "lambda"
  resource_id        = "function:${aws_lambda_function.api_function.function_name}:${aws_lambda_alias.prod.name}"
  scalable_dimension = "lambda:function:ProvisionedConcurrentExecutions"
  min_capacity       = 5
  max_capacity       = 100
  role_arn           = aws_iam_role.lambda_autoscale_role.arn
}

# Target Tracking Scaling Policy
resource "aws_appautoscaling_policy" "lambda_provisioned_concurrency_scaling" {
  name               = "lambda-provisioned-concurrency-scaling"
  service_namespace  = aws_appautoscaling_target.lambda_provisioned_concurrency.service_namespace
  resource_id        = aws_appautoscaling_target.lambda_provisioned_concurrency.resource_id
  scalable_dimension = aws_appautoscaling_target.lambda_provisioned_concurrency.scalable_dimension
  policy_type        = "TargetTrackingScaling"

  target_tracking_scaling_policy_configuration {
    target_value = 0.70

    predefined_metric_specification {
      predefined_metric_type = "LambdaProvisionedConcurrencyUtilization"
    }
  }
}

# Scheduled Scaling - Scale up morning
resource "aws_appautoscaling_scheduled_action" "lambda_scale_up" {
  name               = "lambda-scale-up-morning"
  service_namespace  = aws_appautoscaling_target.lambda_provisioned_concurrency.service_namespace
  resource_id        = aws_appautoscaling_target.lambda_provisioned_concurrency.resource_id
  scalable_dimension = aws_appautoscaling_target.lambda_provisioned_concurrency.scalable_dimension
  schedule           = "cron(0 8 * * ? *)"

  scalable_target_action {
    min_capacity = 20
    max_capacity = 100
  }
}

# Scheduled Scaling - Scale down evening
resource "aws_appautoscaling_scheduled_action" "lambda_scale_down" {
  name               = "lambda-scale-down-evening"
  service_namespace  = aws_appautoscaling_target.lambda_provisioned_concurrency.service_namespace
  resource_id        = aws_appautoscaling_target.lambda_provisioned_concurrency.resource_id
  scalable_dimension = aws_appautoscaling_target.lambda_provisioned_concurrency.scalable_dimension
  schedule           = "cron(0 20 * * ? *)"

  scalable_target_action {
    min_capacity = 5
    max_capacity = 20
  }
}

# CloudWatch alarms for Lambda
resource "aws_cloudwatch_metric_alarm" "lambda_throttles" {
  alarm_name          = "${aws_lambda_function.api_function.function_name}-throttles"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "Throttles"
  namespace           = "AWS/Lambda"
  period              = 60
  statistic           = "Sum"
  threshold           = 10

  dimensions = {
    FunctionName = aws_lambda_function.api_function.function_name
  }

  alarm_description = "Alert when Lambda function is throttled"
  alarm_actions     = [aws_sns_topic.lambda_alerts.arn]
}

resource "aws_cloudwatch_metric_alarm" "lambda_errors" {
  alarm_name          = "${aws_lambda_function.api_function.function_name}-errors"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "Errors"
  namespace           = "AWS/Lambda"
  period              = 60
  statistic           = "Sum"
  threshold           = 5

  dimensions = {
    FunctionName = aws_lambda_function.api_function.function_name
  }

  alarm_description = "Alert when Lambda function has errors"
  alarm_actions     = [aws_sns_topic.lambda_alerts.arn]
}

resource "aws_sns_topic" "lambda_alerts" {
  name = "lambda-alerts"
}

# Outputs
output "lambda_function_arn" {
  value       = aws_lambda_function.api_function.arn
  description = "ARN of the Lambda function"
}

output "lambda_alias_arn" {
  value       = aws_lambda_alias.prod.arn
  description = "ARN of the Lambda alias"
}
```

APPLICATION CODE - Lambda Monitoring (JavaScript):

```javascript
// monitoring/lambda-monitor.js
const AWS = require('aws-sdk');
const lambda = new AWS.Lambda({ region: 'us-east-1' });
const cloudwatch = new AWS.CloudWatch({ region: 'us-east-1' });
const appscaling = new AWS.ApplicationAutoScaling({ region: 'us-east-1' });

// Get Lambda concurrency metrics
async function getLambdaConcurrencyMetrics(functionName) {
    const metrics = [
        'ConcurrentExecutions',
        'ProvisionedConcurrentExecutions',
        'ProvisionedConcurrencyUtilization',
        'UnreservedConcurrentExecutions',
        'Throttles',
        'Errors',
        'Duration'
    ];
    
    for (const metricName of metrics) {
        const params = {
            Namespace: 'AWS/Lambda',
            MetricName: metricName,
            Dimensions: [
                {
                    Name: 'FunctionName',
                    Value: functionName
                }
            ],
            StartTime: new Date(Date.now() - 3600000),
            EndTime: new Date(),
            Period: 300,
            Statistics: ['Average', 'Maximum', 'Sum']
        };
        
        const result = await cloudwatch.getMetricStatistics(params).promise();
        
        if (result.Datapoints.length > 0) {
            console.log(`${metricName}:`);
            result.Datapoints.forEach(dp => {
                console.log(`  ${dp.Timestamp}: ${JSON.stringify(dp)}`);
            });
        }
    }
}

// Get Lambda function configuration
async function getLambdaConfig(functionName) {
    const params = {
        FunctionName: functionName
    };
    
    const result = await lambda.getFunctionConfiguration(params).promise();
    
    return {
        functionName: result.FunctionName,
        runtime: result.Runtime,
        timeout: result.Timeout,
        memorySize: result.MemorySize,
        reservedConcurrency: result.ReservedConcurrentExecutions,
        version: result.Version,
        lastModified: result.LastModified
    };
}

// Get provisioned concurrency config
async function getProvisionedConcurrency(functionName, qualifier) {
    try {
        const params = {
            FunctionName: functionName,
            Qualifier: qualifier
        };
        
        const result = await lambda.getProvisionedConcurrencyConfig(params).promise();
        
        return {
            requestedConcurrency: result.RequestedProvisionedConcurrentExecutions,
            availableConcurrency: result.AvailableProvisionedConcurrentExecutions,
            allocatedConcurrency: result.AllocatedProvisionedConcurrentExecutions,
            status: result.Status,
            lastModified: result.LastModified
        };
    } catch (error) {
        if (error.code === 'ProvisionedConcurrencyConfigNotFoundException') {
            return null;
        }
        throw error;
    }
}

// Monitor Lambda throttles in real-time
async function monitorLambdaThrottles(functionName, durationMinutes = 60) {
    console.log(`Monitoring Lambda throttles for ${durationMinutes} minutes...`);
    
    const endTime = Date.now() + (durationMinutes * 60 * 1000);
    
    while (Date.now() < endTime) {
        const params = {
            Namespace: 'AWS/Lambda',
            MetricName: 'Throttles',
            Dimensions: [
                {
                    Name: 'FunctionName',
                    Value: functionName
                }
            ],
            StartTime: new Date(Date.now() - 300000), // Last 5 minutes
            EndTime: new Date(),
            Period: 60,
            Statistics: ['Sum']
        };
        
        const result = await cloudwatch.getMetricStatistics(params).promise();
        
        if (result.Datapoints.length > 0) {
            const throttles = result.Datapoints.reduce((sum, dp) => sum + dp.Sum, 0);
            
            if (throttles > 0) {
                console.log(`\n[${new Date().toISOString()}]`);
                console.log(`⚠️  ${throttles} throttles detected in last 5 minutes`);
            }
        }
        
        await new Promise(resolve => setTimeout(resolve, 60000));
    }
    
    console.log('Monitoring complete');
}

// Get Lambda scaling activities
async function getLambdaScalingActivities(functionName, alias) {
    const resourceId = `function:${functionName}:${alias}`;
    
    const params = {
        ServiceNamespace: 'lambda',
        ResourceId: resourceId,
        ScalableDimension: 'lambda:function:ProvisionedConcurrentExecutions',
        MaxResults: 20
    };
    
    try {
        const result = await appscaling.describeScalingActivities(params).promise();
        
        result.ScalingActivities.forEach(activity => {
            console.log(`${activity.StartTime}: ${activity.Description}`);
            console.log(`Status: ${activity.StatusCode}`);
            console.log(`Cause: ${activity.Cause}`);
            console.log('---');
        });
        
        return result.ScalingActivities;
    } catch (error) {
        if (error.code === 'ObjectNotFoundException') {
            console.log('No scaling configuration found');
            return [];
        }
        throw error;
    }
}

// Calculate Lambda cost metrics
async function calculateLambdaCosts(functionName, durationHours = 24) {
    const invocationsParams = {
        Namespace: 'AWS/Lambda',
        MetricName: 'Invocations',
        Dimensions: [
            {
                Name: 'FunctionName',
                Value: functionName
            }
        ],
        StartTime: new Date(Date.now() - (durationHours * 3600000)),
        EndTime: new Date(),
        Period: 3600,
        Statistics: ['Sum']
    };
    
    const durationParams = {
        ...invocationsParams,
        MetricName: 'Duration'
    };
    
    const [invocations, duration] = await Promise.all([
        cloudwatch.getMetricStatistics(invocationsParams).promise(),
        cloudwatch.getMetricStatistics(durationParams).promise()
    ]);
    
    const totalInvocations = invocations.Datapoints.reduce((sum, dp) => sum + dp.Sum, 0);
    const avgDuration = duration.Datapoints.reduce((sum, dp) => sum + dp.Sum, 0) / duration.Datapoints.length;
    
    // Get function memory
    const config = await getLambdaConfig(functionName);
    const memoryGB = config.memorySize / 1024;
    
    // AWS Lambda pricing (example rates)
    const costPerRequest = 0.0000002; // $0.20 per 1M requests
    const costPerGBSecond = 0.0000166667; // $0.0000166667 per GB-second
    
    const requestCost = totalInvocations * costPerRequest;
    const computeCost = (totalInvocations * (avgDuration / 1000) * memoryGB) * costPerGBSecond;
    const totalCost = requestCost + computeCost;
    
    return {
        totalInvocations,
        avgDuration,
        memoryGB,
        requestCost,
        computeCost,
        totalCost,
        period: `${durationHours} hours`
    };
}

// Usage example
(async () => {
    const functionName = 'api-function';
    const alias = 'prod';
    
    // Get configuration
    console.log('Lambda Configuration:');
    const config = await getLambdaConfig(functionName);
    console.log(JSON.stringify(config, null, 2));
    
    // Get provisioned concurrency
    console.log('\nProvisioned Concurrency:');
    const provisioned = await getProvisionedConcurrency(functionName, alias);
    console.log(JSON.stringify(provisioned, null, 2));
    
    // Get metrics
    console.log('\nLambda Metrics:');
    await getLambdaConcurrencyMetrics(functionName);
    
    // Get scaling activities
    console.log('\nScaling Activities:');
    await getLambdaScalingActivities(functionName, alias);
    
    // Calculate costs
    console.log('\nCost Analysis (Last 24 hours):');
    const costs = await calculateLambdaCosts(functionName, 24);
    console.log(JSON.stringify(costs, null, 2));
})();
```

LAMBDA CONCURRENCY BEST PRACTICES:

✓ Use provisioned concurrency for latency-sensitive apps
✓ Set reserved concurrency to prevent throttling
✓ Monitor concurrency metrics
✓ Use auto scaling for provisioned concurrency
✓ Consider costs (provisioned concurrency is expensive)
✓ Use aliases for versioning and traffic shifting
✓ Request concurrency limit increase if needed
✓ Implement exponential backoff for throttles
✓ Monitor and set alarms for throttles
✓ Use scheduled scaling for predictable patterns
```

---

**Part 1 Summary:**

✅ **Scalability Fundamentals** - Vertical vs horizontal scaling, metrics  
✅ **EC2 Auto Scaling** - Launch templates, ASG, scaling policies, lifecycle hooks  
✅ **ECS Auto Scaling** - Service and cluster scaling, capacity providers, Fargate  
✅ **Lambda Auto Scaling** - Concurrency management, provisioned capacity

**Next:** Chapter 8 Part 2 - Caching Strategies
