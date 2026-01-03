# Chapter 9: Reliability
## Part 3: Chaos Engineering & Resilience Patterns

### Introduction to Chaos Engineering

```
┌────────────────────────────────────────────────────────────────┐
│                    CHAOS ENGINEERING                            │
└────────────────────────────────────────────────────────────────┘

Chaos Engineering = Intentionally breaking things to learn

REAL-WORLD ANALOGY:

Fire Drills:
├─ Practice evacuating building
├─ Find problems before real emergency
├─ Train people how to respond
└─ Improve procedures

WITHOUT CHAOS ENGINEERING:
├─ Don't know if system can handle failures
├─ Find problems during real outages
├─ Scramble to fix during incident
└─ Long downtime

WITH CHAOS ENGINEERING:
├─ Know system weaknesses
├─ Fix problems proactively
├─ Prepared response procedures
└─ Minimize downtime

THE CHAOS ENGINEERING PRINCIPLES:

1. HYPOTHESIS
   "If we terminate this instance, the system stays up"

2. EXPERIMENT
   Actually terminate the instance

3. OBSERVE
   Monitor metrics, logs, user impact

4. LEARN
   Did hypothesis hold? What broke?

5. IMPROVE
   Fix weaknesses, repeat

FAMOUS EXAMPLE: NETFLIX CHAOS MONKEY

Netflix created "Chaos Monkey" - a tool that randomly 
terminates production instances.

Why?
├─ AWS instances can fail anytime
├─ Better to find issues ourselves
├─ Train teams to handle failures
└─ Build resilient systems

Result:
├─ Netflix rarely has outages
├─ Can handle entire region failures
├─ Automatic recovery
└─ High availability (99.99%+)

TYPES OF CHAOS:

1. RESOURCE CHAOS
   ├─ Terminate instances
   ├─ Fill disk space
   ├─ Exhaust memory
   └─ Saturate CPU

2. NETWORK CHAOS
   ├─ Add latency
   ├─ Drop packets
   ├─ Partition networks
   └─ DNS failures

3. APPLICATION CHAOS
   ├─ Kill processes
   ├─ Corrupt data
   ├─ API errors
   └─ Database failures

4. INFRASTRUCTURE CHAOS
   ├─ Zone failures
   ├─ Region failures
   ├─ Service outages
   └─ Power loss

CHAOS MATURITY MODEL:

Level 0: No chaos testing
├─ Hope everything works
└─ React to failures

Level 1: Manual chaos testing
├─ Occasionally test failures
└─ Development environment only

Level 2: Automated chaos testing
├─ Regular scheduled tests
└─ Staging environment

Level 3: Continuous chaos
├─ Always running in production
├─ Small blast radius
└─ Automated rollback

Level 4: GameDays
├─ Company-wide exercises
├─ Complex scenarios
└─ Practice incident response

WHEN TO DO CHAOS:

START SMALL:
├─ Development environment first
├─ Single service
├─ Small blast radius
└─ Rollback plan ready

THEN EXPAND:
├─ Staging environment
├─ Multiple services
├─ Production (off-peak)
└─ Eventually 24/7

CHAOS ENGINEERING RULES:

1. MINIMIZE BLAST RADIUS
   Limit what can break
   
2. HAVE ROLLBACK PLAN
   Stop experiment immediately if needed
   
3. MONITOR EVERYTHING
   Know what happened
   
4. START SMALL
   Don't take down production first try
   
5. BUILD GRADUALLY
   Increase complexity over time
   
6. AUTOMATE
   Make it repeatable
   
7. SHARE LEARNINGS
   Document and teach

SAFETY MEASURES:

BEFORE CHAOS:
├─ Monitoring in place
├─ Alerts configured
├─ Rollback procedure ready
├─ Team available
└─ Communication plan

DURING CHAOS:
├─ Watch metrics continuously
├─ Ready to abort
├─ Document observations
└─ Note user impact

AFTER CHAOS:
├─ Restore system
├─ Analyze results
├─ Fix issues found
├─ Update runbooks
└─ Share learnings
```

### AWS Fault Injection Simulator (FIS)

```
┌────────────────────────────────────────────────────────────────┐
│              AWS FAULT INJECTION SIMULATOR                      │
└────────────────────────────────────────────────────────────────┘

FIS = Managed chaos engineering service

EXPERIMENT STRUCTURE:

Experiment Template
├─ Actions: What to break
├─ Targets: Which resources
├─ Stop Conditions: When to abort
└─ IAM Role: Permissions

```terraform
# fis-infrastructure.tf

# Variables
variable "environment" {
  description = "Environment name"
  type        = string
  default     = "staging"
}

variable "aws_account_id" {
  description = "AWS Account ID"
  type        = string
}

variable "high_error_rate_alarm_arn" {
  description = "ARN of high error rate CloudWatch alarm"
  type        = string
}

variable "database_down_alarm_arn" {
  description = "ARN of database down CloudWatch alarm"
  type        = string
}

variable "system_unhealthy_alarm_arn" {
  description = "ARN of system unhealthy CloudWatch alarm"
  type        = string
}

variable "disk_full_alarm_arn" {
  description = "ARN of disk full CloudWatch alarm"
  type        = string
}

# IAM Role for FIS
resource "aws_iam_role" "fis_execution" {
  name = "FIS-Execution-Role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Principal = {
          Service = "fis.amazonaws.com"
        }
        Action = "sts:AssumeRole"
      }
    ]
  })

  description = "Role for FIS experiments"

  tags = {
    Purpose     = "Chaos Engineering"
    Environment = var.environment
  }
}

# Attach AWS managed policies
resource "aws_iam_role_policy_attachment" "fis_ec2" {
  role       = aws_iam_role.fis_execution.name
  policy_arn = "arn:aws:iam::aws:policy/AWSFaultInjectionSimulatorEC2Access"
}

resource "aws_iam_role_policy_attachment" "fis_rds" {
  role       = aws_iam_role.fis_execution.name
  policy_arn = "arn:aws:iam::aws:policy/AWSFaultInjectionSimulatorRDSAccess"
}

resource "aws_iam_role_policy_attachment" "fis_ecs" {
  role       = aws_iam_role.fis_execution.name
  policy_arn = "arn:aws:iam::aws:policy/AWSFaultInjectionSimulatorECSAccess"
}

resource "aws_iam_role_policy_attachment" "fis_eks" {
  role       = aws_iam_role.fis_execution.name
  policy_arn = "arn:aws:iam::aws:policy/AWSFaultInjectionSimulatorEKSAccess"
}

resource "aws_iam_role_policy_attachment" "fis_network" {
  role       = aws_iam_role.fis_execution.name
  policy_arn = "arn:aws:iam::aws:policy/AWSFaultInjectionSimulatorNetworkAccess"
}

# Custom policy for SSM
resource "aws_iam_role_policy" "fis_ssm" {
  name = "fis-ssm-access"
  role = aws_iam_role.fis_execution.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "ssm:SendCommand",
          "ssm:GetCommandInvocation",
          "ssm:ListCommands"
        ]
        Resource = "*"
      }
    ]
  })
}

# Experiment 1: Terminate EC2 Instances
resource "aws_fis_experiment_template" "terminate_ec2" {
  description = "Terminate 20% of EC2 instances in Auto Scaling Group"
  role_arn    = aws_iam_role.fis_execution.arn

  stop_condition {
    source = "aws:cloudwatch:alarm"
    value  = var.high_error_rate_alarm_arn
  }

  action {
    name      = "terminate-instances"
    action_id = "aws:ec2:terminate-instances"

    target {
      key   = "Instances"
      value = "target-instances"
    }
  }

  target {
    name           = "target-instances"
    resource_type  = "aws:ec2:instance"
    selection_mode = "PERCENT(20)"

    resource_tag {
      key   = "Environment"
      value = var.environment
    }
  }

  tags = {
    Purpose     = "chaos-engineering"
    Team        = "platform"
    Environment = var.environment
  }
}

# Experiment 2: Network Latency
resource "aws_fis_experiment_template" "network_latency" {
  description = "Add network latency to test resilience"
  role_arn    = aws_iam_role.fis_execution.arn

  stop_condition {
    source = "none"
  }

  action {
    name      = "add-latency"
    action_id = "aws:ssm:send-command"

    parameter {
      key   = "documentArn"
      value = "arn:aws:ssm:us-east-1::document/AWSFIS-Run-Network-Latency"
    }

    parameter {
      key   = "documentParameters"
      value = jsonencode({
        DurationSeconds = "300"
        DelayMilliseconds = "200"
        Interface = "eth0"
      })
    }

    parameter {
      key   = "duration"
      value = "PT5M"
    }

    target {
      key   = "Instances"
      value = "target-instances"
    }
  }

  target {
    name           = "target-instances"
    resource_type  = "aws:ec2:instance"
    selection_mode = "COUNT(1)"

    resource_tag {
      key   = "Environment"
      value = var.environment
    }

    resource_tag {
      key   = "Role"
      value = "api-server"
    }
  }

  tags = {
    Purpose     = "chaos-engineering"
    Environment = var.environment
  }
}

# Experiment 3: RDS Failover
resource "aws_fis_experiment_template" "rds_failover" {
  description = "Force RDS failover to test replica promotion"
  role_arn    = aws_iam_role.fis_execution.arn

  stop_condition {
    source = "aws:cloudwatch:alarm"
    value  = var.database_down_alarm_arn
  }

  action {
    name      = "reboot-db"
    action_id = "aws:rds:reboot-db-instances"

    parameter {
      key   = "forceFailover"
      value = "true"
    }

    target {
      key   = "DBInstances"
      value = "target-db"
    }
  }

  target {
    name           = "target-db"
    resource_type  = "aws:rds:db"
    selection_mode = "COUNT(1)"

    resource_tag {
      key   = "Environment"
      value = var.environment
    }
  }

  tags = {
    Purpose     = "chaos-engineering"
    Environment = var.environment
  }
}

# Experiment 4: CPU Stress Test
resource "aws_fis_experiment_template" "cpu_stress" {
  description = "Stress CPU to 100% for 5 minutes"
  role_arn    = aws_iam_role.fis_execution.arn

  stop_condition {
    source = "aws:cloudwatch:alarm"
    value  = var.system_unhealthy_alarm_arn
  }

  action {
    name      = "cpu-stress"
    action_id = "aws:ssm:send-command"

    parameter {
      key   = "documentArn"
      value = "arn:aws:ssm:us-east-1::document/AWSFIS-Run-CPU-Stress"
    }

    parameter {
      key   = "documentParameters"
      value = jsonencode({
        DurationSeconds = "300"
        CPU = "0"
        LoadPercent = "100"
      })
    }

    parameter {
      key   = "duration"
      value = "PT5M"
    }

    target {
      key   = "Instances"
      value = "target-instances"
    }
  }

  target {
    name           = "target-instances"
    resource_type  = "aws:ec2:instance"
    selection_mode = "COUNT(1)"

    resource_tag {
      key   = "Environment"
      value = var.environment
    }
  }

  tags = {
    Purpose     = "chaos-engineering"
    Environment = var.environment
  }
}

# Experiment 5: Disk I/O Stress
resource "aws_fis_experiment_template" "disk_io_stress" {
  description = "Stress disk I/O"
  role_arn    = aws_iam_role.fis_execution.arn

  stop_condition {
    source = "aws:cloudwatch:alarm"
    value  = var.disk_full_alarm_arn
  }

  action {
    name      = "io-stress"
    action_id = "aws:ssm:send-command"

    parameter {
      key   = "documentArn"
      value = "arn:aws:ssm:us-east-1::document/AWSFIS-Run-IO-Stress"
    }

    parameter {
      key   = "documentParameters"
      value = jsonencode({
        DurationSeconds = "300"
        Workers = "4"
        Percent = "95"
      })
    }

    parameter {
      key   = "duration"
      value = "PT5M"
    }

    target {
      key   = "Instances"
      value = "target-instances"
    }
  }

  target {
    name           = "target-instances"
    resource_type  = "aws:ec2:instance"
    selection_mode = "COUNT(1)"

    resource_tag {
      key   = "Environment"
      value = var.environment
    }
  }

  tags = {
    Purpose     = "chaos-engineering"
    Environment = var.environment
  }
}

# Outputs
output "fis_role_arn" {
  description = "ARN of the FIS execution role"
  value       = aws_iam_role.fis_execution.arn
}

output "experiment_template_ids" {
  description = "Map of experiment template IDs"
  value = {
    terminate_ec2   = aws_fis_experiment_template.terminate_ec2.id
    network_latency = aws_fis_experiment_template.network_latency.id
    rds_failover    = aws_fis_experiment_template.rds_failover.id
    cpu_stress      = aws_fis_experiment_template.cpu_stress.id
    disk_io_stress  = aws_fis_experiment_template.disk_io_stress.id
  }
}
```

```javascript
const AWS = require('aws-sdk');
const fis = new AWS.FIS({ region: 'us-east-1' });
const cloudwatch = new AWS.CloudWatch({ region: 'us-east-1' });

// Run experiment
async function startExperiment(templateId) {
    const params = {
        clientToken: Date.now().toString(),
        experimentTemplateId: templateId,
        tags: {
            StartedBy: 'chaos-team',
            Date: new Date().toISOString()
        }
    };
    
    const result = await fis.startExperiment(params).promise();
    const experimentId = result.experiment.id;
    
    console.log('Started experiment:', experimentId);
    return experimentId;
}

// Monitor experiment
async function monitorExperiment(experimentId) {
    let state = 'initiating';
    
    while (state === 'initiating' || state === 'running') {
        await new Promise(resolve => setTimeout(resolve, 10000)); // Wait 10 seconds
        
        const result = await fis.getExperiment({
            id: experimentId
        }).promise();
        
        state = result.experiment.state.status;
        
        console.log(`Experiment ${experimentId}:`);
        console.log(`  State: ${state}`);
        console.log(`  Actions:`, result.experiment.actions);
        
        if (result.experiment.state.reason) {
            console.log(`  Reason: ${result.experiment.state.reason}`);
        }
    }
    
    console.log(`Experiment completed with state: ${state}`);
}

// Stop experiment
async function stopExperiment(experimentId) {
    await fis.stopExperiment({
        id: experimentId
    }).promise();
    
    console.log('Stopped experiment:', experimentId);
}

// Run chaos experiment with monitoring
async function runChaosExperiment(templateId, description) {
    console.log(`\n${'='.repeat(60)}`);
    console.log(`Starting chaos experiment: ${description}`);
    console.log('='.repeat(60));
    
    // Capture baseline metrics
    console.log('\n1. Capturing baseline metrics...');
    const baselineMetrics = await captureMetrics();
    console.log('Baseline:', baselineMetrics);
    
    // Start experiment
    console.log('\n2. Starting experiment...');
    const experimentId = await startExperiment(templateId);
    
    // Monitor during experiment
    console.log('\n3. Monitoring experiment...');
    await monitorExperiment(experimentId);
    
    // Capture post-experiment metrics
    console.log('\n4. Capturing post-experiment metrics...');
    const postMetrics = await captureMetrics();
    console.log('Post-experiment:', postMetrics);
    
    // Compare metrics
    console.log('\n5. Comparing metrics...');
    const comparison = compareMetrics(baselineMetrics, postMetrics);
    console.log('Changes:', comparison);
    
    console.log('\n' + '='.repeat(60));
    console.log('Experiment completed');
    console.log('='.repeat(60) + '\n');
    
    return {
        experimentId,
        baselineMetrics,
        postMetrics,
        comparison
    };
}

// Capture system metrics
async function captureMetrics() {
    const metrics = {};
    
    // Request count
    const requestCount = await cloudwatch.getMetricStatistics({
        Namespace: 'MyApp',
        MetricName: 'RequestCount',
        StartTime: new Date(Date.now() - 300000),
        EndTime: new Date(),
        Period: 300,
        Statistics: ['Sum']
    }).promise();
    
    metrics.requestCount = requestCount.Datapoints[0]?.Sum || 0;
    
    // Error rate
    const errorCount = await cloudwatch.getMetricStatistics({
        Namespace: 'MyApp',
        MetricName: 'ErrorCount',
        StartTime: new Date(Date.now() - 300000),
        EndTime: new Date(),
        Period: 300,
        Statistics: ['Sum']
    }).promise();
    
    metrics.errorCount = errorCount.Datapoints[0]?.Sum || 0;
    metrics.errorRate = (metrics.errorCount / metrics.requestCount) * 100;
    
    // Latency
    const latency = await cloudwatch.getMetricStatistics({
        Namespace: 'MyApp',
        MetricName: 'RequestDuration',
        StartTime: new Date(Date.now() - 300000),
        EndTime: new Date(),
        Period: 300,
        Statistics: ['Average', 'p99']
    }).promise();
    
    metrics.avgLatency = latency.Datapoints[0]?.Average || 0;
    metrics.p99Latency = latency.Datapoints[0]?.ExtendedStatistics?.p99 || 0;
    
    return metrics;
}

// Compare metrics
function compareMetrics(baseline, current) {
    return {
        requestCountChange: ((current.requestCount - baseline.requestCount) / baseline.requestCount * 100).toFixed(2) + '%',
        errorRateChange: (current.errorRate - baseline.errorRate).toFixed(2) + '%',
        latencyChange: ((current.avgLatency - baseline.avgLatency) / baseline.avgLatency * 100).toFixed(2) + '%',
        p99LatencyChange: ((current.p99Latency - baseline.p99Latency) / baseline.p99Latency * 100).toFixed(2) + '%'
    };
}

// Usage: Run experiments using template IDs from Terraform outputs
(async () => {
    // Get experiment template IDs from Terraform outputs (via environment variables)
    const terminateEC2TemplateId = process.env.FIS_TEMPLATE_TERMINATE_EC2;
    const cpuStressTemplateId = process.env.FIS_TEMPLATE_CPU_STRESS;
    const networkLatencyTemplateId = process.env.FIS_TEMPLATE_NETWORK_LATENCY;
    
    // Run experiment 1: Terminate instances
    await runChaosExperiment(
        terminateEC2TemplateId,
        'Terminate 20% of EC2 instances'
    );
    
    // Run experiment 2: CPU stress
    await runChaosExperiment(
        cpuStressTemplateId,
        'Stress CPU to 100%'
    );
})();
```

FIS AVAILABLE ACTIONS:

```
EC2:
├─ aws:ec2:terminate-instances
├─ aws:ec2:stop-instances
├─ aws:ec2:reboot-instances
└─ aws:ec2:api-insufficient-instance-capacity-error

RDS:
├─ aws:rds:reboot-db-instances
└─ aws:rds:failover-db-cluster

ECS:
├─ aws:ecs:drain-container-instances
└─ aws:ecs:stop-task

SSM (for instance-level chaos):
├─ aws:ssm:send-command
│  ├─ AWSFIS-Run-CPU-Stress
│  ├─ AWSFIS-Run-Memory-Stress
│  ├─ AWSFIS-Run-IO-Stress
│  ├─ AWSFIS-Run-Network-Latency
│  ├─ AWSFIS-Run-Network-Packet-Loss
│  └─ AWSFIS-Run-Kill-Process

Network:
├─ aws:network:disrupt-connectivity
└─ aws:network:route-table-disrupt-cross-region-connectivity

EKS:
├─ aws:eks:terminate-nodegroup-instances
└─ aws:eks:pod-delete
```

FIS BEST PRACTICES:

✓ Start with non-production
✓ Use stop conditions (CloudWatch alarms)
✓ Tag resources for targeting
✓ Limit blast radius (small percentage)
✓ Monitor during experiments
✓ Document results
✓ Run regularly (scheduled)
✓ Automate analysis
✗ Don't run in production without testing
✗ Don't target 100% of resources
✗ Don't run without monitoring
✗ Don't ignore failures
```

### Resilience Patterns

```
┌────────────────────────────────────────────────────────────────┐
│              RESILIENCE PATTERNS                                │
└────────────────────────────────────────────────────────────────┘

Resilience = System continues working despite failures

PATTERN 1: CIRCUIT BREAKER

Like electrical circuit breaker - stops trying when failing

```javascript
class CircuitBreaker {
    constructor(options = {}) {
        this.failureThreshold = options.failureThreshold || 5;
        this.resetTimeout = options.resetTimeout || 60000; // 1 minute
        this.monitoringPeriod = options.monitoringPeriod || 10000; // 10 seconds
        
        this.state = 'CLOSED'; // CLOSED, OPEN, HALF_OPEN
        this.failures = 0;
        this.successes = 0;
        this.nextAttempt = Date.now();
    }
    
    async call(fn) {
        // Check state
        if (this.state === 'OPEN') {
            if (Date.now() < this.nextAttempt) {
                throw new Error('Circuit breaker is OPEN');
            }
            
            // Try to recover
            this.state = 'HALF_OPEN';
            console.log('Circuit breaker entering HALF_OPEN state');
        }
        
        try {
            const result = await fn();
            this.onSuccess();
            return result;
        } catch (error) {
            this.onFailure();
            throw error;
        }
    }
    
    onSuccess() {
        this.failures = 0;
        
        if (this.state === 'HALF_OPEN') {
            console.log('Circuit breaker closing (recovered)');
            this.state = 'CLOSED';
        }
    }
    
    onFailure() {
        this.failures++;
        
        if (this.failures >= this.failureThreshold) {
            console.log('Circuit breaker OPENING (too many failures)');
            this.state = 'OPEN';
            this.nextAttempt = Date.now() + this.resetTimeout;
        }
    }
    
    getState() {
        return {
            state: this.state,
            failures: this.failures,
            nextAttempt: this.state === 'OPEN' ? new Date(this.nextAttempt) : null
        };
    }
}

// Usage with external API
const axios = require('axios');

const externalAPIBreaker = new CircuitBreaker({
    failureThreshold: 3,
    resetTimeout: 30000
});

async function callExternalAPI(data) {
    return await externalAPIBreaker.call(async () => {
        const response = await axios.post('https://api.example.com/data', data, {
            timeout: 5000
        });
        return response.data;
    });
}

// Express middleware
const express = require('express');
const app = express();

app.get('/external-data', async (req, res) => {
    try {
        const data = await callExternalAPI({ query: req.query });
        res.json(data);
    } catch (error) {
        if (error.message === 'Circuit breaker is OPEN') {
            res.status(503).json({
                error: 'Service temporarily unavailable',
                message: 'External service is down, please try again later'
            });
        } else {
            res.status(500).json({ error: 'Internal server error' });
        }
    }
});

// Monitor circuit breaker
setInterval(() => {
    const state = externalAPIBreaker.getState();
    console.log('Circuit breaker state:', state);
}, 10000);

app.listen(3000);
```

CIRCUIT BREAKER STATES:

```
CLOSED (Normal operation):
├─ Requests pass through
├─ Count failures
└─ Open if threshold exceeded

OPEN (Service failing):
├─ Reject all requests immediately
├─ Don't call failing service
└─ Try to recover after timeout

HALF_OPEN (Testing recovery):
├─ Allow one request through
├─ If succeeds → CLOSED
└─ If fails → OPEN
```

PATTERN 2: RETRY WITH BACKOFF

```javascript
// Exponential backoff retry
class RetryPolicy {
    constructor(options = {}) {
        this.maxRetries = options.maxRetries || 3;
        this.initialDelay = options.initialDelay || 1000;
        this.maxDelay = options.maxDelay || 30000;
        this.backoffMultiplier = options.backoffMultiplier || 2;
        this.jitter = options.jitter !== false; // Add randomness
    }
    
    async execute(fn) {
        let lastError;
        
        for (let attempt = 0; attempt <= this.maxRetries; attempt++) {
            try {
                return await fn();
            } catch (error) {
                lastError = error;
                
                // Check if error is retryable
                if (!this.isRetryable(error)) {
                    throw error;
                }
                
                if (attempt < this.maxRetries) {
                    const delay = this.calculateDelay(attempt);
                    console.log(`Attempt ${attempt + 1} failed, retrying in ${delay}ms`);
                    await this.sleep(delay);
                }
            }
        }
        
        throw lastError;
    }
    
    calculateDelay(attempt) {
        // Exponential backoff: delay = initialDelay * (backoffMultiplier ^ attempt)
        let delay = this.initialDelay * Math.pow(this.backoffMultiplier, attempt);
        
        // Cap at max delay
        delay = Math.min(delay, this.maxDelay);
        
        // Add jitter to prevent thundering herd
        if (this.jitter) {
            delay = delay * (0.5 + Math.random() * 0.5);
        }
        
        return Math.floor(delay);
    }
    
    isRetryable(error) {
        // Retry on network errors, timeouts, 5xx errors
        if (error.code === 'ECONNRESET' || 
            error.code === 'ETIMEDOUT' ||
            error.code === 'ENOTFOUND') {
            return true;
        }
        
        if (error.response) {
            const status = error.response.status;
            // Retry on 5xx errors and 429 (rate limit)
            return status >= 500 || status === 429;
        }
        
        return false;
    }
    
    sleep(ms) {
        return new Promise(resolve => setTimeout(resolve, ms));
    }
}

// Usage
const retryPolicy = new RetryPolicy({
    maxRetries: 3,
    initialDelay: 1000,
    backoffMultiplier: 2
});

async function fetchUserData(userId) {
    return await retryPolicy.execute(async () => {
        const response = await axios.get(`https://api.example.com/users/${userId}`, {
            timeout: 5000
        });
        return response.data;
    });
}

// Database retry
const { Pool } = require('pg');
const pool = new Pool();

const dbRetryPolicy = new RetryPolicy({
    maxRetries: 5,
    initialDelay: 500
});

async function queryWithRetry(sql, params) {
    return await dbRetryPolicy.execute(async () => {
        const result = await pool.query(sql, params);
        return result.rows;
    });
}

// Usage
app.get('/users/:id', async (req, res) => {
    try {
        const user = await fetchUserData(req.params.id);
        res.json(user);
    } catch (error) {
        console.error('Failed after retries:', error);
        res.status(500).json({ error: 'Failed to fetch user' });
    }
});
```

RETRY PATTERNS:

```
1. LINEAR BACKOFF
   Delay: 1s, 2s, 3s, 4s
   Simple but can overload

2. EXPONENTIAL BACKOFF
   Delay: 1s, 2s, 4s, 8s
   Better for distributed systems
   
3. EXPONENTIAL WITH JITTER
   Delay: 1s±0.5s, 2s±1s, 4s±2s
   Prevents thundering herd
   
4. FIBONACCI BACKOFF
   Delay: 1s, 1s, 2s, 3s, 5s
   Gradual increase

RETRY BEST PRACTICES:

✓ Set max retries
✓ Use exponential backoff
✓ Add jitter
✓ Only retry transient errors
✓ Set timeouts
✓ Monitor retry rate
✓ Log retry attempts
✗ Don't retry indefinitely
✗ Don't retry client errors (4xx)
✗ Don't retry without backoff
```

PATTERN 3: TIMEOUT

```javascript
// Timeout wrapper
async function withTimeout(promise, timeoutMs) {
    return Promise.race([
        promise,
        new Promise((_, reject) => {
            setTimeout(() => {
                reject(new Error(`Operation timed out after ${timeoutMs}ms`));
            }, timeoutMs);
        })
    ]);
}

// Usage
async function fetchWithTimeout(url) {
    try {
        const response = await withTimeout(
            axios.get(url),
            5000 // 5 second timeout
        );
        return response.data;
    } catch (error) {
        if (error.message.includes('timed out')) {
            console.error('Request timed out');
            throw new Error('Service unavailable');
        }
        throw error;
    }
}

// Database timeout
async function queryWithTimeout(sql, params, timeoutMs = 5000) {
    const client = await pool.connect();
    
    try {
        // Set statement timeout
        await client.query(`SET statement_timeout = ${timeoutMs}`);
        
        const result = await client.query(sql, params);
        return result.rows;
    } finally {
        client.release();
    }
}

// Express request timeout
app.use((req, res, next) => {
    req.setTimeout(30000); // 30 second timeout
    res.setTimeout(30000);
    next();
});
```

PATTERN 4: BULKHEAD

```javascript
// Bulkhead pattern - isolate resources
class Bulkhead {
    constructor(maxConcurrent) {
        this.maxConcurrent = maxConcurrent;
        this.running = 0;
        this.queue = [];
    }
    
    async execute(fn) {
        // Wait for available slot
        await this.acquire();
        
        try {
            return await fn();
        } finally {
            this.release();
        }
    }
    
    async acquire() {
        if (this.running < this.maxConcurrent) {
            this.running++;
            return;
        }
        
        // Wait in queue
        await new Promise(resolve => {
            this.queue.push(resolve);
        });
    }
    
    release() {
        this.running--;
        
        // Process queue
        if (this.queue.length > 0) {
            const resolve = this.queue.shift();
            this.running++;
            resolve();
        }
    }
}

// Separate bulkheads for different resources
const databaseBulkhead = new Bulkhead(10); // Max 10 concurrent DB operations
const externalAPIBulkhead = new Bulkhead(5); // Max 5 concurrent API calls
const s3Bulkhead = new Bulkhead(20); // Max 20 concurrent S3 operations

// Usage
async function queryDatabase(sql, params) {
    return await databaseBulkhead.execute(async () => {
        const result = await pool.query(sql, params);
        return result.rows;
    });
}

async function callExternalAPI(data) {
    return await externalAPIBulkhead.execute(async () => {
        const response = await axios.post('https://api.example.com/data', data);
        return response.data;
    });
}

async function uploadToS3(key, data) {
    return await s3Bulkhead.execute(async () => {
        await s3.putObject({
            Bucket: 'my-bucket',
            Key: key,
            Body: data
        }).promise();
    });
}
```

PATTERN 5: FALLBACK

```javascript
// Fallback pattern
async function getDataWithFallback(userId) {
    try {
        // Try primary source (cache)
        return await getFromCache(userId);
    } catch (error) {
        console.log('Cache failed, trying database');
        
        try {
            // Fallback to database
            const data = await getFromDatabase(userId);
            
            // Update cache
            setCache(userId, data).catch(console.error);
            
            return data;
        } catch (error) {
            console.log('Database failed, returning default');
            
            // Final fallback
            return getDefaultData();
        }
    }
}

// Multi-region fallback
async function fetchFromMultiRegion(key) {
    const regions = ['us-east-1', 'us-west-2', 'eu-west-1'];
    
    for (const region of regions) {
        try {
            const s3 = new AWS.S3({ region });
            const result = await s3.getObject({
                Bucket: 'my-bucket',
                Key: key
            }).promise();
            
            return result.Body;
        } catch (error) {
            console.log(`Failed to fetch from ${region}:`, error.message);
        }
    }
    
    throw new Error('Failed to fetch from all regions');
}
```

PATTERN 6: RATE LIMITING

```javascript
// Rate limiter
class RateLimiter {
    constructor(maxRequests, windowMs) {
        this.maxRequests = maxRequests;
        this.windowMs = windowMs;
        this.requests = new Map();
    }
    
    async checkLimit(key) {
        const now = Date.now();
        const windowStart = now - this.windowMs;
        
        // Get requests in current window
        let userRequests = this.requests.get(key) || [];
        userRequests = userRequests.filter(time => time > windowStart);
        
        if (userRequests.length >= this.maxRequests) {
            const oldestRequest = userRequests[0];
            const resetTime = oldestRequest + this.windowMs;
            const retryAfter = Math.ceil((resetTime - now) / 1000);
            
            throw {
                status: 429,
                message: 'Too many requests',
                retryAfter: retryAfter
            };
        }
        
        // Add current request
        userRequests.push(now);
        this.requests.set(key, userRequests);
        
        // Cleanup old entries
        this.cleanup();
    }
    
    cleanup() {
        const now = Date.now();
        const windowStart = now - this.windowMs;
        
        for (const [key, requests] of this.requests.entries()) {
            const validRequests = requests.filter(time => time > windowStart);
            
            if (validRequests.length === 0) {
                this.requests.delete(key);
            } else {
                this.requests.set(key, validRequests);
            }
        }
    }
}

// Usage
const limiter = new RateLimiter(100, 60000); // 100 requests per minute

app.use(async (req, res, next) => {
    const key = req.ip;
    
    try {
        await limiter.checkLimit(key);
        next();
    } catch (error) {
        res.status(429)
            .header('Retry-After', error.retryAfter)
            .json({ error: error.message });
    }
});

// Token bucket rate limiter
class TokenBucket {
    constructor(capacity, refillRate) {
        this.capacity = capacity;
        this.refillRate = refillRate; // tokens per second
        this.tokens = capacity;
        this.lastRefill = Date.now();
    }
    
    tryConsume(tokens = 1) {
        this.refill();
        
        if (this.tokens >= tokens) {
            this.tokens -= tokens;
            return true;
        }
        
        return false;
    }
    
    refill() {
        const now = Date.now();
        const timePassed = (now - this.lastRefill) / 1000;
        const tokensToAdd = timePassed * this.refillRate;
        
        this.tokens = Math.min(this.capacity, this.tokens + tokensToAdd);
        this.lastRefill = now;
    }
}

// Usage
const bucket = new TokenBucket(10, 1); // 10 tokens, refill 1/sec

app.get('/expensive-operation', async (req, res) => {
    if (!bucket.tryConsume(5)) { // Costs 5 tokens
        return res.status(429).json({ error: 'Rate limit exceeded' });
    }
    
    // Process request
    const result = await expensiveOperation();
    res.json(result);
});
```

COMBINED RESILIENCE EXAMPLE:

```javascript
// Combine all patterns
class ResilientService {
    constructor(options = {}) {
        this.circuitBreaker = new CircuitBreaker({
            failureThreshold: options.failureThreshold || 5,
            resetTimeout: options.resetTimeout || 60000
        });
        
        this.retryPolicy = new RetryPolicy({
            maxRetries: options.maxRetries || 3,
            initialDelay: options.initialDelay || 1000
        });
        
        this.bulkhead = new Bulkhead(options.maxConcurrent || 10);
        this.timeout = options.timeout || 5000;
    }
    
    async call(fn, fallbackFn) {
        return await this.bulkhead.execute(async () => {
            try {
                return await this.circuitBreaker.call(async () => {
                    return await this.retryPolicy.execute(async () => {
                        return await withTimeout(fn(), this.timeout);
                    });
                });
            } catch (error) {
                if (fallbackFn) {
                    console.log('Using fallback');
                    return await fallbackFn();
                }
                throw error;
            }
        });
    }
}

// Usage
const externalService = new ResilientService({
    failureThreshold: 3,
    maxRetries: 3,
    maxConcurrent: 5,
    timeout: 5000
});

app.get('/data/:id', async (req, res) => {
    try {
        const data = await externalService.call(
            // Primary function
            async () => {
                const response = await axios.get(
                    `https://api.example.com/data/${req.params.id}`
                );
                return response.data;
            },
            // Fallback function
            async () => {
                return await getFromCache(req.params.id);
            }
        );
        
        res.json(data);
    } catch (error) {
        res.status(500).json({ error: 'Service unavailable' });
    }
});
```

RESILIENCE BEST PRACTICES:

✓ Use circuit breakers for external services
✓ Retry with exponential backoff
✓ Set timeouts on all operations
✓ Isolate resources with bulkheads
✓ Provide fallbacks
✓ Rate limit incoming requests
✓ Monitor resilience metrics
✓ Test failure scenarios
✗ Don't retry forever
✗ Don't ignore timeouts
✗ Don't share connection pools
✗ Don't forget fallbacks
```

### GameDays and DR Drills

```
┌────────────────────────────────────────────────────────────────┐
│              GAMEDAYS & DR DRILLS                               │
└────────────────────────────────────────────────────────────────┘

GameDay = Simulated disaster to test response

GAMEDAY PLANNING:

1. CHOOSE SCENARIO
   ├─ Database failure
   ├─ Region outage
   ├─ DDoS attack
   ├─ Data corruption
   └─ Key person unavailable

2. SET OBJECTIVES
   ├─ Test recovery procedures
   ├─ Measure RTO/RPO
   ├─ Train team
   └─ Find gaps

3. DEFINE SCOPE
   ├─ Which systems
   ├─ Which team members
   ├─ Time limit
   └─ Success criteria

4. PREPARE
   ├─ Notify stakeholders
   ├─ Schedule off-peak
   ├─ Backup everything
   └─ Communication plan

5. EXECUTE
   ├─ Inject failure
   ├─ Team responds
   ├─ Document actions
   └─ Measure metrics

6. REVIEW
   ├─ What worked
   ├─ What didn't
   ├─ Lessons learned
   └─ Action items

```javascript
// GameDay automation
class GameDay {
    constructor(scenario) {
        this.scenario = scenario;
        this.startTime = null;
        this.events = [];
        this.metrics = {};
    }
    
    async start() {
        console.log(`\n${'='.repeat(60)}`);
        console.log(`GAMEDAY: ${this.scenario.name}`);
        console.log('='.repeat(60));
        console.log(`Objective: ${this.scenario.objective}`);
        console.log(`Duration: ${this.scenario.duration} minutes`);
        console.log('='.repeat(60) + '\n');
        
        this.startTime = Date.now();
        
        // Notify team
        await this.notifyTeam('GameDay started');
        
        // Inject failures
        for (const failure of this.scenario.failures) {
            await this.injectFailure(failure);
        }
        
        // Monitor response
        await this.monitorResponse();
        
        // Generate report
        await this.generateReport();
    }
    
    async injectFailure(failure) {
        console.log(`\n[${this.getElapsedTime()}] Injecting failure: ${failure.description}`);
        
        this.events.push({
            time: Date.now(),
            type: 'failure-injection',
            description: failure.description
        });
        
        // Execute failure
        await failure.execute();
        
        await this.notifyTeam(`⚠️ Failure injected: ${failure.description}`);
    }
    
    async monitorResponse() {
        const endTime = Date.now() + (this.scenario.duration * 60000);
        
        while (Date.now() < endTime) {
            // Capture metrics
            const metrics = await this.captureMetrics();
            
            console.log(`\n[${this.getElapsedTime()}] Current metrics:`, metrics);
            
            // Check if recovered
            if (this.isRecovered(metrics)) {
                const recoveryTime = Date.now() - this.startTime;
                console.log(`\n✅ System recovered in ${recoveryTime / 1000}s`);
                
                this.metrics.recoveryTime = recoveryTime;
                break;
            }
            
            await new Promise(resolve => setTimeout(resolve, 30000)); // Check every 30s
        }
        
        if (!this.metrics.recoveryTime) {
            console.log(`\n❌ System did not recover within ${this.scenario.duration} minutes`);
        }
    }
    
    async captureMetrics() {
        // Capture system health metrics
        const metrics = {
            timestamp: Date.now(),
            availability: await this.checkAvailability(),
            latency: await this.checkLatency(),
            errorRate: await this.checkErrorRate(),
            throughput: await this.checkThroughput()
        };
        
        return metrics;
    }
    
    async checkAvailability() {
        try {
            const response = await axios.get('https://myapp.example.com/health', {
                timeout: 5000
            });
            return response.status === 200;
        } catch (error) {
            return false;
        }
    }
    
    async checkLatency() {
        const start = Date.now();
        try {
            await axios.get('https://myapp.example.com/api/test');
            return Date.now() - start;
        } catch (error) {
            return null;
        }
    }
    
    async checkErrorRate() {
        const cloudwatch = new AWS.CloudWatch({ region: 'us-east-1' });
        
        const result = await cloudwatch.getMetricStatistics({
            Namespace: 'MyApp',
            MetricName: 'ErrorRate',
            StartTime: new Date(Date.now() - 300000),
            EndTime: new Date(),
            Period: 300,
            Statistics: ['Average']
        }).promise();
        
        return result.Datapoints[0]?.Average || 0;
    }
    
    async checkThroughput() {
        const cloudwatch = new AWS.CloudWatch({ region: 'us-east-1' });
        
        const result = await cloudwatch.getMetricStatistics({
            Namespace: 'MyApp',
            MetricName: 'RequestCount',
            StartTime: new Date(Date.now() - 300000),
            EndTime: new Date(),
            Period: 300,
            Statistics: ['Sum']
        }).promise();
        
        return result.Datapoints[0]?.Sum || 0;
    }
    
    isRecovered(metrics) {
        return metrics.availability && 
               metrics.errorRate < 1 && 
               metrics.latency < 1000;
    }
    
    async notifyTeam(message) {
        // Send to Slack
        await axios.post(process.env.SLACK_WEBHOOK, {
            text: `[GameDay] ${message}`
        });
    }
    
    getElapsedTime() {
        const elapsed = Date.now() - this.startTime;
        const minutes = Math.floor(elapsed / 60000);
        const seconds = Math.floor((elapsed % 60000) / 1000);
        return `${minutes}m ${seconds}s`;
    }
    
    async generateReport() {
        console.log(`\n${'='.repeat(60)}`);
        console.log('GAMEDAY REPORT');
        console.log('='.repeat(60));
        console.log(`Scenario: ${this.scenario.name}`);
        console.log(`Duration: ${this.getElapsedTime()}`);
        console.log(`Recovery Time: ${this.metrics.recoveryTime ? this.metrics.recoveryTime / 1000 + 's' : 'Did not recover'}`);
        console.log(`\nEvents:`);
        
        for (const event of this.events) {
            const time = new Date(event.time).toISOString();
            console.log(`  ${time}: ${event.description}`);
        }
        
        console.log('='.repeat(60) + '\n');
        
        // Send report
        await this.notifyTeam(`GameDay completed. Recovery time: ${this.metrics.recoveryTime ? this.metrics.recoveryTime / 1000 + 's' : 'Did not recover'}`);
    }
}

// Define scenarios
const scenarios = {
    databaseFailure: {
        name: 'Database Failover',
        objective: 'Test RDS automatic failover to standby',
        duration: 10,
        failures: [
            {
                description: 'Reboot RDS primary with failover',
                execute: async () => {
                    const rds = new AWS.RDS({ region: 'us-east-1' });
                    await rds.rebootDBInstance({
                        DBInstanceIdentifier: 'mydb-primary',
                        ForceFailover: true
                    }).promise();
                }
            }
        ]
    },
    
    ec2Termination: {
        name: 'EC2 Instance Failure',
        objective: 'Test Auto Scaling Group recovery',
        duration: 15,
        failures: [
            {
                description: 'Terminate 50% of EC2 instances',
                execute: async () => {
                    const ec2 = new AWS.EC2({ region: 'us-east-1' });
                    
                    // Get instances
                    const instances = await ec2.describeInstances({
                        Filters: [
                            { Name: 'tag:Environment', Values: ['production'] },
                            { Name: 'instance-state-name', Values: ['running'] }
                        ]
                    }).promise();
                    
                    const instanceIds = instances.Reservations
                        .flatMap(r => r.Instances)
                        .map(i => i.InstanceId);
                    
                    // Terminate half
                    const toTerminate = instanceIds.slice(0, Math.ceil(instanceIds.length / 2));
                    
                    await ec2.terminateInstances({
                        InstanceIds: toTerminate
                    }).promise();
                    
                    console.log(`Terminated ${toTerminate.length} instances:`, toTerminate);
                }
            }
        ]
    },
    
    regionFailure: {
        name: 'Region Failure',
        objective: 'Test multi-region failover',
        duration: 30,
        failures: [
            {
                description: 'Simulate us-east-1 region failure',
                execute: async () => {
                    // Update Route 53 health checks to fail
                    const route53 = new AWS.Route53();
                    
                    // Disable primary region endpoints
                    console.log('Failing over to secondary region...');
                }
            }
        ]
    },
    
    networkLatency: {
        name: 'Network Latency',
        objective: 'Test system under network degradation',
        duration: 20,
        failures: [
            {
                description: 'Add 500ms latency to database connections',
                execute: async () => {
                    // Use FIS to inject latency
                    const fis = new AWS.FIS({ region: 'us-east-1' });
                    
                    await fis.startExperiment({
                        clientToken: Date.now().toString(),
                        experimentTemplateId: 'EXT-network-latency'
                    }).promise();
                }
            }
        ]
    },
    
    highTraffic: {
        name: 'Traffic Spike',
        objective: 'Test auto-scaling under load',
        duration: 15,
        failures: [
            {
                description: 'Generate 10x normal traffic',
                execute: async () => {
                    // Start load test
                    console.log('Starting load test...');
                    
                    const loadTest = require('artillery');
                    // Configure and run load test
                }
            }
        ]
    }
};

// Run GameDay
(async () => {
    const gameday = new GameDay(scenarios.databaseFailure);
    await gameday.start();
})();
```

GAMEDAY SCENARIOS:

1. **Database Failover**
   - Terminate primary database
   - Test failover to replica
   - Measure downtime

2. **Instance Failure**
   - Terminate multiple instances
   - Test Auto Scaling recovery
   - Check health checks

3. **Region Outage**
   - Simulate region failure
   - Test multi-region failover
   - Verify data replication

4. **Network Issues**
   - Add latency
   - Drop packets
   - Test timeouts and retries

5. **Dependency Failure**
   - External API down
   - Test circuit breakers
   - Verify fallbacks

6. **High Traffic**
   - Load test
   - Test auto-scaling
   - Find bottlenecks

7. **Data Corruption**
   - Corrupt database records
   - Test backup restore
   - Verify data integrity

GAMEDAY BEST PRACTICES:

✓ Schedule regularly (quarterly)
✓ Rotate scenarios
✓ Include all team members
✓ Use production-like environment
✓ Document everything
✓ Share learnings company-wide
✓ Create action items
✓ Track improvements
✗ Don't skip post-mortem
✗ Don't blame individuals
✗ Don't forget to fix issues found
✗ Don't run same scenario every time
```

---

**Part 3 Summary:**

✅ **Chaos Engineering Principles** - Hypothesis-driven failure injection, Netflix Chaos Monkey, chaos maturity model  
✅ **AWS Fault Injection Simulator** - Experiment templates, EC2/RDS/ECS chaos, CPU/memory/disk stress, network latency  
✅ **Resilience Patterns** - Circuit breaker, retry with backoff, timeouts, bulkhead, fallback, rate limiting  
✅ **Combined Resilience** - Multi-pattern implementation for robust services  
✅ **GameDays** - Disaster recovery drills, automated failure injection, team training

**Next:** Chapter 10 - High Availability
