# Chapter 7: Security
## Part 3: Encryption and Secrets Management

### Introduction to Encryption

```
┌────────────────────────────────────────────────────────────────┐
│                    ENCRYPTION                                   │
└────────────────────────────────────────────────────────────────┘

ENCRYPTION = Transform data into unreadable format

REAL-WORLD ANALOGY:

Safe Deposit Box:
├─ Put valuables in box (encryption)
├─ Lock it with key
├─ Only key holder can open (decryption)
├─ Even bank can't see contents
└─ If stolen, useless without key

WHY ENCRYPT?

1. CONFIDENTIALITY
   Keep data private from unauthorized access

2. COMPLIANCE
   GDPR, HIPAA, PCI-DSS require encryption

3. BREACH PROTECTION
   Stolen encrypted data is useless

4. TRUST
   Users trust you with their data

ENCRYPTION BASICS:

Plaintext → Encryption Algorithm + Key → Ciphertext
Ciphertext → Decryption Algorithm + Key → Plaintext

Example:
"Hello World" → Encrypt → "x8$kL#9mP2q" → Decrypt → "Hello World"

TWO TYPES OF ENCRYPTION:

1. SYMMETRIC (Same key for encrypt/decrypt)
   ├─ Fast
   ├─ Simple
   ├─ Key distribution problem
   └─ Examples: AES, DES, 3DES

2. ASYMMETRIC (Different keys)
   ├─ Public key (encrypt)
   ├─ Private key (decrypt)
   ├─ Slower
   ├─ Solves key distribution
   └─ Examples: RSA, ECC

SYMMETRIC ENCRYPTION:

┌──────────┐                              ┌──────────┐
│  Alice   │                              │   Bob    │
└────┬─────┘                              └────┬─────┘
     │                                         │
     │ Shared Secret Key: "abc123"             │
     │                                         │
     │ Encrypt("Hello") with "abc123"          │
     │ = "x8$kL"                               │
     │                                         │
     │ Send "x8$kL" ─────────────────────────> │
     │                                         │
     │                 Decrypt("x8$kL")        │
     │                 with "abc123"           │
     │                 = "Hello"               │

Problem: How to share the key securely?

ASYMMETRIC ENCRYPTION:

┌──────────┐                              ┌──────────┐
│  Alice   │                              │   Bob    │
└────┬─────┘                              └────┬─────┘
     │                                         │
     │                        Bob's Public Key │
     │ <────────────────────────────────────── │
     │                                         │
     │ Encrypt("Hello") with Bob's public key  │
     │ = "x8$kL"                               │
     │                                         │
     │ Send "x8$kL" ─────────────────────────> │
     │                                         │
     │                 Decrypt("x8$kL")        │
     │                 with Bob's private key  │
     │                 = "Hello"               │

Benefit: Public key can be shared openly

ENCRYPTION AT REST vs IN TRANSIT:

AT REST (Stored Data):
├─ Database encryption
├─ File encryption
├─ Disk encryption
└─ Backup encryption

IN TRANSIT (Moving Data):
├─ HTTPS/TLS
├─ VPN
├─ SSH
└─ Encrypted APIs

HASHING vs ENCRYPTION:

HASHING (One-way):
├─ Can't reverse
├─ Same input = same output
├─ For passwords, integrity checks
└─ Examples: SHA-256, bcrypt

ENCRYPTION (Two-way):
├─ Can reverse with key
├─ For protecting data you need to read
└─ Examples: AES, RSA
```

### TLS/SSL and HTTPS

```
┌────────────────────────────────────────────────────────────────┐
│              TLS/SSL & HTTPS                                    │
└────────────────────────────────────────────────────────────────┘

TLS = Transport Layer Security
SSL = Secure Sockets Layer (older, deprecated)

HTTPS = HTTP + TLS

REAL-WORLD ANALOGY:

Sealed Envelope:
├─ Put letter in envelope (encryption)
├─ Seal it (integrity)
├─ Check return address (authentication)
└─ Postal service can't read contents

TLS provides:
1. ENCRYPTION - Data can't be read
2. INTEGRITY - Data can't be modified
3. AUTHENTICATION - Verify server identity

HOW TLS WORKS:

TLS HANDSHAKE:

┌──────────┐                              ┌──────────┐
│ Client   │                              │ Server   │
└────┬─────┘                              └────┬─────┘
     │                                         │
     │ 1. ClientHello                          │
     │    (Supported ciphers, TLS versions)    │
     ├────────────────────────────────────────>│
     │                                         │
     │                          2. ServerHello │
     │                   (Selected cipher, etc)│
     │                         3. Certificate  │
     │                         4. ServerDone   │
     │<────────────────────────────────────────┤
     │                                         │
     │ 5. Verify certificate                   │
     │                                         │
     │ 6. ClientKeyExchange                    │
     │    (Encrypted pre-master secret)        │
     │ 7. ChangeCipherSpec                     │
     │ 8. Finished                             │
     ├────────────────────────────────────────>│
     │                                         │
     │                    9. ChangeCipherSpec  │
     │                    10. Finished         │
     │<────────────────────────────────────────┤
     │                                         │
     │ 11. Encrypted data exchange             │
     │<───────────────────────────────────────>│

Steps:
1. Client says hello, lists capabilities
2. Server picks cipher suite
3. Server sends SSL certificate
4. Client verifies certificate
5. Exchange keys securely
6. Start encrypted communication

SSL CERTIFICATE:

Certificate contains:
├─ Domain name
├─ Company information
├─ Public key
├─ Expiration date
└─ Signature from Certificate Authority (CA)

Certificate Authority (CA):
├─ Trusted organization
├─ Verifies domain ownership
├─ Signs certificates
└─ Examples: Let's Encrypt, DigiCert, Comodo

CERTIFICATE VALIDATION:

1. Check certificate signature (CA signed it)
2. Check domain matches
3. Check not expired
4. Check not revoked (CRL/OCSP)
5. Check CA is trusted

IMPLEMENTING HTTPS IN NODE.JS:

```javascript
const https = require('https');
const fs = require('fs');
const express = require('express');

const app = express();

// Load SSL certificate and key
const options = {
    key: fs.readFileSync('path/to/private-key.pem'),
    cert: fs.readFileSync('path/to/certificate.pem'),
    ca: fs.readFileSync('path/to/ca-bundle.pem') // Optional, for intermediate certs
};

// Routes
app.get('/', (req, res) => {
    res.send('Secure HTTPS connection!');
});

// Create HTTPS server
const server = https.createServer(options, app);

server.listen(443, () => {
    console.log('HTTPS Server running on port 443');
});

// Redirect HTTP to HTTPS
const http = require('http');

http.createServer((req, res) => {
    res.writeHead(301, { 
        Location: `https://${req.headers.host}${req.url}` 
    });
    res.end();
}).listen(80);
```

GENERATE SELF-SIGNED CERTIFICATE (FOR DEVELOPMENT):

```javascript
// generate-cert.js
const { execSync } = require('child_process');

// Generate private key
execSync('openssl genrsa -out key.pem 2048');

// Generate certificate signing request
execSync('openssl req -new -key key.pem -out csr.pem -subj "/C=US/ST=State/L=City/O=Organization/CN=localhost"');

// Generate self-signed certificate
execSync('openssl x509 -req -days 365 -in csr.pem -signkey key.pem -out cert.pem');

console.log('Certificate generated successfully!');
```

For production, use Let's Encrypt:

```bash
# Install certbot
sudo apt-get install certbot

# Get certificate
sudo certbot certonly --standalone -d example.com -d www.example.com

# Certificate files will be at:
# /etc/letsencrypt/live/example.com/fullchain.pem
# /etc/letsencrypt/live/example.com/privkey.pem
```

ENFORCE HTTPS IN EXPRESS:

```javascript
// Middleware to enforce HTTPS
function requireHTTPS(req, res, next) {
    if (!req.secure && req.get('x-forwarded-proto') !== 'https' && process.env.NODE_ENV === 'production') {
        return res.redirect(301, `https://${req.get('host')}${req.url}`);
    }
    next();
}

app.use(requireHTTPS);

// Security headers
const helmet = require('helmet');

app.use(helmet({
    strictTransportSecurity: {
        maxAge: 31536000, // 1 year
        includeSubDomains: true,
        preload: true
    },
    contentSecurityPolicy: {
        directives: {
            defaultSrc: ["'self'"],
            styleSrc: ["'self'", "'unsafe-inline'"],
            scriptSrc: ["'self'"],
            imgSrc: ["'self'", "data:", "https:"]
        }
    }
}));
```

AWS CERTIFICATE MANAGER (ACM):

Terraform infrastructure for SSL/TLS certificates

```hcl
# terraform/acm.tf

# Variables
variable "domain_name" {
  description = "Domain name for certificate"
  type        = string
  default     = "example.com"
}

variable "route53_zone_id" {
  description = "Route53 hosted zone ID for DNS validation"
  type        = string
}

# Request ACM Certificate
resource "aws_acm_certificate" "main" {
  domain_name               = var.domain_name
  subject_alternative_names = ["*.${var.domain_name}"]
  validation_method         = "DNS"
  
  lifecycle {
    create_before_destroy = true
  }
  
  tags = {
    Name        = "${var.domain_name}-certificate"
    Environment = "production"
    ManagedBy   = "terraform"
  }
}

# DNS validation records
resource "aws_route53_record" "cert_validation" {
  for_each = {
    for dvo in aws_acm_certificate.main.domain_validation_options : dvo.domain_name => {
      name   = dvo.resource_record_name
      record = dvo.resource_record_value
      type   = dvo.resource_record_type
    }
  }
  
  allow_overwrite = true
  name            = each.value.name
  records         = [each.value.record]
  ttl             = 60
  type            = each.value.type
  zone_id         = var.route53_zone_id
}

# Wait for certificate validation
resource "aws_acm_certificate_validation" "main" {
  certificate_arn         = aws_acm_certificate.main.arn
  validation_record_fqdns = [for record in aws_route53_record.cert_validation : record.fqdn]
}

# Application Load Balancer
resource "aws_lb" "main" {
  name               = "app-load-balancer"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = var.public_subnet_ids
  
  enable_deletion_protection = true
  enable_http2              = true
  enable_cross_zone_load_balancing = true
  
  tags = {
    Name = "app-alb"
  }
}

# HTTPS Listener with certificate
resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.main.arn
  port              = 443
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS-1-2-2017-01"
  certificate_arn   = aws_acm_certificate_validation.main.certificate_arn
  
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}

# HTTP listener (redirect to HTTPS)
resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.main.arn
  port              = 80
  protocol          = "HTTP"
  
  default_action {
    type = "redirect"
    
    redirect {
      port        = "443"
      protocol    = "HTTPS"
      status_code = "HTTP_301"
    }
  }
}

# Target group
resource "aws_lb_target_group" "app" {
  name     = "app-target-group"
  port     = 3000
  protocol = "HTTP"
  vpc_id   = var.vpc_id
  
  health_check {
    enabled             = true
    healthy_threshold   = 2
    interval            = 30
    matcher             = "200"
    path                = "/health"
    port                = "traffic-port"
    protocol            = "HTTP"
    timeout             = 5
    unhealthy_threshold = 2
  }
  
  tags = {
    Name = "app-target-group"
  }
}

# Security group for ALB
resource "aws_security_group" "alb" {
  name        = "alb-security-group"
  description = "Security group for Application Load Balancer"
  vpc_id      = var.vpc_id
  
  ingress {
    description = "HTTP from internet"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  ingress {
    description = "HTTPS from internet"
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
  
  tags = {
    Name = "alb-sg"
  }
}

# Outputs
output "certificate_arn" {
  description = "ARN of the ACM certificate"
  value       = aws_acm_certificate.main.arn
}

output "load_balancer_dns" {
  description = "DNS name of the load balancer"
  value       = aws_lb.main.dns_name
}

output "load_balancer_arn" {
  description = "ARN of the load balancer"
  value       = aws_lb.main.arn
}
```

Application code to get certificate information:

```javascript
const AWS = require('aws-sdk');
const acm = new AWS.ACM({ region: 'us-east-1' });

// Get certificate details (application monitoring/checking)
async function getCertificateDetails(certificateArn) {
    try {
        const result = await acm.describeCertificate({
            CertificateArn: certificateArn
        }).promise();
        
        const cert = result.Certificate;
        
        return {
            domain: cert.DomainName,
            status: cert.Status,
            issuedAt: cert.IssuedAt,
            notBefore: cert.NotBefore,
            notAfter: cert.NotAfter,
            daysUntilExpiry: Math.floor((new Date(cert.NotAfter) - new Date()) / (1000 * 60 * 60 * 24)),
            inUse: cert.InUseBy.length > 0
        };
    } catch (error) {
        console.error('Error getting certificate details:', error);
        throw error;
    }
}

// Monitor certificate expiration (application monitoring)
async function checkCertificateExpiration(certificateArn, warningDays = 30) {
    const details = await getCertificateDetails(certificateArn);
    
    if (details.daysUntilExpiry <= warningDays) {
        console.warn(`⚠️ Certificate expires in ${details.daysUntilExpiry} days!`);
        // Send alert (SNS, Slack, PagerDuty, etc.)
        return { needsRenewal: true, daysRemaining: details.daysUntilExpiry };
    }
    
    console.log(`✓ Certificate valid for ${details.daysUntilExpiry} more days`);
    return { needsRenewal: false, daysRemaining: details.daysUntilExpiry };
}

// List all certificates (for monitoring dashboard)
async function listAllCertificates() {
    try {
        const result = await acm.listCertificates({
            CertificateStatuses: ['ISSUED', 'PENDING_VALIDATION', 'EXPIRED']
        }).promise();
        
        const certificates = await Promise.all(
            result.CertificateSummaryList.map(async (cert) => {
                const details = await getCertificateDetails(cert.CertificateArn);
                return details;
            })
        );
        
        return certificates;
    } catch (error) {
        console.error('Error listing certificates:', error);
        throw error;
    }
}

// Usage in monitoring application
(async () => {
    const certificateArn = process.env.CERTIFICATE_ARN;
    
    // Check expiration
    const status = await checkCertificateExpiration(certificateArn, 30);
    
    if (status.needsRenewal) {
        // Trigger renewal workflow or alert
        console.log('Initiating certificate renewal process...');
    }
    
    // Get all certificates for dashboard
    const allCerts = await listAllCertificates();
    console.log('All certificates:', allCerts);
})();
```

TLS BEST PRACTICES:

✓ Use TLS 1.2 or higher (TLS 1.3 preferred)
✓ Disable SSL 2.0, SSL 3.0, TLS 1.0, TLS 1.1
✓ Use strong cipher suites
✓ Enable HSTS (HTTP Strict Transport Security)
✓ Use certificate from trusted CA
✓ Renew certificates before expiration
✓ Use 2048-bit or 4096-bit keys
✓ Enable OCSP stapling
✓ Test with SSL Labs (ssllabs.com/ssltest)
✓ Monitor certificate expiration
```

### Encryption at Rest

```
┌────────────────────────────────────────────────────────────────┐
│              ENCRYPTION AT REST                                 │
└────────────────────────────────────────────────────────────────┘

Encryption at rest = Encrypt stored data

WHAT TO ENCRYPT:

✓ Databases
✓ Files/documents
✓ Backups
✓ Log files
✓ Disk volumes
✓ Object storage (S3)
✓ Configuration files

DATABASE ENCRYPTION:

Types:
1. Transparent Data Encryption (TDE)
   Encrypts entire database automatically

2. Column-level encryption
   Encrypt specific sensitive columns

3. Application-level encryption
   Encrypt before storing

POSTGRES ENCRYPTION:

```javascript
const { Client } = require('pg');
const crypto = require('crypto');

class EncryptedDatabase {
    constructor() {
        this.client = new Client({
            host: process.env.DB_HOST,
            database: process.env.DB_NAME,
            user: process.env.DB_USER,
            password: process.env.DB_PASSWORD,
            ssl: { rejectUnauthorized: false }
        });
        
        this.algorithm = 'aes-256-gcm';
        this.key = Buffer.from(process.env.ENCRYPTION_KEY, 'hex');
    }
    
    async connect() {
        await this.client.connect();
    }
    
    // Encrypt data
    encrypt(text) {
        const iv = crypto.randomBytes(16);
        const cipher = crypto.createCipheriv(this.algorithm, this.key, iv);
        
        let encrypted = cipher.update(text, 'utf8', 'hex');
        encrypted += cipher.final('hex');
        
        const authTag = cipher.getAuthTag();
        
        // Return IV + encrypted data + auth tag
        return {
            iv: iv.toString('hex'),
            encryptedData: encrypted,
            authTag: authTag.toString('hex')
        };
    }
    
    // Decrypt data
    decrypt(encrypted) {
        const decipher = crypto.createDecipheriv(
            this.algorithm,
            this.key,
            Buffer.from(encrypted.iv, 'hex')
        );
        
        decipher.setAuthTag(Buffer.from(encrypted.authTag, 'hex'));
        
        let decrypted = decipher.update(encrypted.encryptedData, 'hex', 'utf8');
        decrypted += decipher.final('utf8');
        
        return decrypted;
    }
    
    // Insert encrypted data
    async insertUser(email, password, ssn) {
        const encryptedSSN = this.encrypt(ssn);
        
        const query = `
            INSERT INTO users (email, password, ssn_encrypted, ssn_iv, ssn_auth_tag)
            VALUES ($1, $2, $3, $4, $5)
            RETURNING id
        `;
        
        const result = await this.client.query(query, [
            email,
            password, // Should be hashed, not encrypted!
            encryptedSSN.encryptedData,
            encryptedSSN.iv,
            encryptedSSN.authTag
        ]);
        
        return result.rows[0].id;
    }
    
    // Retrieve and decrypt data
    async getUser(id) {
        const query = `
            SELECT id, email, ssn_encrypted, ssn_iv, ssn_auth_tag
            FROM users
            WHERE id = $1
        `;
        
        const result = await this.client.query(query, [id]);
        
        if (result.rows.length === 0) {
            return null;
        }
        
        const user = result.rows[0];
        
        // Decrypt SSN
        const decryptedSSN = this.decrypt({
            encryptedData: user.ssn_encrypted,
            iv: user.ssn_iv,
            authTag: user.ssn_auth_tag
        });
        
        return {
            id: user.id,
            email: user.email,
            ssn: decryptedSSN
        };
    }
}

// Usage
(async () => {
    const db = new EncryptedDatabase();
    await db.connect();
    
    // Insert
    const userId = await db.insertUser(
        'user@example.com',
        hashedPassword,
        '123-45-6789'
    );
    
    // Retrieve
    const user = await db.getUser(userId);
    console.log('SSN:', user.ssn); // Decrypted
})();
```

MONGODB ENCRYPTION:

```javascript
const { MongoClient } = require('mongodb');
const crypto = require('crypto');

class EncryptedMongoDB {
    constructor() {
        this.algorithm = 'aes-256-gcm';
        this.key = Buffer.from(process.env.ENCRYPTION_KEY, 'hex');
    }
    
    async connect() {
        this.client = await MongoClient.connect(process.env.MONGO_URI, {
            useNewUrlParser: true,
            useUnifiedTopology: true,
            tls: true // Enable TLS
        });
        
        this.db = this.client.db('myapp');
    }
    
    encrypt(text) {
        const iv = crypto.randomBytes(16);
        const cipher = crypto.createCipheriv(this.algorithm, this.key, iv);
        
        let encrypted = cipher.update(text, 'utf8', 'base64');
        encrypted += cipher.final('base64');
        
        const authTag = cipher.getAuthTag();
        
        return {
            encrypted: encrypted,
            iv: iv.toString('base64'),
            authTag: authTag.toString('base64')
        };
    }
    
    decrypt(data) {
        const decipher = crypto.createDecipheriv(
            this.algorithm,
            this.key,
            Buffer.from(data.iv, 'base64')
        );
        
        decipher.setAuthTag(Buffer.from(data.authTag, 'base64'));
        
        let decrypted = decipher.update(data.encrypted, 'base64', 'utf8');
        decrypted += decipher.final('utf8');
        
        return decrypted;
    }
    
    async insertDocument(collection, document, fieldsToEncrypt) {
        const doc = { ...document };
        
        // Encrypt specified fields
        for (const field of fieldsToEncrypt) {
            if (doc[field]) {
                const encrypted = this.encrypt(doc[field]);
                doc[`${field}_encrypted`] = encrypted;
                delete doc[field];
            }
        }
        
        const result = await this.db.collection(collection).insertOne(doc);
        return result.insertedId;
    }
    
    async findDocument(collection, query, fieldsToDecrypt) {
        const doc = await this.db.collection(collection).findOne(query);
        
        if (!doc) return null;
        
        // Decrypt specified fields
        for (const field of fieldsToDecrypt) {
            if (doc[`${field}_encrypted`]) {
                doc[field] = this.decrypt(doc[`${field}_encrypted`]);
                delete doc[`${field}_encrypted`];
            }
        }
        
        return doc;
    }
}

// Usage
(async () => {
    const db = new EncryptedMongoDB();
    await db.connect();
    
    // Insert with encryption
    await db.insertDocument('users', {
        email: 'user@example.com',
        creditCard: '1234-5678-9012-3456',
        address: '123 Main St'
    }, ['creditCard', 'address']);
    
    // Find with decryption
    const user = await db.findDocument(
        'users',
        { email: 'user@example.com' },
        ['creditCard', 'address']
    );
    
    console.log('Credit Card:', user.creditCard); // Decrypted
})();
```

AWS S3 ENCRYPTION:

Terraform infrastructure for encrypted S3 buckets

```hcl
# terraform/s3.tf

# Variables
variable "bucket_name" {
  description = "S3 bucket name"
  type        = string
}

variable "kms_key_id" {
  description = "KMS key ID for encryption"
  type        = string
}

# S3 bucket with encryption
resource "aws_s3_bucket" "encrypted" {
  bucket = var.bucket_name
  
  tags = {
    Name        = var.bucket_name
    Environment = "production"
    Encrypted   = "true"
  }
}

# Enable versioning
resource "aws_s3_bucket_versioning" "encrypted" {
  bucket = aws_s3_bucket.encrypted.id
  
  versioning_configuration {
    status = "Enabled"
  }
}

# Server-side encryption with KMS
resource "aws_s3_bucket_server_side_encryption_configuration" "encrypted" {
  bucket = aws_s3_bucket.encrypted.id
  
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = var.kms_key_id
    }
    bucket_key_enabled = true
  }
}

# Block public access
resource "aws_s3_bucket_public_access_block" "encrypted" {
  bucket = aws_s3_bucket.encrypted.id
  
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

# Bucket policy - enforce encryption
resource "aws_s3_bucket_policy" "encrypted" {
  bucket = aws_s3_bucket.encrypted.id
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "DenyUnencryptedObjectUploads"
        Effect = "Deny"
        Principal = "*"
        Action = "s3:PutObject"
        Resource = "${aws_s3_bucket.encrypted.arn}/*"
        Condition = {
          StringNotEquals = {
            "s3:x-amz-server-side-encryption" = "aws:kms"
          }
        }
      },
      {
        Sid    = "DenyInsecureTransport"
        Effect = "Deny"
        Principal = "*"
        Action = "s3:*"
        Resource = [
          aws_s3_bucket.encrypted.arn,
          "${aws_s3_bucket.encrypted.arn}/*"
        ]
        Condition = {
          Bool = {
            "aws:SecureTransport" = "false"
          }
        }
      }
    ]
  })
}

# Lifecycle rule
resource "aws_s3_bucket_lifecycle_configuration" "encrypted" {
  bucket = aws_s3_bucket.encrypted.id
  
  rule {
    id     = "expire-old-versions"
    status = "Enabled"
    
    noncurrent_version_expiration {
      noncurrent_days = 90
    }
  }
  
  rule {
    id     = "delete-old-delete-markers"
    status = "Enabled"
    
    expiration {
      expired_object_delete_marker = true
    }
  }
}

# Outputs
output "bucket_name" {
  value = aws_s3_bucket.encrypted.id
}

output "bucket_arn" {
  value = aws_s3_bucket.encrypted.arn
}
```

Application code for S3 operations:

```javascript
const AWS = require('aws-sdk');
const s3 = new AWS.S3();
const crypto = require('crypto');

// Upload with different encryption methods
async function uploadWithSSE_S3(bucket, key, data) {
    const params = {
        Bucket: bucket,
        Key: key,
        Body: data,
        ServerSideEncryption: 'AES256' // S3 manages keys
    };
    
    await s3.putObject(params).promise();
    console.log('Uploaded with SSE-S3 encryption');
}

async function uploadWithSSE_KMS(bucket, key, data, kmsKeyId) {
    const params = {
        Bucket: bucket,
        Key: key,
        Body: data,
        ServerSideEncryption: 'aws:kms',
        SSEKMSKeyId: kmsKeyId
    };
    
    await s3.putObject(params).promise();
    console.log('Uploaded with SSE-KMS encryption');
}

async function uploadWithSSE_C(bucket, key, data, customerKey) {
    const params = {
        Bucket: bucket,
        Key: key,
        Body: data,
        SSECustomerAlgorithm: 'AES256',
        SSECustomerKey: customerKey,
        SSECustomerKeyMD5: crypto.createHash('md5').update(customerKey).digest('base64')
    };
    
    await s3.putObject(params).promise();
    console.log('Uploaded with SSE-C encryption');
}

// Client-Side Encryption (encrypt before upload)
async function uploadWithClientEncryption(bucket, key, data) {
    const algorithm = 'aes-256-gcm';
    const encryptionKey = Buffer.from(process.env.CLIENT_ENCRYPTION_KEY, 'hex');
    const iv = crypto.randomBytes(16);
    
    const cipher = crypto.createCipheriv(algorithm, encryptionKey, iv);
    let encrypted = cipher.update(data, 'utf8', 'base64');
    encrypted += cipher.final('base64');
    const authTag = cipher.getAuthTag();
    
    // Store IV and auth tag as metadata
    const params = {
        Bucket: bucket,
        Key: key,
        Body: encrypted,
        Metadata: {
            'x-amz-iv': iv.toString('base64'),
            'x-amz-auth-tag': authTag.toString('base64'),
            'x-amz-encrypted': 'true'
        }
    };
    
    await s3.putObject(params).promise();
    console.log('Uploaded with client-side encryption');
}

// Download and decrypt
async function downloadAndDecrypt(bucket, key) {
    const result = await s3.getObject({ Bucket: bucket, Key: key }).promise();
    
    if (result.Metadata && result.Metadata['x-amz-encrypted'] === 'true') {
        const algorithm = 'aes-256-gcm';
        const encryptionKey = Buffer.from(process.env.CLIENT_ENCRYPTION_KEY, 'hex');
        const iv = Buffer.from(result.Metadata['x-amz-iv'], 'base64');
        const authTag = Buffer.from(result.Metadata['x-amz-auth-tag'], 'base64');
        
        const decipher = crypto.createDecipheriv(algorithm, encryptionKey, iv);
        decipher.setAuthTag(authTag);
        
        let decrypted = decipher.update(result.Body.toString(), 'base64', 'utf8');
        decrypted += decipher.final('utf8');
        
        return decrypted;
    }
    
    return result.Body.toString();
}

// Usage
(async () => {
    const bucket = process.env.BUCKET_NAME;
    const kmsKeyId = process.env.KMS_KEY_ID;
    
    // Upload with KMS encryption
    await uploadWithSSE_KMS(bucket, 'documents/report.pdf', fileBuffer, kmsKeyId);
    
    // Upload with client-side encryption
    await uploadWithClientEncryption(bucket, 'sensitive/data.txt', sensitiveData);
    
    // Download and decrypt
    const decryptedData = await downloadAndDecrypt(bucket, 'sensitive/data.txt');
    console.log('Decrypted:', decryptedData);
})();
```

EBS VOLUME ENCRYPTION:

Terraform infrastructure for encrypted EBS volumes

```hcl
# terraform/ebs.tf

# Variables
variable "availability_zone" {
  description = "Availability zone for EBS volume"
  type        = string
  default     = "us-east-1a"
}

# Encrypted EBS volume
resource "aws_ebs_volume" "encrypted" {
  availability_zone = var.availability_zone
  size              = 100
  type              = "gp3"
  encrypted         = true
  kms_key_id        = var.kms_key_id
  
  iops       = 3000
  throughput = 125
  
  tags = {
    Name      = "encrypted-volume"
    Encrypted = "true"
  }
}

# Attach volume to EC2 instance
resource "aws_volume_attachment" "encrypted" {
  device_name = "/dev/sdf"
  volume_id   = aws_ebs_volume.encrypted.id
  instance_id = aws_instance.app.id
}

# EC2 instance with encrypted root volume
resource "aws_instance" "app" {
  ami           = data.aws_ami.amazon_linux_2.id
  instance_type = "t3.medium"
  
  root_block_device {
    volume_size           = 30
    volume_type           = "gp3"
    encrypted             = true
    kms_key_id            = var.kms_key_id
    delete_on_termination = true
  }
  
  tags = {
    Name = "app-server"
  }
}

# Encrypted snapshot
resource "aws_ebs_snapshot" "backup" {
  volume_id   = aws_ebs_volume.encrypted.id
  description = "Encrypted backup snapshot"
  
  tags = {
    Name      = "encrypted-snapshot"
    Backup    = "true"
  }
}

# Data source for AMI
data "aws_ami" "amazon_linux_2" {
  most_recent = true
  owners      = ["amazon"]
  
  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }
}

# Outputs
output "volume_id" {
  value = aws_ebs_volume.encrypted.id
}

output "snapshot_id" {
  value = aws_ebs_snapshot.backup.id
}
```

Application code for EBS snapshot management:

```javascript
const AWS = require('aws-sdk');
const ec2 = new AWS.EC2();

// Create snapshot (application backup trigger)
async function createSnapshot(volumeId, description) {
    try {
        const params = {
            VolumeId: volumeId,
            Description: description || `Backup ${new Date().toISOString()}`,
            TagSpecifications: [{
                ResourceType: 'snapshot',
                Tags: [
                    { Key: 'Type', Value: 'Backup' },
                    { Key: 'CreatedAt', Value: new Date().toISOString() }
                ]
            }]
        };
        
        const result = await ec2.createSnapshot(params).promise();
        console.log('Created snapshot:', result.SnapshotId);
        
        // Wait for snapshot completion
        await ec2.waitFor('snapshotCompleted', { SnapshotIds: [result.SnapshotId] }).promise();
        console.log('Snapshot completed');
        
        return result.SnapshotId;
    } catch (error) {
        console.error('Error creating snapshot:', error);
        throw error;
    }
}

// List snapshots
async function listSnapshots(volumeId) {
    try {
        const params = {
            Filters: [
                { Name: 'volume-id', Values: [volumeId] },
                { Name: 'status', Values: ['completed'] }
            ]
        };
        
        const result = await ec2.describeSnapshots(params).promise();
        return result.Snapshots.sort((a, b) => 
            new Date(b.StartTime) - new Date(a.StartTime)
        );
    } catch (error) {
        console.error('Error listing snapshots:', error);
        throw error;
    }
}

// Delete old snapshots (retention policy)
async function deleteOldSnapshots(volumeId, retentionDays = 30) {
    const snapshots = await listSnapshots(volumeId);
    const cutoffDate = new Date();
    cutoffDate.setDate(cutoffDate.getDate() - retentionDays);
    
    for (const snapshot of snapshots) {
        if (new Date(snapshot.StartTime) < cutoffDate) {
            try {
                await ec2.deleteSnapshot({ SnapshotId: snapshot.SnapshotId }).promise();
                console.log(`Deleted old snapshot: ${snapshot.SnapshotId}`);
            } catch (error) {
                console.error(`Error deleting snapshot ${snapshot.SnapshotId}:`, error);
            }
        }
    }
}

// Usage
(async () => {
    const volumeId = process.env.VOLUME_ID;
    
    // Create backup
    const snapshotId = await createSnapshot(volumeId, 'Daily backup');
    
    // List all snapshots
    const snapshots = await listSnapshots(volumeId);
    console.log(`Found ${snapshots.length} snapshots`);
    
    // Clean up old snapshots
    await deleteOldSnapshots(volumeId, 30);
})();
```

ENCRYPTION BEST PRACTICES:

✓ Encrypt sensitive data at rest
✓ Use strong encryption algorithms (AES-256)
✓ Separate encryption keys from encrypted data
✓ Rotate encryption keys regularly
✓ Use envelope encryption for large data
✓ Encrypt backups
✓ Test decryption process
✓ Document what is encrypted
✓ Use hardware security modules (HSM) for keys
✓ Monitor encryption key usage
```

### AWS KMS (Key Management Service)

```
┌────────────────────────────────────────────────────────────────┐
│              AWS KMS                                            │
└────────────────────────────────────────────────────────────────┘

AWS KMS = Managed service for encryption keys

REAL-WORLD ANALOGY:

Bank Vault for Keys:
├─ Bank (KMS) stores master keys
├─ You request to encrypt/decrypt
├─ Bank uses key but never gives it to you
├─ Highly secure
└─ Audit trail of all operations

KMS CONCEPTS:

Customer Master Key (CMK):
├─ Master encryption key
├─ Never leaves KMS
├─ Used to encrypt data keys
└─ Rotates automatically

Data Key:
├─ Used to encrypt actual data
├─ Generated by KMS
├─ Encrypted by CMK
└─ You store encrypted data key with data

Envelope Encryption:
1. KMS generates data key
2. Use data key to encrypt data
3. KMS encrypts data key with CMK
4. Store encrypted data + encrypted data key
5. To decrypt: KMS decrypts data key, you decrypt data

```
┌────────────────────────────────────────────────────────────────┐
│              ENVELOPE ENCRYPTION                                │
└────────────────────────────────────────────────────────────────┘

ENCRYPT:
1. Call KMS: "Generate data key"
   ├─ KMS generates random key
   ├─ KMS encrypts it with CMK
   └─ Returns plaintext key + encrypted key

2. Use plaintext key to encrypt data
   └─ AES-256 encryption

3. Delete plaintext key from memory

4. Store: Encrypted data + Encrypted data key

DECRYPT:
1. Call KMS: "Decrypt this data key"
   └─ Send encrypted data key to KMS

2. KMS decrypts data key with CMK
   └─ Returns plaintext data key

3. Use plaintext key to decrypt data

4. Delete plaintext key from memory

IMPLEMENTING KMS:

```javascript
const AWS = require('aws-sdk');
const kms = new AWS.KMS({ region: 'us-east-1' });
const crypto = require('crypto');

class KMSEncryption {
    constructor(keyId) {
        this.keyId = keyId; // CMK ID
    }
    
    // Generate data key
    async generateDataKey() {
        const params = {
            KeyId: this.keyId,
            KeySpec: 'AES_256' // Generate 256-bit key
        };
        
        const result = await kms.generateDataKey(params).promise();
        
        return {
            plaintextKey: result.Plaintext, // Use this to encrypt
            encryptedKey: result.CiphertextBlob // Store this
        };
    }
    
    // Encrypt data using envelope encryption
    async encryptData(data) {
        // Generate data key
        const { plaintextKey, encryptedKey } = await this.generateDataKey();
        
        // Encrypt data with data key
        const algorithm = 'aes-256-gcm';
        const iv = crypto.randomBytes(16);
        const cipher = crypto.createCipheriv(algorithm, plaintextKey, iv);
        
        let encrypted = cipher.update(data, 'utf8', 'base64');
        encrypted += cipher.final('base64');
        
        const authTag = cipher.getAuthTag();
        
        // Return encrypted data + metadata
        return {
            encryptedData: encrypted,
            encryptedDataKey: encryptedKey.toString('base64'),
            iv: iv.toString('base64'),
            authTag: authTag.toString('base64')
        };
    }
    
    // Decrypt data
    async decryptData(encryptedObj) {
        // Decrypt data key using KMS
        const params = {
            CiphertextBlob: Buffer.from(encryptedObj.encryptedDataKey, 'base64')
        };
        
        const result = await kms.decrypt(params).promise();
        const plaintextKey = result.Plaintext;
        
        // Decrypt data with decrypted data key
        const algorithm = 'aes-256-gcm';
        const decipher = crypto.createDecipheriv(
            algorithm,
            plaintextKey,
            Buffer.from(encryptedObj.iv, 'base64')
        );
        
        decipher.setAuthTag(Buffer.from(encryptedObj.authTag, 'base64'));
        
        let decrypted = decipher.update(encryptedObj.encryptedData, 'base64', 'utf8');
        decrypted += decipher.final('utf8');
        
        return decrypted;
    }
    
    // Encrypt with CMK directly (for small data < 4KB)
    async encryptSmallData(data) {
        const params = {
            KeyId: this.keyId,
            Plaintext: Buffer.from(data, 'utf8')
        };
        
        const result = await kms.encrypt(params).promise();
        return result.CiphertextBlob.toString('base64');
    }
    
    // Decrypt with CMK
    async decryptSmallData(encryptedData) {
        const params = {
            CiphertextBlob: Buffer.from(encryptedData, 'base64')
        };
        
        const result = await kms.decrypt(params).promise();
        return result.Plaintext.toString('utf8');
    }
}

// Usage
(async () => {
    const kmsEncryption = new KMSEncryption('arn:aws:kms:us-east-1:123456789:key/your-key-id');
    
    // Encrypt large data (envelope encryption)
    const largeData = 'This is sensitive data that needs encryption...';
    const encrypted = await kmsEncryption.encryptData(largeData);
    
    console.log('Encrypted:', encrypted);
    
    // Store encrypted data and encrypted data key
    await db.save({
        data: encrypted.encryptedData,
        dataKey: encrypted.encryptedDataKey,
        iv: encrypted.iv,
        authTag: encrypted.authTag
    });
    
    // Decrypt
    const decrypted = await kmsEncryption.decryptData(encrypted);
    console.log('Decrypted:', decrypted);
    
    // Encrypt small data (direct KMS encryption)
    const apiKey = 'sk_live_abc123';
    const encryptedKey = await kmsEncryption.encryptSmallData(apiKey);
    console.log('Encrypted API key:', encryptedKey);
    
    const decryptedKey = await kmsEncryption.decryptSmallData(encryptedKey);
    console.log('Decrypted API key:', decryptedKey);
})();
```

CREATING AND MANAGING KMS KEYS:

Terraform infrastructure for KMS keys

```hcl
# terraform/kms.tf

# Variables
variable "key_admins" {
  description = "List of IAM user ARNs who can administer the key"
  type        = list(string)
}

variable "key_users" {
  description = "List of IAM user/role ARNs who can use the key"
  type        = list(string)
}

# KMS Key
resource "aws_kms_key" "main" {
  description             = "KMS key for data encryption"
  deletion_window_in_days = 30
  enable_key_rotation     = true
  multi_region            = false
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "Enable IAM User Permissions"
        Effect = "Allow"
        Principal = {
          AWS = "arn:aws:iam::${data.aws_caller_identity.current.account_id}:root"
        }
        Action   = "kms:*"
        Resource = "*"
      },
      {
        Sid    = "Allow key administrators"
        Effect = "Allow"
        Principal = {
          AWS = var.key_admins
        }
        Action = [
          "kms:Create*",
          "kms:Describe*",
          "kms:Enable*",
          "kms:List*",
          "kms:Put*",
          "kms:Update*",
          "kms:Revoke*",
          "kms:Disable*",
          "kms:Get*",
          "kms:Delete*",
          "kms:ScheduleKeyDeletion",
          "kms:CancelKeyDeletion",
          "kms:TagResource",
          "kms:UntagResource"
        ]
        Resource = "*"
      },
      {
        Sid    = "Allow use of the key"
        Effect = "Allow"
        Principal = {
          AWS = var.key_users
        }
        Action = [
          "kms:Encrypt",
          "kms:Decrypt",
          "kms:ReEncrypt*",
          "kms:GenerateDataKey*",
          "kms:DescribeKey"
        ]
        Resource = "*"
      },
      {
        Sid    = "Allow attachment of persistent resources"
        Effect = "Allow"
        Principal = {
          AWS = var.key_users
        }
        Action = [
          "kms:CreateGrant",
          "kms:ListGrants",
          "kms:RevokeGrant"
        ]
        Resource = "*"
        Condition = {
          Bool = {
            "kms:GrantIsForAWSResource" = "true"
          }
        }
      }
    ]
  })
  
  tags = {
    Name        = "main-encryption-key"
    Environment = "production"
    Purpose     = "data-encryption"
    ManagedBy   = "terraform"
  }
}

# KMS Key Alias
resource "aws_kms_alias" "main" {
  name          = "alias/main-encryption-key"
  target_key_id = aws_kms_key.main.key_id
}

# Additional KMS keys for different purposes
resource "aws_kms_key" "database" {
  description             = "KMS key for database encryption"
  deletion_window_in_days = 30
  enable_key_rotation     = true
  
  tags = {
    Name    = "database-encryption-key"
    Purpose = "database"
  }
}

resource "aws_kms_alias" "database" {
  name          = "alias/database-encryption"
  target_key_id = aws_kms_key.database.key_id
}

resource "aws_kms_key" "s3" {
  description             = "KMS key for S3 encryption"
  deletion_window_in_days = 30
  enable_key_rotation     = true
  
  tags = {
    Name    = "s3-encryption-key"
    Purpose = "s3"
  }
}

resource "aws_kms_alias" "s3" {
  name          = "alias/s3-encryption"
  target_key_id = aws_kms_key.s3.key_id
}

# Data source for current AWS account
data "aws_caller_identity" "current" {}

# Outputs
output "kms_key_id" {
  description = "ID of the main KMS key"
  value       = aws_kms_key.main.key_id
}

output "kms_key_arn" {
  description = "ARN of the main KMS key"
  value       = aws_kms_key.main.arn
}

output "kms_key_alias" {
  description = "Alias of the main KMS key"
  value       = aws_kms_alias.main.name
}

output "database_kms_key_arn" {
  description = "ARN of the database KMS key"
  value       = aws_kms_key.database.arn
}

output "s3_kms_key_arn" {
  description = "ARN of the S3 KMS key"
  value       = aws_kms_key.s3.arn
}
```

Application code for KMS key management:

```javascript
const AWS = require('aws-sdk');
const kms = new AWS.KMS({ region: 'us-east-1' });

// Get key details (application monitoring)
async function getKeyDetails(keyId) {
    try {
        const result = await kms.describeKey({ KeyId: keyId }).promise();
        const metadata = result.KeyMetadata;
        
        return {
            keyId: metadata.KeyId,
            arn: metadata.Arn,
            description: metadata.Description,
            enabled: metadata.Enabled,
            keyState: metadata.KeyState,
            creationDate: metadata.CreationDate,
            keyRotationEnabled: await isKeyRotationEnabled(keyId)
        };
    } catch (error) {
        console.error('Error getting key details:', error);
        throw error;
    }
}

// Check if key rotation is enabled
async function isKeyRotationEnabled(keyId) {
    try {
        const result = await kms.getKeyRotationStatus({ KeyId: keyId }).promise();
        return result.KeyRotationEnabled;
    } catch (error) {
        return false;
    }
}

// List all KMS keys (for monitoring/auditing)
async function listAllKeys() {
    try {
        const result = await kms.listKeys().promise();
        
        const keys = await Promise.all(
            result.Keys.map(async (key) => {
                return await getKeyDetails(key.KeyId);
            })
        );
        
        return keys;
    } catch (error) {
        console.error('Error listing keys:', error);
        throw error;
    }
}

// Create grant (temporary access)
async function createGrant(keyId, granteeArn, operations) {
    try {
        const params = {
            KeyId: keyId,
            GranteePrincipal: granteeArn,
            Operations: operations, // ['Encrypt', 'Decrypt', 'GenerateDataKey']
            Constraints: {
                EncryptionContextSubset: {
                    Department: 'Engineering'
                }
            }
        };
        
        const result = await kms.createGrant(params).promise();
        console.log('Created grant:', result.GrantId);
        
        return result.GrantId;
    } catch (error) {
        console.error('Error creating grant:', error);
        throw error;
    }
}

// List grants
async function listGrants(keyId) {
    try {
        const result = await kms.listGrants({ KeyId: keyId }).promise();
        return result.Grants;
    } catch (error) {
        console.error('Error listing grants:', error);
        throw error;
    }
}

// Revoke grant
async function revokeGrant(keyId, grantId) {
    try {
        await kms.revokeGrant({ KeyId: keyId, GrantId: grantId }).promise();
        console.log('Revoked grant');
    } catch (error) {
        console.error('Error revoking grant:', error);
        throw error;
    }
}

// Usage in monitoring/management application
(async () => {
    const keyId = process.env.KMS_KEY_ID;
    
    // Get key details
    const details = await getKeyDetails(keyId);
    console.log('Key details:', details);
    
    // List all keys
    const allKeys = await listAllKeys();
    console.log('Total keys:', allKeys.length);
    
    // Create temporary grant
    const grantId = await createGrant(
        keyId,
        'arn:aws:iam::123456789:role/temp-role',
        ['Encrypt', 'Decrypt']
    );
    
    // List grants
    const grants = await listGrants(keyId);
    console.log('Active grants:', grants.length);
})();
```

KMS WITH AWS SERVICES:

Terraform configuration for using KMS with S3, DynamoDB, and RDS

```hcl
# terraform/encrypted-services.tf

# DynamoDB table with KMS encryption
resource "aws_dynamodb_table" "encrypted" {
  name         = "encrypted-table"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "id"
  
  attribute {
    name = "id"
    type = "S"
  }
  
  server_side_encryption {
    enabled     = true
    kms_key_arn = aws_kms_key.database.arn
  }
  
  point_in_time_recovery {
    enabled = true
  }
  
  tags = {
    Name      = "encrypted-dynamodb-table"
    Encrypted = "true"
  }
}

# RDS PostgreSQL with KMS encryption
resource "aws_db_instance" "encrypted" {
  identifier     = "encrypted-postgres"
  engine         = "postgres"
  engine_version = "15.3"
  instance_class = "db.t3.micro"
  
  allocated_storage     = 20
  max_allocated_storage = 100
  storage_type          = "gp3"
  storage_encrypted     = true
  kms_key_id            = aws_kms_key.database.arn
  
  db_name  = "myapp"
  username = "admin"
  password = random_password.db_password.result
  
  backup_retention_period = 7
  backup_window           = "03:00-04:00"
  maintenance_window      = "sun:04:00-sun:05:00"
  
  enabled_cloudwatch_logs_exports = ["postgresql", "upgrade"]
  
  deletion_protection = true
  skip_final_snapshot = false
  final_snapshot_identifier = "encrypted-postgres-final-snapshot"
  
  tags = {
    Name      = "encrypted-rds-instance"
    Encrypted = "true"
  }
}

# Random password for RDS
resource "random_password" "db_password" {
  length  = 32
  special = true
}

# Store RDS password in Secrets Manager
resource "aws_secretsmanager_secret" "db_password" {
  name                    = "rds/postgres/admin-password"
  recovery_window_in_days = 30
  kms_key_id              = aws_kms_key.main.arn
  
  tags = {
    Name = "rds-admin-password"
  }
}

resource "aws_secretsmanager_secret_version" "db_password" {
  secret_id = aws_secretsmanager_secret.db_password.id
  secret_string = jsonencode({
    username = aws_db_instance.encrypted.username
    password = random_password.db_password.result
    engine   = "postgres"
    host     = aws_db_instance.encrypted.endpoint
    port     = 5432
    dbname   = aws_db_instance.encrypted.db_name
  })
}
```

Application code for using encrypted services:

```javascript
const AWS = require('aws-sdk');
const s3 = new AWS.S3();
const dynamodb = new AWS.DynamoDB.DocumentClient();

// Upload to S3 with KMS encryption (uses bucket default encryption)
async function uploadToS3WithKMS(bucket, key, data) {
    const params = {
        Bucket: bucket,
        Key: key,
        Body: data
        // ServerSideEncryption configured at bucket level in Terraform
    };
    
    await s3.putObject(params).promise();
    console.log('Uploaded to S3 with KMS encryption');
}

// DynamoDB operations (encryption automatic with KMS)
async function putItemToDynamoDB(tableName, item) {
    const params = {
        TableName: tableName,
        Item: item
    };
    
    await dynamodb.put(params).promise();
    console.log('Item stored in encrypted DynamoDB table');
}

// Usage
(async () => {
    const bucket = process.env.BUCKET_NAME;
    const tableName = process.env.TABLE_NAME;
    
    // S3 upload (encrypted with KMS automatically)
    await uploadToS3WithKMS(bucket, 'data/file.json', JSON.stringify({ data: 'sensitive' }));
    
    // DynamoDB put (encrypted with KMS automatically)
    await putItemToDynamoDB(tableName, {
        id: '123',
        sensitiveData: 'encrypted at rest with KMS'
    });
})();
```

KMS BEST PRACTICES:

✓ Enable automatic key rotation
✓ Use separate keys for different purposes
✓ Use key policies for access control
✓ Monitor key usage with CloudTrail
✓ Use grants for temporary access
✓ Never delete keys (disable instead)
✓ Use multi-region keys for DR
✓ Audit key access regularly
✓ Use encryption context for additional security
✓ Test disaster recovery procedures
```

### AWS Secrets Manager

```
┌────────────────────────────────────────────────────────────────┐
│            AWS SECRETS MANAGER                                  │
└────────────────────────────────────────────────────────────────┘

Secrets Manager = Store and rotate secrets securely

WHAT ARE SECRETS?

✓ Database passwords
✓ API keys
✓ OAuth tokens
✓ Private keys
✓ Certificates
✓ Connection strings

WHY USE SECRETS MANAGER?

✓ Automatic rotation
✓ Encryption at rest (KMS)
✓ Encryption in transit (TLS)
✓ Audit trail (CloudTrail)
✓ Fine-grained access control (IAM)
✓ Versioning
✓ Cross-region replication

SECRETS MANAGER vs PARAMETER STORE:

Secrets Manager:
├─ Automatic rotation
├─ More expensive ($0.40/secret/month)
├─ Built-in integrations (RDS, DocumentDB)
└─ Better for secrets

Parameter Store:
├─ Manual rotation
├─ Free (standard) or $0.05/parameter (advanced)
├─ Good for configuration
└─ Better for config values

IMPLEMENTING SECRETS MANAGER:

Terraform infrastructure for Secrets Manager

```hcl
# terraform/secrets-manager.tf

# Variables
variable "db_username" {
  description = "Database username"
  type        = string
  default     = "admin"
}

variable "api_key_rotation_days" {
  description = "Number of days between API key rotations"
  type        = number
  default     = 30
}

# Database credentials secret
resource "aws_secretsmanager_secret" "db_credentials" {
  name                    = "prod/database/credentials"
  description             = "Database credentials for production"
  recovery_window_in_days = 30
  kms_key_id              = aws_kms_key.main.arn
  
  tags = {
    Name        = "database-credentials"
    Environment = "production"
    ManagedBy   = "terraform"
  }
}

# Generate random password for database
resource "random_password" "db_password" {
  length  = 32
  special = true
}

# Store database credentials
resource "aws_secretsmanager_secret_version" "db_credentials" {
  secret_id = aws_secretsmanager_secret.db_credentials.id
  secret_string = jsonencode({
    username = var.db_username
    password = random_password.db_password.result
    engine   = "postgres"
    host     = aws_db_instance.encrypted.endpoint
    port     = 5432
    database = aws_db_instance.encrypted.db_name
  })
}

# API key secret
resource "aws_secretsmanager_secret" "api_keys" {
  name                    = "prod/api/keys"
  description             = "Third-party API keys"
  recovery_window_in_days = 30
  kms_key_id              = aws_kms_key.main.arn
  
  tags = {
    Name        = "api-keys"
    Environment = "production"
  }
}

resource "aws_secretsmanager_secret_version" "api_keys" {
  secret_id = aws_secretsmanager_secret.api_keys.id
  secret_string = jsonencode({
    stripe_key   = var.stripe_api_key
    sendgrid_key = var.sendgrid_api_key
    github_token = var.github_token
  })
}

# OAuth credentials secret
resource "aws_secretsmanager_secret" "oauth_credentials" {
  name                    = "prod/oauth/credentials"
  description             = "OAuth client credentials"
  recovery_window_in_days = 30
  kms_key_id              = aws_kms_key.main.arn
  
  tags = {
    Name = "oauth-credentials"
  }
}

resource "aws_secretsmanager_secret_version" "oauth_credentials" {
  secret_id = aws_secretsmanager_secret.oauth_credentials.id
  secret_string = jsonencode({
    google_client_id     = var.google_client_id
    google_client_secret = var.google_client_secret
    github_client_id     = var.github_client_id
    github_client_secret = var.github_client_secret
  })
}

# Secret rotation Lambda function
resource "aws_lambda_function" "secret_rotation" {
  filename         = "lambda/secret-rotation.zip"
  function_name    = "secret-rotation-function"
  role             = aws_iam_role.secret_rotation.arn
  handler          = "index.handler"
  runtime          = "nodejs18.x"
  timeout          = 300
  
  environment {
    variables = {
      SECRETS_MANAGER_ENDPOINT = "https://secretsmanager.${data.aws_region.current.name}.amazonaws.com"
    }
  }
}

# IAM role for rotation Lambda
resource "aws_iam_role" "secret_rotation" {
  name = "secret-rotation-lambda-role"
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "lambda.amazonaws.com"
      }
    }]
  })
}

# IAM policy for rotation Lambda
resource "aws_iam_role_policy" "secret_rotation" {
  name = "secret-rotation-policy"
  role = aws_iam_role.secret_rotation.id
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "secretsmanager:DescribeSecret",
          "secretsmanager:GetSecretValue",
          "secretsmanager:PutSecretValue",
          "secretsmanager:UpdateSecretVersionStage"
        ]
        Resource = aws_secretsmanager_secret.db_credentials.arn
      },
      {
        Effect = "Allow"
        Action = [
          "secretsmanager:GetRandomPassword"
        ]
        Resource = "*"
      }
    ]
  })
}

# Enable automatic rotation for database credentials
resource "aws_secretsmanager_secret_rotation" "db_credentials" {
  secret_id           = aws_secretsmanager_secret.db_credentials.id
  rotation_lambda_arn = aws_lambda_function.secret_rotation.arn
  
  rotation_rules {
    automatically_after_days = 30
  }
}

# Permission for Secrets Manager to invoke Lambda
resource "aws_lambda_permission" "secrets_manager" {
  statement_id  = "AllowSecretsManagerInvoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.secret_rotation.function_name
  principal     = "secretsmanager.amazonaws.com"
}

# Data source for current region
data "aws_region" "current" {}

# Outputs
output "db_credentials_secret_arn" {
  description = "ARN of database credentials secret"
  value       = aws_secretsmanager_secret.db_credentials.arn
  sensitive   = true
}

output "api_keys_secret_arn" {
  description = "ARN of API keys secret"
  value       = aws_secretsmanager_secret.api_keys.arn
  sensitive   = true
}

output "oauth_credentials_secret_arn" {
  description = "ARN of OAuth credentials secret"
  value       = aws_secretsmanager_secret.oauth_credentials.arn
  sensitive   = true
}
```

Application code for using Secrets Manager:

```javascript
const AWS = require('aws-sdk');
const secretsManager = new AWS.SecretsManager({ region: 'us-east-1' });

// Get secret
async function getSecret(secretName) {
    try {
        const result = await secretsManager.getSecretValue({
            SecretId: secretName
        }).promise();
        
        if (result.SecretString) {
            return JSON.parse(result.SecretString);
        } else {
            // Binary secret
            return Buffer.from(result.SecretBinary, 'base64');
        }
    } catch (error) {
        console.error('Error retrieving secret:', error);
        throw error;
    }
}

// Update secret (application-triggered update)
async function updateSecret(secretName, newValue) {
    try {
        const params = {
            SecretId: secretName,
            SecretString: JSON.stringify(newValue)
        };
        
        const result = await secretsManager.updateSecret(params).promise();
        console.log('Updated secret:', result.ARN);
        return result.ARN;
    } catch (error) {
        console.error('Error updating secret:', error);
        throw error;
    }
}

// List secret versions (for auditing)
async function listSecretVersions(secretName) {
    try {
        const result = await secretsManager.listSecretVersionIds({
            SecretId: secretName
        }).promise();
        
        return result.Versions;
    } catch (error) {
        console.error('Error listing versions:', error);
        throw error;
    }
}

// Database connection with Secrets Manager
class DatabaseConnection {
    constructor(secretName) {
        this.secretName = secretName;
        this.connection = null;
    }
    
    async getCredentials() {
        const secret = await getSecret(this.secretName);
        return {
            host: secret.host,
            port: secret.port,
            database: secret.database,
            username: secret.username,
            password: secret.password
        };
    }
    
    async connect() {
        const credentials = await this.getCredentials();
        
        const { Client } = require('pg');
        this.connection = new Client({
            host: credentials.host,
            port: credentials.port,
            database: credentials.database,
            user: credentials.username,
            password: credentials.password,
            ssl: { rejectUnauthorized: false }
        });
        
        await this.connection.connect();
        console.log('Connected to database');
        
        return this.connection;
    }
    
    async reconnectIfNeeded() {
        try {
            // Test connection
            await this.connection.query('SELECT 1');
        } catch (error) {
            console.log('Connection lost, reconnecting...');
            await this.connect();
        }
    }
}

// Usage
(async () => {
    const db = new DatabaseConnection('prod/db/credentials');
    const connection = await db.connect();
    
    // Use connection
    const result = await connection.query('SELECT * FROM users');
    console.log(result.rows);
})();
```

CACHE SECRETS FOR PERFORMANCE:

```javascript
class SecretsCache {
    constructor(ttl = 3600000) { // 1 hour default
        this.cache = new Map();
        this.ttl = ttl;
    }
    
    async getSecret(secretName) {
        const cached = this.cache.get(secretName);
        
        if (cached && Date.now() - cached.timestamp < this.ttl) {
            console.log('Using cached secret');
            return cached.value;
        }
        
        console.log('Fetching fresh secret');
        const value = await getSecret(secretName);
        
        this.cache.set(secretName, {
            value,
            timestamp: Date.now()
        });
        
        return value;
    }
    
    invalidate(secretName) {
        this.cache.delete(secretName);
    }
    
    clear() {
        this.cache.clear();
    }
}

const secretsCache = new SecretsCache(3600000); // 1 hour TTL

// Usage
const dbCredentials = await secretsCache.getSecret('prod/db/credentials');
```

AUTOMATIC ROTATION LAMBDA:

```javascript
// Lambda function for secret rotation
exports.handler = async (event) => {
    const { SecretId, Token, Step } = event;
    
    console.log(`Rotation step: ${Step}`);
    
    switch (Step) {
        case 'createSecret':
            await createSecretVersion(SecretId, Token);
            break;
            
        case 'setSecret':
            await setSecretInDatabase(SecretId, Token);
            break;
            
        case 'testSecret':
            await testSecretVersion(SecretId, Token);
            break;
            
        case 'finishSecret':
            await finishSecretRotation(SecretId, Token);
            break;
            
        default:
            throw new Error(`Unknown step: ${Step}`);
    }
};

async function createSecretVersion(secretId, token) {
    // Generate new password
    const newPassword = generateSecurePassword();
    
    // Get current secret
    const currentSecret = await getSecret(secretId);
    
    // Create new version with pending label
    const newSecret = {
        ...currentSecret,
        password: newPassword
    };
    
    await secretsManager.putSecretValue({
        SecretId: secretId,
        ClientRequestToken: token,
        SecretString: JSON.stringify(newSecret),
        VersionStages: ['AWSPENDING']
    }).promise();
    
    console.log('Created new secret version');
}

async function setSecretInDatabase(secretId, token) {
    // Get pending secret
    const secret = await secretsManager.getSecretValue({
        SecretId: secretId,
        VersionStage: 'AWSPENDING'
    }).promise();
    
    const credentials = JSON.parse(secret.SecretString);
    
    // Connect with current credentials
    const { Client } = require('pg');
    const currentCreds = await getSecret(secretId);
    
    const client = new Client({
        host: currentCreds.host,
        user: currentCreds.username,
        password: currentCreds.password,
        database: currentCreds.database
    });
    
    await client.connect();
    
    // Update password in database
    await client.query(
        `ALTER USER ${credentials.username} WITH PASSWORD '${credentials.password}'`
    );
    
    await client.end();
    console.log('Updated password in database');
}

async function testSecretVersion(secretId, token) {
    // Get pending secret
    const secret = await secretsManager.getSecretValue({
        SecretId: secretId,
        VersionStage: 'AWSPENDING'
    }).promise();
    
    const credentials = JSON.parse(secret.SecretString);
    
    // Test connection with new credentials
    const { Client } = require('pg');
    const client = new Client({
        host: credentials.host,
        user: credentials.username,
        password: credentials.password,
        database: credentials.database
    });
    
    await client.connect();
    await client.query('SELECT 1');
    await client.end();
    
    console.log('Successfully tested new credentials');
}

async function finishSecretRotation(secretId, token) {
    // Move AWSCURRENT label to new version
    const metadata = await secretsManager.describeSecret({
        SecretId: secretId
    }).promise();
    
    const currentVersion = Object.keys(metadata.VersionIdsToStages).find(
        version => metadata.VersionIdsToStages[version].includes('AWSCURRENT')
    );
    
    await secretsManager.updateSecretVersionStage({
        SecretId: secretId,
        VersionStage: 'AWSCURRENT',
        MoveToVersionId: token,
        RemoveFromVersionId: currentVersion
    }).promise();
    
    console.log('Finished secret rotation');
}

function generateSecurePassword(length = 32) {
    const crypto = require('crypto');
    return crypto.randomBytes(length).toString('base64').slice(0, length);
}
```

SECRETS MANAGER BEST PRACTICES:

✓ Enable automatic rotation
✓ Use IAM policies for access control
✓ Use separate secrets for different environments
✓ Cache secrets to reduce API calls
✓ Monitor secret access with CloudTrail
✓ Use resource policies for cross-account access
✓ Tag secrets for organization
✓ Test rotation process regularly
✓ Use versioning for rollback
✓ Delete unused secrets
```

---

**Part 3 Summary:**

✅ **TLS/SSL** - HTTPS implementation, certificates, AWS ACM  
✅ **Encryption at Rest** - Database encryption, S3, EBS volumes  
✅ **AWS KMS** - Key management, envelope encryption, integration  
✅ **Secrets Manager** - Secret storage, rotation, caching

**Next:** Chapter 7 Part 4 - Network Security
