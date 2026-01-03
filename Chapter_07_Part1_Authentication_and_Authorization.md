# Chapter 7: Security
## Part 1: Authentication and Authorization Fundamentals

### Introduction to Security

```
┌────────────────────────────────────────────────────────────────┐
│              SECURITY FUNDAMENTALS                              │
└────────────────────────────────────────────────────────────────┘

Security in distributed systems involves:

1. AUTHENTICATION (AuthN)
   Who are you?
   
2. AUTHORIZATION (AuthZ)
   What can you do?

3. ENCRYPTION
   Protect data in transit and at rest

4. AUDITING
   Track who did what

REAL-WORLD ANALOGY:

Hotel Security:
├─ Authentication: Show ID at check-in
│  (Prove you are who you claim to be)
│
├─ Authorization: Room key card
│  (Access only your room, not others)
│
├─ Encryption: Lock on door
│  (Protect contents from unauthorized access)
│
└─ Auditing: Security cameras
   (Track who entered when)

SECURITY PRINCIPLES:

1. Defense in Depth
   Multiple layers of security
   If one fails, others protect

2. Least Privilege
   Give minimum permissions needed
   Reduce blast radius of compromise

3. Zero Trust
   Never trust, always verify
   Verify every request

4. Fail Secure
   When errors occur, deny access
   Better to block legitimate than allow malicious

5. Security by Design
   Build security from the start
   Not added as afterthought

CIA TRIAD:

Confidentiality:
├─ Only authorized users access data
├─ Encryption
└─ Access controls

Integrity:
├─ Data not tampered with
├─ Checksums
└─ Digital signatures

Availability:
├─ Systems accessible when needed
├─ DDoS protection
└─ Redundancy

COMMON SECURITY THREATS:

✗ SQL Injection
✗ Cross-Site Scripting (XSS)
✗ Cross-Site Request Forgery (CSRF)
✗ Man-in-the-Middle attacks
✗ Brute force attacks
✗ DDoS attacks
✗ Data breaches
✗ Social engineering
```

### Authentication Fundamentals

```
┌────────────────────────────────────────────────────────────────┐
│                  AUTHENTICATION                                 │
└────────────────────────────────────────────────────────────────┘

AUTHENTICATION = Proving identity

AUTHENTICATION FACTORS:

1. Something You Know
   ├─ Password
   ├─ PIN
   └─ Security question

2. Something You Have
   ├─ Phone (SMS code)
   ├─ Hardware token
   └─ Smart card

3. Something You Are
   ├─ Fingerprint
   ├─ Face recognition
   └─ Voice recognition

4. Somewhere You Are
   ├─ GPS location
   ├─ IP address
   └─ Network

MULTI-FACTOR AUTHENTICATION (MFA):

Using multiple factors increases security

Single Factor: Password only
├─ Easy to crack
├─ Phishing vulnerable
└─ 81% of breaches due to weak passwords

Multi-Factor: Password + SMS code
├─ Even if password stolen, need phone
├─ Much more secure
└─ Recommended for all systems

Two-Factor Authentication (2FA) = MFA with 2 factors

AUTHENTICATION METHODS:

1. PASSWORD-BASED
```javascript
// Basic password authentication
const bcrypt = require('bcrypt');
const jwt = require('jsonwebtoken');

async function registerUser(email, password) {
    // Hash password
    const saltRounds = 10;
    const hashedPassword = await bcrypt.hash(password, saltRounds);
    
    // Store in database
    await db.users.create({
        email,
        password: hashedPassword,
        createdAt: new Date()
    });
    
    return { message: 'User registered successfully' };
}

async function loginUser(email, password) {
    // Find user
    const user = await db.users.findOne({ email });
    
    if (!user) {
        throw new Error('Invalid credentials');
    }
    
    // Verify password
    const isValid = await bcrypt.compare(password, user.password);
    
    if (!isValid) {
        throw new Error('Invalid credentials');
    }
    
    // Generate JWT token
    const token = jwt.sign(
        { userId: user.id, email: user.email },
        process.env.JWT_SECRET,
        { expiresIn: '1h' }
    );
    
    return {
        token,
        user: { id: user.id, email: user.email }
    };
}

// Middleware to verify token
function authenticateToken(req, res, next) {
    const authHeader = req.headers['authorization'];
    const token = authHeader && authHeader.split(' ')[1]; // Bearer TOKEN
    
    if (!token) {
        return res.status(401).json({ error: 'Access token required' });
    }
    
    jwt.verify(token, process.env.JWT_SECRET, (err, user) => {
        if (err) {
            return res.status(403).json({ error: 'Invalid token' });
        }
        req.user = user;
        next();
    });
}

// Protected route
app.get('/api/profile', authenticateToken, async (req, res) => {
    const user = await db.users.findById(req.user.userId);
    res.json(user);
});
```

PASSWORD BEST PRACTICES:

Storage:
✓ Never store plain text
✓ Use bcrypt, scrypt, or Argon2
✓ Salt passwords (unique per user)
✓ Use slow hashing (prevents brute force)

Requirements:
✓ Minimum 12 characters
✓ Mix of upper/lower/numbers/symbols
✓ Check against common passwords
✓ Password expiration policy
✓ Account lockout after failed attempts

2. MULTI-FACTOR AUTHENTICATION
```javascript
const speakeasy = require('speakeasy');
const QRCode = require('qrcode');

// Setup MFA for user
async function setupMFA(userId) {
    // Generate secret
    const secret = speakeasy.generateSecret({
        name: `MyApp (${userId})`,
        length: 32
    });
    
    // Store secret in database
    await db.users.update(userId, {
        mfaSecret: secret.base32,
        mfaEnabled: false // User must verify first
    });
    
    // Generate QR code for Google Authenticator
    const qrCodeUrl = await QRCode.toDataURL(secret.otpauth_url);
    
    return {
        secret: secret.base32,
        qrCode: qrCodeUrl
    };
}

// Verify MFA token
async function verifyMFA(userId, token) {
    const user = await db.users.findById(userId);
    
    const verified = speakeasy.totp.verify({
        secret: user.mfaSecret,
        encoding: 'base32',
        token: token,
        window: 2 // Allow 2 time steps (60 seconds)
    });
    
    if (verified) {
        // Enable MFA if first time
        if (!user.mfaEnabled) {
            await db.users.update(userId, { mfaEnabled: true });
        }
        return true;
    }
    
    return false;
}

// Login with MFA
async function loginWithMFA(email, password, mfaToken) {
    // Step 1: Verify password
    const user = await db.users.findOne({ email });
    if (!user) throw new Error('Invalid credentials');
    
    const isValidPassword = await bcrypt.compare(password, user.password);
    if (!isValidPassword) throw new Error('Invalid credentials');
    
    // Step 2: Verify MFA if enabled
    if (user.mfaEnabled) {
        if (!mfaToken) {
            return { requiresMFA: true };
        }
        
        const isValidMFA = await verifyMFA(user.id, mfaToken);
        if (!isValidMFA) {
            throw new Error('Invalid MFA token');
        }
    }
    
    // Generate JWT token
    const token = jwt.sign(
        { userId: user.id, email: user.email },
        process.env.JWT_SECRET,
        { expiresIn: '1h' }
    );
    
    return { token, user };
}
```

3. BIOMETRIC AUTHENTICATION
```javascript
// WebAuthn API for biometric authentication
async function registerBiometric(userId) {
    // Server generates challenge
    const challenge = crypto.randomBytes(32);
    
    // Store challenge temporarily
    await redis.setex(`webauthn:${userId}`, 300, challenge.toString('base64'));
    
    // Send to client
    return {
        challenge: challenge.toString('base64'),
        rp: {
            name: 'My Application',
            id: 'example.com'
        },
        user: {
            id: userId,
            name: user.email,
            displayName: user.name
        },
        pubKeyCredParams: [
            { alg: -7, type: 'public-key' }, // ES256
            { alg: -257, type: 'public-key' } // RS256
        ],
        authenticatorSelection: {
            authenticatorAttachment: 'platform', // Use device's biometric
            userVerification: 'required'
        }
    };
}

async function verifyBiometric(userId, credential) {
    const storedChallenge = await redis.get(`webauthn:${userId}`);
    
    // Verify credential response
    const verification = await verifyAuthenticationResponse({
        credential,
        expectedChallenge: storedChallenge,
        expectedOrigin: 'https://example.com',
        expectedRPID: 'example.com'
    });
    
    if (verification.verified) {
        // Store credential for future use
        await db.credentials.create({
            userId,
            credentialId: credential.id,
            publicKey: verification.publicKey,
            counter: verification.counter
        });
        
        return true;
    }
    
    return false;
}
```

4. SOCIAL LOGIN (OAuth)
```javascript
const passport = require('passport');
const GoogleStrategy = require('passport-google-oauth20').Strategy;

// Configure Google OAuth
passport.use(new GoogleStrategy({
    clientID: process.env.GOOGLE_CLIENT_ID,
    clientSecret: process.env.GOOGLE_CLIENT_SECRET,
    callbackURL: '/auth/google/callback'
  },
  async (accessToken, refreshToken, profile, done) => {
    try {
      // Find or create user
      let user = await db.users.findOne({ googleId: profile.id });
      
      if (!user) {
        user = await db.users.create({
          googleId: profile.id,
          email: profile.emails[0].value,
          name: profile.displayName,
          avatar: profile.photos[0].value
        });
      }
      
      return done(null, user);
    } catch (error) {
      return done(error);
    }
  }
));

// Routes
app.get('/auth/google',
  passport.authenticate('google', { scope: ['profile', 'email'] })
);

app.get('/auth/google/callback',
  passport.authenticate('google', { failureRedirect: '/login' }),
  (req, res) => {
    // Generate JWT for our application
    const token = jwt.sign(
      { userId: req.user.id, email: req.user.email },
      process.env.JWT_SECRET,
      { expiresIn: '1h' }
    );
    
    res.redirect(`/dashboard?token=${token}`);
  }
);
```

AUTHENTICATION FLOW:

Basic Authentication Flow:
1. User submits credentials
2. Server validates credentials
3. Server generates token (JWT)
4. Client stores token
5. Client sends token with each request
6. Server validates token

```
┌─────────┐                     ┌─────────┐
│ Client  │                     │ Server  │
└────┬────┘                     └────┬────┘
     │                               │
     │ POST /login                   │
     │ {email, password}             │
     ├──────────────────────────────>│
     │                               │
     │                          Verify credentials
     │                          Generate JWT
     │                               │
     │ 200 OK                        │
     │ {token: "eyJ..."}             │
     │<──────────────────────────────┤
     │                               │
Store token                          │
     │                               │
     │ GET /api/profile              │
     │ Authorization: Bearer eyJ...  │
     ├──────────────────────────────>│
     │                               │
     │                          Verify token
     │                          Fetch profile
     │                               │
     │ 200 OK                        │
     │ {user data}                   │
     │<──────────────────────────────┤
     │                               │
```

SESSION-BASED vs TOKEN-BASED:

SESSION-BASED:
├─ Server stores session
├─ Client stores session ID
├─ Stateful (server remembers)
├─ Works with cookies
└─ Hard to scale (need shared session store)

TOKEN-BASED (JWT):
├─ Server doesn't store token
├─ Client stores token
├─ Stateless (server doesn't remember)
├─ Works across domains
└─ Easy to scale

COMPLETE AUTHENTICATION SYSTEM:
```javascript
const express = require('express');
const bcrypt = require('bcrypt');
const jwt = require('jsonwebtoken');
const rateLimit = require('express-rate-limit');

const app = express();
app.use(express.json());

// Rate limiting to prevent brute force
const loginLimiter = rateLimit({
    windowMs: 15 * 60 * 1000, // 15 minutes
    max: 5, // 5 attempts
    message: 'Too many login attempts, please try again later'
});

// Register
app.post('/api/auth/register', async (req, res) => {
    try {
        const { email, password, name } = req.body;
        
        // Validation
        if (!email || !password || !name) {
            return res.status(400).json({ error: 'All fields required' });
        }
        
        if (password.length < 12) {
            return res.status(400).json({ error: 'Password must be at least 12 characters' });
        }
        
        // Check if user exists
        const existingUser = await db.users.findOne({ email });
        if (existingUser) {
            return res.status(409).json({ error: 'Email already registered' });
        }
        
        // Hash password
        const hashedPassword = await bcrypt.hash(password, 10);
        
        // Create user
        const user = await db.users.create({
            email,
            password: hashedPassword,
            name,
            createdAt: new Date()
        });
        
        // Generate token
        const token = jwt.sign(
            { userId: user.id, email: user.email },
            process.env.JWT_SECRET,
            { expiresIn: '24h' }
        );
        
        res.status(201).json({
            token,
            user: { id: user.id, email: user.email, name: user.name }
        });
    } catch (error) {
        console.error('Registration error:', error);
        res.status(500).json({ error: 'Registration failed' });
    }
});

// Login
app.post('/api/auth/login', loginLimiter, async (req, res) => {
    try {
        const { email, password } = req.body;
        
        if (!email || !password) {
            return res.status(400).json({ error: 'Email and password required' });
        }
        
        // Find user
        const user = await db.users.findOne({ email });
        if (!user) {
            return res.status(401).json({ error: 'Invalid credentials' });
        }
        
        // Check if account locked
        if (user.lockUntil && user.lockUntil > Date.now()) {
            return res.status(423).json({ error: 'Account locked. Try again later.' });
        }
        
        // Verify password
        const isValid = await bcrypt.compare(password, user.password);
        
        if (!isValid) {
            // Increment failed attempts
            await db.users.update(user.id, {
                failedAttempts: (user.failedAttempts || 0) + 1,
                lockUntil: (user.failedAttempts >= 4) ? Date.now() + 15 * 60 * 1000 : null
            });
            
            return res.status(401).json({ error: 'Invalid credentials' });
        }
        
        // Reset failed attempts
        await db.users.update(user.id, {
            failedAttempts: 0,
            lockUntil: null,
            lastLogin: new Date()
        });
        
        // Generate token
        const token = jwt.sign(
            { userId: user.id, email: user.email },
            process.env.JWT_SECRET,
            { expiresIn: '24h' }
        );
        
        res.json({
            token,
            user: { id: user.id, email: user.email, name: user.name }
        });
    } catch (error) {
        console.error('Login error:', error);
        res.status(500).json({ error: 'Login failed' });
    }
});

// Refresh token
app.post('/api/auth/refresh', authenticateToken, async (req, res) => {
    try {
        const user = req.user;
        
        // Generate new token
        const token = jwt.sign(
            { userId: user.userId, email: user.email },
            process.env.JWT_SECRET,
            { expiresIn: '24h' }
        );
        
        res.json({ token });
    } catch (error) {
        console.error('Refresh error:', error);
        res.status(500).json({ error: 'Token refresh failed' });
    }
});

// Logout (if using token blacklist)
app.post('/api/auth/logout', authenticateToken, async (req, res) => {
    try {
        // Add token to blacklist (Redis)
        const token = req.headers.authorization.split(' ')[1];
        const decoded = jwt.decode(token);
        const expiresIn = decoded.exp - Math.floor(Date.now() / 1000);
        
        await redis.setex(`blacklist:${token}`, expiresIn, '1');
        
        res.json({ message: 'Logged out successfully' });
    } catch (error) {
        console.error('Logout error:', error);
        res.status(500).json({ error: 'Logout failed' });
    }
});

// Middleware to check blacklist
async function checkBlacklist(req, res, next) {
    const token = req.headers.authorization?.split(' ')[1];
    if (!token) return next();
    
    const blacklisted = await redis.get(`blacklist:${token}`);
    if (blacklisted) {
        return res.status(401).json({ error: 'Token invalidated' });
    }
    
    next();
}

app.use(checkBlacklist);
```

AUTHENTICATION BEST PRACTICES:

✓ Use HTTPS only
✓ Hash passwords with bcrypt/scrypt/Argon2
✓ Implement rate limiting
✓ Use MFA for sensitive operations
✓ Lock accounts after failed attempts
✓ Rotate secrets regularly
✓ Monitor for suspicious activity
✓ Use secure session management
✓ Implement password reset safely
✓ Log authentication events
```

### Authorization Fundamentals

```
┌────────────────────────────────────────────────────────────────┐
│                   AUTHORIZATION                                 │
└────────────────────────────────────────────────────────────────┘

AUTHORIZATION = What you can do

After authentication proves WHO you are,
authorization determines WHAT you can access.

AUTHORIZATION MODELS:

1. ACCESS CONTROL LIST (ACL)
   Each resource has list of who can access it
   
   File permissions:
   ├─ Owner: Read, Write, Execute
   ├─ Group: Read, Execute
   └─ Others: Read

2. ROLE-BASED ACCESS CONTROL (RBAC)
   Users assigned to roles
   Roles have permissions
   
   Roles:
   ├─ Admin: All permissions
   ├─ Editor: Create, Read, Update
   ├─ Viewer: Read only
   └─ Guest: Limited read

3. ATTRIBUTE-BASED ACCESS CONTROL (ABAC)
   Access based on attributes
   
   Attributes:
   ├─ User attributes (department, level)
   ├─ Resource attributes (classification, owner)
   ├─ Environment (time, location, device)
   └─ Action (read, write, delete)

4. POLICY-BASED ACCESS CONTROL (PBAC)
   Flexible policies define access
   
   Policy: "Allow users in Sales department
            to read customer data
            during business hours"

REAL-WORLD ANALOGY:

Office Building:
├─ Authentication: Badge to enter building
├─ Authorization: Badge determines floors you can access
│  ├─ CEO: All floors
│  ├─ Manager: Floors 1-3
│  └─ Employee: Floor 1 only

ROLE-BASED ACCESS CONTROL (RBAC):

Most common authorization model

```javascript
// Define roles and permissions
const roles = {
    admin: {
        permissions: [
            'users:create',
            'users:read',
            'users:update',
            'users:delete',
            'posts:create',
            'posts:read',
            'posts:update',
            'posts:delete',
            'settings:update'
        ]
    },
    editor: {
        permissions: [
            'users:read',
            'posts:create',
            'posts:read',
            'posts:update',
            'posts:delete'
        ]
    },
    viewer: {
        permissions: [
            'users:read',
            'posts:read'
        ]
    },
    user: {
        permissions: [
            'posts:read',
            'posts:create_own'
        ]
    }
};

// Middleware to check permissions
function authorize(requiredPermission) {
    return async (req, res, next) => {
        try {
            // Get user from token
            const userId = req.user.userId;
            const user = await db.users.findById(userId);
            
            if (!user) {
                return res.status(401).json({ error: 'Unauthorized' });
            }
            
            // Get user's role
            const userRole = roles[user.role];
            
            if (!userRole) {
                return res.status(403).json({ error: 'Invalid role' });
            }
            
            // Check if user has required permission
            if (!userRole.permissions.includes(requiredPermission)) {
                return res.status(403).json({ 
                    error: 'Insufficient permissions',
                    required: requiredPermission,
                    userPermissions: userRole.permissions
                });
            }
            
            next();
        } catch (error) {
            console.error('Authorization error:', error);
            res.status(500).json({ error: 'Authorization failed' });
        }
    };
}

// Usage in routes
app.get('/api/users', 
    authenticateToken,
    authorize('users:read'),
    async (req, res) => {
        const users = await db.users.find();
        res.json(users);
    }
);

app.post('/api/users',
    authenticateToken,
    authorize('users:create'),
    async (req, res) => {
        const user = await db.users.create(req.body);
        res.status(201).json(user);
    }
);

app.delete('/api/users/:id',
    authenticateToken,
    authorize('users:delete'),
    async (req, res) => {
        await db.users.delete(req.params.id);
        res.status(204).send();
    }
);

// Resource-based authorization (user can only edit own posts)
app.put('/api/posts/:id',
    authenticateToken,
    async (req, res) => {
        const post = await db.posts.findById(req.params.id);
        
        if (!post) {
            return res.status(404).json({ error: 'Post not found' });
        }
        
        // Check if user owns the post or is admin
        const user = await db.users.findById(req.user.userId);
        const isOwner = post.authorId === req.user.userId;
        const isAdmin = user.role === 'admin';
        
        if (!isOwner && !isAdmin) {
            return res.status(403).json({ error: 'Can only edit own posts' });
        }
        
        const updatedPost = await db.posts.update(req.params.id, req.body);
        res.json(updatedPost);
    }
);
```

HIERARCHICAL RBAC:
```javascript
// Role hierarchy
const roleHierarchy = {
    admin: ['editor', 'viewer', 'user'],
    editor: ['viewer', 'user'],
    viewer: ['user'],
    user: []
};

// Check if role inherits permissions from another role
function inheritsFrom(userRole, targetRole) {
    if (userRole === targetRole) return true;
    return roleHierarchy[userRole]?.includes(targetRole) || false;
}

// Enhanced authorization with hierarchy
function authorizeWithHierarchy(requiredPermission) {
    return async (req, res, next) => {
        const user = await db.users.findById(req.user.userId);
        
        // Check direct permissions
        const userPermissions = roles[user.role]?.permissions || [];
        if (userPermissions.includes(requiredPermission)) {
            return next();
        }
        
        // Check inherited permissions
        for (const inheritedRole of roleHierarchy[user.role] || []) {
            const inheritedPermissions = roles[inheritedRole]?.permissions || [];
            if (inheritedPermissions.includes(requiredPermission)) {
                return next();
            }
        }
        
        res.status(403).json({ error: 'Insufficient permissions' });
    };
}
```

ATTRIBUTE-BASED ACCESS CONTROL (ABAC):
```javascript
// ABAC policy engine
class ABACEngine {
    constructor() {
        this.policies = [];
    }
    
    addPolicy(policy) {
        this.policies.push(policy);
    }
    
    async evaluate(subject, resource, action, environment) {
        for (const policy of this.policies) {
            const result = await policy.evaluate(subject, resource, action, environment);
            
            if (result === 'allow') return true;
            if (result === 'deny') return false;
        }
        
        // Default deny
        return false;
    }
}

// Example policies
const departmentPolicy = {
    name: 'Department Access Policy',
    evaluate: async (subject, resource, action, environment) => {
        // Allow users to access resources in their department
        if (subject.department === resource.department) {
            return 'allow';
        }
        return 'neutral';
    }
};

const businessHoursPolicy = {
    name: 'Business Hours Policy',
    evaluate: async (subject, resource, action, environment) => {
        const hour = new Date().getHours();
        const isBusinessHours = hour >= 9 && hour < 17;
        
        // Require business hours for sensitive actions
        if (action === 'delete' && !isBusinessHours) {
            return 'deny';
        }
        
        return 'neutral';
    }
};

const dataClassificationPolicy = {
    name: 'Data Classification Policy',
    evaluate: async (subject, resource, action, environment) => {
        // Only managers can access confidential data
        if (resource.classification === 'confidential' && subject.level < 5) {
            return 'deny';
        }
        
        return 'neutral';
    }
};

// Usage
const abac = new ABACEngine();
abac.addPolicy(departmentPolicy);
abac.addPolicy(businessHoursPolicy);
abac.addPolicy(dataClassificationPolicy);

async function authorizeABAC(req, res, next) {
    const subject = {
        userId: req.user.userId,
        department: req.user.department,
        level: req.user.level
    };
    
    const resource = {
        type: req.params.resourceType,
        id: req.params.resourceId,
        department: req.resource.department,
        classification: req.resource.classification
    };
    
    const action = req.method.toLowerCase();
    
    const environment = {
        time: new Date(),
        ipAddress: req.ip,
        userAgent: req.headers['user-agent']
    };
    
    const allowed = await abac.evaluate(subject, resource, action, environment);
    
    if (!allowed) {
        return res.status(403).json({ error: 'Access denied by policy' });
    }
    
    next();
}
```

AWS IAM (IDENTITY AND ACCESS MANAGEMENT):

IAM is AWS's authorization system

IAM CONCEPTS:
├─ Users: Individual people or services
├─ Groups: Collections of users
├─ Roles: Temporary permissions for AWS services
└─ Policies: JSON documents defining permissions

TERRAFORM IAM INFRASTRUCTURE:

Infrastructure as Code for IAM roles and policies

```hcl
# terraform/iam.tf

# Variables
variable "project_name" {
  description = "Project name"
  type        = string
  default     = "myapp"
}

variable "environment" {
  description = "Environment"
  type        = string
  default     = "dev"
}

# S3 Bucket (example resource)
resource "aws_s3_bucket" "app_bucket" {
  bucket = "${var.project_name}-files-${var.environment}"
  
  tags = {
    Name        = "${var.project_name}-files"
    Environment = var.environment
  }
}

# DynamoDB Table (example resource)
resource "aws_dynamodb_table" "users" {
  name           = "${var.project_name}-users-${var.environment}"
  billing_mode   = "PAY_PER_REQUEST"
  hash_key       = "id"
  
  attribute {
    name = "id"
    type = "S"
  }
  
  tags = {
    Name        = "${var.project_name}-users"
    Environment = var.environment
  }
}

# IAM Policy for S3 Access
resource "aws_iam_policy" "s3_access" {
  name        = "${var.project_name}-s3-access-${var.environment}"
  description = "Allow Lambda to read and write S3 objects"
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "s3:GetObject",
          "s3:PutObject"
        ]
        Resource = "${aws_s3_bucket.app_bucket.arn}/*"
      },
      {
        Effect = "Deny"
        Action = "s3:DeleteBucket"
        Resource = "*"
      }
    ]
  })
}

# IAM Policy for DynamoDB Access
resource "aws_iam_policy" "dynamodb_access" {
  name        = "${var.project_name}-dynamodb-access-${var.environment}"
  description = "Allow Lambda to access DynamoDB table"
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "dynamodb:GetItem",
          "dynamodb:PutItem",
          "dynamodb:UpdateItem",
          "dynamodb:DeleteItem",
          "dynamodb:Query",
          "dynamodb:Scan"
        ]
        Resource = [
          aws_dynamodb_table.users.arn,
          "${aws_dynamodb_table.users.arn}/index/*"
        ]
      }
    ]
  })
}

# IAM Role for Lambda Function
resource "aws_iam_role" "lambda_role" {
  name = "${var.project_name}-lambda-role-${var.environment}"
  
  # Trust policy - who can assume this role
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Principal = {
          Service = "lambda.amazonaws.com"
        }
        Action = "sts:AssumeRole"
      }
    ]
  })
  
  tags = {
    Name        = "${var.project_name}-lambda-role"
    Environment = var.environment
  }
}

# Attach AWS managed policy for Lambda basic execution
resource "aws_iam_role_policy_attachment" "lambda_basic" {
  role       = aws_iam_role.lambda_role.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole"
}

# Attach custom S3 access policy
resource "aws_iam_role_policy_attachment" "lambda_s3" {
  role       = aws_iam_role.lambda_role.name
  policy_arn = aws_iam_policy.s3_access.arn
}

# Attach custom DynamoDB access policy
resource "aws_iam_role_policy_attachment" "lambda_dynamodb" {
  role       = aws_iam_role.lambda_role.name
  policy_arn = aws_iam_policy.dynamodb_access.arn
}

# Read-only IAM Role (for read-only Lambda functions)
resource "aws_iam_role" "lambda_readonly_role" {
  name = "${var.project_name}-lambda-readonly-${var.environment}"
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Principal = {
          Service = "lambda.amazonaws.com"
        }
        Action = "sts:AssumeRole"
      }
    ]
  })
}

# Read-only policy
resource "aws_iam_policy" "readonly_access" {
  name        = "${var.project_name}-readonly-${var.environment}"
  description = "Read-only access to resources"
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "s3:GetObject",
          "s3:ListBucket"
        ]
        Resource = [
          aws_s3_bucket.app_bucket.arn,
          "${aws_s3_bucket.app_bucket.arn}/*"
        ]
      },
      {
        Effect = "Allow"
        Action = [
          "dynamodb:GetItem",
          "dynamodb:Query",
          "dynamodb:Scan"
        ]
        Resource = aws_dynamodb_table.users.arn
      }
    ]
  })
}

resource "aws_iam_role_policy_attachment" "lambda_readonly" {
  role       = aws_iam_role.lambda_readonly_role.name
  policy_arn = aws_iam_policy.readonly_access.arn
}

# Admin IAM Role (for admin operations)
resource "aws_iam_role" "lambda_admin_role" {
  name = "${var.project_name}-lambda-admin-${var.environment}"
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Principal = {
          Service = "lambda.amazonaws.com"
        }
        Action = "sts:AssumeRole"
      }
    ]
  })
}

# Admin policy with time-based conditions
resource "aws_iam_policy" "admin_access" {
  name        = "${var.project_name}-admin-${var.environment}"
  description = "Admin access with conditions"
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "s3:*",
          "dynamodb:*"
        ]
        Resource = "*"
        Condition = {
          IpAddress = {
            "aws:SourceIp" = ["10.0.0.0/8"]  # VPC only
          }
        }
      }
    ]
  })
}

resource "aws_iam_role_policy_attachment" "lambda_admin" {
  role       = aws_iam_role.lambda_admin_role.name
  policy_arn = aws_iam_policy.admin_access.arn
}

# Outputs
output "lambda_role_arn" {
  description = "Lambda execution role ARN"
  value       = aws_iam_role.lambda_role.arn
}

output "lambda_readonly_role_arn" {
  description = "Lambda read-only role ARN"
  value       = aws_iam_role.lambda_readonly_role.arn
}

output "lambda_admin_role_arn" {
  description = "Lambda admin role ARN"
  value       = aws_iam_role.lambda_admin_role.arn
}

output "s3_bucket_name" {
  description = "S3 bucket name"
  value       = aws_s3_bucket.app_bucket.id
}

output "dynamodb_table_name" {
  description = "DynamoDB table name"
  value       = aws_dynamodb_table.users.name
}
```

APPLICATION CODE (JavaScript):

Lambda functions use IAM roles defined in Terraform

```javascript
// lambda/users/create.js
// Uses IAM role: lambda_role (with DynamoDB write access)
const AWS = require('aws-sdk');
const dynamodb = new AWS.DynamoDB.DocumentClient();
const { v4: uuidv4 } = require('uuid');

exports.handler = async (event) => {
    try {
        const body = JSON.parse(event.body);
        
        // Validation
        if (!body.email || !body.name) {
            return {
                statusCode: 400,
                body: JSON.stringify({ error: 'Email and name required' })
            };
        }
        
        const user = {
            id: uuidv4(),
            email: body.email,
            name: body.name,
            createdAt: new Date().toISOString()
        };
        
        // IAM role allows this action
        await dynamodb.put({
            TableName: process.env.USERS_TABLE,
            Item: user
        }).promise();
        
        return {
            statusCode: 201,
            body: JSON.stringify(user)
        };
    } catch (error) {
        console.error('Error:', error);
        
        // Check if it's a permissions error
        if (error.code === 'AccessDeniedException') {
            return {
                statusCode: 403,
                body: JSON.stringify({ 
                    error: 'Permission denied',
                    message: 'IAM role lacks required permissions'
                })
            };
        }
        
        return {
            statusCode: 500,
            body: JSON.stringify({ error: 'Internal server error' })
        };
    }
};

// lambda/users/get.js
// Uses IAM role: lambda_readonly_role (read-only access)
exports.handler = async (event) => {
    try {
        const userId = event.pathParameters.id;
        
        // IAM role allows read operations
        const result = await dynamodb.get({
            TableName: process.env.USERS_TABLE,
            Key: { id: userId }
        }).promise();
        
        if (!result.Item) {
            return {
                statusCode: 404,
                body: JSON.stringify({ error: 'User not found' })
            };
        }
        
        return {
            statusCode: 200,
            body: JSON.stringify(result.Item)
        };
    } catch (error) {
        console.error('Error:', error);
        return {
            statusCode: 500,
            body: JSON.stringify({ error: 'Internal server error' })
        };
    }
};

// lambda/files/process.js
// Uses IAM role: lambda_role (with S3 and DynamoDB access)
const s3 = new AWS.S3();

exports.handler = async (event) => {
    try {
        const { userId, fileName } = JSON.parse(event.body);
        
        // IAM role allows S3 read
        const object = await s3.getObject({
            Bucket: process.env.BUCKET_NAME,
            Key: `uploads/${fileName}`
        }).promise();
        
        console.log(`Processing file: ${fileName}`);
        const processedData = processFile(object.Body);
        
        // IAM role allows S3 write
        await s3.putObject({
            Bucket: process.env.BUCKET_NAME,
            Key: `processed/${fileName}`,
            Body: processedData
        }).promise();
        
        // IAM role allows DynamoDB write
        await dynamodb.update({
            TableName: process.env.USERS_TABLE,
            Key: { id: userId },
            UpdateExpression: 'SET lastProcessed = :timestamp, #status = :status',
            ExpressionAttributeNames: {
                '#status': 'status'
            },
            ExpressionAttributeValues: {
                ':timestamp': new Date().toISOString(),
                ':status': 'processed'
            }
        }).promise();
        
        return {
            statusCode: 200,
            body: JSON.stringify({ 
                message: 'File processed successfully',
                fileName: fileName
            })
        };
    } catch (error) {
        console.error('Error:', error);
        
        if (error.code === 'AccessDenied' || error.code === 'AccessDeniedException') {
            return {
                statusCode: 403,
                body: JSON.stringify({ 
                    error: 'Permission denied',
                    details: error.message
                })
            };
        }
        
        return {
            statusCode: 500,
            body: JSON.stringify({ error: 'Processing failed' })
        };
    }
};

function processFile(data) {
    // File processing logic
    return data;
}

// lambda/admin/cleanup.js
// Uses IAM role: lambda_admin_role (admin access with IP restriction)
exports.handler = async (event) => {
    try {
        // This Lambda can only be invoked from within VPC (IP restriction in IAM policy)
        
        // Admin operation: Delete old records
        const cutoffDate = new Date();
        cutoffDate.setDate(cutoffDate.getDate() - 90); // 90 days ago
        
        const result = await dynamodb.scan({
            TableName: process.env.USERS_TABLE,
            FilterExpression: 'createdAt < :cutoff',
            ExpressionAttributeValues: {
                ':cutoff': cutoffDate.toISOString()
            }
        }).promise();
        
        console.log(`Found ${result.Items.length} old records`);
        
        // Delete old records
        for (const item of result.Items) {
            await dynamodb.delete({
                TableName: process.env.USERS_TABLE,
                Key: { id: item.id }
            }).promise();
        }
        
        // Admin operation: Clean up old S3 files
        const s3Objects = await s3.listObjectsV2({
            Bucket: process.env.BUCKET_NAME,
            Prefix: 'processed/'
        }).promise();
        
        const oldFiles = s3Objects.Contents.filter(obj => {
            return new Date(obj.LastModified) < cutoffDate;
        });
        
        for (const file of oldFiles) {
            await s3.deleteObject({
                Bucket: process.env.BUCKET_NAME,
                Key: file.Key
            }).promise();
        }
        
        return {
            statusCode: 200,
            body: JSON.stringify({ 
                message: 'Cleanup completed',
                deletedUsers: result.Items.length,
                deletedFiles: oldFiles.length
            })
        };
    } catch (error) {
        console.error('Error:', error);
        return {
            statusCode: 500,
            body: JSON.stringify({ error: 'Cleanup failed' })
        };
    }
};
```

LAMBDA TERRAFORM CONFIGURATION:

Connect Lambda functions to IAM roles

```hcl
# terraform/lambda.tf

# Lambda function with standard role
resource "aws_lambda_function" "create_user" {
  filename         = "lambda_packages/create_user.zip"
  function_name    = "${var.project_name}-create-user-${var.environment}"
  role            = aws_iam_role.lambda_role.arn  # Standard role
  handler         = "create.handler"
  runtime         = "nodejs18.x"
  timeout         = 10
  
  environment {
    variables = {
      USERS_TABLE = aws_dynamodb_table.users.name
    }
  }
}

# Lambda function with read-only role
resource "aws_lambda_function" "get_user" {
  filename         = "lambda_packages/get_user.zip"
  function_name    = "${var.project_name}-get-user-${var.environment}"
  role            = aws_iam_role.lambda_readonly_role.arn  # Read-only role
  handler         = "get.handler"
  runtime         = "nodejs18.x"
  timeout         = 10
  
  environment {
    variables = {
      USERS_TABLE = aws_dynamodb_table.users.name
    }
  }
}

# Lambda function with admin role (VPC-only)
resource "aws_lambda_function" "admin_cleanup" {
  filename         = "lambda_packages/cleanup.zip"
  function_name    = "${var.project_name}-admin-cleanup-${var.environment}"
  role            = aws_iam_role.lambda_admin_role.arn  # Admin role
  handler         = "cleanup.handler"
  runtime         = "nodejs18.x"
  timeout         = 300  # 5 minutes for cleanup
  
  vpc_config {
    subnet_ids         = var.private_subnet_ids
    security_group_ids = var.lambda_security_group_ids
  }
  
  environment {
    variables = {
      USERS_TABLE = aws_dynamodb_table.users.name
      BUCKET_NAME = aws_s3_bucket.app_bucket.id
    }
  }
}
```

DEPLOYMENT:

```bash
# 1. Deploy IAM infrastructure
cd terraform
terraform init
terraform plan
terraform apply

# 2. Package Lambda functions
cd ../lambda
zip -r ../terraform/lambda_packages/create_user.zip users/create.js node_modules/
zip -r ../terraform/lambda_packages/get_user.zip users/get.js node_modules/
zip -r ../terraform/lambda_packages/cleanup.zip admin/cleanup.js node_modules/

# 3. Deploy Lambda functions
cd ../terraform
terraform apply

# 4. Test permissions
aws lambda invoke \
  --function-name myapp-create-user-dev \
  --payload '{"body": "{\"email\":\"test@example.com\",\"name\":\"Test\"}"}' \
  response.json

# 5. Verify IAM permissions
aws iam get-role --role-name myapp-lambda-role-dev
aws iam list-attached-role-policies --role-name myapp-lambda-role-dev

# 6. Test with insufficient permissions (should fail)
# Try to delete S3 bucket with lambda_role (has Deny policy)
```

IAM POLICY EXAMPLES:

```hcl
# Least privilege policy (specific actions on specific resources)
resource "aws_iam_policy" "least_privilege" {
  name = "least-privilege-example"
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = ["dynamodb:GetItem"]
        Resource = aws_dynamodb_table.users.arn
        Condition = {
          StringEquals = {
            "dynamodb:LeadingKeys" = ["$${aws:userid}"]  # User can only read own data
          }
        }
      }
    ]
  })
}

# Time-based access policy
resource "aws_iam_policy" "time_based" {
  name = "time-based-access"
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = "s3:*"
        Resource = "*"
        Condition = {
          DateGreaterThan = {
            "aws:CurrentTime" = "2024-01-01T00:00:00Z"
          }
          DateLessThan = {
            "aws:CurrentTime" = "2024-12-31T23:59:59Z"
          }
        }
      }
    ]
  })
}

# MFA-required policy
resource "aws_iam_policy" "mfa_required" {
  name = "mfa-required"
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = "*"
        Resource = "*"
        Condition = {
          BoolIfExists = {
            "aws:MultiFactorAuthPresent" = "true"
          }
        }
      }
    ]
  })
}
```

IAM BEST PRACTICES:

✓ Use least privilege principle
✓ Use roles instead of users for services
✓ Enable MFA for privileged users
✓ Rotate credentials regularly
✓ Use IAM policies not inline policies
✓ Monitor with CloudTrail
✓ Use temporary credentials (STS)
✓ Avoid root account for daily tasks
✓ Use policy conditions for extra security

COMPLETE AUTHORIZATION SYSTEM:
```javascript
// Comprehensive authorization middleware
class AuthorizationSystem {
    constructor() {
        this.roles = new Map();
        this.permissions = new Map();
    }
    
    // Define role
    defineRole(roleName, permissions, inherits = []) {
        this.roles.set(roleName, {
            permissions,
            inherits
        });
    }
    
    // Define permission
    definePermission(name, description) {
        this.permissions.set(name, { name, description });
    }
    
    // Get all permissions for a role (including inherited)
    getRolePermissions(roleName) {
        const role = this.roles.get(roleName);
        if (!role) return [];
        
        const permissions = new Set(role.permissions);
        
        // Add inherited permissions
        for (const inheritedRole of role.inherits) {
            const inheritedPerms = this.getRolePermissions(inheritedRole);
            inheritedPerms.forEach(p => permissions.add(p));
        }
        
        return Array.from(permissions);
    }
    
    // Check if user has permission
    async userHasPermission(userId, permission) {
        const user = await db.users.findById(userId);
        if (!user) return false;
        
        const userPermissions = this.getRolePermissions(user.role);
        return userPermissions.includes(permission);
    }
    
    // Middleware factory
    require(permission) {
        return async (req, res, next) => {
            const hasPermission = await this.userHasPermission(
                req.user.userId,
                permission
            );
            
            if (!hasPermission) {
                return res.status(403).json({
                    error: 'Forbidden',
                    message: `Required permission: ${permission}`
                });
            }
            
            next();
        };
    }
    
    // Check multiple permissions (AND)
    requireAll(...permissions) {
        return async (req, res, next) => {
            for (const permission of permissions) {
                const hasPermission = await this.userHasPermission(
                    req.user.userId,
                    permission
                );
                
                if (!hasPermission) {
                    return res.status(403).json({
                        error: 'Forbidden',
                        message: `Required permission: ${permission}`
                    });
                }
            }
            
            next();
        };
    }
    
    // Check multiple permissions (OR)
    requireAny(...permissions) {
        return async (req, res, next) => {
            for (const permission of permissions) {
                const hasPermission = await this.userHasPermission(
                    req.user.userId,
                    permission
                );
                
                if (hasPermission) {
                    return next();
                }
            }
            
            res.status(403).json({
                error: 'Forbidden',
                message: `Required one of: ${permissions.join(', ')}`
            });
        };
    }
}

// Setup authorization system
const authz = new AuthorizationSystem();

// Define permissions
authz.definePermission('users:create', 'Create new users');
authz.definePermission('users:read', 'View users');
authz.definePermission('users:update', 'Update users');
authz.definePermission('users:delete', 'Delete users');
authz.definePermission('posts:create', 'Create posts');
authz.definePermission('posts:read', 'View posts');
authz.definePermission('posts:update', 'Update posts');
authz.definePermission('posts:delete', 'Delete posts');

// Define roles
authz.defineRole('admin', [
    'users:create', 'users:read', 'users:update', 'users:delete',
    'posts:create', 'posts:read', 'posts:update', 'posts:delete'
]);

authz.defineRole('editor', [
    'posts:create', 'posts:read', 'posts:update', 'posts:delete'
], ['viewer']);

authz.defineRole('viewer', [
    'users:read', 'posts:read'
]);

// Use in routes
app.get('/api/users', 
    authenticateToken,
    authz.require('users:read'),
    async (req, res) => {
        const users = await db.users.find();
        res.json(users);
    }
);

app.post('/api/posts',
    authenticateToken,
    authz.require('posts:create'),
    async (req, res) => {
        const post = await db.posts.create({
            ...req.body,
            authorId: req.user.userId
        });
        res.status(201).json(post);
    }
);

app.delete('/api/users/:id',
    authenticateToken,
    authz.requireAll('users:delete', 'users:read'),
    async (req, res) => {
        await db.users.delete(req.params.id);
        res.status(204).send();
    }
);
```

AUTHORIZATION BEST PRACTICES:

✓ Use principle of least privilege
✓ Separate authentication from authorization
✓ Use role-based access control for simplicity
✓ Consider ABAC for complex requirements
✓ Audit authorization decisions
✓ Test permission boundaries
✓ Document roles and permissions
✓ Regular permission reviews
✓ Centralize authorization logic
✓ Handle authorization failures gracefully
```

### Single Sign-On (SSO)

```
┌────────────────────────────────────────────────────────────────┐
│              SINGLE SIGN-ON (SSO)                               │
└────────────────────────────────────────────────────────────────┘

SSO = Log in once, access multiple applications

REAL-WORLD ANALOGY:

Airport Security:
├─ Go through security once (SSO login)
├─ Access all gates and lounges
├─ Don't need to show ID at each gate
└─ One checkpoint for entire airport

WITHOUT SSO:
User → App 1 (login)
User → App 2 (login again)
User → App 3 (login again)
User → App 4 (login again)

WITH SSO:
User → SSO (login once)
     → App 1 (automatic)
     → App 2 (automatic)
     → App 3 (automatic)
     → App 4 (automatic)

SSO BENEFITS:

✓ Better user experience (one login)
✓ Reduced password fatigue
✓ Improved security (fewer passwords)
✓ Centralized access control
✓ Easier onboarding/offboarding
✓ Reduced support costs

SSO PROTOCOLS:

1. SAML (Security Assertion Markup Language)
   Enterprise standard, XML-based

2. OAuth 2.0
   Authorization framework, token-based

3. OpenID Connect (OIDC)
   Identity layer on top of OAuth 2.0

SAML SSO FLOW:

```
┌─────────┐              ┌─────────────┐           ┌─────────────┐
│  User   │              │   Service   │           │Identity     │
│ Browser │              │  Provider   │           │Provider(IdP)│
└────┬────┘              └──────┬──────┘           └──────┬──────┘
     │                          │                         │
     │ 1. Access app            │                         │
     ├─────────────────────────>│                         │
     │                          │                         │
     │ 2. Redirect to IdP       │                         │
     │<─────────────────────────┤                         │
     │                          │                         │
     │ 3. Authenticate          │                         │
     ├─────────────────────────────────────────────────>│
     │                          │                         │
     │ 4. Return SAML Assertion │                         │
     │<─────────────────────────────────────────────────┤
     │                          │                         │
     │ 5. Post assertion to SP  │                         │
     ├─────────────────────────>│                         │
     │                          │ 6. Validate assertion   │
     │                          │                         │
     │ 7. Grant access          │                         │
     │<─────────────────────────┤                         │
     │                          │                         │
```

IMPLEMENTING SSO WITH SAML:
```javascript
const saml = require('passport-saml');
const passport = require('passport');

// SAML Strategy configuration
const samlStrategy = new saml.Strategy(
    {
        // Identity Provider (IdP) settings
        entryPoint: 'https://idp.example.com/sso',
        issuer: 'my-app',
        callbackUrl: 'https://myapp.com/sso/callback',
        cert: process.env.IDP_CERT, // IdP's public certificate
        
        // Service Provider (SP) settings
        privateKey: process.env.SP_PRIVATE_KEY,
        decryptionPvk: process.env.SP_PRIVATE_KEY,
        
        // Attributes to retrieve
        identifierFormat: null,
        wantAssertionsSigned: true,
        wantAuthnResponseSigned: true
    },
    async (profile, done) => {
        try {
            // Profile contains user info from IdP
            const email = profile.email || profile.nameID;
            
            // Find or create user
            let user = await db.users.findOne({ email });
            
            if (!user) {
                user = await db.users.create({
                    email,
                    name: profile.displayName,
                    ssoProvider: 'saml',
                    ssoId: profile.nameID
                });
            }
            
            return done(null, user);
        } catch (error) {
            return done(error);
        }
    }
);

passport.use('saml', samlStrategy);

// SSO routes
app.get('/sso/login',
    passport.authenticate('saml', {
        failureRedirect: '/login',
        failureFlash: true
    })
);

app.post('/sso/callback',
    passport.authenticate('saml', {
        failureRedirect: '/login',
        failureFlash: true
    }),
    (req, res) => {
        // Generate JWT for our application
        const token = jwt.sign(
            { userId: req.user.id, email: req.user.email },
            process.env.JWT_SECRET,
            { expiresIn: '8h' }
        );
        
        res.redirect(`/dashboard?token=${token}`);
    }
);

app.get('/sso/metadata', (req, res) => {
    // Return SP metadata for IdP configuration
    res.type('application/xml');
    res.send(samlStrategy.generateServiceProviderMetadata());
});

app.get('/sso/logout', (req, res) => {
    req.logout();
    res.redirect('/');
});
```

IMPLEMENTING SSO WITH OPENID CONNECT:
```javascript
const { Issuer, Strategy } = require('openid-client');

// Discover OpenID Provider
const issuer = await Issuer.discover('https://accounts.google.com');

const client = new issuer.Client({
    client_id: process.env.OIDC_CLIENT_ID,
    client_secret: process.env.OIDC_CLIENT_SECRET,
    redirect_uris: ['https://myapp.com/auth/callback'],
    response_types: ['code']
});

// OpenID Connect Strategy
const oidcStrategy = new Strategy(
    { client },
    async (tokenSet, userinfo, done) => {
        try {
            console.log('Token set:', tokenSet);
            console.log('User info:', userinfo);
            
            // Find or create user
            let user = await db.users.findOne({ email: userinfo.email });
            
            if (!user) {
                user = await db.users.create({
                    email: userinfo.email,
                    name: userinfo.name,
                    avatar: userinfo.picture,
                    ssoProvider: 'oidc',
                    ssoId: userinfo.sub
                });
            }
            
            // Store tokens for API access
            await db.tokens.upsert(user.id, {
                accessToken: tokenSet.access_token,
                refreshToken: tokenSet.refresh_token,
                expiresAt: new Date(tokenSet.expires_at * 1000)
            });
            
            return done(null, user);
        } catch (error) {
            return done(error);
        }
    }
);

passport.use('oidc', oidcStrategy);

// Routes
app.get('/auth/login',
    passport.authenticate('oidc')
);

app.get('/auth/callback',
    passport.authenticate('oidc', {
        failureRedirect: '/login',
        failureFlash: true
    }),
    (req, res) => {
        // Generate JWT
        const token = jwt.sign(
            { userId: req.user.id, email: req.user.email },
            process.env.JWT_SECRET,
            { expiresIn: '8h' }
        );
        
        res.redirect(`/dashboard?token=${token}`);
    }
);

// Refresh access token
async function refreshAccessToken(userId) {
    const tokens = await db.tokens.findOne({ userId });
    
    if (!tokens.refreshToken) {
        throw new Error('No refresh token available');
    }
    
    const tokenSet = await client.refresh(tokens.refreshToken);
    
    await db.tokens.update(userId, {
        accessToken: tokenSet.access_token,
        refreshToken: tokenSet.refresh_token,
        expiresAt: new Date(tokenSet.expires_at * 1000)
    });
    
    return tokenSet.access_token;
}
```

ENTERPRISE SSO INTEGRATION:
```javascript
// Support multiple SSO providers
const ssoProviders = {
    google: {
        type: 'oidc',
        discoveryUrl: 'https://accounts.google.com',
        clientId: process.env.GOOGLE_CLIENT_ID,
        clientSecret: process.env.GOOGLE_CLIENT_SECRET
    },
    azure: {
        type: 'oidc',
        discoveryUrl: 'https://login.microsoftonline.com/common/v2.0',
        clientId: process.env.AZURE_CLIENT_ID,
        clientSecret: process.env.AZURE_CLIENT_SECRET
    },
    okta: {
        type: 'saml',
        entryPoint: process.env.OKTA_ENTRY_POINT,
        cert: process.env.OKTA_CERT
    }
};

// Dynamic SSO provider selection
app.get('/auth/:provider', async (req, res, next) => {
    const provider = req.params.provider;
    const config = ssoProviders[provider];
    
    if (!config) {
        return res.status(404).json({ error: 'Provider not found' });
    }
    
    passport.authenticate(provider)(req, res, next);
});

// Organization-specific SSO
async function getOrgSSOConfig(email) {
    const domain = email.split('@')[1];
    
    // Look up organization's SSO configuration
    const org = await db.organizations.findOne({ domain });
    
    if (org && org.ssoEnabled) {
        return {
            provider: org.ssoProvider,
            config: org.ssoConfig
        };
    }
    
    return null;
}

app.post('/auth/initiate', async (req, res) => {
    const { email } = req.body;
    
    // Check if organization uses SSO
    const ssoConfig = await getOrgSSOConfig(email);
    
    if (ssoConfig) {
        return res.json({
            usesSSO: true,
            provider: ssoConfig.provider,
            redirectUrl: `/auth/${ssoConfig.provider}`
        });
    }
    
    res.json({
        usesSSO: false,
        method: 'password'
    });
});
```

SSO BEST PRACTICES:

✓ Use industry-standard protocols (SAML, OIDC)
✓ Validate SAML assertions/OIDC tokens
✓ Use HTTPS for all SSO flows
✓ Implement proper session management
✓ Support Single Logout (SLO)
✓ Handle token expiration gracefully
✓ Store minimal user data
✓ Audit SSO access
✓ Implement fallback authentication
✓ Test with multiple IdPs
```

### Keycloak - Open Source Identity and Access Management

```
┌────────────────────────────────────────────────────────────────┐
│                  KEYCLOAK SSO                                   │
└────────────────────────────────────────────────────────────────┘

WHAT IS KEYCLOAK?

Keycloak is an open-source Identity and Access Management (IAM) solution
Provides SSO, user federation, identity brokering, and social login

REAL-WORLD ANALOGY:

Hotel Chain:
├─ Keycloak = Central Reservation System
├─ One account for all hotels (SSO)
├─ Different room types (Realms)
├─ Key cards with access levels (Roles)
└─ Guest preferences synced everywhere (User Federation)

KEYCLOAK FEATURES:

✓ Single Sign-On (SSO)
✓ Identity Brokering (login via Google, Facebook, etc.)
✓ User Federation (LDAP, Active Directory)
✓ Social Login
✓ Multi-Factor Authentication (MFA)
✓ Fine-Grained Authorization
✓ User Management
✓ Admin Console
✓ Account Management Console
✓ Standard Protocols (OIDC, SAML 2.0, OAuth 2.0)

KEYCLOAK ARCHITECTURE:

```
┌──────────────────────────────────────────────────────────────┐
│                    KEYCLOAK SERVER                            │
│                                                               │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐            │
│  │  Realm 1   │  │  Realm 2   │  │  Realm 3   │            │
│  │            │  │            │  │            │            │
│  │  Clients   │  │  Clients   │  │  Clients   │            │
│  │  Users     │  │  Users     │  │  Users     │            │
│  │  Roles     │  │  Roles     │  │  Roles     │            │
│  │  Groups    │  │  Groups    │  │  Groups    │            │
│  └────────────┘  └────────────┘  └────────────┘            │
│                                                               │
│  ┌────────────────────────────────────────────────┐         │
│  │         Identity Providers (IdP)               │         │
│  │  ├─ Google  ├─ GitHub  ├─ Facebook            │         │
│  └────────────────────────────────────────────────┘         │
│                                                               │
│  ┌────────────────────────────────────────────────┐         │
│  │         User Federation                         │         │
│  │  ├─ LDAP  ├─ Active Directory  ├─ Custom       │         │
│  └────────────────────────────────────────────────┘         │
└──────────────────────────────────────────────────────────────┘
         │                    │                   │
         ▼                    ▼                   ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   Web App    │    │  Mobile App  │    │   REST API   │
└──────────────┘    └──────────────┘    └──────────────┘
```

KEYCLOAK AUTHENTICATION FLOW (OIDC Authorization Code):

```
┌──────────┐                ┌──────────┐               ┌──────────┐
│  User    │                │  Client  │               │ Keycloak │
│ Browser  │                │   App    │               │  Server  │
└────┬─────┘                └────┬─────┘               └────┬─────┘
     │                           │                          │
     │ 1. User clicks "Login"    │                          │
     ├──────────────────────────>│                          │
     │                           │                          │
     │                           │ 2. Redirect to Keycloak  │
     │                           │    /auth?client_id=...   │
     │                           │    &redirect_uri=...     │
     │                           │    &response_type=code   │
     │                           │    &scope=openid profile │
     │<──────────────────────────┤                          │
     │                           │                          │
     │ 3. Redirected to Keycloak login page                 │
     ├─────────────────────────────────────────────────────>│
     │                           │                          │
     │                           │   4. Keycloak checks     │
     │                           │      existing session    │
     │                           │                          │
     │ 5. Show login form        │                          │
     │   (if not logged in)      │                          │
     │<─────────────────────────────────────────────────────┤
     │                           │                          │
     │ 6. User enters credentials                           │
     │    (username + password)  │                          │
     ├─────────────────────────────────────────────────────>│
     │                           │                          │
     │                           │   7. Validate credentials│
     │                           │      Check LDAP/DB       │
     │                           │      Apply policies      │
     │                           │                          │
     │                           │   8. If MFA enabled:     │
     │ 9. Show MFA prompt        │      request 2FA code    │
     │<─────────────────────────────────────────────────────┤
     │                           │                          │
     │ 10. Enter MFA code        │                          │
     ├─────────────────────────────────────────────────────>│
     │                           │                          │
     │                           │   11. Verify MFA code    │
     │                           │                          │
     │                           │   12. Create session     │
     │                           │       Generate auth code │
     │                           │                          │
     │ 13. Redirect to callback  │                          │
     │     with authorization code                          │
     │<─────────────────────────────────────────────────────┤
     │                           │                          │
     │ 14. POST to callback      │                          │
     │     ?code=ABC123          │                          │
     ├──────────────────────────>│                          │
     │                           │                          │
     │                           │ 15. Exchange code for    │
     │                           │     tokens (backend)     │
     │                           │     POST /token          │
     │                           │     grant_type=          │
     │                           │     authorization_code   │
     │                           ├─────────────────────────>│
     │                           │                          │
     │                           │   16. Validate code      │
     │                           │       Check PKCE         │
     │                           │       Check redirect_uri │
     │                           │                          │
     │                           │ 17. Return tokens:       │
     │                           │     {                    │
     │                           │       access_token,      │
     │                           │       id_token,          │
     │                           │       refresh_token      │
     │                           │     }                    │
     │                           │<─────────────────────────┤
     │                           │                          │
     │                           │ 18. Decode & validate    │
     │                           │     tokens (JWT)         │
     │                           │                          │
     │ 19. Set session cookie    │                          │
     │     Show dashboard        │                          │
     │<──────────────────────────┤                          │
     │                           │                          │
     │ 20. Access protected      │                          │
     │     resource              │                          │
     ├──────────────────────────>│                          │
     │                           │                          │
     │                           │ 21. Validate token       │
     │                           │     Check signature      │
     │                           │     Check expiration     │
     │                           │                          │
     │                           │ 22. If expired:          │
     │                           │     Use refresh_token    │
     │                           │     POST /token          │
     │                           │     grant_type=          │
     │                           │     refresh_token        │
     │                           ├─────────────────────────>│
     │                           │                          │
     │                           │ 23. Return new tokens    │
     │                           │<─────────────────────────┤
     │                           │                          │
     │ 24. Return protected      │                          │
     │     resource data         │                          │
     │<──────────────────────────┤                          │
     │                           │                          │
```

JWT TOKEN STRUCTURE AND LIFECYCLE:

```
┌────────────────────────────────────────────────────────────────┐
│                  JWT TOKEN LIFECYCLE                            │
└────────────────────────────────────────────────────────────────┘

TOKEN GENERATION (at login):
┌─────────────────────────────────────────────────────────────────┐
│                                                                  │
│  User Authenticates → Keycloak validates → Generate 3 Tokens:   │
│                                                                  │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐ │
│  │  ACCESS TOKEN    │  │    ID TOKEN      │  │REFRESH TOKEN │ │
│  │                  │  │                  │  │              │ │
│  │ Lifetime: 5 min  │  │ Lifetime: 5 min  │  │Lifetime: 30d │ │
│  │ Purpose: API     │  │ Purpose: User    │  │Purpose: Get  │ │
│  │ authorization    │  │ info             │  │new tokens    │ │
│  └──────────────────┘  └──────────────────┘  └──────────────┘ │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘

ACCESS TOKEN (JWT) STRUCTURE:
┌─────────────────────────────────────────────────────────────────┐
│                                                                  │
│  eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6IjEyMyJ9.        │
│  eyJleHAiOjE2MTYyMzkwMjIsImlhdCI6MTYxNjIzODcyMiwianRp...      │
│  SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c                   │
│                                                                  │
│  ├─ HEADER (Base64)                                             │
│  │  {                                                           │
│  │    "alg": "RS256",              ← Signing algorithm          │
│  │    "typ": "JWT",                ← Token type                 │
│  │    "kid": "abc123"              ← Key ID for verification    │
│  │  }                                                           │
│  │                                                              │
│  ├─ PAYLOAD (Base64)                                            │
│  │  {                                                           │
│  │    "exp": 1616239022,           ← Expiration time           │
│  │    "iat": 1616238722,           ← Issued at                 │
│  │    "jti": "uuid-123",           ← JWT ID                    │
│  │    "iss": "http://keycloak/realms/myapp",  ← Issuer         │
│  │    "aud": "myapp-api",          ← Audience                  │
│  │    "sub": "user-id-456",        ← Subject (user ID)         │
│  │    "typ": "Bearer",             ← Token type                │
│  │    "azp": "myapp-frontend",     ← Authorized party          │
│  │    "session_state": "sess-789", ← Session reference         │
│  │    "scope": "openid profile email",  ← Requested scopes     │
│  │    "email_verified": true,                                  │
│  │    "name": "John Doe",                                      │
│  │    "preferred_username": "john",                            │
│  │    "given_name": "John",                                    │
│  │    "family_name": "Doe",                                    │
│  │    "email": "john@example.com",                             │
│  │    "realm_access": {            ← Realm-level roles         │
│  │      "roles": ["user", "editor"]                            │
│  │    },                                                        │
│  │    "resource_access": {         ← Client-level roles        │
│  │      "myapp-api": {                                         │
│  │        "roles": ["read", "write"]                           │
│  │      }                                                       │
│  │    }                                                         │
│  │  }                                                           │
│  │                                                              │
│  └─ SIGNATURE (RSA-256)                                         │
│     RSASHA256(                                                  │
│       base64UrlEncode(header) + "." +                           │
│       base64UrlEncode(payload),                                 │
│       private_key                                               │
│     )                                                           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘

TOKEN USAGE FLOW:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Time: T+0min     [Login] → Get access_token (exp: T+5min)      │
│                             Get refresh_token (exp: T+30days)     │
│           ┌──────────────────────────────────────┐               │
│           │   Use access_token for API calls    │               │
│           └──────────────────────────────────────┘               │
│                          │                                        │
│  Time: T+4min            │ API Request with access_token         │
│                          │ ✓ Token valid                         │
│                          │ ✓ Return data                         │
│                          │                                        │
│  Time: T+5min            │ API Request with access_token         │
│                          │ ✗ Token expired!                      │
│                          ▼                                        │
│           ┌──────────────────────────────────────┐               │
│           │   Use refresh_token to get new       │               │
│           │   access_token (exp: T+10min)        │               │
│           └──────────────────────────────────────┘               │
│                          │                                        │
│  Time: T+10min           │ API Request with NEW access_token     │
│                          │ ✓ Token valid                         │
│                          │ ✓ Return data                         │
│                          │                                        │
│  Time: T+30days          │ Refresh token expires                │
│                          ▼                                        │
│           ┌──────────────────────────────────────┐               │
│           │   User must login again              │               │
│           └──────────────────────────────────────┘               │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

TOKEN REFRESH MECHANISM:
┌─────────────┐              ┌─────────────┐              ┌──────────┐
│   Client    │              │     API     │              │ Keycloak │
└──────┬──────┘              └──────┬──────┘              └────┬─────┘
       │                            │                          │
       │ 1. API request with        │                          │
       │    access_token            │                          │
       ├───────────────────────────>│                          │
       │                            │                          │
       │                            │ 2. Verify token          │
       │                            │    - Check signature     │
       │                            │    - Check expiration    │
       │                            │    ✗ Expired!            │
       │                            │                          │
       │ 3. 401 Unauthorized        │                          │
       │    Token expired           │                          │
       │<───────────────────────────┤                          │
       │                            │                          │
       │ 4. POST /token             │                          │
       │    grant_type=refresh_token│                          │
       │    refresh_token=xyz...    │                          │
       ├───────────────────────────────────────────────────────>│
       │                            │                          │
       │                            │   5. Validate refresh    │
       │                            │      token               │
       │                            │      - Check signature   │
       │                            │      - Check expiration  │
       │                            │      - Check session     │
       │                            │                          │
       │ 6. Return new tokens:      │                          │
       │    {                       │                          │
       │      access_token: new,    │                          │
       │      refresh_token: new,   │                          │
       │      expires_in: 300       │                          │
       │    }                       │                          │
       │<───────────────────────────────────────────────────────┤
       │                            │                          │
       │ 7. Store new tokens        │                          │
       │                            │                          │
       │ 8. Retry API request       │                          │
       │    with NEW access_token   │                          │
       ├───────────────────────────>│                          │
       │                            │                          │
       │                            │ 9. Verify new token      │
       │                            │    ✓ Valid!              │
       │                            │                          │
       │ 10. 200 OK                 │                          │
       │     Return data            │                          │
       │<───────────────────────────┤                          │
       │                            │                          │
```

IDENTITY BROKERING (SOCIAL LOGIN) FLOW:

```
┌────────────────────────────────────────────────────────────────┐
│          IDENTITY BROKERING - SOCIAL LOGIN                      │
│          (Login with Google, Facebook, GitHub, etc.)            │
└────────────────────────────────────────────────────────────────┘

┌──────────┐       ┌──────────┐      ┌──────────┐      ┌─────────┐
│   User   │       │  Client  │      │ Keycloak │      │ Google  │
│ Browser  │       │   App    │      │  Server  │      │   IdP   │
└────┬─────┘       └────┬─────┘      └────┬─────┘      └────┬────┘
     │                  │                  │                  │
     │ 1. Click "Login │                  │                  │
     │    with Google" │                  │                  │
     ├─────────────────>│                  │                  │
     │                  │                  │                  │
     │                  │ 2. Redirect to   │                  │
     │                  │    Keycloak      │                  │
     │                  │    /auth?        │                  │
     │                  │    kc_idp_hint=  │                  │
     │                  │    google        │                  │
     │<─────────────────┤                  │                  │
     │                  │                  │                  │
     │ 3. Request to Keycloak              │                  │
     │    with IdP hint                    │                  │
     ├────────────────────────────────────>│                  │
     │                  │                  │                  │
     │                  │   4. Keycloak recognizes           │
     │                  │      "google" IdP                  │
     │                  │      Checks IdP config             │
     │                  │                  │                  │
     │                  │   5. Build OAuth2 request          │
     │                  │      to Google                     │
     │                  │                  │                  │
     │ 6. Redirect to Google OAuth         │                  │
     │    https://accounts.google.com/     │                  │
     │    o/oauth2/v2/auth?                │                  │
     │    client_id=...                    │                  │
     │    &redirect_uri=keycloak/callback  │                  │
     │    &scope=email profile             │                  │
     │<────────────────────────────────────┤                  │
     │                  │                  │                  │
     │ 7. User authenticates with Google                      │
     │    (Google login page)              │                  │
     ├────────────────────────────────────────────────────────>│
     │                  │                  │                  │
     │                  │                  │   8. User enters │
     │                  │                  │      Google      │
     │                  │                  │      credentials │
     │                  │                  │                  │
     │                  │                  │   9. Google shows│
     │                  │                  │      consent     │
     │                  │                  │      screen      │
     │                  │                  │                  │
     │ 10. User approves consent           │                  │
     ├────────────────────────────────────────────────────────>│
     │                  │                  │                  │
     │                  │                  │   11. Google     │
     │                  │                  │       generates  │
     │                  │                  │       auth code  │
     │                  │                  │                  │
     │ 12. Redirect back to Keycloak       │                  │
     │     with Google auth code           │                  │
     │<────────────────────────────────────────────────────────┤
     │                  │                  │                  │
     │ 13. POST to Keycloak broker callback│                  │
     │     ?code=GOOGLE_CODE               │                  │
     ├────────────────────────────────────>│                  │
     │                  │                  │                  │
     │                  │   14. Keycloak exchanges          │
     │                  │       Google code for tokens      │
     │                  │       POST /token                 │
     │                  │       to Google                   │
     │                  ├──────────────────────────────────────>│
     │                  │                  │                  │
     │                  │                  │   15. Google     │
     │                  │                  │       validates  │
     │                  │                  │       code       │
     │                  │                  │                  │
     │                  │   16. Return Google tokens         │
     │                  │       {                            │
     │                  │         access_token,              │
     │                  │         id_token (with user info)  │
     │                  │       }                            │
     │                  │<──────────────────────────────────────┤
     │                  │                  │                  │
     │                  │   17. Keycloak decodes            │
     │                  │       Google id_token:            │
     │                  │       {                            │
     │                  │         email: "user@gmail.com"   │
     │                  │         name: "John Doe",         │
     │                  │         picture: "https://..."    │
     │                  │       }                            │
     │                  │                  │                  │
     │                  │   18. Check if user exists        │
     │                  │       in Keycloak                 │
     │                  │                  │                  │
     │                  │   IF NEW USER:                    │
     │                  │   19a. Create new user            │
     │                  │        username: "user@gmail.com" │
     │                  │        email: "user@gmail.com"    │
     │                  │        firstName: "John"          │
     │                  │        lastName: "Doe"            │
     │                  │        emailVerified: true        │
     │                  │                  │                  │
     │                  │   19b. Link Google identity       │
     │                  │        to Keycloak user           │
     │                  │        Store Google user ID       │
     │                  │                  │                  │
     │                  │   19c. Apply default roles        │
     │                  │        Assign "user" role         │
     │                  │                  │                  │
     │                  │   IF EXISTING USER:               │
     │                  │   20a. Find user by linked        │
     │                  │        Google identity            │
     │                  │                  │                  │
     │                  │   20b. Update user attributes     │
     │                  │        (if changed)               │
     │                  │                  │                  │
     │                  │   21. Create Keycloak session     │
     │                  │       Generate auth code          │
     │                  │                  │                  │
     │ 22. Redirect to client callback     │                  │
     │     with Keycloak auth code         │                  │
     │<────────────────────────────────────┤                  │
     │                  │                  │                  │
     │ 23. POST to client callback         │                  │
     │     ?code=KEYCLOAK_CODE             │                  │
     ├─────────────────>│                  │                  │
     │                  │                  │                  │
     │                  │ 24. Exchange Keycloak code        │
     │                  │     for tokens                    │
     │                  │     POST /token                   │
     │                  ├────────────────────>               │
     │                  │                  │                  │
     │                  │ 25. Return Keycloak tokens        │
     │                  │     {                              │
     │                  │       access_token,                │
     │                  │       id_token,                    │
     │                  │       refresh_token                │
     │                  │     }                              │
     │                  │<────────────────────┤              │
     │                  │                  │                  │
     │ 26. Set session  │                  │                  │
     │     Show dashboard│                 │                  │
     │<─────────────────┤                  │                  │
     │                  │                  │                  │

IDENTITY PROVIDER MAPPERS:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Google Response → Keycloak User Attributes                      │
│                                                                   │
│  Google ID Token:                    Keycloak User:              │
│  {                                   {                            │
│    "email": "user@gmail.com"  ───→     "username": "user@..."   │
│    "name": "John Doe"         ───→     "email": "user@..."      │
│    "given_name": "John"       ───→     "firstName": "John"       │
│    "family_name": "Doe"       ───→     "lastName": "Doe"         │
│    "picture": "https://..."   ───→     "attributes": {           │
│    "email_verified": true     ───→       "picture": "...",       │
│    "sub": "google-user-id"              "googleId": "..."        │
│  }                                     }                          │
│                                        "emailVerified": true      │
│                                      }                            │
│                                                                   │
│  Identity Link Stored:                                           │
│  ┌────────────────────────────────────────────┐                 │
│  │ User ID: keycloak-uuid-123                 │                 │
│  │ Provider: google                           │                 │
│  │ Provider User ID: google-user-id-456       │                 │
│  │ Provider Username: user@gmail.com          │                 │
│  └────────────────────────────────────────────┘                 │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

ACCOUNT LINKING (Existing User):
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Scenario: User already has Keycloak account with password       │
│            Now logs in with Google for first time                │
│                                                                   │
│  ┌────────────────────────────────────────────────────────┐     │
│  │  1. User logs in with Google                           │     │
│  │  2. Keycloak receives: email = "john@company.com"      │     │
│  │  3. Find existing user with same email                 │     │
│  │  4. Show "Link Account" page                           │     │
│  │     ┌──────────────────────────────────────────┐       │     │
│  │     │ An account with email john@company.com   │       │     │
│  │     │ already exists. Link to Google account?  │       │     │
│  │     │                                           │       │     │
│  │     │ Enter password to confirm:                │       │     │
│  │     │ [________________]                        │       │     │
│  │     │                                           │       │     │
│  │     │ [Link Account]  [Create New Account]     │       │     │
│  │     └──────────────────────────────────────────┘       │     │
│  │  5. User enters password                                │     │
│  │  6. Keycloak validates password                         │     │
│  │  7. Link Google identity to existing account           │     │
│  │  8. User can now login with:                            │     │
│  │     - Email + Password (original)                       │     │
│  │     - Google (newly linked)                             │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                   │
│  Identity Links for User:                                        │
│  ┌────────────────────────────────────────────────────┐         │
│  │ User: john@company.com                             │         │
│  │ ├─ Password: enabled                               │         │
│  │ ├─ Google: linked (provider_user_id: 12345)        │         │
│  │ └─ GitHub: not linked                              │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

MULTIPLE IDENTITY PROVIDERS:
┌──────────────────────────────────────────────────────────────────┐
│                      Keycloak Login Page                          │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │                                                             │ │
│  │  Username: [_________________]                             │ │
│  │  Password: [_________________]                             │ │
│  │                                                             │ │
│  │  [Login]                                                    │ │
│  │                                                             │ │
│  │  ─────────────── Or sign in with ───────────────          │ │
│  │                                                             │ │
│  │  [ Google  ]  [ Facebook ]  [ GitHub ]  [ Microsoft ]      │ │
│  │                                                             │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  Each button triggers:                                           │
│  ┌─────────────────────────────────────────────────┐            │
│  │ /auth/realms/myapp/protocol/openid-connect/     │            │
│  │ auth?client_id=myapp&kc_idp_hint=google         │            │
│  └─────────────────────────────────────────────────┘            │
│                                                                   │
│  Direct Provider Link (skip Keycloak login page):                │
│  ┌─────────────────────────────────────────────────┐            │
│  │ <a href="/auth/realms/myapp/protocol/            │            │
│  │         openid-connect/auth?                      │            │
│  │         client_id=myapp-frontend&                 │            │
│  │         redirect_uri=https://app.com/callback&    │            │
│  │         response_type=code&                       │            │
│  │         kc_idp_hint=google">                      │            │
│  │   Login with Google                               │            │
│  │ </a>                                              │            │
│  └─────────────────────────────────────────────────┘            │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

LDAP/ACTIVE DIRECTORY FEDERATION FLOW:

```
┌────────────────────────────────────────────────────────────────┐
│          LDAP/ACTIVE DIRECTORY USER FEDERATION                  │
│          (Sync and authenticate users from LDAP/AD)             │
└────────────────────────────────────────────────────────────────┘

FEDERATION OVERVIEW:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  ┌───────────────┐      Sync       ┌───────────────┐            │
│  │   LDAP/AD     │ ←─────────────→ │   Keycloak    │            │
│  │   Server      │    Federation    │   Server      │            │
│  │               │                  │               │            │
│  │  Users        │ ──────────────→  │  Cached Users │            │
│  │  Groups       │ ──────────────→  │  Groups       │            │
│  │  Attributes   │ ──────────────→  │  Attributes   │            │
│  └───────────────┘                  └───────────────┘            │
│                                            │                      │
│                                            │ Authenticate         │
│                                            ▼                      │
│                                     ┌───────────────┐            │
│                                     │  Client App   │            │
│                                     └───────────────┘            │
│                                                                   │
│  Sync Modes:                                                      │
│  ├─ Import: Copy users to Keycloak database (one-time)          │
│  ├─ Read-Only: Query LDAP on each login (no local copy)         │
│  └─ Writable: Sync changes both ways (bidirectional)            │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

LDAP FEDERATION SETUP FLOW:
┌──────────┐                           ┌──────────┐
│  Admin   │                           │ Keycloak │
│ Console  │                           │  Server  │
└────┬─────┘                           └────┬─────┘
     │                                      │
     │ 1. Configure LDAP Provider           │
     │    - Connection URL:                 │
     │      ldap://ldap.company.com:389     │
     │    - Bind DN: cn=admin,dc=company,dc=com
     │    - Bind Credential: password       │
     │    - Users DN: ou=users,dc=company,dc=com
     │    - Edit Mode: READ_ONLY            │
     ├─────────────────────────────────────>│
     │                                      │
     │                                   2. Test LDAP
     │                                      Connection
     │                                      │
     │ 3. Connection success                │
     │<─────────────────────────────────────┤
     │                                      │
     │ 4. Configure User Attribute Mapping  │
     │    LDAP → Keycloak                   │
     │    - uid → username                  │
     │    - cn → firstName                  │
     │    - sn → lastName                   │
     │    - mail → email                    │
     ├─────────────────────────────────────>│
     │                                      │
     │ 5. Trigger User Sync                 │
     │    (Sync all users from LDAP)        │
     ├─────────────────────────────────────>│
     │                                      │
     │                                   6. Connect to LDAP
     │                                      Query users:
     │                                      ldapsearch -x
     │                                      -b "ou=users,..."
     │                                      │
     │                                   7. Parse LDAP entries:
     │                                      dn: uid=john,ou=users,...
     │                                      uid: john
     │                                      cn: John
     │                                      sn: Doe
     │                                      mail: john@company.com
     │                                      │
     │                                   8. Create Keycloak users
     │                                      (federated link to LDAP)
     │                                      │
     │ 9. Sync complete: 1,243 users        │
     │<─────────────────────────────────────┤
     │                                      │
     │ 10. Configure Group Sync (optional)  │
     │     LDAP groups → Keycloak groups    │
     ├─────────────────────────────────────>│
     │                                      │

LDAP AUTHENTICATION FLOW (User Login):
┌──────────┐       ┌──────────┐      ┌──────────┐      ┌─────────┐
│   User   │       │  Client  │      │ Keycloak │      │  LDAP   │
│ Browser  │       │   App    │      │  Server  │      │ Server  │
└────┬─────┘       └────┬─────┘      └────┬─────┘      └────┬────┘
     │                  │                  │                  │
     │ 1. Click Login   │                  │                  │
     ├─────────────────>│                  │                  │
     │                  │                  │                  │
     │                  │ 2. Redirect to Keycloak             │
     │                  │    /auth?client_id=...              │
     │<─────────────────┤                  │                  │
     │                  │                  │                  │
     │ 3. Show Keycloak login page         │                  │
     │<────────────────────────────────────┤                  │
     │                  │                  │                  │
     │ 4. Enter LDAP credentials           │                  │
     │    Username: john                   │                  │
     │    Password: ********               │                  │
     ├────────────────────────────────────>│                  │
     │                  │                  │                  │
     │                  │               5. Search user in     │
     │                  │                  Keycloak DB        │
     │                  │                  (federated users)  │
     │                  │                  │                  │
     │                  │               6. User found with    │
     │                  │                  LDAP federation    │
     │                  │                  link               │
     │                  │                  │                  │
     │                  │               7. Authenticate with  │
     │                  │                  LDAP server:       │
     │                  │                  BIND request       │
     │                  │                  dn: uid=john,...   │
     │                  │                  password: ******   │
     │                  │                  ├─────────────────>│
     │                  │                  │                  │
     │                  │                  │   8. LDAP validates
     │                  │                  │      credentials │
     │                  │                  │      Check password
     │                  │                  │      Check account
     │                  │                  │      status      │
     │                  │                  │                  │
     │                  │               9. BIND success       │
     │                  │                  │<─────────────────┤
     │                  │                  │                  │
     │                  │              10. Query LDAP for     │
     │                  │                  updated attributes │
     │                  │                  (email, name, etc.)│
     │                  │                  ├─────────────────>│
     │                  │                  │                  │
     │                  │              11. Return attributes  │
     │                  │                  │<─────────────────┤
     │                  │                  │                  │
     │                  │              12. Update Keycloak    │
     │                  │                  user cache         │
     │                  │                  (sync attributes)  │
     │                  │                  │                  │
     │                  │              13. Query LDAP groups  │
     │                  │                  (if group sync     │
     │                  │                  enabled)           │
     │                  │                  ├─────────────────>│
     │                  │                  │                  │
     │                  │              14. Return group       │
     │                  │                  memberships        │
     │                  │                  │<─────────────────┤
     │                  │                  │                  │
     │                  │              15. Map LDAP groups to │
     │                  │                  Keycloak groups    │
     │                  │                  Assign roles       │
     │                  │                  │                  │
     │                  │              16. Create Keycloak    │
     │                  │                  session            │
     │                  │                  Generate auth code │
     │                  │                  │                  │
     │ 17. Redirect with auth code         │                  │
     │<────────────────────────────────────┤                  │
     │                  │                  │                  │
     │ 18. Exchange code for tokens        │                  │
     ├─────────────────>│                  │                  │
     │                  │                  │                  │
     │                  │ 19. POST /token  │                  │
     │                  │    code=ABC123   │                  │
     │                  ├─────────────────>│                  │
     │                  │                  │                  │
     │                  │ 20. Return tokens│                  │
     │                  │    (JWT with     │                  │
     │                  │    LDAP user     │                  │
     │                  │    attributes)   │                  │
     │                  │<─────────────────┤                  │
     │                  │                  │                  │
     │ 21. Login success│                  │                  │
     │<─────────────────┤                  │                  │
     │                  │                  │                  │

LDAP ATTRIBUTE MAPPING:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  LDAP Entry → Keycloak User                                      │
│                                                                   │
│  LDAP Entry:                         Keycloak User:              │
│  dn: uid=john,ou=users,dc=company,dc=com                         │
│  {                                   {                            │
│    objectClass: inetOrgPerson  ───→   (determines user type)     │
│    uid: john                   ───→   username: "john"           │
│    cn: John Doe                ───→   firstName: "John"          │
│    sn: Doe                     ───→   lastName: "Doe"            │
│    mail: john@company.com      ───→   email: "john@company.com"  │
│    telephoneNumber: +1234...   ───→   attributes: {              │
│    employeeNumber: EMP001      ───→     phone: "+1234...",       │
│    department: Engineering     ───→     employeeId: "EMP001",    │
│    title: Senior Developer     ───→     department: "Eng...",    │
│    memberOf: cn=developers,... ───→     title: "Senior Dev"      │
│  }                                    }                           │
│                                       emailVerified: true         │
│                                       enabled: true               │
│                                       federationLink: "ldap-id"   │
│                                     }                             │
│                                                                   │
│  Custom Mappers:                                                 │
│  ┌────────────────────────────────────────────┐                 │
│  │ Mapper Name: "employee-number"             │                 │
│  │ LDAP Attribute: employeeNumber             │                 │
│  │ User Attribute: employeeId                 │                 │
│  │ Read Only: true                            │                 │
│  │ Always Read From LDAP: true                │                 │
│  └────────────────────────────────────────────┘                 │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

LDAP GROUP SYNC:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  LDAP Groups → Keycloak Groups                                   │
│                                                                   │
│  LDAP Directory:                     Keycloak:                   │
│  dn: ou=groups,dc=company,dc=com                                 │
│                                                                   │
│  ├─ cn=developers                    /developers                 │
│  │  ├─ member: uid=john,...    ───→    ├─ john                  │
│  │  ├─ member: uid=jane,...    ───→    ├─ jane                  │
│  │  └─ member: uid=bob,...     ───→    └─ bob                   │
│  │                                      Roles: [developer]       │
│  │                                                                │
│  ├─ cn=managers                       /managers                  │
│  │  ├─ member: uid=alice,...   ───→    ├─ alice                 │
│  │  └─ member: uid=mike,...    ───→    └─ mike                  │
│  │                                      Roles: [manager, editor] │
│  │                                                                │
│  └─ cn=admins                         /admins                    │
│     └─ member: uid=root,...    ───→    └─ root                  │
│                                         Roles: [admin, all]      │
│                                                                   │
│  Group Mapper Configuration:                                     │
│  ┌────────────────────────────────────────────┐                 │
│  │ Mapper Type: group-ldap-mapper             │                 │
│  │ LDAP Groups DN: ou=groups,dc=company,...   │                 │
│  │ Group Object Classes: groupOfNames         │                 │
│  │ Membership Attribute: member               │                 │
│  │ Mode: READ_ONLY                            │                 │
│  │ Drop Non-Existing Groups: false            │                 │
│  │ User Groups Retrieve Strategy: LOAD_GROUPS │                 │
│  └────────────────────────────────────────────┘                 │
│                                                                   │
│  Role Mapping:                                                   │
│  ┌────────────────────────────────────────────┐                 │
│  │ Keycloak Group → Realm Roles               │                 │
│  │                                             │                 │
│  │ /developers   → [developer, user]          │                 │
│  │ /managers     → [manager, editor, user]    │                 │
│  │ /admins       → [admin, all]               │                 │
│  └────────────────────────────────────────────┘                 │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

SYNC STRATEGIES:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  1. FULL SYNC (Periodic Batch Import)                            │
│  ┌────────────────────────────────────────────────────────┐     │
│  │  Trigger: Manual or Scheduled (e.g., daily at 2 AM)    │     │
│  │  Process:                                               │     │
│  │    1. Query all users from LDAP                         │     │
│  │    2. Query all existing federated users in Keycloak    │     │
│  │    3. Compare and sync:                                 │     │
│  │       - Create new users                                │     │
│  │       - Update existing users                           │     │
│  │       - Optionally remove deleted users                 │     │
│  │    4. Sync groups and memberships                       │     │
│  │  Use Case: Initial import, bulk updates                 │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                   │
│  2. CHANGED USERS SYNC (Incremental)                             │
│  ┌────────────────────────────────────────────────────────┐     │
│  │  Trigger: Scheduled (e.g., every hour)                  │     │
│  │  Process:                                               │     │
│  │    1. Query LDAP for users modified since last sync     │     │
│  │       (using modifyTimestamp or similar)                │     │
│  │    2. Update only changed users in Keycloak             │     │
│  │  Use Case: Keep attributes up-to-date, efficient        │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                   │
│  3. ON-DEMAND SYNC (Per Login)                                   │
│  ┌────────────────────────────────────────────────────────┐     │
│  │  Trigger: User login                                    │     │
│  │  Process:                                               │     │
│  │    1. User authenticates                                │     │
│  │    2. Query LDAP for latest user attributes             │     │
│  │    3. Update Keycloak user cache                        │     │
│  │    4. Query LDAP groups for user                        │     │
│  │    5. Update group memberships                          │     │
│  │  Use Case: Always fresh data, no stale attributes       │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

EDIT MODES:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  READ_ONLY:                                                       │
│  ├─ Keycloak reads from LDAP                                     │
│  ├─ Changes in Keycloak NOT written to LDAP                      │
│  ├─ LDAP is source of truth                                      │
│  └─ Use Case: LDAP managed by external team                      │
│                                                                   │
│  WRITABLE:                                                        │
│  ├─ Keycloak reads from LDAP                                     │
│  ├─ Changes in Keycloak written back to LDAP                     │
│  ├─ Bi-directional sync                                          │
│  └─ Use Case: Keycloak is user management interface              │
│                                                                   │
│  UNSYNCED:                                                        │
│  ├─ Import users from LDAP once                                  │
│  ├─ Break federation link                                        │
│  ├─ Users become local Keycloak users                            │
│  └─ Use Case: Migration from LDAP to Keycloak                    │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

PASSWORD VALIDATION:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Password Always Validated Against LDAP:                         │
│                                                                   │
│  ┌────────────────────────────────────────────────────────┐     │
│  │  User enters password                                   │     │
│  │         ┌──────────────┐                                │     │
│  │         │   Keycloak   │                                │     │
│  │         └──────┬───────┘                                │     │
│  │                │                                         │     │
│  │                │ LDAP BIND with                          │     │
│  │                │ user DN + password                      │     │
│  │                ▼                                         │     │
│  │         ┌──────────────┐                                │     │
│  │         │ LDAP Server  │                                │     │
│  │         └──────┬───────┘                                │     │
│  │                │                                         │     │
│  │                ├─ Success: User authenticated            │     │
│  │                └─ Failure: Invalid credentials           │     │
│  │                                                           │     │
│  │  Password NOT stored in Keycloak database                │     │
│  │  Always validated against LDAP in real-time              │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

TROUBLESHOOTING:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Common Issues:                                                   │
│                                                                   │
│  ❌ Connection Failed:                                           │
│     ├─ Check LDAP server URL and port                            │
│     ├─ Verify network connectivity                               │
│     ├─ Test with: ldapsearch -x -H ldap://server:389            │
│     └─ Check firewall rules                                      │
│                                                                   │
│  ❌ Authentication Failed:                                       │
│     ├─ Verify Bind DN and credentials                            │
│     ├─ Check user search base (Users DN)                         │
│     ├─ Verify user DN format: uid=user,ou=users,...             │
│     └─ Test bind: ldapsearch -x -D "cn=admin,..." -W            │
│                                                                   │
│  ❌ No Users Imported:                                           │
│     ├─ Check Users DN path                                       │
│     ├─ Verify User Object Classes (inetOrgPerson, person)       │
│     ├─ Check Username LDAP attribute (uid, cn, sAMAccountName)  │
│     └─ Review Keycloak server logs                              │
│                                                                   │
│  ❌ Groups Not Syncing:                                          │
│     ├─ Verify Groups DN path                                     │
│     ├─ Check Group Object Classes (groupOfNames, group)         │
│     ├─ Verify Membership Attribute (member, memberUid)          │
│     └─ Enable "Drop Non-Existing Groups" carefully              │
│                                                                   │
│  ❌ Attributes Not Mapping:                                      │
│     ├─ Check LDAP attribute names (case-sensitive)              │
│     ├─ Verify "Always Read From LDAP" setting                    │
│     ├─ Test LDAP query: ldapsearch -x "(uid=john)"              │
│     └─ Check mapper configuration                               │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

ACTIVE DIRECTORY SPECIFICS:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Active Directory differs from standard LDAP:                    │
│                                                                   │
│  Connection:                                                      │
│  ├─ Use LDAPS (port 636) for security                            │
│  ├─ Connection URL: ldaps://ad.company.com:636                   │
│  └─ Vendor: Select "Active Directory"                            │
│                                                                   │
│  User Attributes:                                                 │
│  ├─ Username: sAMAccountName (not uid)                           │
│  ├─ RDN: cn (not uid)                                            │
│  ├─ UUID: objectGUID                                             │
│  └─ Users DN: CN=Users,DC=company,DC=com                         │
│                                                                   │
│  Groups:                                                          │
│  ├─ Object Class: group (not groupOfNames)                       │
│  ├─ Membership: member (DN format)                               │
│  ├─ Groups DN: CN=Groups,DC=company,DC=com                       │
│  └─ User Groups: memberOf attribute                              │
│                                                                   │
│  Authentication:                                                  │
│  ├─ Bind DN format: CN=Service Account,CN=Users,DC=company,...  │
│  ├─ User login: DOMAIN\username or user@domain.com              │
│  └─ Password policies enforced by AD                             │
│                                                                   │
│  Kerberos Integration:                                            │
│  ├─ Enable Kerberos authentication                               │
│  ├─ Configure KDC: ad.company.com                                │
│  ├─ Realm: COMPANY.COM                                           │
│  └─ Allow users to login with Windows credentials                │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

USER/ROLE/GROUP MANAGEMENT STRUCTURE:

```
┌────────────────────────────────────────────────────────────────┐
│          KEYCLOAK USER/ROLE/GROUP HIERARCHY                     │
│          (Identity and Access Management Structure)             │
└────────────────────────────────────────────────────────────────┘

COMPLETE REALM STRUCTURE:
┌──────────────────────────────────────────────────────────────────┐
│                      REALM: "myapp"                               │
│                                                                   │
│  ┌────────────────────────────────────────────────────────┐     │
│  │                    REALM ROLES                          │     │
│  │  (Global roles applicable across all clients)          │     │
│  │                                                          │     │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │     │
│  │  │    admin    │  │  moderator  │  │    user     │    │     │
│  │  │ (All access)│  │  (Moderate) │  │ (Basic)     │    │     │
│  │  └─────────────┘  └─────────────┘  └─────────────┘    │     │
│  │         │               │                 │             │     │
│  │         └───────────────┴─────────────────┘             │     │
│  └────────────────────────────────────────────────────────┘     │
│                          │                                        │
│                          ▼                                        │
│  ┌────────────────────────────────────────────────────────┐     │
│  │                 CLIENT ROLES                            │     │
│  │  (Specific to each application/client)                 │     │
│  │                                                          │     │
│  │  Client: "myapp-api"                                    │     │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐            │     │
│  │  │ api:read │  │api:write │  │api:admin │            │     │
│  │  └──────────┘  └──────────┘  └──────────┘            │     │
│  │                                                          │     │
│  │  Client: "myapp-frontend"                               │     │
│  │  ┌──────────┐  ┌──────────┐                           │     │
│  │  │ui:editor │  │ui:viewer │                           │     │
│  │  └──────────┘  └──────────┘                           │     │
│  └────────────────────────────────────────────────────────┘     │
│                          │                                        │
│                          ▼                                        │
│  ┌────────────────────────────────────────────────────────┐     │
│  │                    GROUPS                               │     │
│  │  (Hierarchical organization with role inheritance)     │     │
│  │                                                          │     │
│  │  /company                                               │     │
│  │  ├─ /engineering                                        │     │
│  │  │  ├─ /backend                                         │     │
│  │  │  │  Roles: [user, api:read, api:write]              │     │
│  │  │  │  Users: [john, jane, bob]                         │     │
│  │  │  │                                                    │     │
│  │  │  ├─ /frontend                                        │     │
│  │  │  │  Roles: [user, ui:editor]                         │     │
│  │  │  │  Users: [alice, mike]                             │     │
│  │  │  │                                                    │     │
│  │  │  └─ /devops                                          │     │
│  │  │     Roles: [user, api:admin, moderator]             │     │
│  │  │     Users: [dave]                                    │     │
│  │  │                                                       │     │
│  │  ├─ /management                                         │     │
│  │  │  Roles: [admin, moderator]                           │     │
│  │  │  Users: [ceo, cto]                                   │     │
│  │  │                                                       │     │
│  │  └─ /support                                            │     │
│  │     Roles: [user, moderator]                            │     │
│  │     Users: [support1, support2]                         │     │
│  └────────────────────────────────────────────────────────┘     │
│                          │                                        │
│                          ▼                                        │
│  ┌────────────────────────────────────────────────────────┐     │
│  │                     USERS                               │     │
│  │                                                          │     │
│  │  User: john@example.com                                 │     │
│  │  ├─ Direct Roles: [user]                                │     │
│  │  ├─ Group: /engineering/backend                         │     │
│  │  │  └─ Inherited: [api:read, api:write]                │     │
│  │  └─ Effective Roles: [user, api:read, api:write]       │     │
│  │                                                          │     │
│  │  User: ceo@example.com                                  │     │
│  │  ├─ Direct Roles: [admin]                               │     │
│  │  ├─ Group: /management                                  │     │
│  │  │  └─ Inherited: [moderator]                           │     │
│  │  └─ Effective Roles: [admin, moderator, ALL]           │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

ROLE COMPOSITION AND INHERITANCE:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Composite Roles (A role that includes other roles):             │
│                                                                   │
│  ┌─────────────────────────────────────────────────────┐        │
│  │ Role: "admin" (Composite)                           │        │
│  │                                                      │        │
│  │ Contains:                                            │        │
│  │  ├─ moderator         (realm role)                  │        │
│  │  ├─ user              (realm role)                  │        │
│  │  ├─ api:admin         (client role)                 │        │
│  │  ├─ api:read          (client role)                 │        │
│  │  ├─ api:write         (client role)                 │        │
│  │  ├─ ui:editor         (client role)                 │        │
│  │  └─ ui:viewer         (client role)                 │        │
│  │                                                      │        │
│  │ Result: User with "admin" automatically gets ALL    │        │
│  │         the above roles                             │        │
│  └─────────────────────────────────────────────────────┘        │
│                                                                   │
│  ┌─────────────────────────────────────────────────────┐        │
│  │ Role: "moderator" (Composite)                       │        │
│  │                                                      │        │
│  │ Contains:                                            │        │
│  │  ├─ user              (realm role)                  │        │
│  │  ├─ api:read          (client role)                 │        │
│  │  └─ ui:viewer         (client role)                 │        │
│  └─────────────────────────────────────────────────────┘        │
│                                                                   │
│  ┌─────────────────────────────────────────────────────┐        │
│  │ Role: "user" (Basic - No composition)               │        │
│  │                                                      │        │
│  │ Contains:                                            │        │
│  │  └─ (No sub-roles, just the "user" role itself)    │        │
│  └─────────────────────────────────────────────────────┘        │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

GROUP ROLE INHERITANCE FLOW:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  User "john" in Group "/engineering/backend"                     │
│                                                                   │
│  ┌─────────────────────────────────────────────────────┐        │
│  │                     User: john                      │        │
│  │                                                      │        │
│  │  Personal Attributes:                               │        │
│  │  ├─ Email: john@example.com                         │        │
│  │  ├─ First Name: John                                │        │
│  │  ├─ Last Name: Doe                                  │        │
│  │  └─ Employee ID: EMP001                             │        │
│  │                                                      │        │
│  │  Direct Role Assignment:                            │        │
│  │  └─ [user] ─────────────────────────────────┐      │        │
│  │                                               │      │        │
│  └───────────────────────────────────────────────┼─────┘        │
│                                                   │               │
│                                                   ▼               │
│  ┌──────────────────────────────────────────────────────┐       │
│  │            Group: /engineering/backend               │       │
│  │                                                       │       │
│  │  Group Attributes:                                   │       │
│  │  ├─ Description: Backend Engineering Team           │       │
│  │  └─ Cost Center: ENG-001                            │       │
│  │                                                       │       │
│  │  Group Roles:                                        │       │
│  │  ├─ api:read  ────────────────────────────┐         │       │
│  │  └─ api:write ────────────────────────────┼─┐       │       │
│  │                                             │ │       │       │
│  └─────────────────────────────────────────────┼─┼──────┘       │
│                                                 │ │               │
│                                                 ▼ ▼               │
│  ┌──────────────────────────────────────────────────────┐       │
│  │         John's Effective Roles (JWT Token)           │       │
│  │                                                       │       │
│  │  realm_access: {                                     │       │
│  │    roles: ["user"]                                   │       │
│  │  }                                                    │       │
│  │                                                       │       │
│  │  resource_access: {                                  │       │
│  │    "myapp-api": {                                    │       │
│  │      roles: ["api:read", "api:write"]                │       │
│  │    }                                                  │       │
│  │  }                                                    │       │
│  │                                                       │       │
│  │  groups: ["/engineering/backend"]                    │       │
│  └──────────────────────────────────────────────────────┘       │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

NESTED GROUP INHERITANCE (Hierarchical):
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  /company                                                         │
│  ├─ Roles: [user]                        ← Inherited by ALL      │
│  │                                                                │
│  └─ /engineering                                                  │
│     ├─ Roles: [api:read]                 ← Inherited by children │
│     │                                                             │
│     ├─ /backend                                                   │
│     │  ├─ Roles: [api:write]             ← Specific to backend   │
│     │  └─ Users: [john]                                          │
│     │     Effective: [user, api:read, api:write]                │
│     │                                                             │
│     ├─ /frontend                                                  │
│     │  ├─ Roles: [ui:editor]             ← Specific to frontend  │
│     │  └─ Users: [alice]                                         │
│     │     Effective: [user, api:read, ui:editor]                │
│     │                                                             │
│     └─ /devops                                                    │
│        ├─ Roles: [api:admin]             ← Specific to devops    │
│        └─ Users: [dave]                                          │
│           Effective: [user, api:read, api:admin]                │
│                                                                   │
│  Inheritance Rule:                                                │
│  User in child group inherits ALL roles from:                    │
│  ├─ Own group                                                     │
│  ├─ Parent group                                                  │
│  ├─ Grandparent group                                             │
│  └─ All ancestors up to root                                      │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

USER CREATION AND ROLE ASSIGNMENT FLOW:
┌──────────┐                           ┌──────────┐
│  Admin   │                           │ Keycloak │
│ Console  │                           │  Server  │
└────┬─────┘                           └────┬─────┘
     │                                      │
     │ 1. Create User                       │
     │    Email: john@example.com           │
     │    First Name: John                  │
     │    Last Name: Doe                    │
     │    Password: (temporary)             │
     ├─────────────────────────────────────>│
     │                                      │
     │                                   2. User Created
     │                                      User ID: uuid-123
     │                                      │
     │ 3. User created successfully         │
     │<─────────────────────────────────────┤
     │                                      │
     │ 4. Assign Realm Role                 │
     │    User: john@example.com            │
     │    Role: "user"                      │
     ├─────────────────────────────────────>│
     │                                      │
     │                                   5. Add role mapping
     │                                      user_role_mapping
     │                                      table
     │                                      │
     │ 5. Role assigned                     │
     │<─────────────────────────────────────┤
     │                                      │
     │ 6. Assign Client Role                │
     │    User: john@example.com            │
     │    Client: "myapp-api"               │
     │    Role: "api:write"                 │
     ├─────────────────────────────────────>│
     │                                      │
     │                                   7. Add client role
     │                                      mapping
     │                                      │
     │ 8. Client role assigned              │
     │<─────────────────────────────────────┤
     │                                      │
     │ 9. Add User to Group                 │
     │    User: john@example.com            │
     │    Group: /engineering/backend       │
     ├─────────────────────────────────────>│
     │                                      │
     │                                  10. Add group membership
     │                                      user_group_membership
     │                                      │
     │                                  11. Calculate effective
     │                                      roles (direct +
     │                                      group roles)
     │                                      │
     │ 12. Group membership added           │
     │     Effective roles updated          │
     │<─────────────────────────────────────┤
     │                                      │
     │ 13. Verify User Permissions          │
     ├─────────────────────────────────────>│
     │                                      │
     │                                  14. Query:
     │                                      - Direct roles
     │                                      - Group memberships
     │                                      - Group roles
     │                                      - Composite roles
     │                                      │
     │ 15. Return effective roles:          │
     │     {                                │
     │       realm_roles: ["user"],         │
     │       client_roles: {                │
     │         "myapp-api": ["api:read",    │
     │                       "api:write"]   │
     │       },                             │
     │       groups: ["/engineering/backend"]
     │     }                                │
     │<─────────────────────────────────────┤
     │                                      │

ROLE-BASED ACCESS CONTROL IN ACTION:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  API Request with JWT Token                                      │
│                                                                   │
│  ┌────────────────────────────────────────────────────┐         │
│  │  1. User "john" makes API request:                 │         │
│  │     GET /api/users                                 │         │
│  │     Authorization: Bearer eyJhbGc...                │         │
│  │                                                     │         │
│  │  2. API Gateway extracts JWT token                 │         │
│  │                                                     │         │
│  │  3. Decode JWT payload:                            │         │
│  │     {                                               │         │
│  │       "sub": "uuid-123",                           │         │
│  │       "email": "john@example.com",                 │         │
│  │       "realm_access": {                            │         │
│  │         "roles": ["user"]                          │         │
│  │       },                                            │         │
│  │       "resource_access": {                         │         │
│  │         "myapp-api": {                             │         │
│  │           "roles": ["api:read", "api:write"]       │         │
│  │         }                                           │         │
│  │       },                                            │         │
│  │       "groups": ["/engineering/backend"]           │         │
│  │     }                                               │         │
│  │                                                     │         │
│  │  4. Authorization Check:                           │         │
│  │     Required: "api:read" OR "api:write"            │         │
│  │     User has: ["api:read", "api:write"]            │         │
│  │     ✓ AUTHORIZED                                   │         │
│  │                                                     │         │
│  │  5. Return data:                                   │         │
│  │     200 OK                                         │         │
│  │     [list of users]                                │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                   │
│  ┌────────────────────────────────────────────────────┐         │
│  │  User "alice" makes admin request:                 │         │
│  │     DELETE /api/users/xyz                          │         │
│  │     Authorization: Bearer eyJhbGc...                │         │
│  │                                                     │         │
│  │  JWT payload:                                      │         │
│  │     {                                               │         │
│  │       "resource_access": {                         │         │
│  │         "myapp-api": {                             │         │
│  │           "roles": ["api:read"]                    │         │
│  │         }                                           │         │
│  │       }                                             │         │
│  │     }                                               │         │
│  │                                                     │         │
│  │  Authorization Check:                              │         │
│  │     Required: "api:admin"                          │         │
│  │     User has: ["api:read"]                         │         │
│  │     ✗ DENIED                                       │         │
│  │                                                     │         │
│  │  Return error:                                     │         │
│  │     403 Forbidden                                  │         │
│  │     {error: "Insufficient permissions"}            │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

GROUP MANAGEMENT OPERATIONS:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Create Group:                                                    │
│  ┌────────────────────────────────────────────────┐             │
│  │ POST /admin/realms/myapp/groups                │             │
│  │ {                                               │             │
│  │   "name": "backend",                           │             │
│  │   "path": "/engineering/backend",              │             │
│  │   "attributes": {                              │             │
│  │     "description": ["Backend Team"],           │             │
│  │     "costCenter": ["ENG-001"]                  │             │
│  │   }                                             │             │
│  │ }                                               │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  Assign Role to Group:                                           │
│  ┌────────────────────────────────────────────────┐             │
│  │ POST /admin/realms/myapp/groups/{groupId}/     │             │
│  │      role-mappings/clients/{clientId}          │             │
│  │ [                                               │             │
│  │   {                                             │             │
│  │     "id": "role-uuid",                         │             │
│  │     "name": "api:read"                         │             │
│  │   }                                             │             │
│  │ ]                                               │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  Add User to Group:                                              │
│  ┌────────────────────────────────────────────────┐             │
│  │ PUT /admin/realms/myapp/users/{userId}/        │             │
│  │     groups/{groupId}                           │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  Remove User from Group:                                         │
│  ┌────────────────────────────────────────────────┐             │
│  │ DELETE /admin/realms/myapp/users/{userId}/     │             │
│  │        groups/{groupId}                        │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  Get User's Effective Roles:                                     │
│  ┌────────────────────────────────────────────────┐             │
│  │ GET /admin/realms/myapp/users/{userId}/        │             │
│  │     role-mappings/realm/composite              │             │
│  │                                                 │             │
│  │ Returns: All roles (direct + group + composite)│             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

BEST PRACTICES:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  ✓ Use Groups for Organizational Structure                       │
│    - Mirror your company's org chart                             │
│    - Easier to manage than individual assignments                │
│    - Automatic role inheritance                                  │
│                                                                   │
│  ✓ Use Composite Roles for Common Patterns                       │
│    - "admin" role includes all other roles                       │
│    - Reduces redundant assignments                               │
│    - Easier to maintain                                          │
│                                                                   │
│  ✓ Separate Realm Roles from Client Roles                        │
│    - Realm roles: Application-agnostic (user, admin)            │
│    - Client roles: Application-specific (api:read, ui:editor)   │
│    - Clear separation of concerns                                │
│                                                                   │
│  ✓ Use Descriptive Role Names                                    │
│    - Format: "resource:action" (users:read, posts:delete)       │
│    - Self-documenting                                            │
│    - Easier to understand permissions                            │
│                                                                   │
│  ✓ Minimize Direct Role Assignments                              │
│    - Prefer group membership over direct assignment              │
│    - Easier to audit and manage                                  │
│    - Better scalability                                          │
│                                                                   │
│  ✓ Regular Audit of Permissions                                  │
│    - Review user roles quarterly                                 │
│    - Remove unused roles                                         │
│    - Verify group memberships                                    │
│    - Principle of least privilege                                │
│                                                                   │
│  ✓ Document Role Purposes                                        │
│    - Add descriptions to roles                                   │
│    - Explain what each role grants                               │
│    - Makes onboarding easier                                     │
│                                                                   │
│  ✓ Test Role Permissions                                         │
│    - Create test users for each role                             │
│    - Verify access boundaries                                    │
│    - Ensure no unintended access                                 │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

AUTHORIZATION SERVICES FLOW (UMA 2.0):

```
┌────────────────────────────────────────────────────────────────┐
│          KEYCLOAK AUTHORIZATION SERVICES                        │
│          (Fine-Grained Permissions with UMA 2.0)                │
└────────────────────────────────────────────────────────────────┘

AUTHORIZATION ARCHITECTURE:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  ┌────────────────────────────────────────────────────────┐     │
│  │              AUTHORIZATION SERVER                       │     │
│  │              (Keycloak + Auth Services)                 │     │
│  │                                                          │     │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │     │
│  │  │  RESOURCES   │  │    SCOPES    │  │   POLICIES   │ │     │
│  │  │              │  │              │  │              │ │     │
│  │  │ • Document   │  │ • view       │  │ • User-based │ │     │
│  │  │ • Image      │  │ • edit       │  │ • Role-based │ │     │
│  │  │ • Report     │  │ • delete     │  │ • Time-based │ │     │
│  │  │ • Folder     │  │ • share      │  │ • JS Policy  │ │     │
│  │  └──────────────┘  └──────────────┘  └──────────────┘ │     │
│  │           │                 │                 │         │     │
│  │           └─────────────────┴─────────────────┘         │     │
│  │                             ▼                            │     │
│  │                    ┌──────────────┐                     │     │
│  │                    │ PERMISSIONS  │                     │     │
│  │                    │ (Resource +  │                     │     │
│  │                    │  Scope +     │                     │     │
│  │                    │  Policy)     │                     │     │
│  │                    └──────────────┘                     │     │
│  │                             │                            │     │
│  │                             ▼                            │     │
│  │                    ┌──────────────┐                     │     │
│  │                    │  EVALUATION  │                     │     │
│  │                    │   ENGINE     │                     │     │
│  │                    └──────────────┘                     │     │
│  └────────────────────────────────────────────────────────┘     │
│                             │                                     │
│                             ▼                                     │
│  ┌────────────────────────────────────────────────────────┐     │
│  │              RESOURCE SERVER (Your API)                 │     │
│  │  Validates RPT (Requesting Party Token)                │     │
│  │  Enforces authorization decisions                       │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

COMPLETE AUTHORIZATION FLOW:
┌──────────┐       ┌──────────┐      ┌──────────┐      ┌──────────┐
│  Client  │       │Resource  │      │ Keycloak │      │ Resource │
│  User    │       │ Server   │      │   Auth   │      │  Owner   │
└────┬─────┘       └────┬─────┘      └────┬─────┘      └────┬─────┘
     │                  │                  │                  │
     │ 1. Request Resource                 │                  │
     │    GET /api/documents/123           │                  │
     │    Authorization: Bearer <token>    │                  │
     ├─────────────────>│                  │                  │
     │                  │                  │                  │
     │                  │ 2. Extract token │                  │
     │                  │    Check permissions                │
     │                  │    (No RPT or insufficient)         │
     │                  │                  │                  │
     │ 3. 401 Unauthorized                 │                  │
     │    WWW-Authenticate: UMA            │                  │
     │    realm="myapp"                    │                  │
     │    as_uri="https://keycloak/auth"   │                  │
     │    ticket="TICKET-123"              │                  │
     │<─────────────────┤                  │                  │
     │                  │                  │                  │
     │ 4. Request RPT (Requesting Party Token)                │
     │    POST /token                      │                  │
     │    grant_type=urn:ietf:params:oauth:grant-type:uma-ticket
     │    ticket=TICKET-123                │                  │
     │    claim_token=<access_token>       │                  │
     ├────────────────────────────────────>│                  │
     │                  │                  │                  │
     │                  │               5. Evaluate policies:  │
     │                  │                  ├─ User policy     │
     │                  │                  ├─ Role policy     │
     │                  │                  ├─ Time policy     │
     │                  │                  └─ Custom JS       │
     │                  │                  │                  │
     │                  │               6. Check resource     │
     │                  │                  ownership          │
     │                  │                  │                  │
     │                  │               7. Query resource     │
     │                  │                  attributes         │
     │                  │                  │                  │
     │                  │               8. IF owner approval  │
     │                  │                  required:          │
     │                  │                  │                  │
     │                  │               9. Check pending      │
     │                  │                  permissions        │
     │                  │                  ├────────────────>│
     │                  │                  │                  │
     │                  │                  │ 10. Owner grants │
     │                  │                  │     or denies    │
     │                  │                  │<─────────────────┤
     │                  │                  │                  │
     │                  │              11. IF GRANTED:        │
     │                  │                  Create RPT with    │
     │                  │                  permissions        │
     │                  │                  │                  │
     │ 12. Return RPT                      │                  │
     │     {                               │                  │
     │       "access_token": "RPT-xyz",    │                  │
     │       "token_type": "Bearer",       │                  │
     │       "permissions": [              │                  │
     │         {                           │                  │
     │           "rsid": "doc-123",        │                  │
     │           "rsname": "Document 123", │                  │
     │           "scopes": ["view", "edit"]│                  │
     │         }                           │                  │
     │       ]                             │                  │
     │     }                               │                  │
     │<────────────────────────────────────┤                  │
     │                  │                  │                  │
     │ 13. Retry Request with RPT          │                  │
     │     GET /api/documents/123          │                  │
     │     Authorization: Bearer <RPT>     │                  │
     ├─────────────────>│                  │                  │
     │                  │                  │                  │
     │                  │ 14. Validate RPT │                  │
     │                  │     (verify sig, │                  │
     │                  │     check perms) │                  │
     │                  │                  │                  │
     │                  │ 15. Extract permissions             │
     │                  │     from RPT     │                  │
     │                  │                  │                  │
     │                  │ 16. Check if scope "view"           │
     │                  │     is granted for doc-123          │
     │                  │     ✓ AUTHORIZED │                  │
     │                  │                  │                  │
     │ 17. 200 OK                          │                  │
     │     {document data}                 │                  │
     │<─────────────────┤                  │                  │
     │                  │                  │                  │

RESOURCE DEFINITION:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Resource: Document                                               │
│  ┌────────────────────────────────────────────────┐             │
│  │ Name: "Company Documents"                      │             │
│  │ Type: document                                 │             │
│  │ URI: /api/documents/*                          │             │
│  │ Owner: john@example.com                        │             │
│  │                                                 │             │
│  │ Available Scopes:                              │             │
│  │ ├─ view       (Read document)                  │             │
│  │ ├─ edit       (Modify document)                │             │
│  │ ├─ delete     (Remove document)                │             │
│  │ ├─ share      (Share with others)              │             │
│  │ └─ approve    (Approve changes)                │             │
│  │                                                 │             │
│  │ Attributes:                                     │             │
│  │ ├─ classification: confidential                │             │
│  │ ├─ department: engineering                     │             │
│  │ └─ expiry: 2026-12-31                          │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  Resource: User Profile                                          │
│  ┌────────────────────────────────────────────────┐             │
│  │ Name: "User Profile Data"                      │             │
│  │ Type: profile                                  │             │
│  │ URI: /api/users/{userId}/profile               │             │
│  │ Owner: {userId}                                │             │
│  │                                                 │             │
│  │ Available Scopes:                              │             │
│  │ ├─ view       (View profile)                   │             │
│  │ ├─ edit       (Edit own profile)               │             │
│  │ └─ view:sensitive (View PII data)              │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

POLICY TYPES AND EXAMPLES:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  1. USER POLICY                                                   │
│  ┌────────────────────────────────────────────────┐             │
│  │ Name: "Owner Only"                             │             │
│  │ Description: Only resource owner can access    │             │
│  │ Logic: POSITIVE                                │             │
│  │ Users: [john@example.com, jane@example.com]   │             │
│  │ Decision: Grant if user in list               │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  2. ROLE POLICY                                                   │
│  ┌────────────────────────────────────────────────┐             │
│  │ Name: "Admin Access"                           │             │
│  │ Description: Admins can do everything          │             │
│  │ Logic: POSITIVE                                │             │
│  │ Roles: [admin, super-admin]                    │             │
│  │ Decision: Grant if user has any of these roles│             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  3. GROUP POLICY                                                  │
│  ┌────────────────────────────────────────────────┐             │
│  │ Name: "Engineering Department"                 │             │
│  │ Description: Engineering team access           │             │
│  │ Logic: POSITIVE                                │             │
│  │ Groups: [/engineering, /engineering/backend]   │             │
│  │ Extend to Children: true                       │             │
│  │ Decision: Grant if user in group              │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  4. TIME POLICY                                                   │
│  ┌────────────────────────────────────────────────┐             │
│  │ Name: "Business Hours Only"                    │             │
│  │ Description: Access only during work hours     │             │
│  │ Logic: POSITIVE                                │             │
│  │ Start: 09:00 (timezone: America/New_York)      │             │
│  │ End: 17:00                                     │             │
│  │ Days: Mon, Tue, Wed, Thu, Fri                  │             │
│  │ Decision: Grant if current time in range      │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  5. JAVASCRIPT POLICY                                             │
│  ┌────────────────────────────────────────────────┐             │
│  │ Name: "Same Department"                        │             │
│  │ Description: Custom business logic             │             │
│  │ Code:                                          │             │
│  │   var context = $evaluation.getContext();      │             │
│  │   var identity = context.getIdentity();        │             │
│  │   var attributes = identity.getAttributes();   │             │
│  │   var resource = $evaluation.getPermission()   │             │
│  │                  .getResource();                │             │
│  │   var userDept = attributes.getValue('dept');  │             │
│  │   var resDept = resource.getAttribute('dept'); │             │
│  │                                                 │             │
│  │   if (userDept === resDept) {                  │             │
│  │     $evaluation.grant();                       │             │
│  │   }                                             │             │
│  │ Decision: Grant if custom logic passes         │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  6. AGGREGATED POLICY                                             │
│  ┌────────────────────────────────────────────────┐             │
│  │ Name: "Admin OR Owner"                         │             │
│  │ Description: Combines multiple policies        │             │
│  │ Decision Strategy: AFFIRMATIVE (any grants)    │             │
│  │ Policies:                                       │             │
│  │ ├─ Admin Access          (role policy)         │             │
│  │ └─ Owner Only            (user policy)         │             │
│  │ Result: Grant if ANY policy grants             │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  7. CLIENT POLICY                                                 │
│  ┌────────────────────────────────────────────────┐             │
│  │ Name: "Trusted Clients"                        │             │
│  │ Description: Only specific clients allowed     │             │
│  │ Logic: POSITIVE                                │             │
│  │ Clients: [myapp-frontend, myapp-mobile]       │             │
│  │ Decision: Grant if request from these clients │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

PERMISSION CONFIGURATION:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Permission: "View Documents"                                     │
│  ┌────────────────────────────────────────────────────────┐     │
│  │ Name: View Documents                                    │     │
│  │ Description: Who can view documents                     │     │
│  │                                                          │     │
│  │ Resources: [Company Documents]                          │     │
│  │ Scopes: [view]                                          │     │
│  │                                                          │     │
│  │ Apply Policy:                                           │     │
│  │ ├─ Engineering Department (group policy)               │     │
│  │ └─ Business Hours Only (time policy)                   │     │
│  │                                                          │     │
│  │ Decision Strategy: UNANIMOUS                            │     │
│  │ (ALL policies must grant)                               │     │
│  │                                                          │     │
│  │ Result: User can view IF:                               │     │
│  │   - In /engineering group AND                           │     │
│  │   - During business hours (9am-5pm)                     │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                   │
│  Permission: "Edit Documents"                                     │
│  ┌────────────────────────────────────────────────────────┐     │
│  │ Name: Edit Documents                                    │     │
│  │ Description: Who can edit documents                     │     │
│  │                                                          │     │
│  │ Resources: [Company Documents]                          │     │
│  │ Scopes: [edit]                                          │     │
│  │                                                          │     │
│  │ Apply Policy:                                           │     │
│  │ ├─ Admin OR Owner (aggregated policy)                  │     │
│  │    ├─ Admin Access                                      │     │
│  │    └─ Owner Only                                        │     │
│  │ └─ Same Department (JavaScript policy)                 │     │
│  │                                                          │     │
│  │ Decision Strategy: UNANIMOUS                            │     │
│  │                                                          │     │
│  │ Result: User can edit IF:                               │     │
│  │   - (Admin OR Owner) AND                                │     │
│  │   - Same department as resource                         │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                   │
│  Permission: "Delete Documents"                                   │
│  ┌────────────────────────────────────────────────────────┐     │
│  │ Name: Delete Documents                                  │     │
│  │ Description: Who can delete documents                   │     │
│  │                                                          │     │
│  │ Resources: [Company Documents]                          │     │
│  │ Scopes: [delete]                                        │     │
│  │                                                          │     │
│  │ Apply Policy:                                           │     │
│  │ └─ Admin Access (role policy)                          │     │
│  │                                                          │     │
│  │ Decision Strategy: AFFIRMATIVE                          │     │
│  │                                                          │     │
│  │ Result: Only admins can delete                          │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

DECISION STRATEGIES:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  AFFIRMATIVE (Default):                                           │
│  ├─ At least ONE policy must grant                               │
│  ├─ If any denies, final decision is deny                        │
│  └─ Use case: "Admin OR Owner"                                   │
│                                                                   │
│  UNANIMOUS:                                                       │
│  ├─ ALL policies must grant                                      │
│  ├─ If any denies, final decision is deny                        │
│  └─ Use case: "Manager AND Business Hours"                       │
│                                                                   │
│  CONSENSUS:                                                       │
│  ├─ Majority of policies must grant                              │
│  ├─ Number of grants > Number of denies                          │
│  └─ Use case: Multi-approver workflows                           │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

RPT (REQUESTING PARTY TOKEN) STRUCTURE:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  RPT JWT Payload:                                                 │
│  {                                                                │
│    "exp": 1616239022,                                            │
│    "iat": 1616238722,                                            │
│    "jti": "rpt-uuid-789",                                        │
│    "iss": "http://keycloak/realms/myapp",                        │
│    "aud": "myapp-api",                                           │
│    "sub": "user-uuid-456",                                       │
│    "typ": "Bearer",                                              │
│    "azp": "myapp-frontend",                                      │
│    "authorization": {                 ← UMA-specific section     │
│      "permissions": [                                            │
│        {                                                          │
│          "rsid": "doc-123-uuid",     ← Resource ID               │
│          "rsname": "Document 123",   ← Resource name             │
│          "scopes": ["view", "edit"]  ← Granted scopes            │
│        },                                                         │
│        {                                                          │
│          "rsid": "folder-456-uuid",                              │
│          "rsname": "Engineering Folder",                         │
│          "scopes": ["view", "create"]                            │
│        }                                                          │
│      ]                                                            │
│    },                                                             │
│    "realm_access": {                                             │
│      "roles": ["user"]                                           │
│    }                                                              │
│  }                                                                │
│                                                                   │
│  Validation in Resource Server:                                  │
│  ┌────────────────────────────────────────────────┐             │
│  │ 1. Verify JWT signature                        │             │
│  │ 2. Check expiration                            │             │
│  │ 3. Validate issuer                             │             │
│  │ 4. Extract authorization.permissions           │             │
│  │ 5. Find permission for requested resource      │             │
│  │ 6. Check if required scope is granted          │             │
│  │ 7. Grant or deny access                        │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

EVALUATION CONTEXT:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  During policy evaluation, Keycloak provides:                    │
│                                                                   │
│  Identity Context:                                                │
│  ├─ User ID, email, attributes                                   │
│  ├─ Roles (realm + client)                                       │
│  ├─ Groups                                                        │
│  └─ Claims from access token                                     │
│                                                                   │
│  Resource Context:                                                │
│  ├─ Resource ID, name, type                                      │
│  ├─ Resource URI                                                  │
│  ├─ Resource owner                                                │
│  └─ Resource attributes                                           │
│                                                                   │
│  Permission Context:                                              │
│  ├─ Requested scopes                                             │
│  ├─ Client ID                                                     │
│  └─ Grant type                                                    │
│                                                                   │
│  Environment Context:                                             │
│  ├─ Current time                                                  │
│  ├─ Client IP address                                            │
│  ├─ Request headers                                              │
│  └─ Custom attributes                                             │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

REAL-WORLD USE CASES:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Use Case 1: Document Management System                          │
│  ┌────────────────────────────────────────────────────────┐     │
│  │ Resources:                                              │     │
│  │ ├─ /documents/{id} (view, edit, delete, share)        │     │
│  │ └─ /folders/{id} (view, create, manage)               │     │
│  │                                                          │     │
│  │ Policies:                                               │     │
│  │ ├─ Owner can edit/delete own documents                 │     │
│  │ ├─ Shared users can view                               │     │
│  │ ├─ Admins can do everything                            │     │
│  │ └─ Same department can view                            │     │
│  │                                                          │     │
│  │ Flow:                                                    │     │
│  │ 1. User requests: GET /documents/123                    │     │
│  │ 2. API checks RPT for doc-123 + "view" scope           │     │
│  │ 3. If not present, return 401 with ticket              │     │
│  │ 4. User requests RPT with ticket                        │     │
│  │ 5. Keycloak evaluates: Owner OR Shared OR Admin        │     │
│  │ 6. Returns RPT with granted permissions                │     │
│  │ 7. User retries with RPT, access granted               │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                   │
│  Use Case 2: Multi-Tenant SaaS Application                       │
│  ┌────────────────────────────────────────────────────────┐     │
│  │ Resources:                                              │     │
│  │ ├─ /tenants/{tenantId}/data                           │     │
│  │ └─ /tenants/{tenantId}/users                          │     │
│  │                                                          │     │
│  │ Policies:                                               │     │
│  │ ├─ User can only access own tenant                     │     │
│  │ ├─ Tenant admin can manage users                       │     │
│  │ └─ Super admin can access all tenants                  │     │
│  │                                                          │     │
│  │ JavaScript Policy:                                       │     │
│  │   var reqTenant = resource.getAttribute('tenantId');   │     │
│  │   var userTenant = identity.getAttribute('tenantId');  │     │
│  │   if (reqTenant === userTenant) {                      │     │
│  │     $evaluation.grant();                               │     │
│  │   }                                                      │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                   │
│  Use Case 3: Healthcare - Patient Records (HIPAA)                │
│  ┌────────────────────────────────────────────────────────┐     │
│  │ Resources:                                              │     │
│  │ └─ /patients/{id}/records (view, edit, view:pii)      │     │
│  │                                                          │     │
│  │ Policies:                                               │     │
│  │ ├─ Assigned doctor can view/edit                       │     │
│  │ ├─ Nurse can view (no PII)                             │     │
│  │ ├─ Patient can view own records                        │     │
│  │ ├─ Audit all access (logging policy)                   │     │
│  │ └─ Require MFA for PII access                          │     │
│  │                                                          │     │
│  │ Attributes:                                              │     │
│  │ ├─ assignedDoctor: [dr-smith-uuid]                     │     │
│  │ ├─ classification: confidential                         │     │
│  │ └─ requiresMFA: true                                    │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

BEST PRACTICES:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  ✓ Resource Modeling                                             │
│    - Model resources at appropriate granularity                  │
│    - Use type hierarchies for common patterns                    │
│    - Include relevant attributes for policy decisions            │
│                                                                   │
│  ✓ Scope Design                                                  │
│    - Keep scopes simple and action-oriented                      │
│    - Use consistent naming (view, edit, delete, etc.)           │
│    - Don't create too many scopes                                │
│                                                                   │
│  ✓ Policy Composition                                            │
│    - Prefer reusable policies over inline logic                  │
│    - Use aggregated policies for OR conditions                   │
│    - Use unanimous strategy for AND conditions                   │
│    - Document complex JavaScript policies                        │
│                                                                   │
│  ✓ Performance                                                    │
│    - Cache policy evaluation results when possible               │
│    - Avoid excessive JavaScript policy complexity                │
│    - Monitor evaluation time                                     │
│    - Use decision strategies wisely                              │
│                                                                   │
│  ✓ Security                                                       │
│    - Always validate RPT on resource server                      │
│    - Use short RPT lifetimes                                     │
│    - Log all authorization decisions                             │
│    - Regularly audit permissions                                 │
│                                                                   │
│  ✓ User Experience                                                │
│    - Request RPT proactively when possible                       │
│    - Cache RPT for repeated requests                             │
│    - Handle 401 responses gracefully                             │
│    - Provide clear error messages                                │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

SESSION MANAGEMENT FLOW:

```
┌────────────────────────────────────────────────────────────────┐
│          KEYCLOAK SESSION MANAGEMENT                            │
│          (SSO Sessions, Timeouts, and Logout)                   │
└────────────────────────────────────────────────────────────────┘

SESSION ARCHITECTURE:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  ┌────────────────────────────────────────────────────────┐     │
│  │              KEYCLOAK SERVER                            │     │
│  │                                                          │     │
│  │  ┌──────────────────────────────────────────────┐      │     │
│  │  │        User Session (SSO Session)            │      │     │
│  │  │                                               │      │     │
│  │  │  Session ID: sess-abc-123                    │      │     │
│  │  │  User: john@example.com                      │      │     │
│  │  │  Realm: myapp                                │      │     │
│  │  │  Created: 2026-01-03 10:00:00                │      │     │
│  │  │  Last Access: 2026-01-03 10:15:00            │      │     │
│  │  │  Expiry: 2026-01-03 18:00:00 (8 hours)      │      │     │
│  │  │                                               │      │     │
│  │  │  Authenticated Clients:                      │      │     │
│  │  │  ├─ myapp-frontend (Web)                     │      │     │
│  │  │  ├─ myapp-mobile (Mobile)                    │      │     │
│  │  │  └─ myapp-api (Service)                      │      │     │
│  │  │                                               │      │     │
│  │  │  Session Cookie: KEYCLOAK_SESSION=sess-...   │      │     │
│  │  │  Session State: AUTHENTICATED                │      │     │
│  │  └──────────────────────────────────────────────┘      │     │
│  │                        │                                 │     │
│  │                        ▼                                 │     │
│  │  ┌──────────────────────────────────────────────┐      │     │
│  │  │        Client Sessions (per client)          │      │     │
│  │  │                                               │      │     │
│  │  │  Client: myapp-frontend                      │      │     │
│  │  │  ├─ Client Session ID: client-sess-xyz       │      │     │
│  │  │  ├─ Redirect URI: https://app.com/callback   │      │     │
│  │  │  ├─ Access Token: (ref to token)             │      │     │
│  │  │  ├─ ID Token: (ref to token)                 │      │     │
│  │  │  └─ Refresh Token: (ref to token)            │      │     │
│  │  │                                               │      │     │
│  │  │  Client: myapp-mobile                        │      │     │
│  │  │  ├─ Client Session ID: client-sess-789       │      │     │
│  │  │  └─ ... (tokens for mobile)                  │      │     │
│  │  └──────────────────────────────────────────────┘      │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                   │
│  Session Storage:                                                │
│  ├─ In-Memory (default, single node)                            │
│  ├─ Database (persistent, shared)                               │
│  ├─ Infinispan Cache (distributed, clustered)                   │
│  └─ Redis/External (custom)                                     │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

COMPLETE SESSION LIFECYCLE:
┌──────────┐       ┌──────────┐      ┌──────────┐      ┌──────────┐
│  User    │       │  Client  │      │ Keycloak │      │ Client   │
│ Browser  │       │   App1   │      │  Server  │      │   App2   │
└────┬─────┘       └────┬─────┘      └────┬─────┘      └────┬─────┘
     │                  │                  │                  │
     │ === SESSION CREATION ===           │                  │
     │                  │                  │                  │
     │ 1. Login to App1 │                  │                  │
     ├─────────────────>│                  │                  │
     │                  │                  │                  │
     │                  │ 2. Redirect to Keycloak             │
     │                  │    /auth?client_id=app1             │
     │<─────────────────┤                  │                  │
     │                  │                  │                  │
     │ 3. Authenticate (username/password) │                  │
     ├────────────────────────────────────>│                  │
     │                  │                  │                  │
     │                  │               4. Create USER SESSION
     │                  │                  Session ID: sess-123
     │                  │                  User: john@example.com
     │                  │                  Expiry: T+8hours
     │                  │                  │                  │
     │                  │               5. Create CLIENT SESSION
     │                  │                  for app1           │
     │                  │                  Store tokens       │
     │                  │                  │                  │
     │                  │               6. Set SESSION COOKIE
     │ 7. Redirect with │                  KEYCLOAK_SESSION  │
     │    auth code +   │                  =sess-123          │
     │    session cookie│                  HttpOnly, Secure  │
     │<────────────────────────────────────┤                  │
     │                  │                  │                  │
     │ 8. Exchange code │                  │                  │
     ├─────────────────>│                  │                  │
     │                  │                  │                  │
     │                  │ 9. POST /token   │                  │
     │                  ├─────────────────>│                  │
     │                  │                  │                  │
     │                  │ 10. Return tokens│                  │
     │                  │     (access, id, refresh)           │
     │                  │<─────────────────┤                  │
     │                  │                  │                  │
     │ 11. App1 logged in                  │                  │
     │<─────────────────┤                  │                  │
     │                  │                  │                  │
     │ === SSO TO APP2 (Same Session) === │                  │
     │                  │                  │                  │
     │ 12. Click link to App2              │                  │
     ├──────────────────────────────────────────────────────>│
     │                  │                  │                  │
     │                  │                  │ 13. Redirect to  │
     │                  │                  │     Keycloak     │
     │<────────────────────────────────────────────────────────┤
     │                  │                  │                  │
     │ 14. Request with session cookie     │                  │
     │     KEYCLOAK_SESSION=sess-123       │                  │
     ├────────────────────────────────────>│                  │
     │                  │                  │                  │
     │                  │              15. Find existing      │
     │                  │                  user session       │
     │                  │                  sess-123 (VALID)   │
     │                  │                  │                  │
     │                  │              16. NO LOGIN REQUIRED  │
     │                  │                  Session active!    │
     │                  │                  │                  │
     │                  │              17. Create client      │
     │                  │                  session for app2   │
     │                  │                  │                  │
     │ 18. Redirect with auth code         │                  │
     │     (NO login prompt shown!)        │                  │
     │<────────────────────────────────────┤                  │
     │                  │                  │                  │
     │ 19. Exchange code for tokens        │                  │
     ├──────────────────────────────────────────────────────>│
     │                  │                  │                  │
     │                  │                  │ 20. POST /token  │
     │                  │                  │<─────────────────┤
     │                  │                  │                  │
     │                  │                  │ 21. Return tokens│
     │                  │                  │─────────────────>│
     │                  │                  │                  │
     │ 22. App2 logged in (SSO!)           │                  │
     │<────────────────────────────────────────────────────────┤
     │                  │                  │                  │
     │ === SESSION VALIDATION ===          │                  │
     │                  │                  │                  │
     │ 23. API Request (after 30 min)      │                  │
     ├─────────────────>│                  │                  │
     │                  │                  │                  │
     │                  │ 24. Validate access token           │
     │                  │     (expired!)   │                  │
     │                  │                  │                  │
     │                  │ 25. Use refresh token               │
     │                  │     POST /token  │                  │
     │                  │     grant_type=refresh_token        │
     │                  ├─────────────────>│                  │
     │                  │                  │                  │
     │                  │              26. Check user session │
     │                  │                  sess-123 (VALID)   │
     │                  │                  │                  │
     │                  │              27. Check client session
     │                  │                  Still active       │
     │                  │                  │                  │
     │                  │ 28. Return new tokens               │
     │                  │<─────────────────┤                  │
     │                  │                  │                  │
     │ 29. API response │                  │                  │
     │<─────────────────┤                  │                  │
     │                  │                  │                  │
     │ === SESSION TIMEOUT ===             │                  │
     │                  │                  │                  │
     │                  │              30. Session Max (8h)   │
     │                  │                  reached            │
     │                  │                  │                  │
     │ 31. API Request  │                  │                  │
     ├─────────────────>│                  │                  │
     │                  │                  │                  │
     │                  │ 32. Try refresh  │                  │
     │                  ├─────────────────>│                  │
     │                  │                  │                  │
     │                  │              33. Session EXPIRED    │
     │                  │                  Remove session     │
     │                  │                  │                  │
     │                  │ 34. 401 Unauthorized                │
     │                  │     session_expired                 │
     │                  │<─────────────────┤                  │
     │                  │                  │                  │
     │ 35. Redirect to login               │                  │
     │<─────────────────┤                  │                  │
     │                  │                  │                  │
     │ === SINGLE LOGOUT (SLO) ===         │                  │
     │                  │                  │                  │
     │ 36. Logout from App1                │                  │
     ├─────────────────>│                  │                  │
     │                  │                  │                  │
     │                  │ 37. Logout request                  │
     │                  │     /logout      │                  │
     │                  ├─────────────────>│                  │
     │                  │                  │                  │
     │                  │              38. Find user session  │
     │                  │                  sess-123           │
     │                  │                  │                  │
     │                  │              39. Get all client     │
     │                  │                  sessions:          │
     │                  │                  - app1             │
     │                  │                  - app2             │
     │                  │                  │                  │
     │                  │              40. Send logout        │
     │                  │                  backchannel to app2│
     │                  │                  ├─────────────────>│
     │                  │                  │                  │
     │                  │                  │ 41. Invalidate   │
     │                  │                  │     app2 tokens  │
     │                  │                  │                  │
     │                  │              42. Delete user session
     │                  │                  sess-123           │
     │                  │                  │                  │
     │                  │              43. Delete client      │
     │                  │                  sessions (app1,app2)
     │                  │                  │                  │
     │                  │              44. Clear session cookie
     │                  │                  │                  │
     │                  │ 45. Logout success                  │
     │                  │<─────────────────┤                  │
     │                  │                  │                  │
     │ 46. Logged out   │                  │                  │
     │<─────────────────┤                  │                  │
     │                  │                  │                  │

SESSION TIMEOUT CONFIGURATION:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Realm Settings → Sessions:                                      │
│                                                                   │
│  ┌────────────────────────────────────────────────┐             │
│  │ SSO Session Max:                               │             │
│  │ └─ 10 hours                                    │             │
│  │    Maximum lifetime of user session            │             │
│  │    After this, user MUST re-login              │             │
│  │                                                 │             │
│  │ SSO Session Idle:                              │             │
│  │ └─ 30 minutes                                  │             │
│  │    Time without activity before timeout        │             │
│  │    Refreshing tokens extends this              │             │
│  │                                                 │             │
│  │ SSO Session Max Remember Me:                   │             │
│  │ └─ 30 days                                     │             │
│  │    If "Remember Me" checked at login           │             │
│  │                                                 │             │
│  │ SSO Session Idle Remember Me:                  │             │
│  │ └─ 7 days                                      │             │
│  │    Idle timeout with "Remember Me"             │             │
│  │                                                 │             │
│  │ Client Session Max:                            │             │
│  │ └─ Inherit from SSO Session Max                │             │
│  │    Or set per-client override                  │             │
│  │                                                 │             │
│  │ Client Session Idle:                           │             │
│  │ └─ Inherit from SSO Session Idle               │             │
│  │    Or set per-client override                  │             │
│  │                                                 │             │
│  │ Offline Session Max:                           │             │
│  │ └─ 60 days                                     │             │
│  │    For offline access (refresh tokens)         │             │
│  │                                                 │             │
│  │ Offline Session Idle:                          │             │
│  │ └─ 30 days                                     │             │
│  │    Offline token idle timeout                  │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  Timeline Example:                                               │
│  ┌────────────────────────────────────────────────┐             │
│  │ T+0min:   Login → Session created              │             │
│  │ T+15min:  API call → Last access updated       │             │
│  │ T+30min:  API call → Last access updated       │             │
│  │ T+45min:  No activity                          │             │
│  │ T+60min:  No activity                          │             │
│  │ T+75min:  API call → Session EXPIRED (idle)    │             │
│  │           (45min since last access > 30min)    │             │
│  │           Redirect to login                    │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

SESSION STORAGE AND REPLICATION:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Single Node (Development):                                      │
│  ┌────────────────────────────────────────────────┐             │
│  │  Keycloak Server                               │             │
│  │  ├─ Sessions stored in memory                  │             │
│  │  ├─ Fast, no network overhead                  │             │
│  │  ├─ Lost on restart                            │             │
│  │  └─ Not suitable for production                │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  Clustered (Production):                                         │
│  ┌────────────────────────────────────────────────┐             │
│  │  ┌────────────┐      ┌────────────┐           │             │
│  │  │ Keycloak 1 │      │ Keycloak 2 │           │             │
│  │  │            │      │            │           │             │
│  │  │  Session:  │◄────►│  Session:  │           │             │
│  │  │  sess-123  │ Sync │  sess-123  │           │             │
│  │  │  (owner)   │      │  (replica) │           │             │
│  │  └────────────┘      └────────────┘           │             │
│  │         │                   │                  │             │
│  │         └───────┬───────────┘                  │             │
│  │                 │                              │             │
│  │         ┌───────▼────────┐                    │             │
│  │         │   Infinispan   │                    │             │
│  │         │  Cache Cluster │                    │             │
│  │         │  (distributed) │                    │             │
│  │         └────────────────┘                    │             │
│  │                                                │             │
│  │  How it works:                                │             │
│  │  1. Session created on Node 1 (owner)         │             │
│  │  2. Replicated to Node 2 (backup)             │             │
│  │  3. If Node 1 fails, Node 2 has session       │             │
│  │  4. User seamlessly continues                 │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  External Cache (Redis):                                         │
│  ┌────────────────────────────────────────────────┐             │
│  │  ┌────────────┐      ┌────────────┐           │             │
│  │  │ Keycloak 1 │      │ Keycloak 2 │           │             │
│  │  └─────┬──────┘      └─────┬──────┘           │             │
│  │        │                    │                  │             │
│  │        └────────┬───────────┘                  │             │
│  │                 │                              │             │
│  │         ┌───────▼────────┐                    │             │
│  │         │  Redis Cluster │                    │             │
│  │         │  (external)    │                    │             │
│  │         └────────────────┘                    │             │
│  │                                                │             │
│  │  Benefits:                                     │             │
│  │  ├─ Shared session store                      │             │
│  │  ├─ Survives Keycloak restarts                │             │
│  │  ├─ Horizontal scaling                         │             │
│  │  └─ Independent cache management               │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

SESSION COOKIE STRUCTURE:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Session Cookie:                                                  │
│  ┌────────────────────────────────────────────────┐             │
│  │ Name: KEYCLOAK_SESSION                         │             │
│  │ Value: myapp/uuid-123/uuid-456                 │             │
│  │        ├─────┬─────┬────────┬──────────┘       │             │
│  │        │     │     │        │                   │             │
│  │        Realm │     │        Session UUID        │             │
│  │              │     │                            │             │
│  │              User  Client Session ID            │             │
│  │              UUID                               │             │
│  │                                                 │             │
│  │ Attributes:                                     │             │
│  │ ├─ HttpOnly: true (no JavaScript access)       │             │
│  │ ├─ Secure: true (HTTPS only)                   │             │
│  │ ├─ SameSite: Lax (CSRF protection)             │             │
│  │ ├─ Path: /auth/realms/myapp                    │             │
│  │ ├─ Domain: .example.com (subdomain sharing)    │             │
│  │ └─ Max-Age: Session (or Remember Me duration)  │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  Legacy Cookie (for older browsers):                             │
│  ┌────────────────────────────────────────────────┐             │
│  │ Name: KEYCLOAK_SESSION_LEGACY                  │             │
│  │ Same value and attributes                      │             │
│  │ Used for compatibility                         │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

SINGLE LOGOUT (SLO) MECHANISMS:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  1. FRONT-CHANNEL LOGOUT (Browser-based):                        │
│  ┌────────────────────────────────────────────────────────┐     │
│  │                                                          │     │
│  │  User                Keycloak              Client Apps  │     │
│  │   │                     │                      │        │     │
│  │   │ 1. Logout request   │                      │        │     │
│  │   ├────────────────────>│                      │        │     │
│  │   │                     │                      │        │     │
│  │   │                     │ 2. Logout page with  │        │     │
│  │   │                     │    hidden iframes    │        │     │
│  │   │<────────────────────┤    to each client   │        │     │
│  │   │                     │                      │        │     │
│  │   │ 3. Browser loads iframes                   │        │     │
│  │   ├────────────────────────────────────────────────────>│
│  │   │                     │                      │        │     │
│  │   │                     │    4. Each client    │        │     │
│  │   │                     │       invalidates    │        │     │
│  │   │                     │       session        │        │     │
│  │   │                     │                      │        │     │
│  │   │ 5. All logged out   │                      │        │     │
│  │   │<────────────────────┤                      │        │     │
│  │                                                          │     │
│  │  Pros: Works with web browsers, simple                  │     │
│  │  Cons: Requires browser, popup blockers may interfere   │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                   │
│  2. BACK-CHANNEL LOGOUT (Server-to-server):                      │
│  ┌────────────────────────────────────────────────────────┐     │
│  │                                                          │     │
│  │  User         Keycloak              Client APIs         │     │
│  │   │              │                       │              │     │
│  │   │ 1. Logout    │                       │              │     │
│  │   ├─────────────>│                       │              │     │
│  │   │              │                       │              │     │
│  │   │              │ 2. POST /logout       │              │     │
│  │   │              │    to each client     │              │     │
│  │   │              ├──────────────────────>│              │     │
│  │   │              │                       │              │     │
│  │   │              │ 3. Client invalidates │              │     │
│  │   │              │    tokens in DB       │              │     │
│  │   │              │<──────────────────────┤              │     │
│  │   │              │                       │              │     │
│  │   │ 4. Confirmed │                       │              │     │
│  │   │<─────────────┤                       │              │     │
│  │                                                          │     │
│  │  Pros: Reliable, works for APIs, immediate              │     │
│  │  Cons: Requires client logout endpoint                  │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                   │
│  3. RP-INITIATED LOGOUT (Relying Party):                         │
│  ┌────────────────────────────────────────────────────────┐     │
│  │  Client initiates logout by redirecting to:            │     │
│  │  /auth/realms/myapp/protocol/openid-connect/logout     │     │
│  │  ?id_token_hint=<id_token>                             │     │
│  │  &post_logout_redirect_uri=https://app.com/goodbye     │     │
│  │                                                          │     │
│  │  Keycloak:                                              │     │
│  │  1. Validates id_token_hint                             │     │
│  │  2. Logs out user session                               │     │
│  │  3. Performs SLO to other clients                       │     │
│  │  4. Redirects to post_logout_redirect_uri               │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

SESSION MONITORING AND ADMIN:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Admin Console → Sessions:                                       │
│                                                                   │
│  Active Sessions List:                                           │
│  ┌────────────────────────────────────────────────┐             │
│  │ User           │ IP         │ Started    │ Last Access        │
│  ├────────────────┼────────────┼────────────┼────────┐          │
│  │ john@ex.com    │192.168.1.5 │10:00 AM    │10:45 AM│          │
│  │ jane@ex.com    │192.168.1.8 │09:30 AM    │10:30 AM│          │
│  │ bob@ex.com     │192.168.1.12│11:00 AM    │11:15 AM│          │
│  └────────────────┴────────────┴────────────┴────────┘          │
│                                                                   │
│  Actions:                                                         │
│  ├─ View session details                                         │
│  ├─ Revoke specific session (logout user)                        │
│  ├─ Revoke all sessions for user                                 │
│  └─ Revoke all sessions in realm                                 │
│                                                                   │
│  Session Details:                                                │
│  ┌────────────────────────────────────────────────┐             │
│  │ Session ID: sess-abc-123-def-456               │             │
│  │ User: john@example.com                         │             │
│  │ Client Sessions:                               │             │
│  │ ├─ myapp-frontend                              │             │
│  │ │  ├─ Started: 10:00 AM                        │             │
│  │ │  ├─ Last Access: 10:45 AM                    │             │
│  │ │  └─ Active Tokens: 3                         │             │
│  │ └─ myapp-mobile                                │             │
│  │    ├─ Started: 10:15 AM                        │             │
│  │    ├─ Last Access: 10:30 AM                    │             │
│  │    └─ Active Tokens: 3                         │             │
│  │                                                 │             │
│  │ [Revoke Session]                               │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

SESSION EVENTS AND LOGGING:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Session Events:                                                  │
│  ┌────────────────────────────────────────────────┐             │
│  │ LOGIN                                          │             │
│  │ ├─ Time: 2026-01-03 10:00:00                   │             │
│  │ ├─ User: john@example.com                      │             │
│  │ ├─ IP: 192.168.1.5                             │             │
│  │ ├─ Client: myapp-frontend                      │             │
│  │ └─ Session ID: sess-abc-123                    │             │
│  │                                                 │             │
│  │ LOGIN_ERROR                                    │             │
│  │ ├─ Time: 2026-01-03 09:55:00                   │             │
│  │ ├─ User: john@example.com                      │             │
│  │ ├─ Error: invalid_credentials                  │             │
│  │ └─ IP: 192.168.1.5                             │             │
│  │                                                 │             │
│  │ LOGOUT                                         │             │
│  │ ├─ Time: 2026-01-03 12:00:00                   │             │
│  │ ├─ User: john@example.com                      │             │
│  │ ├─ Session ID: sess-abc-123                    │             │
│  │ └─ Reason: user_initiated                      │             │
│  │                                                 │             │
│  │ SESSION_EXPIRED                                │             │
│  │ ├─ Time: 2026-01-03 18:00:00                   │             │
│  │ ├─ User: jane@example.com                      │             │
│  │ ├─ Session ID: sess-xyz-789                    │             │
│  │ └─ Reason: max_lifetime_exceeded               │             │
│  │                                                 │             │
│  │ REFRESH_TOKEN                                  │             │
│  │ ├─ Time: 2026-01-03 10:30:00                   │             │
│  │ ├─ User: john@example.com                      │             │
│  │ ├─ Session ID: sess-abc-123                    │             │
│  │ └─ Client: myapp-frontend                      │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  Event Listeners:                                                │
│  ├─ Database (persist to DB)                                    │
│  ├─ Syslog (send to logging server)                             │
│  ├─ JMS (send to message queue)                                 │
│  └─ Custom (implement EventListenerProvider)                    │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

BEST PRACTICES:
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  ✓ Session Timeout Configuration                                 │
│    - Set appropriate idle timeout (30-60 minutes)                │
│    - Set reasonable max lifetime (8-12 hours)                    │
│    - Use "Remember Me" for convenience (optional)                │
│    - Consider user activity patterns                             │
│                                                                   │
│  ✓ Security                                                       │
│    - Always use HTTPS                                            │
│    - Set HttpOnly and Secure flags on cookies                    │
│    - Use SameSite attribute for CSRF protection                  │
│    - Implement proper SLO for all clients                        │
│    - Monitor for suspicious session activity                     │
│                                                                   │
│  ✓ High Availability                                              │
│    - Use clustered setup for production                          │
│    - Configure session replication                               │
│    - Use external cache (Redis) for persistence                  │
│    - Test failover scenarios                                     │
│                                                                   │
│  ✓ User Experience                                                │
│    - Show session timeout warnings before expiry                 │
│    - Provide "Keep me logged in" option                          │
│    - Implement graceful session expiry handling                  │
│    - Save user state before redirect to login                    │
│                                                                   │
│  ✓ Monitoring                                                     │
│    - Track active sessions count                                 │
│    - Monitor session duration metrics                            │
│    - Alert on abnormal session patterns                          │
│    - Log session events for audit                                │
│                                                                   │
│  ✓ Administration                                                 │
│    - Provide session revocation for security                     │
│    - Allow admins to view active sessions                        │
│    - Enable bulk session management                              │
│    - Document session management procedures                      │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘
```

KEY CONCEPTS:

REALM:
├─ Isolated management domain
├─ Contains users, clients, roles
├─ Each realm has its own configuration
└─ Example: dev-realm, prod-realm, customer-realm

CLIENT:
├─ Application that wants to use Keycloak
├─ Web app, mobile app, or service
├─ Has client ID and secret
└─ Example: myapp-frontend, myapp-api

USER:
├─ Person or service account
├─ Has credentials and attributes
├─ Belongs to groups, has roles
└─ Example: john@example.com

ROLE:
├─ Permission or privilege
├─ Can be realm-level or client-level
├─ Assigned to users or groups
└─ Example: admin, editor, viewer

GROUP:
├─ Collection of users
├─ Inherits roles
├─ Hierarchical structure
└─ Example: /engineering/backend

DOCKER SETUP:

Quick start with Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  postgres:
    image: postgres:15
    container_name: keycloak-postgres
    environment:
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloak
      POSTGRES_PASSWORD: keycloak_password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - keycloak-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U keycloak"]
      interval: 10s
      timeout: 5s
      retries: 5

  keycloak:
    image: quay.io/keycloak/keycloak:23.0
    container_name: keycloak
    command: start-dev
    environment:
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://postgres:5432/keycloak
      KC_DB_USERNAME: keycloak
      KC_DB_PASSWORD: keycloak_password
      KC_HOSTNAME: localhost
      KC_HOSTNAME_PORT: 8080
      KC_HOSTNAME_STRICT: false
      KC_HOSTNAME_STRICT_HTTPS: false
      KC_LOG_LEVEL: info
      KC_METRICS_ENABLED: true
      KC_HEALTH_ENABLED: true
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: admin123
    ports:
      - "8080:8080"
      - "8443:8443"
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - keycloak-network
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:8080/health/ready || exit 1"]
      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 60s

networks:
  keycloak-network:
    driver: bridge

volumes:
  postgres_data:
```

STARTING KEYCLOAK:

```bash
# Start Keycloak
docker-compose up -d

# Check logs
docker-compose logs -f keycloak

# Wait for Keycloak to be ready
curl http://localhost:8080/health/ready

# Access Admin Console
# URL: http://localhost:8080/admin
# Username: admin
# Password: admin123

# Stop Keycloak
docker-compose down

# Stop and remove data
docker-compose down -v
```

TOKEN INTROSPECTION AND VALIDATION FLOW:

```
┌────────────────────────────────────────────────────────────────┐
│          TOKEN INTROSPECTION AND VALIDATION                     │
│          (Verify JWT Tokens, Signature, and Claims)             │
└────────────────────────────────────────────────────────────────┘

TOKEN VALIDATION OVERVIEW:

Token validation ensures that:
├─ Token is genuine (signed by Keycloak)
├─ Token has not expired
├─ Token has not been tampered with
├─ Token is for the correct audience
└─ Token has required scopes/permissions

TWO VALIDATION APPROACHES:

┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  1. LOCAL VALIDATION (Offline)                                   │
│     ┌──────────────────────────────────────┐                    │
│     │ Client validates JWT locally         │                    │
│     │ ├─ Download public key (JWKS)        │                    │
│     │ ├─ Verify signature                  │                    │
│     │ ├─ Check expiration                  │                    │
│     │ └─ Check claims                      │                    │
│     │                                       │                    │
│     │ Pros: Fast, no network call          │                    │
│     │ Cons: Can't check revocation         │                    │
│     └──────────────────────────────────────┘                    │
│                                                                   │
│  2. REMOTE VALIDATION (Introspection)                            │
│     ┌──────────────────────────────────────┐                    │
│     │ Ask Keycloak if token is valid       │                    │
│     │ ├─ POST to /token/introspect         │                    │
│     │ ├─ Keycloak checks database          │                    │
│     │ ├─ Checks revocation status          │                    │
│     │ └─ Returns active: true/false        │                    │
│     │                                       │                    │
│     │ Pros: Can check revocation           │                    │
│     │ Cons: Network overhead, slower       │                    │
│     └──────────────────────────────────────┘                    │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

LOCAL JWT VALIDATION FLOW:

┌──────────┐              ┌──────────┐              ┌──────────┐
│  Client  │              │   API    │              │ Keycloak │
│  App     │              │  Server  │              │  Server  │
└────┬─────┘              └────┬─────┘              └────┬─────┘
     │                         │                         │
     │ === INITIAL SETUP ===   │                         │
     │                         │                         │
     │                         │ 1. Fetch JWKS           │
     │                         │    (JSON Web Key Set)   │
     │                         │    GET /realms/myapp/   │
     │                         │    protocol/openid-     │
     │                         │    connect/certs        │
     │                         ├────────────────────────>│
     │                         │                         │
     │                         │ 2. Return public keys   │
     │                         │    {                    │
     │                         │      "keys": [          │
     │                         │        {                │
     │                         │          "kid": "abc",  │
     │                         │          "kty": "RSA",  │
     │                         │          "use": "sig",  │
     │                         │          "n": "...",    │
     │                         │          "e": "AQAB"    │
     │                         │        }                │
     │                         │      ]                  │
     │                         │    }                    │
     │                         │<────────────────────────┤
     │                         │                         │
     │                      3. Cache public keys         │
     │                         Store in memory           │
     │                         │                         │
     │ === API REQUEST ===     │                         │
     │                         │                         │
     │ 4. API Request          │                         │
     │    GET /api/users       │                         │
     │    Authorization:       │                         │
     │    Bearer eyJhbGci...   │                         │
     ├────────────────────────>│                         │
     │                         │                         │
     │                      5. Extract JWT               │
     │                         from Authorization        │
     │                         header                    │
     │                         │                         │
     │                      6. Decode JWT                │
     │                         (without verification)    │
     │                         Get header.kid            │
     │                         │                         │
     │                      7. Find matching key         │
     │                         in cached JWKS            │
     │                         (match by kid)            │
     │                         │                         │
     │                      8. Verify signature          │
     │                         using public key          │
     │                         ✓ Signature valid         │
     │                         │                         │
     │                      9. Check expiration          │
     │                         Check exp claim           │
     │                         current_time < exp?       │
     │                         ✓ Not expired             │
     │                         │                         │
     │                     10. Check issuer              │
     │                         iss == expected?          │
     │                         ✓ Correct issuer          │
     │                         │                         │
     │                     11. Check audience            │
     │                         aud contains API?         │
     │                         ✓ Correct audience        │
     │                         │                         │
     │                     12. Check issued time         │
     │                         iat <= current_time?      │
     │                         ✓ Valid                   │
     │                         │                         │
     │                     13. Check not-before          │
     │                         nbf <= current_time?      │
     │                         (if present)              │
     │                         ✓ Valid                   │
     │                         │                         │
     │                     14. Extract claims            │
     │                         Get user info, roles      │
     │                         │                         │
     │                     15. Process request           │
     │                         with user context         │
     │                         │                         │
     │ 16. Return response     │                         │
     │<────────────────────────┤                         │
     │                         │                         │
     │ === KEY ROTATION ===    │                         │
     │                         │                         │
     │                         │ 17. Periodic key check  │
     │                         │     (every 10 min)      │
     │                         │     GET /certs          │
     │                         ├────────────────────────>│
     │                         │                         │
     │                         │ 18. Return updated keys │
     │                         │<────────────────────────┤
     │                         │                         │
     │                     19. Update cached keys        │
     │                         Keep old keys for         │
     │                         grace period              │
     │                         │                         │

JWKS (JSON WEB KEY SET) STRUCTURE:

┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  GET http://localhost:8080/realms/myapp/protocol/                │
│      openid-connect/certs                                         │
│                                                                   │
│  Response:                                                        │
│  {                                                                │
│    "keys": [                                                      │
│      {                                                            │
│        "kid": "abc-123-def-456",        ← Key ID (identifier)    │
│        "kty": "RSA",                     ← Key type (RSA)        │
│        "alg": "RS256",                   ← Algorithm             │
│        "use": "sig",                     ← Use: signature        │
│        "n": "xGOr-H7xbUDk...",          ← RSA modulus (Base64)  │
│        "e": "AQAB",                      ← RSA exponent          │
│        "x5c": ["MIIC..."],              ← X.509 certificate      │
│        "x5t": "abc123",                  ← Cert SHA-1 thumbprint │
│        "x5t#S256": "def456"              ← Cert SHA-256 thumb    │
│      },                                                           │
│      {                                                            │
│        "kid": "xyz-789-ghi-012",        ← Second key             │
│        "kty": "RSA",                     (for rotation)          │
│        "alg": "RS256",                                           │
│        "use": "sig",                                             │
│        "n": "yHPs-I8ycVEl...",                                   │
│        "e": "AQAB"                                               │
│      }                                                            │
│    ]                                                              │
│  }                                                                │
│                                                                   │
│  Key Rotation:                                                    │
│  ├─ Keycloak maintains multiple keys                             │
│  ├─ New tokens signed with latest key                            │
│  ├─ Old keys kept for grace period (verify old tokens)           │
│  └─ Clients cache keys and refresh periodically                  │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

JWT VALIDATION CODE (Node.js):

┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  // jwt-validator.js                                             │
│  const jwt = require('jsonwebtoken');                            │
│  const jwksClient = require('jwks-rsa');                         │
│                                                                   │
│  // JWKS client (caches keys)                                    │
│  const client = jwksClient({                                     │
│    jwksUri: 'http://localhost:8080/realms/myapp/protocol/' +    │
│              'openid-connect/certs',                             │
│    cache: true,                                                  │
│    cacheMaxAge: 600000,  // 10 minutes                           │
│    rateLimit: true,                                              │
│    jwksRequestsPerMinute: 10                                     │
│  });                                                             │
│                                                                   │
│  // Get signing key                                              │
│  function getKey(header, callback) {                             │
│    client.getSigningKey(header.kid, (err, key) => {             │
│      if (err) return callback(err);                              │
│      const signingKey = key.publicKey || key.rsaPublicKey;       │
│      callback(null, signingKey);                                 │
│    });                                                           │
│  }                                                               │
│                                                                   │
│  // Validate JWT token                                           │
│  async function validateToken(token) {                           │
│    return new Promise((resolve, reject) => {                     │
│      jwt.verify(token, getKey, {                                 │
│        // Validation options                                     │
│        issuer: 'http://localhost:8080/realms/myapp',            │
│        audience: 'myapp-api',  // Expected audience              │
│        algorithms: ['RS256'],  // Allowed algorithms             │
│        clockTolerance: 30      // 30 seconds clock skew          │
│      }, (err, decoded) => {                                      │
│        if (err) {                                                │
│          if (err.name === 'TokenExpiredError') {                 │
│            return reject({ error: 'token_expired' });            │
│          }                                                       │
│          if (err.name === 'JsonWebTokenError') {                 │
│            return reject({ error: 'invalid_token' });            │
│          }                                                       │
│          if (err.name === 'NotBeforeError') {                    │
│            return reject({ error: 'token_not_active' });         │
│          }                                                       │
│          return reject({ error: 'validation_failed' });          │
│        }                                                         │
│        resolve(decoded);                                         │
│      });                                                         │
│    });                                                           │
│  }                                                               │
│                                                                   │
│  // Express middleware                                           │
│  async function validateJWT(req, res, next) {                    │
│    try {                                                         │
│      // Extract token from header                                │
│      const authHeader = req.headers['authorization'];            │
│      if (!authHeader) {                                          │
│        return res.status(401).json({                             │
│          error: 'missing_authorization_header'                   │
│        });                                                       │
│      }                                                           │
│                                                                   │
│      const parts = authHeader.split(' ');                        │
│      if (parts.length !== 2 || parts[0] !== 'Bearer') {         │
│        return res.status(401).json({                             │
│          error: 'invalid_authorization_format'                   │
│        });                                                       │
│      }                                                           │
│                                                                   │
│      const token = parts[1];                                     │
│                                                                   │
│      // Validate token                                           │
│      const decoded = await validateToken(token);                 │
│                                                                   │
│      // Attach user info to request                              │
│      req.user = {                                                │
│        sub: decoded.sub,                                         │
│        email: decoded.email,                                     │
│        name: decoded.name,                                       │
│        roles: decoded.realm_access?.roles || [],                 │
│        clientRoles: decoded.resource_access || {}                │
│      };                                                          │
│                                                                   │
│      next();                                                     │
│    } catch (error) {                                             │
│      res.status(401).json({ error: error.error });               │
│    }                                                             │
│  }                                                               │
│                                                                   │
│  module.exports = { validateToken, validateJWT };                │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

REMOTE TOKEN INTROSPECTION FLOW:

┌──────────┐              ┌──────────┐              ┌──────────┐
│  Client  │              │   API    │              │ Keycloak │
│  App     │              │  Server  │              │  Server  │
└────┬─────┘              └────┬─────┘              └────┬─────┘
     │                         │                         │
     │ 1. API Request          │                         │
     │    GET /api/users       │                         │
     │    Authorization:       │                         │
     │    Bearer eyJhbGci...   │                         │
     ├────────────────────────>│                         │
     │                         │                         │
     │                      2. Extract token             │
     │                         │                         │
     │                         │ 3. POST /token/introspect
     │                         │    Content-Type:         │
     │                         │    x-www-form-urlencoded│
     │                         │                         │
     │                         │    Body:                │
     │                         │    token=eyJhbGci...    │
     │                         │    client_id=myapp-api  │
     │                         │    client_secret=***    │
     │                         ├────────────────────────>│
     │                         │                         │
     │                         │        4. Validate token
     │                         │           Check DB      │
     │                         │           Check session │
     │                         │           Check revoked │
     │                         │                         │
     │                         │ 5. Return introspection │
     │                         │    result:              │
     │                         │    {                    │
     │                         │      "active": true,    │
     │                         │      "scope": "openid", │
     │                         │      "username": "john",│
     │                         │      "exp": 1616239022, │
     │                         │      "iat": 1616238722, │
     │                         │      "sub": "user-123", │
     │                         │      "aud": "myapp-api",│
     │                         │      "iss": "...",      │
     │                         │      "token_type": "...",
     │                         │      "client_id": "..." │
     │                         │    }                    │
     │                         │<────────────────────────┤
     │                         │                         │
     │                      6. Check active flag         │
     │                         if (!active) reject       │
     │                         │                         │
     │                      7. Process request           │
     │                         with user context         │
     │                         │                         │
     │ 8. Return response      │                         │
     │<────────────────────────┤                         │
     │                         │                         │
     │ === REVOKED TOKEN ===   │                         │
     │                         │                         │
     │ 9. API Request          │                         │
     │    (with revoked token) │                         │
     ├────────────────────────>│                         │
     │                         │                         │
     │                         │ 10. POST /token/        │
     │                         │     introspect          │
     │                         ├────────────────────────>│
     │                         │                         │
     │                         │       11. Check token   │
     │                         │           Found revoked │
     │                         │                         │
     │                         │ 12. Return:             │
     │                         │     {                   │
     │                         │       "active": false   │
     │                         │     }                   │
     │                         │<────────────────────────┤
     │                         │                         │
     │                     13. Reject request            │
     │                         │                         │
     │ 14. 401 Unauthorized    │                         │
     │<────────────────────────┤                         │
     │                         │                         │

TOKEN INTROSPECTION CODE (Node.js):

┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  // token-introspection.js                                       │
│  const axios = require('axios');                                 │
│  const qs = require('querystring');                              │
│                                                                   │
│  const KEYCLOAK_URL = 'http://localhost:8080';                   │
│  const REALM = 'myapp';                                          │
│  const CLIENT_ID = 'myapp-api';                                  │
│  const CLIENT_SECRET = process.env.CLIENT_SECRET;                │
│                                                                   │
│  // Introspect token                                             │
│  async function introspectToken(token) {                         │
│    try {                                                         │
│      const response = await axios.post(                          │
│        `${KEYCLOAK_URL}/realms/${REALM}/protocol/` +            │
│        `openid-connect/token/introspect`,                        │
│        qs.stringify({                                            │
│          token: token,                                           │
│          client_id: CLIENT_ID,                                   │
│          client_secret: CLIENT_SECRET                            │
│        }),                                                       │
│        {                                                         │
│          headers: {                                              │
│            'Content-Type': 'application/x-www-form-urlencoded'   │
│          }                                                       │
│        }                                                         │
│      );                                                          │
│                                                                   │
│      return response.data;                                       │
│    } catch (error) {                                             │
│      console.error('Introspection error:', error);               │
│      throw new Error('Token introspection failed');              │
│    }                                                             │
│  }                                                               │
│                                                                   │
│  // Middleware with introspection                                │
│  async function validateWithIntrospection(req, res, next) {      │
│    try {                                                         │
│      const authHeader = req.headers['authorization'];            │
│      if (!authHeader) {                                          │
│        return res.status(401).json({                             │
│          error: 'missing_authorization_header'                   │
│        });                                                       │
│      }                                                           │
│                                                                   │
│      const token = authHeader.split(' ')[1];                     │
│      if (!token) {                                               │
│        return res.status(401).json({                             │
│          error: 'invalid_authorization_format'                   │
│        });                                                       │
│      }                                                           │
│                                                                   │
│      // Introspect token                                         │
│      const introspection = await introspectToken(token);         │
│                                                                   │
│      // Check if token is active                                 │
│      if (!introspection.active) {                                │
│        return res.status(401).json({                             │
│          error: 'token_inactive'                                 │
│        });                                                       │
│      }                                                           │
│                                                                   │
│      // Attach user info to request                              │
│      req.user = {                                                │
│        sub: introspection.sub,                                   │
│        username: introspection.username,                         │
│        email: introspection.email,                               │
│        scope: introspection.scope,                               │
│        clientId: introspection.client_id                         │
│      };                                                          │
│                                                                   │
│      next();                                                     │
│    } catch (error) {                                             │
│      res.status(500).json({ error: 'validation_failed' });       │
│    }                                                             │
│  }                                                               │
│                                                                   │
│  module.exports = {                                              │
│    introspectToken,                                              │
│    validateWithIntrospection                                     │
│  };                                                              │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

VALIDATION COMPARISON:

┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Local Validation (JWT Signature Verification):                  │
│  ┌────────────────────────────────────────────────┐             │
│  │ Pros:                                          │             │
│  │ ✓ Fast (no network call)                      │             │
│  │ ✓ Low latency                                 │             │
│  │ ✓ Works offline                               │             │
│  │ ✓ Scales horizontally                         │             │
│  │ ✓ Reduced load on Keycloak                    │             │
│  │                                                │             │
│  │ Cons:                                          │             │
│  │ ✗ Can't detect revoked tokens                 │             │
│  │ ✗ Can't detect logged-out sessions            │             │
│  │ ✗ Valid until expiration                      │             │
│  │ ✗ Requires key caching/rotation handling      │             │
│  │                                                │             │
│  │ Use when:                                      │             │
│  │ • Performance is critical                      │             │
│  │ • Token lifetime is short (5-15 min)          │             │
│  │ • Revocation not critical                     │             │
│  │ • High-volume APIs                            │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  Remote Introspection:                                           │
│  ┌────────────────────────────────────────────────┐             │
│  │ Pros:                                          │             │
│  │ ✓ Detects revoked tokens                      │             │
│  │ ✓ Detects logged-out sessions                 │             │
│  │ ✓ Always current state                        │             │
│  │ ✓ No key management needed                    │             │
│  │ ✓ Centralized validation                      │             │
│  │                                                │             │
│  │ Cons:                                          │             │
│  │ ✗ Network overhead (slower)                   │             │
│  │ ✗ Depends on Keycloak availability            │             │
│  │ ✗ Additional load on Keycloak                 │             │
│  │ ✗ Increased latency                           │             │
│  │                                                │             │
│  │ Use when:                                      │             │
│  │ • Token revocation is critical                │             │
│  │ • Long-lived tokens                           │             │
│  │ • Security over performance                   │             │
│  │ • Admin operations                            │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

HYBRID APPROACH:

┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Combine both methods for optimal performance and security:      │
│                                                                   │
│  ┌────────────────────────────────────────────────┐             │
│  │ 1. Local validation (fast path)                │             │
│  │    ├─ Verify signature locally                 │             │
│  │    ├─ Check expiration                         │             │
│  │    └─ Cache result for N seconds               │             │
│  │                                                 │             │
│  │ 2. Periodic introspection (slow path)          │             │
│  │    ├─ Every 5-10 minutes                       │             │
│  │    ├─ Or on sensitive operations               │             │
│  │    └─ Check revocation status                  │             │
│  │                                                 │             │
│  │ 3. Revocation cache                            │             │
│  │    ├─ Cache revoked tokens (Redis)             │             │
│  │    ├─ Check cache before validation            │             │
│  │    └─ Fast rejection of revoked tokens         │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  // Hybrid validation                                            │
│  const redis = require('redis').createClient();                  │
│  const cache = new Map();                                        │
│                                                                   │
│  async function validateTokenHybrid(token) {                     │
│    const tokenHash = crypto                                      │
│      .createHash('sha256')                                       │
│      .update(token)                                              │
│      .digest('hex');                                             │
│                                                                   │
│    // Check revocation cache first                               │
│    const revoked = await redis.get(`revoked:${tokenHash}`);     │
│    if (revoked) {                                                │
│      throw new Error('Token revoked');                           │
│    }                                                             │
│                                                                   │
│    // Check validation cache                                     │
│    const cached = cache.get(tokenHash);                          │
│    if (cached && Date.now() < cached.expiresAt) {               │
│      return cached.user;                                         │
│    }                                                             │
│                                                                   │
│    // Perform local validation                                   │
│    const decoded = await validateToken(token);                   │
│                                                                   │
│    // Cache for 5 minutes                                        │
│    cache.set(tokenHash, {                                        │
│      user: decoded,                                              │
│      expiresAt: Date.now() + 300000                              │
│    });                                                           │
│                                                                   │
│    // Periodically verify with introspection                     │
│    // (every 10 minutes or on sensitive operations)              │
│    if (shouldIntrospect(tokenHash)) {                            │
│      introspectToken(token)                                      │
│        .then(result => {                                         │
│          if (!result.active) {                                   │
│            // Token revoked, add to cache                        │
│            redis.setex(                                          │
│              `revoked:${tokenHash}`,                             │
│              3600,  // 1 hour                                    │
│              '1'                                                 │
│            );                                                    │
│            cache.delete(tokenHash);                              │
│          }                                                       │
│        })                                                        │
│        .catch(err => console.error('Introspection failed:', err));
│    }                                                             │
│                                                                   │
│    return decoded;                                               │
│  }                                                               │
│                                                                   │
│  function shouldIntrospect(tokenHash) {                          │
│    const lastCheck = cache.get(`introspect:${tokenHash}`);      │
│    if (!lastCheck) {                                             │
│      cache.set(`introspect:${tokenHash}`, Date.now());          │
│      return true;                                                │
│    }                                                             │
│    // Introspect every 10 minutes                                │
│    if (Date.now() - lastCheck > 600000) {                        │
│      cache.set(`introspect:${tokenHash}`, Date.now());          │
│      return true;                                                │
│    }                                                             │
│    return false;                                                 │
│  }                                                               │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

TOKEN VALIDATION ERRORS:

┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Common validation errors and how to handle them:                │
│                                                                   │
│  ┌────────────────────────────────────────────────┐             │
│  │ 1. TOKEN EXPIRED                               │             │
│  │    Error: "TokenExpiredError"                  │             │
│  │    HTTP: 401 Unauthorized                      │             │
│  │    Response: { error: "token_expired" }        │             │
│  │    Action: Client should refresh token         │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  ┌────────────────────────────────────────────────┐             │
│  │ 2. INVALID SIGNATURE                           │             │
│  │    Error: "JsonWebTokenError"                  │             │
│  │    HTTP: 401 Unauthorized                      │             │
│  │    Response: { error: "invalid_token" }        │             │
│  │    Action: Token tampered, reject immediately  │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  ┌────────────────────────────────────────────────┐             │
│  │ 3. WRONG AUDIENCE                              │             │
│  │    Error: "Audience invalid"                   │             │
│  │    HTTP: 403 Forbidden                         │             │
│  │    Response: { error: "wrong_audience" }       │             │
│  │    Action: Token not for this API              │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  ┌────────────────────────────────────────────────┐             │
│  │ 4. WRONG ISSUER                                │             │
│  │    Error: "Issuer invalid"                     │             │
│  │    HTTP: 401 Unauthorized                      │             │
│  │    Response: { error: "untrusted_issuer" }     │             │
│  │    Action: Token from wrong Keycloak           │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  ┌────────────────────────────────────────────────┐             │
│  │ 5. TOKEN NOT YET VALID                         │             │
│  │    Error: "NotBeforeError"                     │             │
│  │    HTTP: 401 Unauthorized                      │             │
│  │    Response: { error: "token_not_active" }     │             │
│  │    Action: Clock skew or future-dated token    │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  ┌────────────────────────────────────────────────┐             │
│  │ 6. MISSING AUTHORIZATION HEADER                │             │
│  │    HTTP: 401 Unauthorized                      │             │
│  │    Response: {                                 │             │
│  │      error: "missing_authorization_header"     │             │
│  │    }                                           │             │
│  │    Action: Client must include header          │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  ┌────────────────────────────────────────────────┐             │
│  │ 7. TOKEN REVOKED (via introspection)           │             │
│  │    Introspection: { "active": false }          │             │
│  │    HTTP: 401 Unauthorized                      │             │
│  │    Response: { error: "token_revoked" }        │             │
│  │    Action: User must re-authenticate           │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

COMPLETE VALIDATION MIDDLEWARE:

┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  // complete-validation.js                                       │
│  const express = require('express');                             │
│  const { validateJWT } = require('./jwt-validator');            │
│  const { validateWithIntrospection } =                           │
│    require('./token-introspection');                             │
│                                                                   │
│  const app = express();                                          │
│                                                                   │
│  // Public routes (no authentication)                            │
│  app.get('/api/health', (req, res) => {                          │
│    res.json({ status: 'ok' });                                   │
│  });                                                             │
│                                                                   │
│  // Protected routes (JWT validation)                            │
│  app.get('/api/users',                                           │
│    validateJWT,  // Fast local validation                        │
│    async (req, res) => {                                         │
│      const users = await db.users.find();                        │
│      res.json(users);                                            │
│    }                                                             │
│  );                                                              │
│                                                                   │
│  // Sensitive routes (introspection)                             │
│  app.delete('/api/users/:id',                                    │
│    validateWithIntrospection,  // Check revocation               │
│    async (req, res) => {                                         │
│      await db.users.delete(req.params.id);                       │
│      res.status(204).send();                                     │
│    }                                                             │
│  );                                                              │
│                                                                   │
│  // Admin routes (introspection + role check)                    │
│  app.post('/api/admin/cleanup',                                  │
│    validateWithIntrospection,                                    │
│    requireRole('admin'),                                         │
│    async (req, res) => {                                         │
│      await performCleanup();                                     │
│      res.json({ message: 'Cleanup complete' });                  │
│    }                                                             │
│  );                                                              │
│                                                                   │
│  // Role-based authorization                                     │
│  function requireRole(role) {                                    │
│    return (req, res, next) => {                                  │
│      if (!req.user.roles.includes(role)) {                       │
│        return res.status(403).json({                             │
│          error: 'insufficient_permissions'                       │
│        });                                                       │
│      }                                                           │
│      next();                                                     │
│    };                                                            │
│  }                                                               │
│                                                                   │
│  app.listen(3000, () => {                                        │
│    console.log('API server running on port 3000');               │
│  });                                                             │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

BEST PRACTICES:

┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  ✓ Token Validation Strategy                                     │
│    - Use local validation for most requests (performance)        │
│    - Use introspection for sensitive operations (security)       │
│    - Cache JWKS with reasonable TTL (10 minutes)                 │
│    - Handle key rotation gracefully (keep old keys)              │
│                                                                   │
│  ✓ Error Handling                                                 │
│    - Return appropriate HTTP status codes                        │
│    - Provide clear error messages                                │
│    - Don't leak security details in errors                       │
│    - Log validation failures for monitoring                      │
│                                                                   │
│  ✓ Performance Optimization                                       │
│    - Cache validation results (short TTL)                        │
│    - Use connection pooling for introspection                    │
│    - Implement circuit breaker for Keycloak calls                │
│    - Monitor validation latency                                  │
│                                                                   │
│  ✓ Security Considerations                                        │
│    - Always validate signature                                   │
│    - Check all JWT claims (exp, iss, aud)                        │
│    - Use HTTPS for all communications                            │
│    - Implement token revocation for logout                       │
│    - Set short token lifetimes (5-15 minutes)                    │
│    - Use refresh tokens for long sessions                        │
│                                                                   │
│  ✓ Monitoring and Alerting                                       │
│    - Track validation success/failure rates                      │
│    - Monitor token expiration patterns                           │
│    - Alert on unusual validation failures                        │
│    - Track introspection latency                                 │
│    - Monitor JWKS fetch failures                                 │
│                                                                   │
│  ✓ Clock Skew Handling                                           │
│    - Use clockTolerance setting (30-60 seconds)                  │
│    - Sync server clocks with NTP                                 │
│    - Account for network latency                                 │
│    - Log clock skew warnings                                     │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘
```

HIGH AVAILABILITY AND CLUSTERING ARCHITECTURE:

```
┌────────────────────────────────────────────────────────────────┐
│          KEYCLOAK HIGH AVAILABILITY ARCHITECTURE                │
│          (Multi-Node Cluster with Failover)                     │
└────────────────────────────────────────────────────────────────┘

PRODUCTION ARCHITECTURE OVERVIEW:

┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│                      ┌─────────────────┐                         │
│                      │   LOAD BALANCER │                         │
│                      │   (HAProxy/     │                         │
│                      │    Nginx/ALB)   │                         │
│                      └────────┬────────┘                         │
│                               │                                   │
│                               │ Round Robin                       │
│                               │ Sticky Sessions                   │
│                               │                                   │
│             ┌─────────────────┼─────────────────┐                │
│             │                 │                 │                │
│     ┌───────▼──────┐  ┌──────▼──────┐  ┌──────▼──────┐         │
│     │  Keycloak 1  │  │ Keycloak 2  │  │ Keycloak 3  │         │
│     │              │  │             │  │             │         │
│     │  Node 1      │  │  Node 2     │  │  Node 3     │         │
│     │  (Active)    │  │  (Active)   │  │  (Active)   │         │
│     └───────┬──────┘  └──────┬──────┘  └──────┬──────┘         │
│             │                 │                 │                │
│             │   Infinispan    │   Infinispan    │                │
│             │   Cluster       │   Cluster       │                │
│             │   (Cache Sync)  │   (Cache Sync)  │                │
│             └─────────────────┼─────────────────┘                │
│                               │                                   │
│                     ┌─────────▼─────────┐                        │
│                     │   DATABASE CLUSTER │                        │
│                     │   (PostgreSQL HA)  │                        │
│                     │                    │                        │
│                     │  ┌──────┐ ┌──────┐│                        │
│                     │  │Primary││Standby││                       │
│                     │  │(R/W)  ││(R/O)  ││                       │
│                     │  └───┬───┘ └───┬──┘│                       │
│                     │      │Replication  │                        │
│                     │      └─────────────┘                        │
│                     └────────────────────┘                        │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

MULTI-NODE CLUSTER SETUP:

┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Components:                                                      │
│                                                                   │
│  1. LOAD BALANCER (HAProxy/Nginx/AWS ALB)                       │
│     ┌────────────────────────────────────────────┐              │
│     │ • Distributes traffic across nodes         │              │
│     │ • Health checks (HTTP /health endpoint)    │              │
│     │ • SSL termination                          │              │
│     │ • Sticky sessions (KEYCLOAK_SESSION cookie)│              │
│     │ • Failover to healthy nodes                │              │
│     └────────────────────────────────────────────┘              │
│                                                                   │
│  2. KEYCLOAK NODES (3+ nodes recommended)                        │
│     ┌────────────────────────────────────────────┐              │
│     │ Node 1: Active - Handles requests          │              │
│     │ Node 2: Active - Handles requests          │              │
│     │ Node 3: Active - Handles requests          │              │
│     │                                             │              │
│     │ Each node:                                  │              │
│     │ • Connects to shared database               │              │
│     │ • Participates in Infinispan cluster       │              │
│     │ • Syncs cache with other nodes             │              │
│     │ • Processes authentication requests         │              │
│     └────────────────────────────────────────────┘              │
│                                                                   │
│  3. INFINISPAN CACHE CLUSTER (Embedded)                          │
│     ┌────────────────────────────────────────────┐              │
│     │ • Distributed cache across all nodes       │              │
│     │ • User sessions replicated                 │              │
│     │ • Client sessions replicated               │              │
│     │ • Realm data cached                        │              │
│     │ • 2 owners per cache entry (redundancy)    │              │
│     │ • Automatic failover on node failure       │              │
│     └────────────────────────────────────────────┘              │
│                                                                   │
│  4. DATABASE CLUSTER (PostgreSQL/MySQL)                          │
│     ┌────────────────────────────────────────────┐              │
│     │ Primary (R/W):                              │              │
│     │ • All write operations                      │              │
│     │ • Read operations                           │              │
│     │                                             │              │
│     │ Standby (R/O):                              │              │
│     │ • Read operations (optional)                │              │
│     │ • Automatic promotion on primary failure    │              │
│     │ • Streaming replication                     │              │
│     └────────────────────────────────────────────┘              │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

CACHE REPLICATION FLOW:

┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  User Session Creation and Replication:                          │
│                                                                   │
│  ┌──────────┐         ┌─────────────┐         ┌─────────────┐  │
│  │  User    │         │ Keycloak 1  │         │ Keycloak 2  │  │
│  │ Browser  │         │  (Owner)    │         │  (Backup)   │  │
│  └────┬─────┘         └──────┬──────┘         └──────┬──────┘  │
│       │                      │                        │          │
│       │ 1. Login Request     │                        │          │
│       ├─────────────────────>│                        │          │
│       │                      │                        │          │
│       │                   2. Authenticate             │          │
│       │                      User                     │          │
│       │                      │                        │          │
│       │                   3. Create Session           │          │
│       │                      sess-abc-123             │          │
│       │                      Store in local cache     │          │
│       │                      │                        │          │
│       │                      │ 4. Replicate session   │          │
│       │                      │    to backup nodes     │          │
│       │                      │    (Infinispan)        │          │
│       │                      ├───────────────────────>│          │
│       │                      │                        │          │
│       │                      │ 5. ACK replication     │          │
│       │                      │<───────────────────────┤          │
│       │                      │                        │          │
│       │ 6. Return token      │                        │          │
│       │    + session cookie  │                        │          │
│       │<─────────────────────┤                        │          │
│       │                      │                        │          │
│       │ === NEXT REQUEST === │                        │          │
│       │                      │                        │          │
│       │ 7. Request routed    │                        │          │
│       │    to Node 2         │                        │          │
│       ├────────────────────────────────────────────────>         │
│       │                      │                        │          │
│       │                      │    8. Session found    │          │
│       │                      │       in local cache   │          │
│       │                      │       (replicated)     │          │
│       │                      │                        │          │
│       │ 9. Response          │                        │          │
│       │<────────────────────────────────────────────────         │
│       │                      │                        │          │
│                                                                   │
│  Cache Ownership:                                                │
│  ├─ Primary Owner: Node that created the entry                  │
│  ├─ Backup Owner: Node that has replica                         │
│  └─ On owner failure: Backup promoted to primary                │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

FAILOVER SCENARIO:

┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Node Failure and Automatic Failover:                            │
│                                                                   │
│  Normal Operation:                                               │
│  ┌────────────────────────────────────────────────┐             │
│  │                                                 │             │
│  │         Load Balancer                           │             │
│  │               │                                 │             │
│  │       ┌───────┼───────┐                        │             │
│  │       │       │       │                        │             │
│  │    Node 1  Node 2  Node 3                      │             │
│  │    (Active)(Active)(Active)                    │             │
│  │    ✓ OK    ✓ OK    ✓ OK                        │             │
│  │                                                 │             │
│  │    All nodes healthy, traffic distributed      │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  Node 2 Fails:                                                   │
│  ┌────────────────────────────────────────────────┐             │
│  │                                                 │             │
│  │         Load Balancer                           │             │
│  │         (Detects failure)                       │             │
│  │               │                                 │             │
│  │       ┌───────┼───────┐                        │             │
│  │       │       │       │                        │             │
│  │    Node 1  Node 2  Node 3                      │             │
│  │    (Active) (FAILED)(Active)                   │             │
│  │    ✓ OK    ✗ DOWN  ✓ OK                        │             │
│  │                                                 │             │
│  │    1. Health check fails for Node 2            │             │
│  │    2. Load balancer stops routing to Node 2    │             │
│  │    3. Active sessions on Node 2 available      │             │
│  │       on Node 1 and Node 3 (replicated)        │             │
│  │    4. Users continue without interruption      │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  User Experience During Failover:                                │
│  ┌──────────┐         ┌─────────────┐         ┌─────────────┐  │
│  │  User    │         │ Keycloak 1  │         │ Keycloak 3  │  │
│  │ Browser  │         │             │         │             │  │
│  └────┬─────┘         └──────┬──────┘         └──────┬──────┘  │
│       │                      │                        │          │
│       │ 1. Request to Node 2 (fails)                  │          │
│       ├──────────────────────X                        │          │
│       │                      │                        │          │
│       │ 2. Load balancer     │                        │          │
│       │    retries on Node 3 │                        │          │
│       ├────────────────────────────────────────────────>         │
│       │                      │                        │          │
│       │                      │    3. Session found    │          │
│       │                      │       (replicated from │          │
│       │                      │        Node 2)         │          │
│       │                      │                        │          │
│       │ 4. Success response  │                        │          │
│       │<────────────────────────────────────────────────         │
│       │                      │                        │          │
│       │ User experiences seamless continuation        │          │
│       │ (Transparent failover - no re-login needed)   │          │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

DOCKER COMPOSE CLUSTER SETUP:

┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  # docker-compose-cluster.yml                                    │
│                                                                   │
│  version: '3.8'                                                  │
│                                                                   │
│  services:                                                       │
│    # PostgreSQL Database                                         │
│    postgres:                                                     │
│      image: postgres:15                                          │
│      environment:                                                │
│        POSTGRES_DB: keycloak                                     │
│        POSTGRES_USER: keycloak                                   │
│        POSTGRES_PASSWORD: keycloak_password                      │
│      volumes:                                                    │
│        - postgres_data:/var/lib/postgresql/data                 │
│      networks:                                                   │
│        - keycloak-network                                        │
│      healthcheck:                                                │
│        test: ["CMD-SHELL", "pg_isready -U keycloak"]            │
│        interval: 10s                                             │
│                                                                   │
│    # Keycloak Node 1                                             │
│    keycloak-1:                                                   │
│      image: quay.io/keycloak/keycloak:23.0                       │
│      command: start --cache-stack=kubernetes                     │
│      environment:                                                │
│        KC_DB: postgres                                           │
│        KC_DB_URL: jdbc:postgresql://postgres:5432/keycloak      │
│        KC_DB_USERNAME: keycloak                                  │
│        KC_DB_PASSWORD: keycloak_password                         │
│        KC_HOSTNAME: localhost                                    │
│        KC_PROXY: edge                                            │
│        KC_HTTP_ENABLED: true                                     │
│        KEYCLOAK_ADMIN: admin                                     │
│        KEYCLOAK_ADMIN_PASSWORD: admin123                         │
│        # Clustering                                              │
│        JAVA_OPTS_APPEND: >-                                      │
│          -Djgroups.dns.query=keycloak-1,keycloak-2,keycloak-3   │
│          -Dcache.owners.count=2                                  │
│          -Dcache.owners.auth-sessions.count=2                    │
│      depends_on:                                                 │
│        - postgres                                                │
│      networks:                                                   │
│        - keycloak-network                                        │
│                                                                   │
│    # Keycloak Node 2                                             │
│    keycloak-2:                                                   │
│      image: quay.io/keycloak/keycloak:23.0                       │
│      command: start --cache-stack=kubernetes                     │
│      environment:                                                │
│        KC_DB: postgres                                           │
│        KC_DB_URL: jdbc:postgresql://postgres:5432/keycloak      │
│        KC_DB_USERNAME: keycloak                                  │
│        KC_DB_PASSWORD: keycloak_password                         │
│        KC_HOSTNAME: localhost                                    │
│        KC_PROXY: edge                                            │
│        KC_HTTP_ENABLED: true                                     │
│        JAVA_OPTS_APPEND: >-                                      │
│          -Djgroups.dns.query=keycloak-1,keycloak-2,keycloak-3   │
│          -Dcache.owners.count=2                                  │
│      depends_on:                                                 │
│        - postgres                                                │
│      networks:                                                   │
│        - keycloak-network                                        │
│                                                                   │
│    # Keycloak Node 3                                             │
│    keycloak-3:                                                   │
│      image: quay.io/keycloak/keycloak:23.0                       │
│      command: start --cache-stack=kubernetes                     │
│      environment:                                                │
│        KC_DB: postgres                                           │
│        KC_DB_URL: jdbc:postgresql://postgres:5432/keycloak      │
│        KC_DB_USERNAME: keycloak                                  │
│        KC_DB_PASSWORD: keycloak_password                         │
│        KC_HOSTNAME: localhost                                    │
│        KC_PROXY: edge                                            │
│        KC_HTTP_ENABLED: true                                     │
│        JAVA_OPTS_APPEND: >-                                      │
│          -Djgroups.dns.query=keycloak-1,keycloak-2,keycloak-3   │
│          -Dcache.owners.count=2                                  │
│      depends_on:                                                 │
│        - postgres                                                │
│      networks:                                                   │
│        - keycloak-network                                        │
│                                                                   │
│    # HAProxy Load Balancer                                       │
│    haproxy:                                                      │
│      image: haproxy:2.8                                          │
│      volumes:                                                    │
│        - ./haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro    │
│      ports:                                                      │
│        - "8080:8080"                                             │
│        - "8443:8443"                                             │
│        - "9000:9000"  # Stats page                               │
│      depends_on:                                                 │
│        - keycloak-1                                              │
│        - keycloak-2                                              │
│        - keycloak-3                                              │
│      networks:                                                   │
│        - keycloak-network                                        │
│                                                                   │
│  networks:                                                       │
│    keycloak-network:                                             │
│      driver: bridge                                              │
│                                                                   │
│  volumes:                                                        │
│    postgres_data:                                                │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

HAPROXY CONFIGURATION:

┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  # haproxy.cfg                                                   │
│                                                                   │
│  global                                                          │
│      log stdout format raw local0                                │
│      maxconn 4096                                                │
│                                                                   │
│  defaults                                                        │
│      log     global                                              │
│      mode    http                                                │
│      option  httplog                                             │
│      option  dontlognull                                         │
│      timeout connect 5000ms                                      │
│      timeout client  50000ms                                     │
│      timeout server  50000ms                                     │
│                                                                   │
│  # Statistics page                                               │
│  listen stats                                                    │
│      bind *:9000                                                 │
│      stats enable                                                │
│      stats uri /                                                 │
│      stats refresh 10s                                           │
│      stats admin if TRUE                                         │
│                                                                   │
│  # Frontend configuration                                        │
│  frontend keycloak_frontend                                      │
│      bind *:8080                                                 │
│      default_backend keycloak_backend                            │
│                                                                   │
│      # Capture cookie for sticky sessions                        │
│      capture cookie KEYCLOAK_SESSION len 128                     │
│                                                                   │
│      # Headers                                                   │
│      http-request set-header X-Forwarded-For %[src]              │
│      http-request set-header X-Forwarded-Proto https if { ssl_fc }
│                                                                   │
│  # Backend configuration                                         │
│  backend keycloak_backend                                        │
│      balance roundrobin                                          │
│                                                                   │
│      # Sticky sessions based on KEYCLOAK_SESSION cookie          │
│      cookie KEYCLOAK_SESSION prefix nocache                      │
│                                                                   │
│      # Health checks                                             │
│      option httpchk GET /health/ready                            │
│      http-check expect status 200                                │
│                                                                   │
│      # Keycloak servers                                          │
│      server keycloak-1 keycloak-1:8080 check cookie kc1 \        │
│             inter 5s fall 3 rise 2                               │
│      server keycloak-2 keycloak-2:8080 check cookie kc2 \        │
│             inter 5s fall 3 rise 2                               │
│      server keycloak-3 keycloak-3:8080 check cookie kc3 \        │
│             inter 5s fall 3 rise 2                               │
│                                                                   │
│  Configuration Explanation:                                      │
│  ├─ balance roundrobin: Distribute requests evenly               │
│  ├─ cookie KEYCLOAK_SESSION: Sticky sessions                     │
│  ├─ option httpchk: Health check endpoint                        │
│  ├─ inter 5s: Check every 5 seconds                              │
│  ├─ fall 3: Mark down after 3 failed checks                      │
│  └─ rise 2: Mark up after 2 successful checks                    │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

KUBERNETES DEPLOYMENT:

┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  # keycloak-deployment.yaml                                      │
│                                                                   │
│  apiVersion: v1                                                  │
│  kind: Service                                                   │
│  metadata:                                                       │
│    name: keycloak                                                │
│    labels:                                                       │
│      app: keycloak                                               │
│  spec:                                                           │
│    type: LoadBalancer                                            │
│    ports:                                                        │
│      - name: http                                                │
│        port: 8080                                                │
│        targetPort: 8080                                          │
│    selector:                                                     │
│      app: keycloak                                               │
│    sessionAffinity: ClientIP  # Sticky sessions                  │
│                                                                   │
│  ---                                                             │
│  apiVersion: apps/v1                                             │
│  kind: StatefulSet                                               │
│  metadata:                                                       │
│    name: keycloak                                                │
│  spec:                                                           │
│    serviceName: keycloak-headless                                │
│    replicas: 3                                                   │
│    selector:                                                     │
│      matchLabels:                                                │
│        app: keycloak                                             │
│    template:                                                     │
│      metadata:                                                   │
│        labels:                                                   │
│          app: keycloak                                           │
│      spec:                                                       │
│        containers:                                               │
│          - name: keycloak                                        │
│            image: quay.io/keycloak/keycloak:23.0                 │
│            args:                                                 │
│              - start                                             │
│              - --cache-stack=kubernetes                          │
│            env:                                                  │
│              - name: KC_DB                                       │
│                value: postgres                                   │
│              - name: KC_DB_URL                                   │
│                value: jdbc:postgresql://postgres:5432/keycloak  │
│              - name: KC_DB_USERNAME                              │
│                valueFrom:                                        │
│                  secretKeyRef:                                   │
│                    name: keycloak-db-secret                      │
│                    key: username                                 │
│              - name: KC_DB_PASSWORD                              │
│                valueFrom:                                        │
│                  secretKeyRef:                                   │
│                    name: keycloak-db-secret                      │
│                    key: password                                 │
│              - name: KC_HOSTNAME                                 │
│                value: keycloak.example.com                       │
│              - name: KC_PROXY                                    │
│                value: edge                                       │
│              - name: KEYCLOAK_ADMIN                              │
│                valueFrom:                                        │
│                  secretKeyRef:                                   │
│                    name: keycloak-admin-secret                   │
│                    key: username                                 │
│              - name: KEYCLOAK_ADMIN_PASSWORD                     │
│                valueFrom:                                        │
│                  secretKeyRef:                                   │
│                    name: keycloak-admin-secret                   │
│                    key: password                                 │
│              - name: JAVA_OPTS_APPEND                            │
│                value: >-                                         │
│                  -Djgroups.dns.query=keycloak-headless           │
│                  -Dcache.owners.count=2                          │
│            ports:                                                │
│              - name: http                                        │
│                containerPort: 8080                               │
│              - name: jgroups                                     │
│                containerPort: 7800                               │
│            readinessProbe:                                       │
│              httpGet:                                            │
│                path: /health/ready                               │
│                port: 8080                                        │
│              initialDelaySeconds: 60                             │
│              periodSeconds: 10                                   │
│            livenessProbe:                                        │
│              httpGet:                                            │
│                path: /health/live                                │
│                port: 8080                                        │
│              initialDelaySeconds: 90                             │
│              periodSeconds: 30                                   │
│            resources:                                            │
│              requests:                                           │
│                memory: "1Gi"                                     │
│                cpu: "500m"                                       │
│              limits:                                             │
│                memory: "2Gi"                                     │
│                cpu: "1000m"                                      │
│                                                                   │
│  ---                                                             │
│  # Headless service for cluster discovery                        │
│  apiVersion: v1                                                  │
│  kind: Service                                                   │
│  metadata:                                                       │
│    name: keycloak-headless                                       │
│  spec:                                                           │
│    clusterIP: None                                               │
│    ports:                                                        │
│      - name: jgroups                                             │
│        port: 7800                                                │
│        targetPort: 7800                                          │
│    selector:                                                     │
│      app: keycloak                                               │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

CACHE CONFIGURATION:

┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Infinispan Cache Types:                                         │
│                                                                   │
│  1. SESSIONS (User sessions)                                     │
│     ┌────────────────────────────────────────────┐              │
│     │ Distribution Mode: DISTRIBUTED              │              │
│     │ Owners: 2 (primary + 1 backup)             │              │
│     │ L1 Cache: Disabled                          │              │
│     │ Expiration: Based on session timeout        │              │
│     │                                             │              │
│     │ Entry: sess-abc-123                         │              │
│     │ ├─ Owner: Node 1 (primary)                  │              │
│     │ └─ Backup: Node 2                           │              │
│     └────────────────────────────────────────────┘              │
│                                                                   │
│  2. CLIENT_SESSIONS (Client-specific sessions)                   │
│     ┌────────────────────────────────────────────┐              │
│     │ Distribution Mode: DISTRIBUTED              │              │
│     │ Owners: 2                                   │              │
│     │ Linked to user session                      │              │
│     └────────────────────────────────────────────┘              │
│                                                                   │
│  3. OFFLINE_SESSIONS (Long-lived sessions)                       │
│     ┌────────────────────────────────────────────┐              │
│     │ Distribution Mode: DISTRIBUTED              │              │
│     │ Owners: 2                                   │              │
│     │ Persisted to database                       │              │
│     │ Expiration: 60 days (configurable)          │              │
│     └────────────────────────────────────────────┘              │
│                                                                   │
│  4. WORK (Background tasks)                                      │
│     ┌────────────────────────────────────────────┐              │
│     │ Distribution Mode: REPLICATED               │              │
│     │ All nodes have copy                         │              │
│     │ Ensures task execution                      │              │
│     └────────────────────────────────────────────┘              │
│                                                                   │
│  5. REALMS (Realm configuration)                                 │
│     ┌────────────────────────────────────────────┐              │
│     │ Distribution Mode: REPLICATED               │              │
│     │ Cached for performance                      │              │
│     │ Invalidated on changes                      │              │
│     └────────────────────────────────────────────┘              │
│                                                                   │
│  Cache Tuning Parameters:                                        │
│  ┌────────────────────────────────────────────────┐             │
│  │ -Dcache.owners.count=2                         │             │
│  │   Number of copies of each cache entry         │             │
│  │                                                 │             │
│  │ -Dcache.owners.auth-sessions.count=2           │             │
│  │   Owners for authentication sessions           │             │
│  │                                                 │             │
│  │ -Djgroups.bind_addr=0.0.0.0                    │             │
│  │   JGroups bind address                          │             │
│  │                                                 │             │
│  │ -Djgroups.dns.query=keycloak-headless          │             │
│  │   DNS query for cluster discovery               │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

MONITORING AND OBSERVABILITY:

┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Health Check Endpoints:                                         │
│  ┌────────────────────────────────────────────────┐             │
│  │ /health                                         │             │
│  │ ├─ Overall health status                        │             │
│  │ └─ Returns: 200 OK or 503 Service Unavailable  │             │
│  │                                                 │             │
│  │ /health/ready                                   │             │
│  │ ├─ Readiness check (can accept traffic)        │             │
│  │ └─ Checks: Database, cache, startup complete   │             │
│  │                                                 │             │
│  │ /health/live                                    │             │
│  │ ├─ Liveness check (process running)            │             │
│  │ └─ Checks: Application not deadlocked           │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  Metrics Endpoints:                                              │
│  ┌────────────────────────────────────────────────┐             │
│  │ /metrics (Prometheus format)                    │             │
│  │ ├─ HTTP request metrics                         │             │
│  │ ├─ JVM metrics (memory, GC, threads)           │             │
│  │ ├─ Database connection pool metrics             │             │
│  │ ├─ Cache hit/miss rates                         │             │
│  │ └─ Session counts                               │             │
│  │                                                 │             │
│  │ Enable with:                                    │             │
│  │ KC_METRICS_ENABLED=true                         │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  Cluster Monitoring:                                             │
│  ┌────────────────────────────────────────────────┐             │
│  │ Key Metrics:                                    │             │
│  │ ├─ Active nodes count                           │             │
│  │ ├─ Cache replication lag                        │             │
│  │ ├─ Session distribution across nodes            │             │
│  │ ├─ Database connection pool usage               │             │
│  │ ├─ Request latency per node                     │             │
│  │ └─ Failover events                              │             │
│  │                                                 │             │
│  │ Tools:                                          │             │
│  │ ├─ Prometheus (metrics collection)              │             │
│  │ ├─ Grafana (visualization)                      │             │
│  │ ├─ ELK Stack (log aggregation)                  │             │
│  │ └─ Alertmanager (alerts)                        │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

BEST PRACTICES FOR HIGH AVAILABILITY:

┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  ✓ Cluster Sizing                                                 │
│    - Minimum 3 nodes for production                              │
│    - Odd number of nodes for split-brain prevention              │
│    - Size based on: users, sessions, realms                      │
│    - Plan for N+1 or N+2 redundancy                              │
│                                                                   │
│  ✓ Database Configuration                                         │
│    - Use dedicated database cluster                              │
│    - Enable connection pooling (HikariCP)                        │
│    - Configure max connections per node                          │
│    - Use read replicas for scaling (optional)                    │
│    - Regular backups with point-in-time recovery                 │
│                                                                   │
│  ✓ Cache Configuration                                            │
│    - Set owners.count=2 (one primary, one backup)                │
│    - Monitor cache hit rates                                     │
│    - Tune cache expiration based on session timeout              │
│    - Avoid cache stampede with staggered expiration              │
│                                                                   │
│  ✓ Load Balancer Setup                                           │
│    - Enable sticky sessions (KEYCLOAK_SESSION cookie)            │
│    - Configure health checks (5s interval)                       │
│    - Set proper timeouts (idle: 5min, connect: 5s)               │
│    - Use SSL termination at load balancer                        │
│    - Enable access logs for troubleshooting                      │
│                                                                   │
│  ✓ Network Configuration                                          │
│    - Low latency between nodes (< 10ms)                          │
│    - Dedicated cluster network for JGroups                       │
│    - Firewall rules: 7800 (JGroups), 8080 (HTTP)                │
│    - Use DNS for service discovery in Kubernetes                 │
│                                                                   │
│  ✓ Resource Allocation                                            │
│    - Memory: 1-2 GB per node minimum                             │
│    - CPU: 2+ cores per node                                      │
│    - Storage: Fast SSD for database                              │
│    - Network: 1 Gbps+ for cluster communication                  │
│                                                                   │
│  ✓ Monitoring and Alerting                                        │
│    - Monitor all health endpoints                                │
│    - Alert on node failures                                      │
│    - Track cache replication lag                                 │
│    - Monitor database connection pool                            │
│    - Set up log aggregation                                      │
│    - Regular load testing                                        │
│                                                                   │
│  ✓ Deployment Strategy                                            │
│    - Rolling updates (one node at a time)                        │
│    - Blue-green deployment for major versions                    │
│    - Automated rollback on health check failures                 │
│    - Test failover scenarios regularly                           │
│    - Document disaster recovery procedures                       │
│                                                                   │
│  ✓ Security Considerations                                        │
│    - Encrypt cluster communication (JGroups)                     │
│    - Use TLS for database connections                            │
│    - Secure admin console access                                 │
│    - Regular security updates                                    │
│    - Network segmentation (DMZ for load balancer)                │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

TROUBLESHOOTING COMMON ISSUES:

┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Issue: Nodes not forming cluster                                │
│  ┌────────────────────────────────────────────────┐             │
│  │ Symptoms:                                       │             │
│  │ • Nodes show as standalone                      │             │
│  │ • Cache not replicated                          │             │
│  │                                                 │             │
│  │ Solutions:                                      │             │
│  │ 1. Check JGroups discovery configuration       │             │
│  │ 2. Verify network connectivity (port 7800)     │             │
│  │ 3. Check DNS resolution                         │             │
│  │ 4. Review firewall rules                        │             │
│  │ 5. Ensure same cluster name on all nodes        │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  Issue: Sessions lost after node failure                         │
│  ┌────────────────────────────────────────────────┐             │
│  │ Symptoms:                                       │             │
│  │ • Users logged out unexpectedly                 │             │
│  │ • Session not found errors                      │             │
│  │                                                 │             │
│  │ Solutions:                                      │             │
│  │ 1. Verify cache owners.count=2                  │             │
│  │ 2. Check cache replication logs                 │             │
│  │ 3. Ensure sticky sessions enabled               │             │
│  │ 4. Verify load balancer configuration           │             │
│  │ 5. Check database connectivity                  │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  Issue: Database connection pool exhausted                       │
│  ┌────────────────────────────────────────────────┐             │
│  │ Symptoms:                                       │             │
│  │ • Slow response times                           │             │
│  │ • Connection timeout errors                     │             │
│  │                                                 │             │
│  │ Solutions:                                      │             │
│  │ 1. Increase pool size per node                  │             │
│  │ 2. Reduce connection idle timeout               │             │
│  │ 3. Check for connection leaks                   │             │
│  │ 4. Scale database vertically/horizontally       │             │
│  │ 5. Review slow queries                          │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
│  Issue: Split-brain scenario                                     │
│  ┌────────────────────────────────────────────────┐             │
│  │ Symptoms:                                       │             │
│  │ • Multiple independent clusters                 │             │
│  │ • Data inconsistency                            │             │
│  │                                                 │             │
│  │ Solutions:                                      │             │
│  │ 1. Use odd number of nodes (3, 5, 7)           │             │
│  │ 2. Implement network partitioning detection    │             │
│  │ 3. Use external coordinator (ZooKeeper)        │             │
│  │ 4. Monitor cluster membership changes           │             │
│  │ 5. Automate recovery procedures                 │             │
│  └────────────────────────────────────────────────┘             │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘
```

**10. ADMIN API OPERATIONS FLOW**

```
┌────────────────────────────────────────────────────────────────┐
│                  KEYCLOAK ADMIN API                             │
│          Programmatic Management of Keycloak Resources          │
└────────────────────────────────────────────────────────────────┘

ADMIN API OVERVIEW:

The Keycloak Admin REST API allows programmatic management of:
├─ Users (create, update, delete, search)
├─ Roles (realm roles, client roles)
├─ Clients (applications, services)
├─ Groups (organize users)
├─ Realms (tenant management)
├─ Identity Providers (social login config)
└─ Authorization Policies (fine-grained permissions)

AUTHENTICATION:

Two methods to authenticate with Admin API:

1. ADMIN USER CREDENTIALS
   Use admin username/password to get access token
   
2. SERVICE ACCOUNT (Recommended for automation)
   Use client credentials grant
   More secure, no user credentials needed

ADMIN API AUTHENTICATION FLOW:

┌──────────────┐              ┌──────────────┐              ┌──────────────┐
│  Admin Tool  │              │   Keycloak   │              │   Protected  │
│  or Script   │              │  Token API   │              │  Admin API   │
└──────┬───────┘              └──────┬───────┘              └──────┬───────┘
       │                             │                             │
       │ 1. Request admin token      │                             │
       │    POST /token              │                             │
       │    grant_type=password      │                             │
       │    client_id=admin-cli      │                             │
       │    username=admin           │                             │
       │    password=admin123        │                             │
       ├────────────────────────────>│                             │
       │                             │                             │
       │                             │ 2. Validate credentials     │
       │                             │    Check admin role         │
       │                             │                             │
       │ 3. Return access token      │                             │
       │    {                        │                             │
       │      "access_token": "...", │                             │
       │      "expires_in": 60,      │                             │
       │      "token_type": "Bearer" │                             │
       │    }                        │                             │
       │<────────────────────────────┤                             │
       │                             │                             │
       │ 4. Call Admin API           │                             │
       │    GET /admin/realms/myapp/users                          │
       │    Authorization: Bearer eyJ...                           │
       ├───────────────────────────────────────────────────────────>│
       │                             │                             │
       │                             │   5. Validate access token  │
       │                             │      Check admin permissions│
       │                             │                             │
       │ 6. Return users list        │                             │
       │<───────────────────────────────────────────────────────────┤
       │                             │                             │

SERVICE ACCOUNT AUTHENTICATION (Preferred):

┌──────────────┐              ┌──────────────┐              ┌──────────────┐
│  Automation  │              │   Keycloak   │              │  Admin API   │
│   Service    │              │  Token API   │              │              │
└──────┬───────┘              └──────┬───────┘              └──────┬───────┘
       │                             │                             │
       │ 1. Request token via        │                             │
       │    client credentials       │                             │
       │    POST /token              │                             │
       │    grant_type=              │                             │
       │      client_credentials     │                             │
       │    client_id=admin-service  │                             │
       │    client_secret=xyz123     │                             │
       ├────────────────────────────>│                             │
       │                             │                             │
       │                             │ 2. Validate client          │
       │                             │    Check service account    │
       │                             │    Check realm-management   │
       │                             │    roles                    │
       │                             │                             │
       │ 3. Return access token      │                             │
       │    (service account token)  │                             │
       │<────────────────────────────┤                             │
       │                             │                             │
       │ 4. Use token for admin ops  │                             │
       ├───────────────────────────────────────────────────────────>│
       │                             │                             │
```

REALM CONFIGURATION:

Creating and configuring a realm via Admin REST API

```javascript
// keycloak-setup.js
const axios = require('axios');

const KEYCLOAK_URL = 'http://localhost:8080';
const ADMIN_USERNAME = 'admin';
const ADMIN_PASSWORD = 'admin123';

// Get admin access token
async function getAdminToken() {
    const response = await axios.post(
        `${KEYCLOAK_URL}/realms/master/protocol/openid-connect/token`,
        new URLSearchParams({
            grant_type: 'password',
            client_id: 'admin-cli',
            username: ADMIN_USERNAME,
            password: ADMIN_PASSWORD
        }),
        {
            headers: { 'Content-Type': 'application/x-www-form-urlencoded' }
        }
    );
    
    return response.data.access_token;
}

// Create realm
async function createRealm(token, realmName) {
    const realmConfig = {
        realm: realmName,
        enabled: true,
        displayName: 'My Application Realm',
        displayNameHtml: '<b>My Application</b>',
        
        // Login settings
        registrationAllowed: true,
        registrationEmailAsUsername: true,
        loginWithEmailAllowed: true,
        duplicateEmailsAllowed: false,
        verifyEmail: true,
        resetPasswordAllowed: true,
        rememberMe: true,
        
        // Session settings
        ssoSessionIdleTimeout: 1800,      // 30 minutes
        ssoSessionMaxLifespan: 36000,     // 10 hours
        accessTokenLifespan: 300,          // 5 minutes
        accessTokenLifespanForImplicitFlow: 900,  // 15 minutes
        
        // Security settings
        bruteForceProtected: true,
        permanentLockout: false,
        maxFailureWaitSeconds: 900,
        minimumQuickLoginWaitSeconds: 60,
        waitIncrementSeconds: 60,
        quickLoginCheckMilliSeconds: 1000,
        maxDeltaTimeSeconds: 43200,
        failureFactor: 5,
        
        // Password policy
        passwordPolicy: 'length(12) and digits(1) and lowerCase(1) and upperCase(1) and specialChars(1) and notUsername',
        
        // OTP policy
        otpPolicyType: 'totp',
        otpPolicyAlgorithm: 'HmacSHA1',
        otpPolicyDigits: 6,
        otpPolicyPeriod: 30,
        
        // Themes
        loginTheme: 'keycloak',
        accountTheme: 'keycloak',
        adminTheme: 'keycloak',
        emailTheme: 'keycloak',
        
        // Email settings
        smtpServer: {
            host: process.env.SMTP_HOST,
            port: process.env.SMTP_PORT,
            from: 'noreply@example.com',
            fromDisplayName: 'My Application',
            replyTo: 'support@example.com',
            auth: true,
            user: process.env.SMTP_USER,
            password: process.env.SMTP_PASSWORD,
            starttls: true
        }
    };
    
    try {
        await axios.post(
            `${KEYCLOAK_URL}/admin/realms`,
            realmConfig,
            {
                headers: {
                    'Authorization': `Bearer ${token}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        console.log(`✓ Realm '${realmName}' created`);
    } catch (error) {
        if (error.response?.status === 409) {
            console.log(`✓ Realm '${realmName}' already exists`);
        } else {
            throw error;
        }
    }
}

// Create client (application)
async function createClient(token, realmName) {
    const clientConfig = {
        clientId: 'myapp-frontend',
        name: 'My Application Frontend',
        description: 'Frontend web application',
        enabled: true,
        
        // Protocol
        protocol: 'openid-connect',
        publicClient: false,
        bearerOnly: false,
        standardFlowEnabled: true,      // Authorization Code Flow
        implicitFlowEnabled: false,
        directAccessGrantsEnabled: true, // Direct Access Grants (password grant)
        serviceAccountsEnabled: true,   // Client Credentials Flow
        
        // URLs
        rootUrl: 'http://localhost:3000',
        baseUrl: 'http://localhost:3000',
        redirectUris: [
            'http://localhost:3000/*',
            'http://localhost:3000/callback'
        ],
        webOrigins: [
            'http://localhost:3000'
        ],
        adminUrl: 'http://localhost:3000',
        
        // Access settings
        surrogateAuthRequired: false,
        alwaysDisplayInConsole: false,
        frontchannelLogout: true,
        
        // Authentication
        clientAuthenticatorType: 'client-secret',
        secret: 'my-client-secret-change-in-production',
        
        // Attributes
        attributes: {
            'pkce.code.challenge.method': 'S256',
            'post.logout.redirect.uris': 'http://localhost:3000/*',
            'backchannel.logout.session.required': 'true',
            'backchannel.logout.revoke.offline.tokens': 'true'
        },
        
        // Default roles
        defaultRoles: ['user'],
        
        // Consent required
        consentRequired: false,
        
        // Full scope allowed
        fullScopeAllowed: true
    };
    
    try {
        const response = await axios.post(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/clients`,
            clientConfig,
            {
                headers: {
                    'Authorization': `Bearer ${token}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        console.log('✓ Client created');
        return response.data;
    } catch (error) {
        if (error.response?.status === 409) {
            console.log('✓ Client already exists');
        } else {
            throw error;
        }
    }
}

// Create roles
async function createRoles(token, realmName) {
    const roles = [
        {
            name: 'admin',
            description: 'Administrator role with full access',
            composite: false,
            clientRole: false
        },
        {
            name: 'editor',
            description: 'Editor role with write access',
            composite: false,
            clientRole: false
        },
        {
            name: 'viewer',
            description: 'Viewer role with read-only access',
            composite: false,
            clientRole: false
        },
        {
            name: 'user',
            description: 'Basic user role',
            composite: false,
            clientRole: false
        }
    ];
    
    for (const role of roles) {
        try {
            await axios.post(
                `${KEYCLOAK_URL}/admin/realms/${realmName}/roles`,
                role,
                {
                    headers: {
                        'Authorization': `Bearer ${token}`,
                        'Content-Type': 'application/json'
                    }
                }
            );
            console.log(`✓ Role '${role.name}' created`);
        } catch (error) {
            if (error.response?.status === 409) {
                console.log(`✓ Role '${role.name}' already exists`);
            } else {
                throw error;
            }
        }
    }
}

// Create groups
async function createGroups(token, realmName) {
    const groups = [
        {
            name: 'Engineering',
            path: '/Engineering',
            attributes: {
                department: ['engineering']
            }
        },
        {
            name: 'Marketing',
            path: '/Marketing',
            attributes: {
                department: ['marketing']
            }
        }
    ];
    
    for (const group of groups) {
        try {
            await axios.post(
                `${KEYCLOAK_URL}/admin/realms/${realmName}/groups`,
                group,
                {
                    headers: {
                        'Authorization': `Bearer ${token}`,
                        'Content-Type': 'application/json'
                    }
                }
            );
            console.log(`✓ Group '${group.name}' created`);
        } catch (error) {
            if (error.response?.status === 409) {
                console.log(`✓ Group '${group.name}' already exists`);
            } else {
                throw error;
            }
        }
    }
}

// Create test user
async function createUser(token, realmName) {
    const user = {
        username: 'testuser',
        email: 'testuser@example.com',
        firstName: 'Test',
        lastName: 'User',
        enabled: true,
        emailVerified: true,
        credentials: [{
            type: 'password',
            value: 'Test123!@#',
            temporary: false
        }],
        attributes: {
            department: ['engineering'],
            phoneNumber: ['+1234567890']
        },
        realmRoles: ['user', 'editor']
    };
    
    try {
        await axios.post(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/users`,
            user,
            {
                headers: {
                    'Authorization': `Bearer ${token}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        console.log('✓ Test user created');
    } catch (error) {
        if (error.response?.status === 409) {
            console.log('✓ Test user already exists');
        } else {
            throw error;
        }
    }
}

// Setup everything
async function setupKeycloak() {
    try {
        console.log('Setting up Keycloak...\n');
        
        const token = await getAdminToken();
        console.log('✓ Admin token obtained\n');
        
        const realmName = 'myapp';
        
        await createRealm(token, realmName);
        await createClient(token, realmName);
        await createRoles(token, realmName);
        await createGroups(token, realmName);
        await createUser(token, realmName);
        
        console.log('\n✓ Keycloak setup completed!');
        console.log('\nAccess details:');
        console.log(`Admin Console: ${KEYCLOAK_URL}/admin`);
        console.log(`Realm: ${realmName}`);
        console.log(`Account Console: ${KEYCLOAK_URL}/realms/${realmName}/account`);
        console.log(`\nTest User:`);
        console.log(`  Username: testuser`);
        console.log(`  Password: Test123!@#`);
    } catch (error) {
        console.error('Error setting up Keycloak:', error.response?.data || error.message);
        process.exit(1);
    }
}

setupKeycloak();
```

USER MANAGEMENT OPERATIONS:

Complete CRUD operations for users via Admin API

```javascript
// admin-api-users.js
const axios = require('axios');

class KeycloakAdminAPI {
    constructor(baseUrl, realm) {
        this.baseUrl = baseUrl;
        this.realm = realm;
        this.token = null;
    }
    
    // Get admin token
    async authenticate(username, password) {
        const response = await axios.post(
            `${this.baseUrl}/realms/master/protocol/openid-connect/token`,
            new URLSearchParams({
                grant_type: 'password',
                client_id: 'admin-cli',
                username,
                password
            }),
            {
                headers: { 'Content-Type': 'application/x-www-form-urlencoded' }
            }
        );
        
        this.token = response.data.access_token;
        return this.token;
    }
    
    // Headers helper
    getHeaders() {
        return {
            'Authorization': `Bearer ${this.token}`,
            'Content-Type': 'application/json'
        };
    }
    
    // CREATE USER
    async createUser(userData) {
        const user = {
            username: userData.username,
            email: userData.email,
            firstName: userData.firstName,
            lastName: userData.lastName,
            enabled: userData.enabled !== false,
            emailVerified: userData.emailVerified || false,
            credentials: userData.password ? [{
                type: 'password',
                value: userData.password,
                temporary: userData.temporaryPassword || false
            }] : [],
            attributes: userData.attributes || {},
            requiredActions: userData.requiredActions || []
        };
        
        try {
            const response = await axios.post(
                `${this.baseUrl}/admin/realms/${this.realm}/users`,
                user,
                { headers: this.getHeaders() }
            );
            
            // Extract user ID from Location header
            const location = response.headers.location;
            const userId = location.substring(location.lastIndexOf('/') + 1);
            
            console.log(`✓ User created with ID: ${userId}`);
            return userId;
        } catch (error) {
            console.error('Error creating user:', error.response?.data || error.message);
            throw error;
        }
    }
    
    // READ USER BY ID
    async getUserById(userId) {
        try {
            const response = await axios.get(
                `${this.baseUrl}/admin/realms/${this.realm}/users/${userId}`,
                { headers: this.getHeaders() }
            );
            return response.data;
        } catch (error) {
            console.error('Error fetching user:', error.response?.data || error.message);
            throw error;
        }
    }
    
    // SEARCH USERS
    async searchUsers(criteria) {
        const params = new URLSearchParams();
        
        if (criteria.username) params.append('username', criteria.username);
        if (criteria.email) params.append('email', criteria.email);
        if (criteria.firstName) params.append('firstName', criteria.firstName);
        if (criteria.lastName) params.append('lastName', criteria.lastName);
        if (criteria.search) params.append('search', criteria.search);
        if (criteria.max) params.append('max', criteria.max);
        if (criteria.first) params.append('first', criteria.first);
        if (criteria.enabled !== undefined) params.append('enabled', criteria.enabled);
        
        try {
            const response = await axios.get(
                `${this.baseUrl}/admin/realms/${this.realm}/users?${params}`,
                { headers: this.getHeaders() }
            );
            return response.data;
        } catch (error) {
            console.error('Error searching users:', error.response?.data || error.message);
            throw error;
        }
    }
    
    // UPDATE USER
    async updateUser(userId, updates) {
        try {
            // Get current user data
            const currentUser = await this.getUserById(userId);
            
            // Merge updates
            const updatedUser = {
                ...currentUser,
                ...updates
            };
            
            await axios.put(
                `${this.baseUrl}/admin/realms/${this.realm}/users/${userId}`,
                updatedUser,
                { headers: this.getHeaders() }
            );
            
            console.log(`✓ User ${userId} updated`);
            return true;
        } catch (error) {
            console.error('Error updating user:', error.response?.data || error.message);
            throw error;
        }
    }
    
    // DELETE USER
    async deleteUser(userId) {
        try {
            await axios.delete(
                `${this.baseUrl}/admin/realms/${this.realm}/users/${userId}`,
                { headers: this.getHeaders() }
            );
            console.log(`✓ User ${userId} deleted`);
            return true;
        } catch (error) {
            console.error('Error deleting user:', error.response?.data || error.message);
            throw error;
        }
    }
    
    // RESET PASSWORD
    async resetPassword(userId, newPassword, temporary = false) {
        try {
            await axios.put(
                `${this.baseUrl}/admin/realms/${this.realm}/users/${userId}/reset-password`,
                {
                    type: 'password',
                    value: newPassword,
                    temporary: temporary
                },
                { headers: this.getHeaders() }
            );
            console.log(`✓ Password reset for user ${userId}`);
            return true;
        } catch (error) {
            console.error('Error resetting password:', error.response?.data || error.message);
            throw error;
        }
    }
    
    // ASSIGN ROLE TO USER
    async assignRealmRole(userId, roleName) {
        try {
            // Get role by name
            const roleResponse = await axios.get(
                `${this.baseUrl}/admin/realms/${this.realm}/roles/${roleName}`,
                { headers: this.getHeaders() }
            );
            const role = roleResponse.data;
            
            // Assign role to user
            await axios.post(
                `${this.baseUrl}/admin/realms/${this.realm}/users/${userId}/role-mappings/realm`,
                [role],
                { headers: this.getHeaders() }
            );
            
            console.log(`✓ Role '${roleName}' assigned to user ${userId}`);
            return true;
        } catch (error) {
            console.error('Error assigning role:', error.response?.data || error.message);
            throw error;
        }
    }
    
    // GET USER ROLES
    async getUserRoles(userId) {
        try {
            const response = await axios.get(
                `${this.baseUrl}/admin/realms/${this.realm}/users/${userId}/role-mappings`,
                { headers: this.getHeaders() }
            );
            return response.data;
        } catch (error) {
            console.error('Error fetching user roles:', error.response?.data || error.message);
            throw error;
        }
    }
    
    // ADD USER TO GROUP
    async addUserToGroup(userId, groupId) {
        try {
            await axios.put(
                `${this.baseUrl}/admin/realms/${this.realm}/users/${userId}/groups/${groupId}`,
                {},
                { headers: this.getHeaders() }
            );
            console.log(`✓ User ${userId} added to group ${groupId}`);
            return true;
        } catch (error) {
            console.error('Error adding user to group:', error.response?.data || error.message);
            throw error;
        }
    }
    
    // GET USER GROUPS
    async getUserGroups(userId) {
        try {
            const response = await axios.get(
                `${this.baseUrl}/admin/realms/${this.realm}/users/${userId}/groups`,
                { headers: this.getHeaders() }
            );
            return response.data;
        } catch (error) {
            console.error('Error fetching user groups:', error.response?.data || error.message);
            throw error;
        }
    }
    
    // SEND EMAIL VERIFICATION
    async sendVerificationEmail(userId) {
        try {
            await axios.put(
                `${this.baseUrl}/admin/realms/${this.realm}/users/${userId}/send-verify-email`,
                {},
                { headers: this.getHeaders() }
            );
            console.log(`✓ Verification email sent to user ${userId}`);
            return true;
        } catch (error) {
            console.error('Error sending verification email:', error.response?.data || error.message);
            throw error;
        }
    }
    
    // SEND PASSWORD RESET EMAIL
    async sendPasswordResetEmail(userId) {
        try {
            await axios.put(
                `${this.baseUrl}/admin/realms/${this.realm}/users/${userId}/execute-actions-email`,
                ['UPDATE_PASSWORD'],
                { headers: this.getHeaders() }
            );
            console.log(`✓ Password reset email sent to user ${userId}`);
            return true;
        } catch (error) {
            console.error('Error sending password reset email:', error.response?.data || error.message);
            throw error;
        }
    }
    
    // GET USER COUNT
    async getUserCount() {
        try {
            const response = await axios.get(
                `${this.baseUrl}/admin/realms/${this.realm}/users/count`,
                { headers: this.getHeaders() }
            );
            return response.data;
        } catch (error) {
            console.error('Error getting user count:', error.response?.data || error.message);
            throw error;
        }
    }
}

// Usage Example
async function manageUsers() {
    const admin = new KeycloakAdminAPI('http://localhost:8080', 'myapp');
    
    // Authenticate
    await admin.authenticate('admin', 'admin123');
    
    // Create user
    const userId = await admin.createUser({
        username: 'john.doe',
        email: 'john.doe@example.com',
        firstName: 'John',
        lastName: 'Doe',
        password: 'SecurePass123!',
        temporaryPassword: false,
        enabled: true,
        emailVerified: true,
        attributes: {
            department: 'Engineering',
            employeeId: 'EMP12345'
        }
    });
    
    // Search users
    const users = await admin.searchUsers({
        search: 'john',
        max: 10
    });
    console.log('Found users:', users.length);
    
    // Update user
    await admin.updateUser(userId, {
        firstName: 'Jonathan',
        attributes: {
            department: 'Engineering',
            employeeId: 'EMP12345',
            title: 'Senior Developer'
        }
    });
    
    // Assign role
    await admin.assignRealmRole(userId, 'editor');
    
    // Get user roles
    const roles = await admin.getUserRoles(userId);
    console.log('User roles:', roles);
    
    // Send verification email
    await admin.sendVerificationEmail(userId);
    
    // Get user count
    const count = await admin.getUserCount();
    console.log('Total users:', count);
}

manageUsers().catch(console.error);
```

NODE.JS APPLICATION INTEGRATION:

Complete integration with Express application

```javascript
// app.js
const express = require('express');
const session = require('express-session');
const Keycloak = require('keycloak-connect');
const memoryStore = new session.MemoryStore();

const app = express();

// Session configuration
app.use(session({
    secret: 'my-secret-key-change-in-production',
    resave: false,
    saveUninitialized: true,
    store: memoryStore
}));

// Keycloak configuration
const keycloakConfig = {
    realm: 'myapp',
    'auth-server-url': 'http://localhost:8080',
    'ssl-required': 'external',
    resource: 'myapp-frontend',
    credentials: {
        secret: 'my-client-secret-change-in-production'
    },
    'confidential-port': 0,
    'bearer-only': false,
    'public-client': false
};

const keycloak = new Keycloak({ store: memoryStore }, keycloakConfig);

app.use(keycloak.middleware());

// Public route
app.get('/', (req, res) => {
    res.send(`
        <h1>Welcome to My App</h1>
        <a href="/login">Login</a>
    `);
});

// Protected route (requires authentication)
app.get('/protected', keycloak.protect(), (req, res) => {
    res.json({
        message: 'You are authenticated!',
        user: req.kauth.grant.access_token.content
    });
});

// Role-based protection
app.get('/admin', keycloak.protect('admin'), (req, res) => {
    res.json({
        message: 'Admin area',
        user: req.kauth.grant.access_token.content
    });
});

// Multiple roles (OR)
app.get('/editor', keycloak.protect(['editor', 'admin']), (req, res) => {
    res.json({
        message: 'Editor area',
        user: req.kauth.grant.access_token.content
    });
});

// Get user info
app.get('/user', keycloak.protect(), (req, res) => {
    const token = req.kauth.grant.access_token;
    
    res.json({
        username: token.content.preferred_username,
        email: token.content.email,
        name: token.content.name,
        roles: token.content.realm_access?.roles || [],
        groups: token.content.groups || []
    });
});

// Logout
app.get('/logout', (req, res) => {
    req.logout();
    res.redirect('/');
});

app.listen(3000, () => {
    console.log('App running on http://localhost:3000');
});
```

REST API WITH KEYCLOAK (Bearer Token):

Protecting REST APIs with token-based authentication

```javascript
// api.js
const express = require('express');
const axios = require('axios');
const jwt = require('jsonwebtoken');
const jwksClient = require('jwks-rsa');

const app = express();
app.use(express.json());

const KEYCLOAK_URL = 'http://localhost:8080';
const REALM = 'myapp';

// JWKS client for token verification
const jwksClientInstance = jwksClient({
    jwksUri: `${KEYCLOAK_URL}/realms/${REALM}/protocol/openid-connect/certs`,
    cache: true,
    cacheMaxAge: 86400000, // 24 hours
    rateLimit: true,
    jwksRequestsPerMinute: 10
});

// Get signing key
function getKey(header, callback) {
    jwksClientInstance.getSigningKey(header.kid, (err, key) => {
        if (err) {
            callback(err);
        } else {
            const signingKey = key.publicKey || key.rsaPublicKey;
            callback(null, signingKey);
        }
    });
}

// Middleware to verify Keycloak token
async function verifyKeycloakToken(req, res, next) {
    try {
        const authHeader = req.headers.authorization;
        
        if (!authHeader || !authHeader.startsWith('Bearer ')) {
            return res.status(401).json({ error: 'No token provided' });
        }
        
        const token = authHeader.substring(7);
        
        // Verify token
        jwt.verify(token, getKey, {
            issuer: `${KEYCLOAK_URL}/realms/${REALM}`,
            algorithms: ['RS256']
        }, (err, decoded) => {
            if (err) {
                return res.status(401).json({ error: 'Invalid token', details: err.message });
            }
            
            req.user = decoded;
            next();
        });
    } catch (error) {
        res.status(401).json({ error: 'Authentication failed' });
    }
}

// Middleware to check roles
function requireRole(...roles) {
    return (req, res, next) => {
        const userRoles = req.user.realm_access?.roles || [];
        
        const hasRole = roles.some(role => userRoles.includes(role));
        
        if (!hasRole) {
            return res.status(403).json({
                error: 'Forbidden',
                message: `Required role: ${roles.join(' or ')}`
            });
        }
        
        next();
    };
}

// Public endpoint
app.post('/api/auth/login', async (req, res) => {
    try {
        const { username, password } = req.body;
        
        // Get token from Keycloak
        const response = await axios.post(
            `${KEYCLOAK_URL}/realms/${REALM}/protocol/openid-connect/token`,
            new URLSearchParams({
                grant_type: 'password',
                client_id: 'myapp-frontend',
                client_secret: 'my-client-secret-change-in-production',
                username,
                password
            }),
            {
                headers: { 'Content-Type': 'application/x-www-form-urlencoded' }
            }
        );
        
        res.json({
            access_token: response.data.access_token,
            refresh_token: response.data.refresh_token,
            expires_in: response.data.expires_in,
            token_type: response.data.token_type
        });
    } catch (error) {
        res.status(401).json({
            error: 'Login failed',
            message: error.response?.data?.error_description || 'Invalid credentials'
        });
    }
});

// Refresh token
app.post('/api/auth/refresh', async (req, res) => {
    try {
        const { refresh_token } = req.body;
        
        const response = await axios.post(
            `${KEYCLOAK_URL}/realms/${REALM}/protocol/openid-connect/token`,
            new URLSearchParams({
                grant_type: 'refresh_token',
                client_id: 'myapp-frontend',
                client_secret: 'my-client-secret-change-in-production',
                refresh_token
            }),
            {
                headers: { 'Content-Type': 'application/x-www-form-urlencoded' }
            }
        );
        
        res.json({
            access_token: response.data.access_token,
            refresh_token: response.data.refresh_token,
            expires_in: response.data.expires_in
        });
    } catch (error) {
        res.status(401).json({ error: 'Token refresh failed' });
    }
});

// Protected endpoint
app.get('/api/profile', verifyKeycloakToken, (req, res) => {
    res.json({
        username: req.user.preferred_username,
        email: req.user.email,
        name: req.user.name,
        roles: req.user.realm_access?.roles || [],
        groups: req.user.groups || []
    });
});

// Role-protected endpoint
app.get('/api/admin/users', 
    verifyKeycloakToken,
    requireRole('admin'),
    async (req, res) => {
        res.json({
            message: 'Admin users list',
            users: [] // Fetch from database
        });
    }
);

// Resource-based authorization
app.put('/api/posts/:id',
    verifyKeycloakToken,
    async (req, res) => {
        const postId = req.params.id;
        const post = await db.posts.findById(postId);
        
        if (!post) {
            return res.status(404).json({ error: 'Post not found' });
        }
        
        // Check if user owns the post or is admin
        const userRoles = req.user.realm_access?.roles || [];
        const isOwner = post.authorId === req.user.sub;
        const isAdmin = userRoles.includes('admin');
        
        if (!isOwner && !isAdmin) {
            return res.status(403).json({ error: 'Can only edit own posts' });
        }
        
        const updatedPost = await db.posts.update(postId, req.body);
        res.json(updatedPost);
    }
);

// Introspect token (check if valid)
app.post('/api/auth/introspect', verifyKeycloakToken, (req, res) => {
    res.json({
        active: true,
        user: req.user
    });
});

// Logout
app.post('/api/auth/logout', verifyKeycloakToken, async (req, res) => {
    try {
        const refreshToken = req.body.refresh_token;
        
        await axios.post(
            `${KEYCLOAK_URL}/realms/${REALM}/protocol/openid-connect/logout`,
            new URLSearchParams({
                client_id: 'myapp-frontend',
                client_secret: 'my-client-secret-change-in-production',
                refresh_token: refreshToken
            }),
            {
                headers: { 'Content-Type': 'application/x-www-form-urlencoded' }
            }
        );
        
        res.json({ message: 'Logged out successfully' });
    } catch (error) {
        res.status(500).json({ error: 'Logout failed' });
    }
});

app.listen(4000, () => {
    console.log('API running on http://localhost:4000');
});
```

TERRAFORM INFRASTRUCTURE FOR KEYCLOAK:

Production-ready Keycloak deployment on AWS

```hcl
# terraform/keycloak.tf

# Variables
variable "environment" {
  description = "Environment name"
  type        = string
  default     = "production"
}

variable "keycloak_admin_password" {
  description = "Keycloak admin password"
  type        = string
  sensitive   = true
}

variable "db_password" {
  description = "Database password"
  type        = string
  sensitive   = true
}

# VPC and Networking
resource "aws_vpc" "keycloak" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true
  
  tags = {
    Name        = "keycloak-vpc-${var.environment}"
    Environment = var.environment
  }
}

resource "aws_subnet" "public" {
  count             = 2
  vpc_id            = aws_vpc.keycloak.id
  cidr_block        = "10.0.${count.index + 1}.0/24"
  availability_zone = data.aws_availability_zones.available.names[count.index]
  
  map_public_ip_on_launch = true
  
  tags = {
    Name        = "keycloak-public-${count.index + 1}"
    Environment = var.environment
  }
}

resource "aws_subnet" "private" {
  count             = 2
  vpc_id            = aws_vpc.keycloak.id
  cidr_block        = "10.0.${count.index + 10}.0/24"
  availability_zone = data.aws_availability_zones.available.names[count.index]
  
  tags = {
    Name        = "keycloak-private-${count.index + 1}"
    Environment = var.environment
  }
}

data "aws_availability_zones" "available" {
  state = "available"
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.keycloak.id
  
  tags = {
    Name        = "keycloak-igw"
    Environment = var.environment
  }
}

# Route Table
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.keycloak.id
  
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }
  
  tags = {
    Name        = "keycloak-public-rt"
    Environment = var.environment
  }
}

resource "aws_route_table_association" "public" {
  count          = 2
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

# Security Groups
resource "aws_security_group" "alb" {
  name        = "keycloak-alb-sg-${var.environment}"
  description = "Security group for Keycloak ALB"
  vpc_id      = aws_vpc.keycloak.id
  
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    description = "HTTPS from internet"
  }
  
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    description = "HTTP from internet"
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  tags = {
    Name        = "keycloak-alb-sg"
    Environment = var.environment
  }
}

resource "aws_security_group" "ecs" {
  name        = "keycloak-ecs-sg-${var.environment}"
  description = "Security group for Keycloak ECS tasks"
  vpc_id      = aws_vpc.keycloak.id
  
  ingress {
    from_port       = 8080
    to_port         = 8080
    protocol        = "tcp"
    security_groups = [aws_security_group.alb.id]
    description     = "HTTP from ALB"
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  tags = {
    Name        = "keycloak-ecs-sg"
    Environment = var.environment
  }
}

resource "aws_security_group" "rds" {
  name        = "keycloak-rds-sg-${var.environment}"
  description = "Security group for Keycloak RDS"
  vpc_id      = aws_vpc.keycloak.id
  
  ingress {
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [aws_security_group.ecs.id]
    description     = "PostgreSQL from ECS"
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  tags = {
    Name        = "keycloak-rds-sg"
    Environment = var.environment
  }
}

# RDS PostgreSQL Database
resource "aws_db_subnet_group" "keycloak" {
  name       = "keycloak-db-subnet-${var.environment}"
  subnet_ids = aws_subnet.private[*].id
  
  tags = {
    Name        = "keycloak-db-subnet"
    Environment = var.environment
  }
}

resource "aws_db_instance" "keycloak" {
  identifier     = "keycloak-db-${var.environment}"
  engine         = "postgres"
  engine_version = "15.4"
  instance_class = "db.t3.medium"
  
  allocated_storage     = 20
  max_allocated_storage = 100
  storage_type          = "gp3"
  storage_encrypted     = true
  
  db_name  = "keycloak"
  username = "keycloak"
  password = var.db_password
  
  db_subnet_group_name   = aws_db_subnet_group.keycloak.name
  vpc_security_group_ids = [aws_security_group.rds.id]
  
  backup_retention_period = 7
  backup_window          = "03:00-04:00"
  maintenance_window     = "mon:04:00-mon:05:00"
  
  skip_final_snapshot       = false
  final_snapshot_identifier = "keycloak-final-${var.environment}-${formatdate("YYYY-MM-DD-hhmm", timestamp())}"
  
  enabled_cloudwatch_logs_exports = ["postgresql", "upgrade"]
  
  tags = {
    Name        = "keycloak-db"
    Environment = var.environment
  }
}

# Application Load Balancer
resource "aws_lb" "keycloak" {
  name               = "keycloak-alb-${var.environment}"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = aws_subnet.public[*].id
  
  enable_deletion_protection = true
  enable_http2              = true
  
  tags = {
    Name        = "keycloak-alb"
    Environment = var.environment
  }
}

resource "aws_lb_target_group" "keycloak" {
  name        = "keycloak-tg-${var.environment}"
  port        = 8080
  protocol    = "HTTP"
  vpc_id      = aws_vpc.keycloak.id
  target_type = "ip"
  
  health_check {
    enabled             = true
    healthy_threshold   = 2
    unhealthy_threshold = 3
    timeout             = 5
    interval            = 30
    path                = "/health/ready"
    protocol            = "HTTP"
    matcher             = "200"
  }
  
  deregistration_delay = 30
  
  tags = {
    Name        = "keycloak-tg"
    Environment = var.environment
  }
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.keycloak.arn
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

resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.keycloak.arn
  port              = 443
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS-1-2-2017-01"
  certificate_arn   = aws_acm_certificate.keycloak.arn
  
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.keycloak.arn
  }
}

# ACM Certificate
resource "aws_acm_certificate" "keycloak" {
  domain_name       = "auth.example.com"
  validation_method = "DNS"
  
  tags = {
    Name        = "keycloak-cert"
    Environment = var.environment
  }
  
  lifecycle {
    create_before_destroy = true
  }
}

# ECS Cluster
resource "aws_ecs_cluster" "keycloak" {
  name = "keycloak-cluster-${var.environment}"
  
  setting {
    name  = "containerInsights"
    value = "enabled"
  }
  
  tags = {
    Name        = "keycloak-cluster"
    Environment = var.environment
  }
}

# CloudWatch Log Group
resource "aws_cloudwatch_log_group" "keycloak" {
  name              = "/ecs/keycloak-${var.environment}"
  retention_in_days = 30
  
  tags = {
    Name        = "keycloak-logs"
    Environment = var.environment
  }
}

# IAM Role for ECS Task
resource "aws_iam_role" "ecs_task_execution" {
  name = "keycloak-ecs-task-execution-${var.environment}"
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Principal = {
          Service = "ecs-tasks.amazonaws.com"
        }
        Action = "sts:AssumeRole"
      }
    ]
  })
  
  tags = {
    Name        = "keycloak-ecs-task-execution"
    Environment = var.environment
  }
}

resource "aws_iam_role_policy_attachment" "ecs_task_execution" {
  role       = aws_iam_role.ecs_task_execution.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy"
}

# ECS Task Definition
resource "aws_ecs_task_definition" "keycloak" {
  family                   = "keycloak-${var.environment}"
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  cpu                      = "2048"
  memory                   = "4096"
  execution_role_arn       = aws_iam_role.ecs_task_execution.arn
  
  container_definitions = jsonencode([
    {
      name  = "keycloak"
      image = "quay.io/keycloak/keycloak:23.0"
      
      command = ["start"]
      
      environment = [
        {
          name  = "KC_DB"
          value = "postgres"
        },
        {
          name  = "KC_DB_URL"
          value = "jdbc:postgresql://${aws_db_instance.keycloak.endpoint}/keycloak"
        },
        {
          name  = "KC_DB_USERNAME"
          value = "keycloak"
        },
        {
          name  = "KC_HOSTNAME"
          value = "auth.example.com"
        },
        {
          name  = "KC_PROXY"
          value = "edge"
        },
        {
          name  = "KC_HEALTH_ENABLED"
          value = "true"
        },
        {
          name  = "KC_METRICS_ENABLED"
          value = "true"
        },
        {
          name  = "KEYCLOAK_ADMIN"
          value = "admin"
        }
      ]
      
      secrets = [
        {
          name      = "KC_DB_PASSWORD"
          valueFrom = aws_secretsmanager_secret.db_password.arn
        },
        {
          name      = "KEYCLOAK_ADMIN_PASSWORD"
          valueFrom = aws_secretsmanager_secret.admin_password.arn
        }
      ]
      
      portMappings = [
        {
          containerPort = 8080
          protocol      = "tcp"
        }
      ]
      
      logConfiguration = {
        logDriver = "awslogs"
        options = {
          "awslogs-group"         = aws_cloudwatch_log_group.keycloak.name
          "awslogs-region"        = data.aws_region.current.name
          "awslogs-stream-prefix" = "keycloak"
        }
      }
      
      healthCheck = {
        command     = ["CMD-SHELL", "curl -f http://localhost:8080/health/ready || exit 1"]
        interval    = 30
        timeout     = 5
        retries     = 3
        startPeriod = 60
      }
    }
  ])
  
  tags = {
    Name        = "keycloak-task"
    Environment = var.environment
  }
}

# Secrets Manager
resource "aws_secretsmanager_secret" "db_password" {
  name = "keycloak-db-password-${var.environment}"
  
  tags = {
    Name        = "keycloak-db-password"
    Environment = var.environment
  }
}

resource "aws_secretsmanager_secret_version" "db_password" {
  secret_id     = aws_secretsmanager_secret.db_password.id
  secret_string = var.db_password
}

resource "aws_secretsmanager_secret" "admin_password" {
  name = "keycloak-admin-password-${var.environment}"
  
  tags = {
    Name        = "keycloak-admin-password"
    Environment = var.environment
  }
}

resource "aws_secretsmanager_secret_version" "admin_password" {
  secret_id     = aws_secretsmanager_secret.admin_password.id
  secret_string = var.keycloak_admin_password
}

# ECS Service
resource "aws_ecs_service" "keycloak" {
  name            = "keycloak-service-${var.environment}"
  cluster         = aws_ecs_cluster.keycloak.id
  task_definition = aws_ecs_task_definition.keycloak.arn
  desired_count   = 2
  launch_type     = "FARGATE"
  
  network_configuration {
    subnets          = aws_subnet.private[*].id
    security_groups  = [aws_security_group.ecs.id]
    assign_public_ip = false
  }
  
  load_balancer {
    target_group_arn = aws_lb_target_group.keycloak.arn
    container_name   = "keycloak"
    container_port   = 8080
  }
  
  deployment_configuration {
    maximum_percent         = 200
    minimum_healthy_percent = 100
  }
  
  depends_on = [
    aws_lb_listener.https,
    aws_db_instance.keycloak
  ]
  
  tags = {
    Name        = "keycloak-service"
    Environment = var.environment
  }
}

# Auto Scaling
resource "aws_appautoscaling_target" "keycloak" {
  max_capacity       = 10
  min_capacity       = 2
  resource_id        = "service/${aws_ecs_cluster.keycloak.name}/${aws_ecs_service.keycloak.name}"
  scalable_dimension = "ecs:service:DesiredCount"
  service_namespace  = "ecs"
}

resource "aws_appautoscaling_policy" "keycloak_cpu" {
  name               = "keycloak-cpu-scaling-${var.environment}"
  policy_type        = "TargetTrackingScaling"
  resource_id        = aws_appautoscaling_target.keycloak.resource_id
  scalable_dimension = aws_appautoscaling_target.keycloak.scalable_dimension
  service_namespace  = aws_appautoscaling_target.keycloak.service_namespace
  
  target_tracking_scaling_policy_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageCPUUtilization"
    }
    target_value = 70.0
  }
}

data "aws_region" "current" {}

# Outputs
output "keycloak_url" {
  description = "Keycloak URL"
  value       = "https://auth.example.com"
}

output "keycloak_admin_console" {
  description = "Keycloak Admin Console URL"
  value       = "https://auth.example.com/admin"
}

output "database_endpoint" {
  description = "RDS database endpoint"
  value       = aws_db_instance.keycloak.endpoint
}

output "load_balancer_dns" {
  description = "Load balancer DNS name"
  value       = aws_lb.keycloak.dns_name
}
```

DEPLOYMENT INSTRUCTIONS:

```bash
# 1. Setup Docker Compose (local development)
docker-compose up -d
node keycloak-setup.js

# 2. Deploy to AWS (production)
cd terraform

# Initialize Terraform
terraform init

# Create terraform.tfvars
cat > terraform.tfvars <<EOF
environment               = "production"
keycloak_admin_password  = "your-secure-admin-password"
db_password              = "your-secure-db-password"
EOF

# Plan deployment
terraform plan

# Deploy infrastructure
terraform apply

# 3. Configure DNS
# Point auth.example.com to ALB DNS name

# 4. Access Keycloak
# URL: https://auth.example.com/admin
# Username: admin
# Password: (value from terraform.tfvars)

# 5. Monitor
aws logs tail /ecs/keycloak-production --follow

# 6. Scale
aws ecs update-service \
  --cluster keycloak-cluster-production \
  --service keycloak-service-production \
  --desired-count 4
```

KEYCLOAK ADVANCED FEATURES:

```javascript
// Fine-grained authorization with UMA (User-Managed Access)
const keycloakAdapter = require('keycloak-authz');

const keycloakAuthz = keycloakAdapter({
    realm: 'myapp',
    'auth-server-url': 'http://localhost:8080',
    resource: 'myapp-api',
    credentials: {
        secret: 'my-client-secret'
    }
});

// Resource-based authorization
app.get('/api/documents/:id',
    keycloak.protect(),
    async (req, res) => {
        const documentId = req.params.id;
        const token = req.kauth.grant.access_token;
        
        try {
            // Check if user has permission to access document
            const permission = await keycloakAuthz.checkPermission(
                token.token,
                {
                    resource: `document:${documentId}`,
                    scope: 'document:read'
                }
            );
            
            if (permission.granted) {
                const document = await db.documents.findById(documentId);
                res.json(document);
            } else {
                res.status(403).json({ error: 'Access denied to this document' });
            }
        } catch (error) {
            res.status(403).json({ error: 'Authorization failed' });
        }
    }
);

// User impersonation (admin feature)
async function impersonateUser(adminToken, userId) {
    const response = await axios.post(
        `${KEYCLOAK_URL}/admin/realms/${REALM}/users/${userId}/impersonation`,
        {},
        {
            headers: {
                'Authorization': `Bearer ${adminToken}`,
                'Content-Type': 'application/json'
            }
        }
    );
    
    return response.data;
}

// Custom user attributes
async function updateUserAttributes(adminToken, userId, attributes) {
    await axios.put(
        `${KEYCLOAK_URL}/admin/realms/${REALM}/users/${userId}`,
        {
            attributes: attributes
        },
        {
            headers: {
                'Authorization': `Bearer ${adminToken}`,
                'Content-Type': 'application/json'
            }
        }
    );
}

// Event listener
app.post('/keycloak/events', express.json(), (req, res) => {
    const event = req.body;
    
    console.log('Keycloak event:', event.type);
    
    switch (event.type) {
        case 'LOGIN':
            console.log(`User ${event.userId} logged in`);
            // Track login
            break;
        case 'LOGOUT':
            console.log(`User ${event.userId} logged out`);
            break;
        case 'REGISTER':
            console.log(`New user ${event.userId} registered`);
            // Send welcome email
            break;
        case 'UPDATE_PASSWORD':
            console.log(`User ${event.userId} changed password`);
            break;
    }
    
    res.status(200).send();
});
```

KEYCLOAK OIDC (OPENID CONNECT) INTEGRATION:

Complete OpenID Connect implementation with Keycloak

```javascript
// oidc-client.js - Frontend OIDC Client
const { UserManager } = require('oidc-client');

const KEYCLOAK_URL = 'http://localhost:8080';
const REALM = 'myapp';
const CLIENT_ID = 'myapp-frontend';

// OIDC Client Configuration
const oidcConfig = {
    authority: `${KEYCLOAK_URL}/realms/${REALM}`,
    client_id: CLIENT_ID,
    redirect_uri: 'http://localhost:3000/callback',
    post_logout_redirect_uri: 'http://localhost:3000',
    response_type: 'code',
    scope: 'openid profile email',
    
    // PKCE (Proof Key for Code Exchange)
    response_mode: 'query',
    code_challenge_method: 'S256',
    
    // Token settings
    automaticSilentRenew: true,
    silent_redirect_uri: 'http://localhost:3000/silent-renew.html',
    accessTokenExpiringNotificationTime: 60,
    
    // Metadata
    metadata: {
        issuer: `${KEYCLOAK_URL}/realms/${REALM}`,
        authorization_endpoint: `${KEYCLOAK_URL}/realms/${REALM}/protocol/openid-connect/auth`,
        token_endpoint: `${KEYCLOAK_URL}/realms/${REALM}/protocol/openid-connect/token`,
        userinfo_endpoint: `${KEYCLOAK_URL}/realms/${REALM}/protocol/openid-connect/userinfo`,
        end_session_endpoint: `${KEYCLOAK_URL}/realms/${REALM}/protocol/openid-connect/logout`,
        jwks_uri: `${KEYCLOAK_URL}/realms/${REALM}/protocol/openid-connect/certs`,
        introspection_endpoint: `${KEYCLOAK_URL}/realms/${REALM}/protocol/openid-connect/token/introspect`
    }
};

const userManager = new UserManager(oidcConfig);

// Login
async function login() {
    try {
        await userManager.signinRedirect();
    } catch (error) {
        console.error('Login failed:', error);
    }
}

// Handle callback
async function handleCallback() {
    try {
        const user = await userManager.signinRedirectCallback();
        console.log('User logged in:', user);
        
        // Access token
        console.log('Access token:', user.access_token);
        
        // ID token (contains user info)
        console.log('ID token:', user.id_token);
        console.log('User profile:', user.profile);
        
        // Refresh token (for getting new access token)
        console.log('Refresh token:', user.refresh_token);
        
        return user;
    } catch (error) {
        console.error('Callback failed:', error);
        throw error;
    }
}

// Get current user
async function getUser() {
    try {
        const user = await userManager.getUser();
        return user;
    } catch (error) {
        console.error('Get user failed:', error);
        return null;
    }
}

// Refresh token
async function refreshToken() {
    try {
        const user = await userManager.signinSilent();
        console.log('Token refreshed:', user);
        return user;
    } catch (error) {
        console.error('Token refresh failed:', error);
        // Redirect to login if refresh fails
        await login();
    }
}

// Logout
async function logout() {
    try {
        await userManager.signoutRedirect();
    } catch (error) {
        console.error('Logout failed:', error);
    }
}

// Check if user is authenticated
async function isAuthenticated() {
    const user = await getUser();
    return user != null && !user.expired;
}

// Get access token for API calls
async function getAccessToken() {
    const user = await getUser();
    
    if (!user) {
        throw new Error('User not authenticated');
    }
    
    // Check if token is expired
    if (user.expired) {
        // Try to refresh
        const refreshedUser = await refreshToken();
        return refreshedUser.access_token;
    }
    
    return user.access_token;
}

// Setup event listeners
userManager.events.addUserLoaded((user) => {
    console.log('User loaded:', user.profile);
});

userManager.events.addUserUnloaded(() => {
    console.log('User unloaded');
});

userManager.events.addAccessTokenExpiring(() => {
    console.log('Access token expiring, refreshing...');
    refreshToken();
});

userManager.events.addAccessTokenExpired(() => {
    console.log('Access token expired');
    login();
});

userManager.events.addSilentRenewError((error) => {
    console.error('Silent renew error:', error);
    login();
});

// API call with token
async function callApi(endpoint, options = {}) {
    try {
        const accessToken = await getAccessToken();
        
        const response = await fetch(endpoint, {
            ...options,
            headers: {
                ...options.headers,
                'Authorization': `Bearer ${accessToken}`,
                'Content-Type': 'application/json'
            }
        });
        
        if (response.status === 401) {
            // Token might be invalid, try to refresh
            await refreshToken();
            const newToken = await getAccessToken();
            
            // Retry request
            return await fetch(endpoint, {
                ...options,
                headers: {
                    ...options.headers,
                    'Authorization': `Bearer ${newToken}`,
                    'Content-Type': 'application/json'
                }
            });
        }
        
        return response;
    } catch (error) {
        console.error('API call failed:', error);
        throw error;
    }
}

module.exports = {
    login,
    logout,
    handleCallback,
    getUser,
    isAuthenticated,
    getAccessToken,
    callApi
};
```

IDENTITY BROKERING (Social Login):

Configure Keycloak to allow login with Google, Facebook, GitHub, etc.

```javascript
// Configure Identity Providers via Admin API
async function configureIdentityProviders(adminToken, realmName) {
    // Google Identity Provider
    const googleConfig = {
        alias: 'google',
        displayName: 'Sign in with Google',
        providerId: 'google',
        enabled: true,
        trustEmail: true,
        storeToken: true,
        addReadTokenRoleOnCreate: false,
        
        config: {
            clientId: process.env.GOOGLE_CLIENT_ID,
            clientSecret: process.env.GOOGLE_CLIENT_SECRET,
            defaultScope: 'openid profile email',
            hostedDomain: '', // Optional: restrict to specific domain
            useJwksUrl: 'true'
        }
    };
    
    await createIdentityProvider(adminToken, realmName, googleConfig);
    
    // GitHub Identity Provider
    const githubConfig = {
        alias: 'github',
        displayName: 'Sign in with GitHub',
        providerId: 'github',
        enabled: true,
        trustEmail: false, // GitHub emails might not be verified
        storeToken: true,
        
        config: {
            clientId: process.env.GITHUB_CLIENT_ID,
            clientSecret: process.env.GITHUB_CLIENT_SECRET,
            defaultScope: 'user:email'
        }
    };
    
    await createIdentityProvider(adminToken, realmName, githubConfig);
    
    // Facebook Identity Provider
    const facebookConfig = {
        alias: 'facebook',
        displayName: 'Sign in with Facebook',
        providerId: 'facebook',
        enabled: true,
        trustEmail: true,
        storeToken: true,
        
        config: {
            clientId: process.env.FACEBOOK_APP_ID,
            clientSecret: process.env.FACEBOOK_APP_SECRET,
            defaultScope: 'email public_profile'
        }
    };
    
    await createIdentityProvider(adminToken, realmName, facebookConfig);
    
    // Microsoft (Azure AD) Identity Provider
    const microsoftConfig = {
        alias: 'microsoft',
        displayName: 'Sign in with Microsoft',
        providerId: 'microsoft',
        enabled: true,
        trustEmail: true,
        storeToken: true,
        
        config: {
            clientId: process.env.AZURE_CLIENT_ID,
            clientSecret: process.env.AZURE_CLIENT_SECRET,
            defaultScope: 'openid profile email'
        }
    };
    
    await createIdentityProvider(adminToken, realmName, microsoftConfig);
    
    // Custom OIDC Provider (e.g., another Keycloak instance)
    const customOidcConfig = {
        alias: 'custom-oidc',
        displayName: 'Sign in with Custom Provider',
        providerId: 'oidc',
        enabled: true,
        trustEmail: true,
        storeToken: true,
        
        config: {
            clientId: 'my-client-id',
            clientSecret: 'my-client-secret',
            authorizationUrl: 'https://custom-provider.com/oauth/authorize',
            tokenUrl: 'https://custom-provider.com/oauth/token',
            userInfoUrl: 'https://custom-provider.com/oauth/userinfo',
            defaultScope: 'openid profile email',
            validateSignature: 'true',
            useJwksUrl: 'true',
            jwksUrl: 'https://custom-provider.com/.well-known/jwks.json'
        }
    };
    
    await createIdentityProvider(adminToken, realmName, customOidcConfig);
}

async function createIdentityProvider(adminToken, realmName, config) {
    try {
        await axios.post(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/identity-provider/instances`,
            config,
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        console.log(`✓ Identity provider '${config.alias}' created`);
    } catch (error) {
        if (error.response?.status === 409) {
            console.log(`✓ Identity provider '${config.alias}' already exists`);
        } else {
            console.error(`✗ Failed to create ${config.alias}:`, error.response?.data);
        }
    }
}

// Identity Provider Mappers (map external user attributes to Keycloak)
async function configureIdentityProviderMappers(adminToken, realmName) {
    const mappers = [
        {
            name: 'google-email-mapper',
            identityProviderAlias: 'google',
            identityProviderMapper: 'oidc-user-attribute-idp-mapper',
            config: {
                claim: 'email',
                'user.attribute': 'email'
            }
        },
        {
            name: 'google-first-name-mapper',
            identityProviderAlias: 'google',
            identityProviderMapper: 'oidc-user-attribute-idp-mapper',
            config: {
                claim: 'given_name',
                'user.attribute': 'firstName'
            }
        },
        {
            name: 'google-last-name-mapper',
            identityProviderAlias: 'google',
            identityProviderMapper: 'oidc-user-attribute-idp-mapper',
            config: {
                claim: 'family_name',
                'user.attribute': 'lastName'
            }
        },
        {
            name: 'github-username-mapper',
            identityProviderAlias: 'github',
            identityProviderMapper: 'oidc-user-attribute-idp-mapper',
            config: {
                claim: 'login',
                'user.attribute': 'githubUsername'
            }
        }
    ];
    
    for (const mapper of mappers) {
        try {
            await axios.post(
                `${KEYCLOAK_URL}/admin/realms/${realmName}/identity-provider/instances/${mapper.identityProviderAlias}/mappers`,
                mapper,
                {
                    headers: {
                        'Authorization': `Bearer ${adminToken}`,
                        'Content-Type': 'application/json'
                    }
                }
            );
            console.log(`✓ Mapper '${mapper.name}' created`);
        } catch (error) {
            if (error.response?.status === 409) {
                console.log(`✓ Mapper '${mapper.name}' already exists`);
            } else {
                console.error(`✗ Failed to create mapper ${mapper.name}`);
            }
        }
    }
}

// First Login Flow (handle first-time social login users)
async function configureFirstBrokerLogin(adminToken, realmName) {
    // This creates a user automatically when they login via social provider
    const firstBrokerLoginFlow = {
        alias: 'first broker login',
        description: 'Actions taken after first broker login',
        providerId: 'basic-flow',
        topLevel: true,
        builtIn: false,
        authenticationExecutions: [
            {
                authenticator: 'idp-review-profile',
                requirement: 'REQUIRED',
                priority: 10
            },
            {
                authenticator: 'idp-create-user-if-unique',
                requirement: 'ALTERNATIVE',
                priority: 20
            },
            {
                authenticator: 'idp-auto-link',
                requirement: 'ALTERNATIVE',
                priority: 30
            }
        ]
    };
    
    console.log('✓ First broker login flow configured');
}
```

LDAP/ACTIVE DIRECTORY USER FEDERATION:

Connect Keycloak to existing LDAP or Active Directory

```javascript
// Configure LDAP User Federation via Admin API
async function configureLDAPFederation(adminToken, realmName) {
    const ldapConfig = {
        name: 'ldap-federation',
        providerId: 'ldap',
        providerType: 'org.keycloak.storage.UserStorageProvider',
        
        config: {
            // Connection settings
            connectionUrl: ['ldap://ldap.example.com:389'],
            bindDn: ['cn=admin,dc=example,dc=com'],
            bindCredential: [process.env.LDAP_ADMIN_PASSWORD],
            
            // User settings
            usersDn: ['ou=users,dc=example,dc=com'],
            usernameLDAPAttribute: ['uid'],
            rdnLDAPAttribute: ['uid'],
            uuidLDAPAttribute: ['entryUUID'],
            userObjectClasses: ['inetOrgPerson', 'organizationalPerson'],
            
            // Authentication
            authType: ['simple'], // or 'none' for anonymous
            editMode: ['READ_ONLY'], // READ_ONLY, WRITABLE, UNSYNCED
            
            // Search scope
            searchScope: ['1'], // 1 = One Level, 2 = Subtree
            
            // Pagination
            pagination: ['true'],
            
            // Connection pooling
            connectionPooling: ['true'],
            connectionPoolingAuthentication: ['simple'],
            connectionPoolingDebug: ['off'],
            connectionPoolingInitSize: ['1'],
            connectionPoolingMaxSize: ['10'],
            connectionPoolingPrefSize: ['5'],
            connectionPoolingProtocol: ['plain'],
            connectionPoolingTimeout: ['300000'],
            
            // Sync settings
            fullSyncPeriod: ['86400'], // 24 hours
            changedSyncPeriod: ['300'], // 5 minutes
            
            // Cache
            cachePolicy: ['DEFAULT'],
            evictionDay: [''],
            evictionHour: [''],
            evictionMinute: [''],
            maxLifespan: ['3600000'], // 1 hour
            
            // Custom user search filter
            customUserSearchFilter: ['(objectClass=inetOrgPerson)'],
            
            // Batch size for sync
            batchSizeForSync: ['1000'],
            
            // Trust email
            trustEmail: ['true'],
            
            // Priority (lower = higher priority)
            priority: ['0'],
            
            // Enabled
            enabled: ['true']
        }
    };
    
    try {
        const response = await axios.post(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/components`,
            ldapConfig,
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        
        console.log('✓ LDAP user federation configured');
        
        const componentId = response.data.id;
        
        // Configure LDAP mappers
        await configureLDAPMappers(adminToken, realmName, componentId);
        
        // Trigger initial sync
        await syncLDAPUsers(adminToken, realmName, componentId);
        
        return componentId;
    } catch (error) {
        console.error('✗ Failed to configure LDAP:', error.response?.data);
        throw error;
    }
}

// Configure LDAP Attribute Mappers
async function configureLDAPMappers(adminToken, realmName, parentId) {
    const mappers = [
        // Username mapper
        {
            name: 'username',
            providerId: 'user-attribute-ldap-mapper',
            providerType: 'org.keycloak.storage.ldap.mappers.LDAPStorageMapper',
            parentId: parentId,
            config: {
                'ldap.attribute': ['uid'],
                'user.model.attribute': ['username'],
                'read.only': ['true'],
                'always.read.value.from.ldap': ['false'],
                'is.mandatory.in.ldap': ['true']
            }
        },
        // Email mapper
        {
            name: 'email',
            providerId: 'user-attribute-ldap-mapper',
            providerType: 'org.keycloak.storage.ldap.mappers.LDAPStorageMapper',
            parentId: parentId,
            config: {
                'ldap.attribute': ['mail'],
                'user.model.attribute': ['email'],
                'read.only': ['false'],
                'always.read.value.from.ldap': ['false'],
                'is.mandatory.in.ldap': ['true']
            }
        },
        // First name mapper
        {
            name: 'first name',
            providerId: 'user-attribute-ldap-mapper',
            providerType: 'org.keycloak.storage.ldap.mappers.LDAPStorageMapper',
            parentId: parentId,
            config: {
                'ldap.attribute': ['givenName'],
                'user.model.attribute': ['firstName'],
                'read.only': ['false'],
                'always.read.value.from.ldap': ['false'],
                'is.mandatory.in.ldap': ['true']
            }
        },
        // Last name mapper
        {
            name: 'last name',
            providerId: 'user-attribute-ldap-mapper',
            providerType: 'org.keycloak.storage.ldap.mappers.LDAPStorageMapper',
            parentId: parentId,
            config: {
                'ldap.attribute': ['sn'],
                'user.model.attribute': ['lastName'],
                'read.only': ['false'],
                'always.read.value.from.ldap': ['false'],
                'is.mandatory.in.ldap': ['true']
            }
        },
        // Group mapper
        {
            name: 'groups',
            providerId: 'group-ldap-mapper',
            providerType: 'org.keycloak.storage.ldap.mappers.LDAPStorageMapper',
            parentId: parentId,
            config: {
                'groups.dn': ['ou=groups,dc=example,dc=com'],
                'group.name.ldap.attribute': ['cn'],
                'group.object.classes': ['groupOfNames'],
                'membership.ldap.attribute': ['member'],
                'membership.attribute.type': ['DN'],
                'mode': ['READ_ONLY'],
                'user.roles.retrieve.strategy': ['LOAD_GROUPS_BY_MEMBER_ATTRIBUTE'],
                'memberof.ldap.attribute': ['memberOf']
            }
        },
        // Role mapper (map LDAP groups to Keycloak roles)
        {
            name: 'role mapper',
            providerId: 'role-ldap-mapper',
            providerType: 'org.keycloak.storage.ldap.mappers.LDAPStorageMapper',
            parentId: parentId,
            config: {
                'roles.dn': ['ou=roles,dc=example,dc=com'],
                'role.name.ldap.attribute': ['cn'],
                'role.object.classes': ['groupOfNames'],
                'membership.ldap.attribute': ['member'],
                'membership.attribute.type': ['DN'],
                'mode': ['READ_ONLY'],
                'user.roles.retrieve.strategy': ['LOAD_ROLES_BY_MEMBER_ATTRIBUTE']
            }
        }
    ];
    
    for (const mapper of mappers) {
        try {
            await axios.post(
                `${KEYCLOAK_URL}/admin/realms/${realmName}/components`,
                mapper,
                {
                    headers: {
                        'Authorization': `Bearer ${adminToken}`,
                        'Content-Type': 'application/json'
                    }
                }
            );
            console.log(`✓ LDAP mapper '${mapper.name}' created`);
        } catch (error) {
            console.error(`✗ Failed to create mapper ${mapper.name}`);
        }
    }
}

// Sync LDAP users
async function syncLDAPUsers(adminToken, realmName, componentId) {
    try {
        // Full sync
        await axios.post(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/user-storage/${componentId}/sync?action=triggerFullSync`,
            {},
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        console.log('✓ LDAP full sync triggered');
        
        // Changed users sync (incremental)
        await axios.post(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/user-storage/${componentId}/sync?action=triggerChangedUsersSync`,
            {},
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        console.log('✓ LDAP changed users sync triggered');
    } catch (error) {
        console.error('✗ LDAP sync failed:', error.response?.data);
    }
}

// Active Directory Configuration (similar to LDAP but with AD-specific settings)
async function configureActiveDirectoryFederation(adminToken, realmName) {
    const adConfig = {
        name: 'active-directory-federation',
        providerId: 'ldap',
        providerType: 'org.keycloak.storage.UserStorageProvider',
        
        config: {
            // Connection
            connectionUrl: ['ldap://ad.example.com:389'],
            bindDn: ['CN=Administrator,CN=Users,DC=example,DC=com'],
            bindCredential: [process.env.AD_ADMIN_PASSWORD],
            
            // User settings (AD-specific)
            usersDn: ['CN=Users,DC=example,DC=com'],
            usernameLDAPAttribute: ['sAMAccountName'], // AD uses sAMAccountName
            rdnLDAPAttribute: ['cn'],
            uuidLDAPAttribute: ['objectGUID'],
            userObjectClasses: ['person', 'organizationalPerson', 'user'],
            
            // Authentication
            authType: ['simple'],
            editMode: ['WRITABLE'], // Can write back to AD
            
            // Vendor (important for AD)
            vendor: ['ad'], // 'ad' for Active Directory
            
            // Use Kerberos
            useKerberosForPasswordAuthentication: ['false'],
            
            // Search scope
            searchScope: ['2'], // Subtree
            
            // Sync
            fullSyncPeriod: ['86400'],
            changedSyncPeriod: ['300'],
            
            // Cache
            cachePolicy: ['DEFAULT'],
            
            // Enable
            enabled: ['true'],
            priority: ['0']
        }
    };
    
    try {
        const response = await axios.post(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/components`,
            adConfig,
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        
        console.log('✓ Active Directory federation configured');
        return response.data.id;
    } catch (error) {
        console.error('✗ Failed to configure Active Directory:', error.response?.data);
        throw error;
    }
}
```

JWT TOKEN HANDLING:

Complete JWT token management with Keycloak

```javascript
// JWT Token Structure in Keycloak
/*
ACCESS TOKEN:
{
  "exp": 1640000000,              // Expiration time
  "iat": 1639999700,              // Issued at
  "jti": "uuid",                  // JWT ID
  "iss": "http://localhost:8080/realms/myapp",  // Issuer
  "aud": ["myapp-frontend"],      // Audience
  "sub": "user-uuid",             // Subject (user ID)
  "typ": "Bearer",                // Token type
  "azp": "myapp-frontend",        // Authorized party (client)
  "session_state": "uuid",        // Session state
  "acr": "1",                     // Authentication context class
  "realm_access": {
    "roles": ["admin", "user"]    // Realm roles
  },
  "resource_access": {
    "myapp-frontend": {
      "roles": ["client-role"]    // Client roles
    }
  },
  "scope": "openid profile email",
  "sid": "session-uuid",
  "email_verified": true,
  "name": "John Doe",
  "preferred_username": "johndoe",
  "given_name": "John",
  "family_name": "Doe",
  "email": "john@example.com"
}

ID TOKEN:
{
  "exp": 1640000000,
  "iat": 1639999700,
  "auth_time": 1639999700,
  "jti": "uuid",
  "iss": "http://localhost:8080/realms/myapp",
  "aud": "myapp-frontend",
  "sub": "user-uuid",
  "typ": "ID",
  "azp": "myapp-frontend",
  "session_state": "uuid",
  "at_hash": "hash",
  "acr": "1",
  "sid": "session-uuid",
  "email_verified": true,
  "name": "John Doe",
  "preferred_username": "johndoe",
  "given_name": "John",
  "family_name": "Doe",
  "email": "john@example.com"
}
*/

// Decode and verify JWT token
const jwt = require('jsonwebtoken');
const jwksClient = require('jwks-rsa');

// JWKS (JSON Web Key Set) client
const jwksClientInstance = jwksClient({
    jwksUri: `${KEYCLOAK_URL}/realms/${REALM}/protocol/openid-connect/certs`,
    cache: true,
    cacheMaxAge: 86400000, // 24 hours
    rateLimit: true,
    jwksRequestsPerMinute: 10
});

// Get signing key from JWKS
function getSigningKey(header, callback) {
    jwksClientInstance.getSigningKey(header.kid, (err, key) => {
        if (err) {
            callback(err);
        } else {
            const signingKey = key.publicKey || key.rsaPublicKey;
            callback(null, signingKey);
        }
    });
}

// Verify and decode JWT token
async function verifyToken(token) {
    return new Promise((resolve, reject) => {
        jwt.verify(
            token,
            getSigningKey,
            {
                issuer: `${KEYCLOAK_URL}/realms/${REALM}`,
                audience: 'myapp-frontend',
                algorithms: ['RS256']
            },
            (err, decoded) => {
                if (err) {
                    reject(err);
                } else {
                    resolve(decoded);
                }
            }
        );
    });
}

// Decode without verification (for debugging)
function decodeToken(token) {
    return jwt.decode(token, { complete: true });
}

// Extract user info from token
function extractUserInfo(token) {
    const decoded = jwt.decode(token);
    
    return {
        userId: decoded.sub,
        username: decoded.preferred_username,
        email: decoded.email,
        emailVerified: decoded.email_verified,
        name: decoded.name,
        firstName: decoded.given_name,
        lastName: decoded.family_name,
        roles: decoded.realm_access?.roles || [],
        clientRoles: decoded.resource_access || {},
        groups: decoded.groups || [],
        customAttributes: {
            // Extract any custom attributes
        }
    };
}

// Check if token is expired
function isTokenExpired(token) {
    const decoded = jwt.decode(token);
    if (!decoded || !decoded.exp) {
        return true;
    }
    
    const expirationTime = decoded.exp * 1000; // Convert to milliseconds
    const currentTime = Date.now();
    
    return currentTime >= expirationTime;
}

// Check if token expires soon (within threshold)
function isTokenExpiringSoon(token, thresholdSeconds = 60) {
    const decoded = jwt.decode(token);
    if (!decoded || !decoded.exp) {
        return true;
    }
    
    const expirationTime = decoded.exp * 1000;
    const currentTime = Date.now();
    const threshold = thresholdSeconds * 1000;
    
    return (expirationTime - currentTime) <= threshold;
}

// Introspect token (verify with Keycloak server)
async function introspectToken(token, clientId, clientSecret) {
    try {
        const response = await axios.post(
            `${KEYCLOAK_URL}/realms/${REALM}/protocol/openid-connect/token/introspect`,
            new URLSearchParams({
                token: token,
                client_id: clientId,
                client_secret: clientSecret
            }),
            {
                headers: { 'Content-Type': 'application/x-www-form-urlencoded' }
            }
        );
        
        return response.data; // { active: true/false, ... }
    } catch (error) {
        console.error('Token introspection failed:', error);
        return { active: false };
    }
}

// Token exchange (exchange one token for another)
async function exchangeToken(subjectToken, audience) {
    try {
        const response = await axios.post(
            `${KEYCLOAK_URL}/realms/${REALM}/protocol/openid-connect/token`,
            new URLSearchParams({
                grant_type: 'urn:ietf:params:oauth:grant-type:token-exchange',
                client_id: 'myapp-frontend',
                client_secret: 'my-client-secret',
                subject_token: subjectToken,
                subject_token_type: 'urn:ietf:params:oauth:token-type:access_token',
                requested_token_type: 'urn:ietf:params:oauth:token-type:access_token',
                audience: audience
            }),
            {
                headers: { 'Content-Type': 'application/x-www-form-urlencoded' }
            }
        );
        
        return response.data.access_token;
    } catch (error) {
        console.error('Token exchange failed:', error);
        throw error;
    }
}

// Custom JWT claims (add custom attributes to token)
async function configureTokenMappers(adminToken, realmName, clientId) {
    // First, get the client UUID
    const clients = await axios.get(
        `${KEYCLOAK_URL}/admin/realms/${realmName}/clients?clientId=${clientId}`,
        {
            headers: { 'Authorization': `Bearer ${adminToken}` }
        }
    );
    
    const client = clients.data[0];
    if (!client) {
        throw new Error('Client not found');
    }
    
    // Custom claim mapper
    const customClaimMapper = {
        name: 'department-claim',
        protocol: 'openid-connect',
        protocolMapper: 'oidc-usermodel-attribute-mapper',
        config: {
            'user.attribute': 'department',
            'claim.name': 'department',
            'jsonType.label': 'String',
            'id.token.claim': 'true',
            'access.token.claim': 'true',
            'userinfo.token.claim': 'true'
        }
    };
    
    // Audience mapper
    const audienceMapper = {
        name: 'audience-mapper',
        protocol: 'openid-connect',
        protocolMapper: 'oidc-audience-mapper',
        config: {
            'included.client.audience': 'myapp-api',
            'id.token.claim': 'false',
            'access.token.claim': 'true'
        }
    };
    
    // Group membership mapper
    const groupMapper = {
        name: 'group-membership',
        protocol: 'openid-connect',
        protocolMapper: 'oidc-group-membership-mapper',
        config: {
            'claim.name': 'groups',
            'full.path': 'false',
            'id.token.claim': 'true',
            'access.token.claim': 'true',
            'userinfo.token.claim': 'true'
        }
    };
    
    // Role mapper
    const roleMapper = {
        name: 'client-roles',
        protocol: 'openid-connect',
        protocolMapper: 'oidc-usermodel-client-role-mapper',
        config: {
            'claim.name': 'resource_access.${client_id}.roles',
            'jsonType.label': 'String',
            'multivalued': 'true',
            'usermodel.clientRoleMapping.clientId': clientId,
            'id.token.claim': 'true',
            'access.token.claim': 'true'
        }
    };
    
    const mappers = [customClaimMapper, audienceMapper, groupMapper, roleMapper];
    
    for (const mapper of mappers) {
        try {
            await axios.post(
                `${KEYCLOAK_URL}/admin/realms/${realmName}/clients/${client.id}/protocol-mappers/models`,
                mapper,
                {
                    headers: {
                        'Authorization': `Bearer ${adminToken}`,
                        'Content-Type': 'application/json'
                    }
                }
            );
            console.log(`✓ Token mapper '${mapper.name}' created`);
        } catch (error) {
            console.error(`✗ Failed to create mapper ${mapper.name}`);
        }
    }
}

// Offline tokens (long-lived refresh tokens)
async function getOfflineToken(username, password) {
    try {
        const response = await axios.post(
            `${KEYCLOAK_URL}/realms/${REALM}/protocol/openid-connect/token`,
            new URLSearchParams({
                grant_type: 'password',
                client_id: 'myapp-frontend',
                client_secret: 'my-client-secret',
                username: username,
                password: password,
                scope: 'openid offline_access' // Request offline access
            }),
            {
                headers: { 'Content-Type': 'application/x-www-form-urlencoded' }
            }
        );
        
        // This refresh token never expires (or has very long expiration)
        return {
            access_token: response.data.access_token,
            refresh_token: response.data.refresh_token, // Offline token
            expires_in: response.data.expires_in
        };
    } catch (error) {
        console.error('Failed to get offline token:', error);
        throw error;
    }
}
```

SERVICE ACCOUNT AUTHENTICATION (Machine-to-Machine):

Authenticate services without user interaction

```javascript
// Configure service account
async function configureServiceAccount(adminToken, realmName) {
    const serviceAccountClient = {
        clientId: 'myapp-service',
        name: 'My App Service Account',
        description: 'Service account for backend services',
        enabled: true,
        
        // Service account settings
        serviceAccountsEnabled: true,
        standardFlowEnabled: false,
        implicitFlowEnabled: false,
        directAccessGrantsEnabled: false,
        
        // Protocol
        protocol: 'openid-connect',
        publicClient: false,
        
        // Authentication
        clientAuthenticatorType: 'client-secret',
        secret: 'service-account-secret-change-in-production',
        
        // Authorization
        authorizationServicesEnabled: true,
        
        // Full scope
        fullScopeAllowed: true
    };
    
    try {
        await axios.post(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/clients`,
            serviceAccountClient,
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        console.log('✓ Service account client created');
    } catch (error) {
        console.error('✗ Failed to create service account:', error.response?.data);
    }
}

// Get service account token (Client Credentials flow)
async function getServiceAccountToken() {
    try {
        const response = await axios.post(
            `${KEYCLOAK_URL}/realms/${REALM}/protocol/openid-connect/token`,
            new URLSearchParams({
                grant_type: 'client_credentials',
                client_id: 'myapp-service',
                client_secret: 'service-account-secret-change-in-production',
                scope: 'openid'
            }),
            {
                headers: { 'Content-Type': 'application/x-www-form-urlencoded' }
            }
        );
        
        return {
            access_token: response.data.access_token,
            expires_in: response.data.expires_in,
            token_type: response.data.token_type
        };
    } catch (error) {
        console.error('Failed to get service account token:', error);
        throw error;
    }
}

// Use service account token for API calls
async function callApiAsService(endpoint, data) {
    const tokenData = await getServiceAccountToken();
    
    const response = await axios.post(endpoint, data, {
        headers: {
            'Authorization': `Bearer ${tokenData.access_token}`,
            'Content-Type': 'application/json'
        }
    });
    
    return response.data;
}
```

ADVANCED KEYCLOAK FEATURES:

```javascript
// 1. User Session Management
async function getUserSessions(adminToken, userId) {
    const response = await axios.get(
        `${KEYCLOAK_URL}/admin/realms/${REALM}/users/${userId}/sessions`,
        {
            headers: { 'Authorization': `Bearer ${adminToken}` }
        }
    );
    
    return response.data; // Array of active sessions
}

async function logoutUserSession(adminToken, sessionId) {
    await axios.delete(
        `${KEYCLOAK_URL}/admin/realms/${REALM}/sessions/${sessionId}`,
        {
            headers: { 'Authorization': `Bearer ${adminToken}` }
        }
    );
}

async function logoutAllUserSessions(adminToken, userId) {
    await axios.post(
        `${KEYCLOAK_URL}/admin/realms/${REALM}/users/${userId}/logout`,
        {},
        {
            headers: { 'Authorization': `Bearer ${adminToken}` }
        }
    );
}

// 2. Password policies
async function configurePasswordPolicy(adminToken, realmName) {
    const passwordPolicy = [
        'length(12)',                    // Minimum 12 characters
        'digits(1)',                     // At least 1 digit
        'lowerCase(1)',                  // At least 1 lowercase
        'upperCase(1)',                  // At least 1 uppercase
        'specialChars(1)',               // At least 1 special character
        'notUsername',                   // Cannot contain username
        'passwordHistory(5)',            // Cannot reuse last 5 passwords
        'forceExpiredPasswordChange(365)' // Expire after 365 days
    ].join(' and ');
    
    await axios.put(
        `${KEYCLOAK_URL}/admin/realms/${realmName}`,
        { passwordPolicy },
        {
            headers: {
                'Authorization': `Bearer ${adminToken}`,
                'Content-Type': 'application/json'
            }
        }
    );
}

// 3. Email templates customization
async function sendCustomEmail(adminToken, userId, subject, body) {
    // Send custom email to user
    await axios.put(
        `${KEYCLOAK_URL}/admin/realms/${REALM}/users/${userId}/send-verify-email`,
        {
            subject: subject,
            body: body
        },
        {
            headers: {
                'Authorization': `Bearer ${adminToken}`,
                'Content-Type': 'application/json'
            }
        }
    );
}

// 4. Required actions (force user to perform action on next login)
async function addRequiredAction(adminToken, userId, action) {
    // Actions: VERIFY_EMAIL, UPDATE_PASSWORD, CONFIGURE_TOTP, UPDATE_PROFILE
    await axios.put(
        `${KEYCLOAK_URL}/admin/realms/${REALM}/users/${userId}`,
        {
            requiredActions: [action]
        },
        {
            headers: {
                'Authorization': `Bearer ${adminToken}`,
                'Content-Type': 'application/json'
            }
        }
    );
}

// 5. WebAuthn (FIDO2) configuration
async function configureWebAuthn(adminToken, realmName) {
    const webAuthnPolicy = {
        rpEntityName: 'My Application',
        rpId: 'myapp.com',
        attestationConveyancePreference: 'not specified',
        authenticatorAttachment: 'not specified',
        requireResidentKey: 'not specified',
        userVerificationRequirement: 'not specified',
        createTimeout: 0,
        avoidSameAuthenticatorRegister: false,
        acceptableAaguids: []
    };
    
    await axios.put(
        `${KEYCLOAK_URL}/admin/realms/${realmName}`,
        { webAuthnPolicy },
        {
            headers: {
                'Authorization': `Bearer ${adminToken}`,
                'Content-Type': 'application/json'
            }
        }
    );
}

// 6. Client scopes (define what information is included in tokens)
async function createClientScope(adminToken, realmName) {
    const clientScope = {
        name: 'custom-scope',
        description: 'Custom claims scope',
        protocol: 'openid-connect',
        attributes: {
            'include.in.token.scope': 'true',
            'display.on.consent.screen': 'true',
            'consent.screen.text': 'Custom information'
        },
        protocolMappers: [
            {
                name: 'custom-attribute',
                protocol: 'openid-connect',
                protocolMapper: 'oidc-usermodel-attribute-mapper',
                config: {
                    'user.attribute': 'customAttribute',
                    'claim.name': 'custom_claim',
                    'jsonType.label': 'String',
                    'id.token.claim': 'true',
                    'access.token.claim': 'true',
                    'userinfo.token.claim': 'true'
                }
            }
        ]
    };
    
    await axios.post(
        `${KEYCLOAK_URL}/admin/realms/${realmName}/client-scopes`,
        clientScope,
        {
            headers: {
                'Authorization': `Bearer ${adminToken}`,
                'Content-Type': 'application/json'
            }
        }
    );
}

// 7. Authentication flows customization
async function customizeAuthenticationFlow(adminToken, realmName) {
    // Create custom authentication flow
    const customFlow = {
        alias: 'custom-browser-flow',
        description: 'Custom browser authentication flow',
        providerId: 'basic-flow',
        topLevel: true,
        builtIn: false
    };
    
    await axios.post(
        `${KEYCLOAK_URL}/admin/realms/${realmName}/authentication/flows`,
        customFlow,
        {
            headers: {
                'Authorization': `Bearer ${adminToken}`,
                'Content-Type': 'application/json'
            }
        }
    );
    
    // Add execution to flow (e.g., custom authenticator)
    // This allows adding custom authentication steps
}
```

USER MANAGEMENT (Complete CRUD Operations):

```javascript
// Complete user management via Admin API
const KeycloakUserManager = {
    // Create user
    async createUser(adminToken, realmName, userData) {
        try {
            const response = await axios.post(
                `${KEYCLOAK_URL}/admin/realms/${realmName}/users`,
                {
                    username: userData.username,
                    email: userData.email,
                    firstName: userData.firstName,
                    lastName: userData.lastName,
                    enabled: true,
                    emailVerified: userData.emailVerified || false,
                    
                    // Credentials
                    credentials: [{
                        type: 'password',
                        value: userData.password,
                        temporary: userData.temporaryPassword || false
                    }],
                    
                    // Custom attributes
                    attributes: userData.attributes || {},
                    
                    // Groups
                    groups: userData.groups || [],
                    
                    // Required actions
                    requiredActions: userData.requiredActions || []
                },
                {
                    headers: {
                        'Authorization': `Bearer ${adminToken}`,
                        'Content-Type': 'application/json'
                    }
                }
            );
            
            // Get user ID from location header
            const location = response.headers.location;
            const userId = location.substring(location.lastIndexOf('/') + 1);
            
            console.log(`✓ User created with ID: ${userId}`);
            return userId;
        } catch (error) {
            console.error('Failed to create user:', error.response?.data);
            throw error;
        }
    },
    
    // Get user by ID
    async getUser(adminToken, realmName, userId) {
        const response = await axios.get(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/users/${userId}`,
            {
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        return response.data;
    },
    
    // Search users
    async searchUsers(adminToken, realmName, searchParams) {
        const params = new URLSearchParams();
        
        if (searchParams.username) params.append('username', searchParams.username);
        if (searchParams.email) params.append('email', searchParams.email);
        if (searchParams.firstName) params.append('firstName', searchParams.firstName);
        if (searchParams.lastName) params.append('lastName', searchParams.lastName);
        if (searchParams.search) params.append('search', searchParams.search); // Global search
        if (searchParams.first !== undefined) params.append('first', searchParams.first); // Pagination
        if (searchParams.max !== undefined) params.append('max', searchParams.max);
        if (searchParams.enabled !== undefined) params.append('enabled', searchParams.enabled);
        
        const response = await axios.get(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/users?${params}`,
            {
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        return response.data;
    },
    
    // Update user
    async updateUser(adminToken, realmName, userId, updates) {
        await axios.put(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/users/${userId}`,
            updates,
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        
        console.log(`✓ User ${userId} updated`);
    },
    
    // Delete user
    async deleteUser(adminToken, realmName, userId) {
        await axios.delete(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/users/${userId}`,
            {
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        console.log(`✓ User ${userId} deleted`);
    },
    
    // Reset password
    async resetPassword(adminToken, realmName, userId, newPassword, temporary = true) {
        await axios.put(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/users/${userId}/reset-password`,
            {
                type: 'password',
                value: newPassword,
                temporary: temporary
            },
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        
        console.log(`✓ Password reset for user ${userId}`);
    },
    
    // Send email verification
    async sendVerifyEmail(adminToken, realmName, userId, redirectUri) {
        await axios.put(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/users/${userId}/send-verify-email`,
            null,
            {
                params: { redirect_uri: redirectUri },
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        console.log(`✓ Verification email sent to user ${userId}`);
    },
    
    // Execute required actions email
    async executeActionsEmail(adminToken, realmName, userId, actions, redirectUri) {
        // Actions: VERIFY_EMAIL, UPDATE_PASSWORD, CONFIGURE_TOTP, UPDATE_PROFILE
        await axios.put(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/users/${userId}/execute-actions-email`,
            actions,
            {
                params: { redirect_uri: redirectUri },
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        
        console.log(`✓ Actions email sent to user ${userId}`);
    },
    
    // Get user groups
    async getUserGroups(adminToken, realmName, userId) {
        const response = await axios.get(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/users/${userId}/groups`,
            {
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        return response.data;
    },
    
    // Add user to group
    async addUserToGroup(adminToken, realmName, userId, groupId) {
        await axios.put(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/users/${userId}/groups/${groupId}`,
            null,
            {
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        console.log(`✓ User ${userId} added to group ${groupId}`);
    },
    
    // Remove user from group
    async removeUserFromGroup(adminToken, realmName, userId, groupId) {
        await axios.delete(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/users/${userId}/groups/${groupId}`,
            {
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        console.log(`✓ User ${userId} removed from group ${groupId}`);
    },
    
    // Get user role mappings
    async getUserRoleMappings(adminToken, realmName, userId) {
        const response = await axios.get(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/users/${userId}/role-mappings`,
            {
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        return response.data;
    },
    
    // Assign realm roles to user
    async assignRealmRoles(adminToken, realmName, userId, roles) {
        // roles: [{ id, name }]
        await axios.post(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/users/${userId}/role-mappings/realm`,
            roles,
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        
        console.log(`✓ Realm roles assigned to user ${userId}`);
    },
    
    // Remove realm roles from user
    async removeRealmRoles(adminToken, realmName, userId, roles) {
        await axios.delete(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/users/${userId}/role-mappings/realm`,
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                },
                data: roles
            }
        );
        
        console.log(`✓ Realm roles removed from user ${userId}`);
    },
    
    // Get user consents
    async getUserConsents(adminToken, realmName, userId) {
        const response = await axios.get(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/users/${userId}/consents`,
            {
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        return response.data;
    },
    
    // Revoke user consent
    async revokeUserConsent(adminToken, realmName, userId, clientId) {
        await axios.delete(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/users/${userId}/consents/${clientId}`,
            {
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        console.log(`✓ Consent revoked for user ${userId} and client ${clientId}`);
    },
    
    // Disable/Enable user
    async setUserEnabled(adminToken, realmName, userId, enabled) {
        await this.updateUser(adminToken, realmName, userId, { enabled });
        console.log(`✓ User ${userId} ${enabled ? 'enabled' : 'disabled'}`);
    },
    
    // Count users
    async countUsers(adminToken, realmName) {
        const response = await axios.get(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/users/count`,
            {
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        return response.data;
    }
};
```

GROUP MANAGEMENT:

```javascript
// Complete group management
const KeycloakGroupManager = {
    // Create group
    async createGroup(adminToken, realmName, groupData) {
        const response = await axios.post(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/groups`,
            {
                name: groupData.name,
                path: groupData.path,
                attributes: groupData.attributes || {},
                realmRoles: groupData.realmRoles || [],
                clientRoles: groupData.clientRoles || {},
                subGroups: groupData.subGroups || []
            },
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        
        const location = response.headers.location;
        const groupId = location.substring(location.lastIndexOf('/') + 1);
        
        console.log(`✓ Group created with ID: ${groupId}`);
        return groupId;
    },
    
    // Get all groups
    async getGroups(adminToken, realmName, params = {}) {
        const queryParams = new URLSearchParams();
        
        if (params.search) queryParams.append('search', params.search);
        if (params.first !== undefined) queryParams.append('first', params.first);
        if (params.max !== undefined) queryParams.append('max', params.max);
        if (params.briefRepresentation !== undefined) {
            queryParams.append('briefRepresentation', params.briefRepresentation);
        }
        
        const response = await axios.get(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/groups?${queryParams}`,
            {
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        return response.data;
    },
    
    // Get group by ID
    async getGroup(adminToken, realmName, groupId) {
        const response = await axios.get(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/groups/${groupId}`,
            {
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        return response.data;
    },
    
    // Update group
    async updateGroup(adminToken, realmName, groupId, updates) {
        await axios.put(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/groups/${groupId}`,
            updates,
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        
        console.log(`✓ Group ${groupId} updated`);
    },
    
    // Delete group
    async deleteGroup(adminToken, realmName, groupId) {
        await axios.delete(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/groups/${groupId}`,
            {
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        console.log(`✓ Group ${groupId} deleted`);
    },
    
    // Get group members
    async getGroupMembers(adminToken, realmName, groupId, params = {}) {
        const queryParams = new URLSearchParams();
        
        if (params.first !== undefined) queryParams.append('first', params.first);
        if (params.max !== undefined) queryParams.append('max', params.max);
        
        const response = await axios.get(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/groups/${groupId}/members?${queryParams}`,
            {
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        return response.data;
    },
    
    // Create subgroup
    async createSubgroup(adminToken, realmName, parentGroupId, subgroupData) {
        const response = await axios.post(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/groups/${parentGroupId}/children`,
            {
                name: subgroupData.name,
                attributes: subgroupData.attributes || {}
            },
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        
        const location = response.headers.location;
        const subgroupId = location.substring(location.lastIndexOf('/') + 1);
        
        console.log(`✓ Subgroup created with ID: ${subgroupId}`);
        return subgroupId;
    },
    
    // Get group role mappings
    async getGroupRoleMappings(adminToken, realmName, groupId) {
        const response = await axios.get(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/groups/${groupId}/role-mappings`,
            {
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        return response.data;
    },
    
    // Assign realm roles to group
    async assignRealmRolesToGroup(adminToken, realmName, groupId, roles) {
        await axios.post(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/groups/${groupId}/role-mappings/realm`,
            roles,
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        
        console.log(`✓ Realm roles assigned to group ${groupId}`);
    }
};
```

AUTHORIZATION SERVICES (Fine-Grained Permissions):

```javascript
// Fine-grained authorization with Keycloak Authorization Services
const KeycloakAuthorizationServices = {
    // Enable authorization on client
    async enableAuthorization(adminToken, realmName, clientId) {
        // First, get client UUID
        const clients = await axios.get(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/clients?clientId=${clientId}`,
            {
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        const client = clients.data[0];
        
        // Enable authorization services
        await axios.put(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/clients/${client.id}`,
            {
                ...client,
                authorizationServicesEnabled: true,
                serviceAccountsEnabled: true
            },
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        
        console.log(`✓ Authorization services enabled for client ${clientId}`);
        return client.id;
    },
    
    // Create resource
    async createResource(adminToken, realmName, clientUuid, resource) {
        const response = await axios.post(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/clients/${clientUuid}/authz/resource-server/resource`,
            {
                name: resource.name,
                displayName: resource.displayName,
                type: resource.type,
                uris: resource.uris || [],
                scopes: resource.scopes || [],
                attributes: resource.attributes || {},
                ownerManagedAccess: resource.ownerManagedAccess || false
            },
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        
        console.log(`✓ Resource '${resource.name}' created`);
        return response.data;
    },
    
    // Create scope
    async createScope(adminToken, realmName, clientUuid, scope) {
        const response = await axios.post(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/clients/${clientUuid}/authz/resource-server/scope`,
            {
                name: scope.name,
                displayName: scope.displayName,
                iconUri: scope.iconUri
            },
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        
        console.log(`✓ Scope '${scope.name}' created`);
        return response.data;
    },
    
    // Create permission
    async createPermission(adminToken, realmName, clientUuid, permission) {
        const type = permission.type || 'resource'; // resource or scope
        
        const response = await axios.post(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/clients/${clientUuid}/authz/resource-server/permission/${type}`,
            {
                name: permission.name,
                description: permission.description,
                decisionStrategy: permission.decisionStrategy || 'UNANIMOUS',
                resources: permission.resources || [],
                scopes: permission.scopes || [],
                policies: permission.policies || []
            },
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        
        console.log(`✓ Permission '${permission.name}' created`);
        return response.data;
    },
    
    // Create policy (role-based)
    async createRolePolicy(adminToken, realmName, clientUuid, policy) {
        const response = await axios.post(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/clients/${clientUuid}/authz/resource-server/policy/role`,
            {
                name: policy.name,
                description: policy.description,
                logic: policy.logic || 'POSITIVE',
                roles: policy.roles // [{ id, required: true }]
            },
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        
        console.log(`✓ Role policy '${policy.name}' created`);
        return response.data;
    },
    
    // Create policy (user-based)
    async createUserPolicy(adminToken, realmName, clientUuid, policy) {
        const response = await axios.post(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/clients/${clientUuid}/authz/resource-server/policy/user`,
            {
                name: policy.name,
                description: policy.description,
                logic: policy.logic || 'POSITIVE',
                users: policy.users // ['user-id-1', 'user-id-2']
            },
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        
        console.log(`✓ User policy '${policy.name}' created`);
        return response.data;
    },
    
    // Create policy (time-based)
    async createTimePolicy(adminToken, realmName, clientUuid, policy) {
        const response = await axios.post(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/clients/${clientUuid}/authz/resource-server/policy/time`,
            {
                name: policy.name,
                description: policy.description,
                logic: policy.logic || 'POSITIVE',
                notBefore: policy.notBefore, // '2024-01-01 00:00:00'
                notOnOrAfter: policy.notOnOrAfter,
                dayMonth: policy.dayMonth,
                month: policy.month,
                year: policy.year,
                hour: policy.hour,
                minute: policy.minute
            },
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        
        console.log(`✓ Time policy '${policy.name}' created`);
        return response.data;
    },
    
    // Evaluate permissions
    async evaluatePermissions(accessToken, resource, scope) {
        try {
            const response = await axios.post(
                `${KEYCLOAK_URL}/realms/${REALM}/protocol/openid-connect/token`,
                new URLSearchParams({
                    grant_type: 'urn:ietf:params:oauth:grant-type:uma-ticket',
                    audience: 'myapp-api',
                    permission: `${resource}#${scope}`
                }),
                {
                    headers: {
                        'Authorization': `Bearer ${accessToken}`,
                        'Content-Type': 'application/x-www-form-urlencoded'
                    }
                }
            );
            
            return {
                granted: true,
                rpt: response.data.access_token // Requesting Party Token
            };
        } catch (error) {
            if (error.response?.status === 403) {
                return { granted: false };
            }
            throw error;
        }
    }
};
```

EVENTS AND AUDIT LOGGING:

```javascript
// Events and audit logging configuration
const KeycloakEventsManager = {
    // Enable events
    async enableEvents(adminToken, realmName) {
        await axios.put(
            `${KEYCLOAK_URL}/admin/realms/${realmName}`,
            {
                eventsEnabled: true,
                eventsExpiration: 259200, // 3 days
                eventsListeners: ['jboss-logging'],
                enabledEventTypes: [
                    'LOGIN',
                    'LOGIN_ERROR',
                    'LOGOUT',
                    'REGISTER',
                    'REGISTER_ERROR',
                    'UPDATE_EMAIL',
                    'UPDATE_PASSWORD',
                    'UPDATE_PROFILE',
                    'VERIFY_EMAIL',
                    'REMOVE_TOTP',
                    'UPDATE_TOTP',
                    'SEND_VERIFY_EMAIL',
                    'SEND_RESET_PASSWORD',
                    'RESET_PASSWORD',
                    'CODE_TO_TOKEN',
                    'REFRESH_TOKEN'
                ],
                adminEventsEnabled: true,
                adminEventsDetailsEnabled: true
            },
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        
        console.log('✓ Events enabled');
    },
    
    // Get events
    async getEvents(adminToken, realmName, params = {}) {
        const queryParams = new URLSearchParams();
        
        if (params.type) queryParams.append('type', params.type);
        if (params.client) queryParams.append('client', params.client);
        if (params.user) queryParams.append('user', params.user);
        if (params.dateFrom) queryParams.append('dateFrom', params.dateFrom);
        if (params.dateTo) queryParams.append('dateTo', params.dateTo);
        if (params.ipAddress) queryParams.append('ipAddress', params.ipAddress);
        if (params.first !== undefined) queryParams.append('first', params.first);
        if (params.max !== undefined) queryParams.append('max', params.max);
        
        const response = await axios.get(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/events?${queryParams}`,
            {
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        return response.data;
    },
    
    // Clear events
    async clearEvents(adminToken, realmName) {
        await axios.delete(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/events`,
            {
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        console.log('✓ Events cleared');
    },
    
    // Get admin events
    async getAdminEvents(adminToken, realmName, params = {}) {
        const queryParams = new URLSearchParams();
        
        if (params.operationTypes) {
            params.operationTypes.forEach(type => 
                queryParams.append('operationTypes', type)
            );
        }
        if (params.authRealm) queryParams.append('authRealm', params.authRealm);
        if (params.authClient) queryParams.append('authClient', params.authClient);
        if (params.authUser) queryParams.append('authUser', params.authUser);
        if (params.authIpAddress) queryParams.append('authIpAddress', params.authIpAddress);
        if (params.resourcePath) queryParams.append('resourcePath', params.resourcePath);
        if (params.dateFrom) queryParams.append('dateFrom', params.dateFrom);
        if (params.dateTo) queryParams.append('dateTo', params.dateTo);
        if (params.first !== undefined) queryParams.append('first', params.first);
        if (params.max !== undefined) queryParams.append('max', params.max);
        
        const response = await axios.get(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/admin-events?${queryParams}`,
            {
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        return response.data;
    },
    
    // Clear admin events
    async clearAdminEvents(adminToken, realmName) {
        await axios.delete(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/admin-events`,
            {
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        console.log('✓ Admin events cleared');
    },
    
    // Event listener webhook
    async setupEventWebhook(adminToken, realmName, webhookUrl) {
        // This requires custom event listener SPI implementation
        // Example of processing events in your application
        app.post('/keycloak/events', express.json(), async (req, res) => {
            const event = req.body;
            
            console.log('Received Keycloak event:', event);
            
            // Process event based on type
            switch (event.type) {
                case 'LOGIN':
                    await handleLoginEvent(event);
                    break;
                case 'LOGIN_ERROR':
                    await handleLoginErrorEvent(event);
                    break;
                case 'LOGOUT':
                    await handleLogoutEvent(event);
                    break;
                case 'REGISTER':
                    await handleRegisterEvent(event);
                    break;
                case 'UPDATE_PASSWORD':
                    await handlePasswordUpdateEvent(event);
                    break;
                default:
                    console.log('Unhandled event type:', event.type);
            }
            
            res.status(200).send();
        });
    }
};

// Event handler examples
async function handleLoginEvent(event) {
    // Track successful login
    await analytics.track({
        userId: event.userId,
        event: 'User Login',
        properties: {
            ipAddress: event.ipAddress,
            clientId: event.clientId,
            timestamp: new Date(event.time)
        }
    });
    
    // Send notification
    await notifications.send({
        userId: event.userId,
        type: 'login_alert',
        message: `New login from ${event.ipAddress}`
    });
}

async function handleLoginErrorEvent(event) {
    // Track failed login attempts
    const failedAttempts = await redis.incr(`login_failures:${event.userId}`);
    await redis.expire(`login_failures:${event.userId}`, 3600); // 1 hour
    
    // Alert on suspicious activity
    if (failedAttempts >= 5) {
        await security.alert({
            type: 'brute_force_attempt',
            userId: event.userId,
            ipAddress: event.ipAddress,
            attempts: failedAttempts
        });
    }
}
```

REALM IMPORT/EXPORT:

```javascript
// Realm import and export
const KeycloakRealmManager = {
    // Export realm
    async exportRealm(adminToken, realmName) {
        const response = await axios.get(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/partial-export?exportClients=true&exportGroupsAndRoles=true`,
            {
                headers: { 'Authorization': `Bearer ${adminToken}` }
            }
        );
        
        // Save to file
        const fs = require('fs');
        fs.writeFileSync(
            `${realmName}-export.json`,
            JSON.stringify(response.data, null, 2)
        );
        
        console.log(`✓ Realm exported to ${realmName}-export.json`);
        return response.data;
    },
    
    // Import realm
    async importRealm(adminToken, realmData) {
        await axios.post(
            `${KEYCLOAK_URL}/admin/realms`,
            realmData,
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        
        console.log(`✓ Realm imported: ${realmData.realm}`);
    },
    
    // Partial import (update existing realm)
    async partialImportRealm(adminToken, realmName, partialData) {
        await axios.post(
            `${KEYCLOAK_URL}/admin/realms/${realmName}/partialImport`,
            {
                ifResourceExists: 'SKIP', // or 'OVERWRITE'
                ...partialData
            },
            {
                headers: {
                    'Authorization': `Bearer ${adminToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        
        console.log(`✓ Partial import completed for realm ${realmName}`);
    },
    
    // Backup realm to S3
    async backupRealmToS3(adminToken, realmName, s3Bucket) {
        const realmData = await this.exportRealm(adminToken, realmName);
        
        const s3 = new AWS.S3();
        await s3.putObject({
            Bucket: s3Bucket,
            Key: `keycloak-backups/${realmName}/${Date.now()}.json`,
            Body: JSON.stringify(realmData, null, 2),
            ContentType: 'application/json',
            ServerSideEncryption: 'AES256'
        }).promise();
        
        console.log(`✓ Realm backed up to S3: ${s3Bucket}`);
    }
};
```

CUSTOM THEMES:

```javascript
// Custom theme development for Keycloak
/*
Directory structure:
themes/
└── custom-theme/
    ├── login/
    │   ├── theme.properties
    │   ├── login.ftl
    │   ├── register.ftl
    │   ├── resources/
    │   │   ├── css/
    │   │   │   └── login.css
    │   │   ├── js/
    │   │   │   └── login.js
    │   │   └── img/
    │   │       └── logo.png
    ├── account/
    │   ├── theme.properties
    │   └── account.ftl
    ├── admin/
    │   └── theme.properties
    └── email/
        ├── theme.properties
        └── html/
            └── email-verification.ftl
*/

// theme.properties for login theme
/*
parent=keycloak
import=common/keycloak

styles=css/login.css
stylesCommon=node_modules/@patternfly/patternfly/patternfly.min.css

meta=viewport==width=device-width,initial-scale=1
*/

// Custom login.ftl template example
/*
<#import "template.ftl" as layout>
<@layout.registrationLayout displayMessage=!messagesPerField.existsError('username','password') displayInfo=realm.password && realm.registrationAllowed && !registrationDisabled??; section>
    <#if section = "header">
        ${msg("loginAccountTitle")}
    <#elseif section = "form">
    <div id="kc-form">
      <div id="kc-form-wrapper">
        <form id="kc-form-login" onsubmit="login.disabled = true; return true;" action="${url.loginAction}" method="post">
            <div class="${properties.kcFormGroupClass!}">
                <label for="username" class="${properties.kcLabelClass!}">
                    ${msg("usernameOrEmail")}
                </label>

                <input tabindex="1" id="username" class="${properties.kcInputClass!}" name="username"
                       value="${(login.username!'')}" type="text" autofocus autocomplete="off"
                       aria-invalid="<#if messagesPerField.existsError('username','password')>true</#if>"
                />

                <#if messagesPerField.existsError('username','password')>
                    <span class="${properties.kcInputErrorMessageClass!}" aria-live="polite">
                        ${kcSanitize(messagesPerField.getFirstError('username','password'))?no_esc}
                    </span>
                </#if>
            </div>

            <div class="${properties.kcFormGroupClass!}">
                <label for="password" class="${properties.kcLabelClass!}">${msg("password")}</label>

                <input tabindex="2" id="password" class="${properties.kcInputClass!}" name="password"
                       type="password" autocomplete="off"
                       aria-invalid="<#if messagesPerField.existsError('username','password')>true</#if>"
                />
            </div>

            <div id="kc-form-buttons" class="${properties.kcFormGroupClass!}">
                <input type="hidden" id="id-hidden-input" name="credentialId" 
                       <#if auth.selectedCredential?has_content>value="${auth.selectedCredential}"</#if>/>
                <input tabindex="4" class="${properties.kcButtonClass!} ${properties.kcButtonPrimaryClass!} ${properties.kcButtonBlockClass!} ${properties.kcButtonLargeClass!}" 
                       name="login" id="kc-login" type="submit" value="${msg("doLogIn")}"/>
            </div>
        </form>
      </div>
    </div>
    </#if>
</@layout.registrationLayout>
*/

// Deploy custom theme
async function deployCustomTheme(adminToken, realmName, themeName) {
    // Update realm to use custom theme
    await axios.put(
        `${KEYCLOAK_URL}/admin/realms/${realmName}`,
        {
            loginTheme: themeName,
            accountTheme: themeName,
            adminTheme: themeName,
            emailTheme: themeName
        },
        {
            headers: {
                'Authorization': `Bearer ${adminToken}`,
                'Content-Type': 'application/json'
            }
        }
    );
    
    console.log(`✓ Custom theme '${themeName}' applied to realm ${realmName}`);
}
```

HIGH AVAILABILITY AND PRODUCTION DEPLOYMENT:

```bash
# Keycloak Cluster Setup with Kubernetes

# 1. Database (PostgreSQL with replication)
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: postgres-keycloak
spec:
  ports:
  - port: 5432
  selector:
    app: postgres-keycloak
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres-keycloak
spec:
  serviceName: postgres-keycloak
  replicas: 3
  selector:
    matchLabels:
      app: postgres-keycloak
  template:
    metadata:
      labels:
        app: postgres-keycloak
    spec:
      containers:
      - name: postgres
        image: postgres:15
        env:
        - name: POSTGRES_DB
          value: keycloak
        - name: POSTGRES_USER
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: username
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: password
        - name: PGDATA
          value: /var/lib/postgresql/data/pgdata
        ports:
        - containerPort: 5432
        volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
  - metadata:
      name: postgres-storage
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 50Gi
EOF

# 2. Keycloak Cluster Deployment
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: keycloak
  labels:
    app: keycloak
spec:
  ports:
  - name: http
    port: 8080
    targetPort: 8080
  - name: https
    port: 8443
    targetPort: 8443
  - name: jgroups
    port: 7600
    targetPort: 7600
  selector:
    app: keycloak
  type: ClusterIP
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: keycloak
  labels:
    app: keycloak
spec:
  serviceName: keycloak
  replicas: 3
  selector:
    matchLabels:
      app: keycloak
  template:
    metadata:
      labels:
        app: keycloak
    spec:
      containers:
      - name: keycloak
        image: quay.io/keycloak/keycloak:23.0
        args: ["start", "--cache-stack=kubernetes"]
        env:
        # Database
        - name: KC_DB
          value: postgres
        - name: KC_DB_URL_HOST
          value: postgres-keycloak
        - name: KC_DB_URL_DATABASE
          value: keycloak
        - name: KC_DB_USERNAME
          valueFrom:
            secretKeyRef:
              name: keycloak-db-secret
              key: username
        - name: KC_DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: keycloak-db-secret
              key: password
        
        # Hostname
        - name: KC_HOSTNAME
          value: auth.example.com
        - name: KC_HOSTNAME_STRICT: false
        - name: KC_HOSTNAME_STRICT_HTTPS
          value: "true"
        
        # Clustering
        - name: KC_CACHE
          value: ispn
        - name: KC_CACHE_STACK
          value: kubernetes
        - name: JAVA_OPTS_APPEND
          value: "-Djgroups.dns.query=keycloak.default.svc.cluster.local"
        
        # Proxy
        - name: KC_PROXY
          value: edge
        
        # Health
        - name: KC_HEALTH_ENABLED
          value: "true"
        - name: KC_METRICS_ENABLED
          value: "true"
        
        # Admin
        - name: KEYCLOAK_ADMIN
          valueFrom:
            secretKeyRef:
              name: keycloak-admin-secret
              key: username
        - name: KEYCLOAK_ADMIN_PASSWORD
          valueFrom:
            secretKeyRef:
              name: keycloak-admin-secret
              key: password
        
        ports:
        - name: http
          containerPort: 8080
        - name: https
          containerPort: 8443
        - name: jgroups
          containerPort: 7600
        
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 8080
          initialDelaySeconds: 60
          periodSeconds: 10
        
        livenessProbe:
          httpGet:
            path: /health/live
            port: 8080
          initialDelaySeconds: 90
          periodSeconds: 30
        
        resources:
          requests:
            cpu: 500m
            memory: 1Gi
          limits:
            cpu: 2000m
            memory: 2Gi
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: keycloak-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: StatefulSet
    name: keycloak
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: keycloak
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/backend-protocol: "HTTP"
    nginx.ingress.kubernetes.io/proxy-buffer-size: "128k"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - auth.example.com
    secretName: keycloak-tls
  rules:
  - host: auth.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: keycloak
            port:
              number: 8080
EOF

# 3. Monitoring with Prometheus
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ServiceMonitor
metadata:
  name: keycloak
  labels:
    app: keycloak
spec:
  selector:
    matchLabels:
      app: keycloak
  endpoints:
  - port: http
    path: /metrics
    interval: 30s
EOF
```

KEYCLOAK PERFORMANCE TUNING:

```javascript
// Performance optimization configuration
const performanceTuning = {
    // JVM settings
    jvmOptions: `
        -Xms2g -Xmx2g
        -XX:MetaspaceSize=256m
        -XX:MaxMetaspaceSize=512m
        -XX:+UseG1GC
        -XX:MaxGCPauseMillis=200
        -XX:ParallelGCThreads=4
        -XX:ConcGCThreads=2
        -XX:InitiatingHeapOccupancyPercent=45
        -Djava.net.preferIPv4Stack=true
        -Djboss.modules.system.pkgs=org.jboss.byteman
    `,
    
    // Database connection pool
    databaseConfig: {
        poolMinSize: 10,
        poolMaxSize: 50,
        poolPrefill: true,
        connectionTimeout: 5000,
        idleTimeout: 600000,
        maxLifetime: 1800000
    },
    
    // Cache configuration
    cacheConfig: {
        // Infinispan cache settings
        realms: {
            maxEntries: 10000,
            expiration: 3600000 // 1 hour
        },
        users: {
            maxEntries: 10000,
            expiration: 3600000
        },
        sessions: {
            maxEntries: 10000,
            expiration: 28800000 // 8 hours
        },
        authenticationSessions: {
            maxEntries: 5000,
            expiration: 1800000 // 30 minutes
        },
        authorization: {
            maxEntries: 1000,
            expiration: 3600000
        },
        keys: {
            maxEntries: 1000,
            expiration: 3600000
        }
    },
    
    // HTTP/S configuration
    httpConfig: {
        ioThreads: 8,
        workerThreads: 128,
        requestBufferSize: 16384,
        responseBufferSize: 16384
    }
};

// Monitoring queries
const monitoringQueries = {
    // Prometheus queries for Keycloak
    activeSessionsQuery: 'keycloak_sessions_active',
    loginRateQuery: 'rate(keycloak_logins[5m])',
    loginErrorsQuery: 'rate(keycloak_login_errors[5m])',
    dbConnectionsQuery: 'keycloak_db_connections',
    cacheHitRateQuery: 'rate(keycloak_cache_hits[5m]) / rate(keycloak_cache_accesses[5m])',
    responseTimeQuery: 'histogram_quantile(0.95, rate(keycloak_http_response_time_bucket[5m]))'
};
```

BULK OPERATIONS:

Efficient bulk user import and export via Admin API

```javascript
// bulk-operations.js

// BULK USER IMPORT
async function bulkImportUsers(admin, usersData) {
    console.log(`Starting bulk import of ${usersData.length} users...`);
    
    const results = {
        success: 0,
        failed: 0,
        errors: []
    };
    
    // Process in batches to avoid overwhelming the server
    const batchSize = 50;
    
    for (let i = 0; i < usersData.length; i += batchSize) {
        const batch = usersData.slice(i, i + batchSize);
        
        await Promise.allSettled(
            batch.map(async (userData) => {
                try {
                    const userId = await admin.createUser(userData);
                    
                    // Assign roles if specified
                    if (userData.roles) {
                        for (const role of userData.roles) {
                            await admin.assignRealmRole(userId, role);
                        }
                    }
                    
                    // Add to groups if specified
                    if (userData.groups) {
                        for (const groupId of userData.groups) {
                            await admin.addUserToGroup(userId, groupId);
                        }
                    }
                    
                    results.success++;
                } catch (error) {
                    results.failed++;
                    results.errors.push({
                        username: userData.username,
                        error: error.message
                    });
                }
            })
        );
        
        console.log(`Processed ${Math.min(i + batchSize, usersData.length)}/${usersData.length} users`);
    }
    
    console.log(`\nImport completed:`);
    console.log(`✓ Success: ${results.success}`);
    console.log(`✗ Failed: ${results.failed}`);
    
    if (results.errors.length > 0) {
        console.log(`\nErrors:`);
        results.errors.forEach(err => {
            console.log(`  - ${err.username}: ${err.error}`);
        });
    }
    
    return results;
}

// BULK USER EXPORT
async function bulkExportUsers(admin, options = {}) {
    console.log('Exporting users...');
    
    const allUsers = [];
    let first = 0;
    const max = 100;
    let hasMore = true;
    
    while (hasMore) {
        const users = await admin.searchUsers({
            first: first,
            max: max,
            ...options
        });
        
        // Get full details for each user
        for (const user of users) {
            const fullUser = await admin.getUserById(user.id);
            const roles = await admin.getUserRoles(user.id);
            const groups = await admin.getUserGroups(user.id);
            
            allUsers.push({
                ...fullUser,
                roles: roles.realmMappings?.map(r => r.name) || [],
                groups: groups.map(g => g.name)
            });
        }
        
        hasMore = users.length === max;
        first += max;
        
        console.log(`Exported ${allUsers.length} users so far...`);
    }
    
    console.log(`✓ Total users exported: ${allUsers.length}`);
    return allUsers;
}

// BULK USER UPDATE
async function bulkUpdateUsers(admin, updates) {
    console.log(`Updating ${updates.length} users...`);
    
    const results = { success: 0, failed: 0, errors: [] };
    
    for (const update of updates) {
        try {
            await admin.updateUser(update.userId, update.data);
            results.success++;
        } catch (error) {
            results.failed++;
            results.errors.push({
                userId: update.userId,
                error: error.message
            });
        }
    }
    
    console.log(`✓ Updated: ${results.success}`);
    console.log(`✗ Failed: ${results.failed}`);
    
    return results;
}

// BULK PASSWORD RESET
async function bulkPasswordReset(admin, userIds, sendEmail = true) {
    console.log(`Resetting passwords for ${userIds.length} users...`);
    
    const results = { success: 0, failed: 0 };
    
    for (const userId of userIds) {
        try {
            if (sendEmail) {
                await admin.sendPasswordResetEmail(userId);
            } else {
                // Generate temporary password
                const tempPassword = generateSecurePassword();
                await admin.resetPassword(userId, tempPassword, true);
                console.log(`User ${userId}: ${tempPassword}`);
            }
            results.success++;
        } catch (error) {
            results.failed++;
            console.error(`Failed for user ${userId}: ${error.message}`);
        }
    }
    
    console.log(`✓ Password resets sent: ${results.success}`);
    return results;
}

// IMPORT FROM CSV
async function importFromCSV(admin, csvFilePath) {
    const fs = require('fs');
    const csv = require('csv-parser');
    const users = [];
    
    return new Promise((resolve, reject) => {
        fs.createReadStream(csvFilePath)
            .pipe(csv())
            .on('data', (row) => {
                users.push({
                    username: row.username,
                    email: row.email,
                    firstName: row.firstName,
                    lastName: row.lastName,
                    password: row.password || generateSecurePassword(),
                    enabled: row.enabled !== 'false',
                    emailVerified: row.emailVerified === 'true',
                    roles: row.roles ? row.roles.split(';') : [],
                    attributes: row.department ? {
                        department: row.department,
                        employeeId: row.employeeId
                    } : {}
                });
            })
            .on('end', async () => {
                console.log(`CSV parsed: ${users.length} users found`);
                const results = await bulkImportUsers(admin, users);
                resolve(results);
            })
            .on('error', reject);
    });
}

// EXPORT TO CSV
async function exportToCSV(admin, outputPath) {
    const fs = require('fs');
    const { stringify } = require('csv-stringify');
    
    const users = await bulkExportUsers(admin);
    
    const csvData = users.map(user => ({
        id: user.id,
        username: user.username,
        email: user.email,
        firstName: user.firstName,
        lastName: user.lastName,
        enabled: user.enabled,
        emailVerified: user.emailVerified,
        roles: user.roles.join(';'),
        groups: user.groups.join(';'),
        department: user.attributes?.department?.[0] || '',
        employeeId: user.attributes?.employeeId?.[0] || ''
    }));
    
    stringify(csvData, { header: true }, (err, output) => {
        if (err) throw err;
        fs.writeFileSync(outputPath, output);
        console.log(`✓ Users exported to ${outputPath}`);
    });
}

function generateSecurePassword() {
    const length = 16;
    const charset = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789!@#$%^&*';
    let password = '';
    for (let i = 0; i < length; i++) {
        password += charset.charAt(Math.floor(Math.random() * charset.length));
    }
    return password;
}

// Usage Example
async function runBulkOperations() {
    const admin = new KeycloakAdminAPI('http://localhost:8080', 'myapp');
    await admin.authenticate('admin', 'admin123');
    
    // Import users from CSV
    await importFromCSV(admin, './users.csv');
    
    // Export all users to CSV
    await exportToCSV(admin, './exported-users.csv');
    
    // Bulk update enabled status
    const usersToDisable = await admin.searchUsers({ enabled: true, max: 100 });
    await bulkUpdateUsers(admin, usersToDisable.map(u => ({
        userId: u.id,
        data: { enabled: false }
    })));
    
    // Bulk password reset for specific users
    const userIds = ['user-id-1', 'user-id-2', 'user-id-3'];
    await bulkPasswordReset(admin, userIds, true);
}
```

REALM IMPORT/EXPORT:

Export and import complete realm configuration

```javascript
// realm-management.js

// EXPORT REALM
async function exportRealm(admin, realmName, options = {}) {
    try {
        const params = new URLSearchParams({
            exportClients: options.exportClients !== false,
            exportGroupsAndRoles: options.exportGroupsAndRoles !== false
        });
        
        const response = await axios.get(
            `${admin.baseUrl}/admin/realms/${realmName}/partial-export?${params}`,
            { headers: admin.getHeaders() }
        );
        
        console.log(`✓ Realm '${realmName}' exported`);
        return response.data;
    } catch (error) {
        console.error('Export failed:', error.response?.data || error.message);
        throw error;
    }
}

// IMPORT REALM
async function importRealm(admin, realmData) {
    try {
        await axios.post(
            `${admin.baseUrl}/admin/realms`,
            realmData,
            { headers: admin.getHeaders() }
        );
        console.log(`✓ Realm '${realmData.realm}' imported`);
        return true;
    } catch (error) {
        console.error('Import failed:', error.response?.data || error.message);
        throw error;
    }
}

// PARTIAL IMPORT (update existing realm)
async function partialImportRealm(admin, realmName, realmData, options = {}) {
    try {
        const importConfig = {
            ...realmData,
            ifResourceExists: options.ifResourceExists || 'SKIP' // SKIP, OVERWRITE, FAIL
        };
        
        await axios.post(
            `${admin.baseUrl}/admin/realms/${realmName}/partialImport`,
            importConfig,
            { headers: admin.getHeaders() }
        );
        
        console.log(`✓ Partial import completed for realm '${realmName}'`);
        return true;
    } catch (error) {
        console.error('Partial import failed:', error.response?.data || error.message);
        throw error;
    }
}

// BACKUP REALM TO FILE
async function backupRealm(admin, realmName, backupPath) {
    const fs = require('fs');
    
    const realmData = await exportRealm(admin, realmName, {
        exportClients: true,
        exportGroupsAndRoles: true
    });
    
    const backup = {
        timestamp: new Date().toISOString(),
        realm: realmName,
        data: realmData
    };
    
    fs.writeFileSync(backupPath, JSON.stringify(backup, null, 2));
    console.log(`✓ Realm backup saved to ${backupPath}`);
}

// RESTORE REALM FROM FILE
async function restoreRealm(admin, backupPath) {
    const fs = require('fs');
    
    const backup = JSON.parse(fs.readFileSync(backupPath, 'utf8'));
    
    console.log(`Restoring realm '${backup.realm}' from backup ${backup.timestamp}`);
    
    await importRealm(admin, backup.data);
}

// CLONE REALM
async function cloneRealm(admin, sourceRealmName, targetRealmName) {
    console.log(`Cloning realm '${sourceRealmName}' to '${targetRealmName}'...`);
    
    // Export source realm
    const realmData = await exportRealm(admin, sourceRealmName, {
        exportClients: true,
        exportGroupsAndRoles: true
    });
    
    // Change realm name
    realmData.realm = targetRealmName;
    realmData.id = targetRealmName;
    
    // Import as new realm
    await importRealm(admin, realmData);
    
    console.log(`✓ Realm cloned successfully`);
}
```

ADMIN CONSOLE vs REST API:

Comparison and use cases

```
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  ADMIN CONSOLE                      REST API                     │
│  ─────────────                      ────────                     │
│                                                                   │
│  Use Cases:                         Use Cases:                   │
│  • Manual configuration             • Automation                 │
│  • Testing setup                    • CI/CD pipelines            │
│  • Learning Keycloak                • Bulk operations            │
│  • One-time changes                 • Integration with tools     │
│  • Visual exploration               • Programmatic management    │
│                                                                   │
│  Pros:                              Pros:                        │
│  ✓ User-friendly UI                 ✓ Automation-friendly        │
│  ✓ No coding required               ✓ Scriptable                 │
│  ✓ Visual feedback                  ✓ Version controlled         │
│  ✓ Built-in validation              ✓ Bulk operations            │
│  ✓ Easy to explore                  ✓ Integration-ready          │
│                                                                   │
│  Cons:                              Cons:                        │
│  ✗ Manual process                   ✗ Requires coding            │
│  ✗ Not repeatable                   ✗ Steeper learning curve     │
│  ✗ Hard to version control          ✗ Need error handling        │
│  ✗ Time-consuming for bulk          ✗ Less visual feedback       │
│  ✗ Human error prone                ✗ Documentation required     │
│                                                                   │
│  BEST PRACTICE:                                                  │
│  Use Admin Console for:             Use REST API for:            │
│  • Initial setup & learning         • Production deployment      │
│  • Quick configuration changes      • Automated provisioning     │
│  • Testing features                 • User onboarding automation │
│  • Debugging issues                 • Backup & restore           │
│                                     • Multi-environment setup    │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘
```

KEYCLOAK BEST PRACTICES:

✓ Use PostgreSQL for production (not H2)
✓ Enable HTTPS/TLS everywhere
✓ Use secrets management (AWS Secrets Manager)
✓ Configure proper session timeouts
✓ Enable brute force protection
✓ Use password policies
✓ Enable email verification
✓ Configure SMTP for emails
✓ Use realms to separate environments
✓ Enable audit logging
✓ Regular backups of database
✓ Monitor with CloudWatch/Prometheus
✓ Use load balancer for high availability
✓ Enable auto-scaling
✓ Rotate admin credentials regularly
✓ Use service accounts for machine-to-machine
✓ Implement proper CORS policies
✓ Test token expiration handling
✓ Use refresh tokens properly
✓ Implement proper logout (including backchannel)
✓ Keep Keycloak updated

KEYCLOAK vs OTHER SOLUTIONS:

| Feature | Keycloak | Auth0 | Okta | AWS Cognito |
|---------|----------|-------|------|-------------|
| Cost | Free (OSS) | Paid | Paid | Pay-per-use |
| Self-hosted | ✓ | ✗ | ✗ | ✗ |
| SAML | ✓ | ✓ | ✓ | ✓ |
| OIDC | ✓ | ✓ | ✓ | ✓ |
| Social Login | ✓ | ✓ | ✓ | ✓ |
| User Federation | ✓ | Limited | ✓ | Limited |
| Customization | High | Medium | Medium | Low |
| Learning Curve | Medium | Low | Low | Low |
| Enterprise Ready | ✓ | ✓ | ✓ | ✓ |
```

---

**Part 1 Summary:**

✅ **Authentication** - Password-based, MFA, biometric, social login  
✅ **Authorization** - RBAC, ABAC, IAM policies and permissions  
✅ **Single Sign-On** - SAML, OIDC, enterprise SSO integration

**Next:** Chapter 7 Part 2 - JWT and Token-Based Security
