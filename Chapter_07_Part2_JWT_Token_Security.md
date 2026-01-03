# Chapter 7: Security
## Part 2: JWT and Token-Based Security

### Introduction to JWT

```
┌────────────────────────────────────────────────────────────────┐
│           JSON WEB TOKEN (JWT)                                  │
└────────────────────────────────────────────────────────────────┘

JWT = Self-contained token with user information

REAL-WORLD ANALOGY:

Concert Ticket:
├─ Contains info: Name, seat, date, venue
├─ Signed by venue (can't be forged)
├─ Self-contained (no need to check database)
├─ Can be verified independently
└─ Has expiration date

VS

Coat Check Ticket:
├─ Just a number
├─ Need to check with coat check to get coat
├─ Not self-contained
└─ Like session ID

JWT STRUCTURE:

JWT has 3 parts separated by dots (.)

Header.Payload.Signature

Example:
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiIxMjMiLCJlbWFpbCI6InVzZXJAZXhhbXBsZS5jb20iLCJpYXQiOjE2MzAwMDAwMDAsImV4cCI6MTYzMDA4NjQwMH0.5J7LyFMy9eHXeqTJqzJ5YV6J5lYlJ5lJ5lJ5lJ5lJ5

PART 1: HEADER (Base64 encoded)
{
  "alg": "HS256",      // Algorithm (HMAC SHA256)
  "typ": "JWT"         // Type
}

PART 2: PAYLOAD (Base64 encoded)
{
  "userId": "123",                    // Custom claim
  "email": "user@example.com",        // Custom claim
  "role": "admin",                    // Custom claim
  "iat": 1630000000,                  // Issued at
  "exp": 1630086400                   // Expires at
}

PART 3: SIGNATURE
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secret
)

HOW JWT WORKS:

1. USER LOGS IN
   ├─ Sends credentials
   └─ Server validates

2. SERVER CREATES JWT
   ├─ Creates header
   ├─ Creates payload with user info
   ├─ Signs with secret key
   └─ Returns JWT to client

3. CLIENT STORES JWT
   ├─ localStorage (easy, less secure)
   ├─ sessionStorage (cleared on close)
   └─ httpOnly cookie (most secure)

4. CLIENT SENDS JWT WITH REQUESTS
   Authorization: Bearer <JWT>

5. SERVER VALIDATES JWT
   ├─ Checks signature (not tampered)
   ├─ Checks expiration
   └─ Extracts user info from payload

JWT BENEFITS:

✓ Stateless (server doesn't store)
✓ Scalable (works across multiple servers)
✓ Self-contained (all info in token)
✓ Works across domains
✓ Mobile-friendly
✓ Reduces database queries

JWT DRAWBACKS:

✗ Can't revoke before expiration
✗ Larger than session ID
✗ Payload visible (base64 != encryption)
✗ Need to implement token refresh
✗ All services need shared secret

STANDARD CLAIMS (OPTIONAL):

iss: Issuer (who created token)
sub: Subject (user ID)
aud: Audience (who can use token)
exp: Expiration time
nbf: Not before (valid after this time)
iat: Issued at
jti: JWT ID (unique identifier)

CUSTOM CLAIMS:

You can add any data:
├─ userId
├─ email
├─ role
├─ permissions
└─ Any other needed info

WARNING: Don't put sensitive data in JWT!
The payload is NOT encrypted, just encoded.
Anyone can decode and read it.
```

### Implementing JWT

```
┌────────────────────────────────────────────────────────────────┐
│              JWT IMPLEMENTATION                                 │
└────────────────────────────────────────────────────────────────┘

BASIC JWT IMPLEMENTATION:

```javascript
const jwt = require('jsonwebtoken');
const bcrypt = require('bcrypt');

// Configuration
const JWT_SECRET = process.env.JWT_SECRET; // Keep secret!
const JWT_EXPIRES_IN = '1h'; // Token expires in 1 hour
const JWT_REFRESH_EXPIRES_IN = '7d'; // Refresh token expires in 7 days

// Generate access token
function generateAccessToken(user) {
    return jwt.sign(
        {
            userId: user.id,
            email: user.email,
            role: user.role
        },
        JWT_SECRET,
        { expiresIn: JWT_EXPIRES_IN }
    );
}

// Generate refresh token
function generateRefreshToken(user) {
    return jwt.sign(
        {
            userId: user.id,
            tokenType: 'refresh'
        },
        JWT_SECRET,
        { expiresIn: JWT_REFRESH_EXPIRES_IN }
    );
}

// Login endpoint
app.post('/api/auth/login', async (req, res) => {
    try {
        const { email, password } = req.body;
        
        // Find user
        const user = await db.users.findOne({ email });
        if (!user) {
            return res.status(401).json({ error: 'Invalid credentials' });
        }
        
        // Verify password
        const isValid = await bcrypt.compare(password, user.password);
        if (!isValid) {
            return res.status(401).json({ error: 'Invalid credentials' });
        }
        
        // Generate tokens
        const accessToken = generateAccessToken(user);
        const refreshToken = generateRefreshToken(user);
        
        // Store refresh token in database
        await db.refreshTokens.create({
            userId: user.id,
            token: refreshToken,
            expiresAt: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000)
        });
        
        res.json({
            accessToken,
            refreshToken,
            expiresIn: 3600, // 1 hour in seconds
            tokenType: 'Bearer',
            user: {
                id: user.id,
                email: user.email,
                name: user.name,
                role: user.role
            }
        });
    } catch (error) {
        console.error('Login error:', error);
        res.status(500).json({ error: 'Login failed' });
    }
});

// Verify JWT middleware
function authenticateToken(req, res, next) {
    // Get token from Authorization header
    const authHeader = req.headers['authorization'];
    const token = authHeader && authHeader.split(' ')[1]; // Bearer TOKEN
    
    if (!token) {
        return res.status(401).json({ error: 'Access token required' });
    }
    
    try {
        // Verify token
        const decoded = jwt.verify(token, JWT_SECRET);
        
        // Check if it's an access token (not refresh)
        if (decoded.tokenType === 'refresh') {
            return res.status(403).json({ error: 'Invalid token type' });
        }
        
        // Attach user info to request
        req.user = decoded;
        next();
    } catch (error) {
        if (error.name === 'TokenExpiredError') {
            return res.status(401).json({ 
                error: 'Token expired',
                expiredAt: error.expiredAt
            });
        }
        
        if (error.name === 'JsonWebTokenError') {
            return res.status(403).json({ error: 'Invalid token' });
        }
        
        return res.status(500).json({ error: 'Token verification failed' });
    }
}

// Refresh token endpoint
app.post('/api/auth/refresh', async (req, res) => {
    try {
        const { refreshToken } = req.body;
        
        if (!refreshToken) {
            return res.status(401).json({ error: 'Refresh token required' });
        }
        
        // Verify refresh token
        let decoded;
        try {
            decoded = jwt.verify(refreshToken, JWT_SECRET);
        } catch (error) {
            return res.status(403).json({ error: 'Invalid refresh token' });
        }
        
        // Check if it's a refresh token
        if (decoded.tokenType !== 'refresh') {
            return res.status(403).json({ error: 'Invalid token type' });
        }
        
        // Check if refresh token exists in database
        const storedToken = await db.refreshTokens.findOne({
            userId: decoded.userId,
            token: refreshToken
        });
        
        if (!storedToken) {
            return res.status(403).json({ error: 'Token not found or revoked' });
        }
        
        // Get user
        const user = await db.users.findById(decoded.userId);
        if (!user) {
            return res.status(404).json({ error: 'User not found' });
        }
        
        // Generate new access token
        const newAccessToken = generateAccessToken(user);
        
        res.json({
            accessToken: newAccessToken,
            expiresIn: 3600,
            tokenType: 'Bearer'
        });
    } catch (error) {
        console.error('Refresh error:', error);
        res.status(500).json({ error: 'Token refresh failed' });
    }
});

// Logout endpoint (revoke refresh token)
app.post('/api/auth/logout', authenticateToken, async (req, res) => {
    try {
        const { refreshToken } = req.body;
        
        if (refreshToken) {
            // Remove refresh token from database
            await db.refreshTokens.delete({
                userId: req.user.userId,
                token: refreshToken
            });
        }
        
        res.json({ message: 'Logged out successfully' });
    } catch (error) {
        console.error('Logout error:', error);
        res.status(500).json({ error: 'Logout failed' });
    }
});

// Protected route example
app.get('/api/profile', authenticateToken, async (req, res) => {
    try {
        const user = await db.users.findById(req.user.userId);
        
        if (!user) {
            return res.status(404).json({ error: 'User not found' });
        }
        
        res.json({
            id: user.id,
            email: user.email,
            name: user.name,
            role: user.role,
            createdAt: user.createdAt
        });
    } catch (error) {
        console.error('Profile error:', error);
        res.status(500).json({ error: 'Failed to fetch profile' });
    }
});
```

JWT VALIDATION FLOW:

```
┌─────────────────────────────────────────────────────────────┐
│                   JWT VALIDATION                             │
└─────────────────────────────────────────────────────────────┘

Client Request:
GET /api/profile
Authorization: Bearer eyJhbGci...

Server:
1. Extract token from header
   ├─ Check Authorization header exists
   ├─ Split "Bearer token"
   └─ Get token part

2. Verify signature
   ├─ Decode header and payload
   ├─ Recalculate signature using secret
   ├─ Compare with token's signature
   └─ If different → REJECT (tampered)

3. Check expiration
   ├─ Get 'exp' claim from payload
   ├─ Compare with current time
   └─ If expired → REJECT

4. Validate claims
   ├─ Check issuer (iss)
   ├─ Check audience (aud)
   └─ Check custom requirements

5. Extract user info
   ├─ Get userId from payload
   ├─ Get role from payload
   └─ Attach to request object

6. Continue to route handler
```

ADVANCED JWT FEATURES:

```javascript
// JWT with custom claims and validation
function generateAdvancedToken(user, options = {}) {
    const payload = {
        // Standard claims
        iss: 'https://api.myapp.com',           // Issuer
        sub: user.id,                            // Subject (user ID)
        aud: options.audience || 'myapp-api',   // Audience
        iat: Math.floor(Date.now() / 1000),     // Issued at
        nbf: Math.floor(Date.now() / 1000),     // Not before
        jti: generateUniqueId(),                 // JWT ID
        
        // Custom claims
        email: user.email,
        role: user.role,
        permissions: user.permissions,
        
        // Context
        ip: options.ip,
        userAgent: options.userAgent
    };
    
    return jwt.sign(payload, JWT_SECRET, {
        expiresIn: JWT_EXPIRES_IN,
        algorithm: 'HS256'
    });
}

// Advanced verification
function verifyAdvancedToken(token, options = {}) {
    try {
        const decoded = jwt.verify(token, JWT_SECRET, {
            issuer: 'https://api.myapp.com',
            audience: 'myapp-api',
            algorithms: ['HS256']
        });
        
        // Additional validation
        if (options.requireRole && decoded.role !== options.requireRole) {
            throw new Error('Insufficient role');
        }
        
        if (options.requirePermission && 
            !decoded.permissions.includes(options.requirePermission)) {
            throw new Error('Insufficient permissions');
        }
        
        // IP validation (optional, for sensitive operations)
        if (options.validateIp && decoded.ip !== options.currentIp) {
            throw new Error('IP address mismatch');
        }
        
        return decoded;
    } catch (error) {
        throw error;
    }
}

// Usage with advanced validation
app.delete('/api/users/:id', async (req, res) => {
    try {
        const token = req.headers.authorization?.split(' ')[1];
        
        const decoded = verifyAdvancedToken(token, {
            requireRole: 'admin',
            requirePermission: 'users:delete',
            validateIp: true,
            currentIp: req.ip
        });
        
        await db.users.delete(req.params.id);
        res.status(204).send();
    } catch (error) {
        res.status(403).json({ error: error.message });
    }
});
```

TOKEN ROTATION STRATEGY:

```javascript
// Automatic token rotation
class TokenManager {
    constructor() {
        this.accessTokenExpiry = '15m';  // Short lived
        this.refreshTokenExpiry = '7d';   // Long lived
    }
    
    async generateTokenPair(user) {
        const accessToken = jwt.sign(
            {
                userId: user.id,
                email: user.email,
                role: user.role,
                type: 'access'
            },
            JWT_SECRET,
            { expiresIn: this.accessTokenExpiry }
        );
        
        const refreshToken = jwt.sign(
            {
                userId: user.id,
                type: 'refresh',
                jti: generateUniqueId() // Track this token
            },
            JWT_SECRET,
            { expiresIn: this.refreshTokenExpiry }
        );
        
        // Store refresh token with metadata
        await db.refreshTokens.create({
            userId: user.id,
            tokenId: jwt.decode(refreshToken).jti,
            token: refreshToken,
            createdAt: new Date(),
            expiresAt: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000),
            lastUsed: new Date(),
            userAgent: user.userAgent,
            ip: user.ip
        });
        
        return { accessToken, refreshToken };
    }
    
    async rotateTokens(refreshToken) {
        // Verify refresh token
        let decoded;
        try {
            decoded = jwt.verify(refreshToken, JWT_SECRET);
        } catch (error) {
            throw new Error('Invalid refresh token');
        }
        
        if (decoded.type !== 'refresh') {
            throw new Error('Not a refresh token');
        }
        
        // Check if token exists and not revoked
        const storedToken = await db.refreshTokens.findOne({
            tokenId: decoded.jti,
            userId: decoded.userId
        });
        
        if (!storedToken) {
            // Token was revoked or doesn't exist
            // This might indicate token theft
            await this.revokeAllUserTokens(decoded.userId);
            throw new Error('Token not found - all tokens revoked');
        }
        
        // Update last used
        await db.refreshTokens.update(storedToken.id, {
            lastUsed: new Date()
        });
        
        // Get user
        const user = await db.users.findById(decoded.userId);
        
        // Generate new token pair
        const newTokens = await this.generateTokenPair(user);
        
        // Optionally revoke old refresh token (single-use)
        // await db.refreshTokens.delete(storedToken.id);
        
        return newTokens;
    }
    
    async revokeToken(tokenId) {
        await db.refreshTokens.delete({ tokenId });
    }
    
    async revokeAllUserTokens(userId) {
        await db.refreshTokens.deleteMany({ userId });
    }
    
    async getUserTokens(userId) {
        return await db.refreshTokens.find({ userId });
    }
}

const tokenManager = new TokenManager();

// Refresh endpoint with rotation
app.post('/api/auth/refresh', async (req, res) => {
    try {
        const { refreshToken } = req.body;
        
        const tokens = await tokenManager.rotateTokens(refreshToken);
        
        res.json({
            accessToken: tokens.accessToken,
            refreshToken: tokens.refreshToken,
            expiresIn: 900 // 15 minutes
        });
    } catch (error) {
        console.error('Refresh error:', error);
        res.status(403).json({ error: error.message });
    }
});

// Revoke specific token
app.delete('/api/auth/sessions/:tokenId', authenticateToken, async (req, res) => {
    try {
        await tokenManager.revokeToken(req.params.tokenId);
        res.json({ message: 'Session revoked' });
    } catch (error) {
        res.status(500).json({ error: 'Revocation failed' });
    }
});

// Revoke all tokens (logout all devices)
app.post('/api/auth/logout-all', authenticateToken, async (req, res) => {
    try {
        await tokenManager.revokeAllUserTokens(req.user.userId);
        res.json({ message: 'Logged out from all devices' });
    } catch (error) {
        res.status(500).json({ error: 'Logout failed' });
    }
});

// List active sessions
app.get('/api/auth/sessions', authenticateToken, async (req, res) => {
    try {
        const tokens = await tokenManager.getUserTokens(req.user.userId);
        
        const sessions = tokens.map(t => ({
            id: t.tokenId,
            createdAt: t.createdAt,
            lastUsed: t.lastUsed,
            expiresAt: t.expiresAt,
            userAgent: t.userAgent,
            ip: t.ip
        }));
        
        res.json({ sessions });
    } catch (error) {
        res.status(500).json({ error: 'Failed to fetch sessions' });
    }
});
```

JWT SECURITY BEST PRACTICES:

```javascript
// 1. Use strong secret
// WRONG: const JWT_SECRET = 'secret123';
// RIGHT: const JWT_SECRET = crypto.randomBytes(64).toString('hex');
// Store in environment variable!

// 2. Use short expiration for access tokens
const ACCESS_TOKEN_EXPIRY = '15m'; // Not '24h' or '7d'

// 3. Validate token on every request
// Don't trust client-side validation

// 4. Use HTTPS only
app.use((req, res, next) => {
    if (!req.secure && process.env.NODE_ENV === 'production') {
        return res.status(403).json({ error: 'HTTPS required' });
    }
    next();
});

// 5. Store tokens securely on client
// httpOnly cookie (best for web)
res.cookie('accessToken', token, {
    httpOnly: true,  // Prevents JavaScript access
    secure: true,    // HTTPS only
    sameSite: 'strict', // CSRF protection
    maxAge: 900000   // 15 minutes
});

// 6. Implement token blacklist for logout
const tokenBlacklist = new Set();

app.post('/api/auth/logout', authenticateToken, async (req, res) => {
    const token = req.headers.authorization.split(' ')[1];
    const decoded = jwt.decode(token);
    
    // Add to blacklist with expiration
    await redis.setex(
        `blacklist:${decoded.jti}`,
        decoded.exp - Math.floor(Date.now() / 1000),
        '1'
    );
    
    res.json({ message: 'Logged out' });
});

// Check blacklist in middleware
async function authenticateToken(req, res, next) {
    const token = req.headers.authorization?.split(' ')[1];
    
    if (!token) {
        return res.status(401).json({ error: 'Token required' });
    }
    
    try {
        const decoded = jwt.verify(token, JWT_SECRET);
        
        // Check blacklist
        const blacklisted = await redis.get(`blacklist:${decoded.jti}`);
        if (blacklisted) {
            return res.status(401).json({ error: 'Token revoked' });
        }
        
        req.user = decoded;
        next();
    } catch (error) {
        res.status(403).json({ error: 'Invalid token' });
    }
}

// 7. Rate limit authentication endpoints
const authLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    max: 5,
    message: 'Too many authentication attempts'
});

app.post('/api/auth/login', authLimiter, loginHandler);
app.post('/api/auth/refresh', authLimiter, refreshHandler);

// 8. Don't put sensitive data in JWT
// WRONG:
const token = jwt.sign({
    userId: user.id,
    password: user.password, // NEVER!
    ssn: user.ssn,           // NEVER!
    creditCard: user.cc      // NEVER!
}, JWT_SECRET);

// RIGHT:
const token = jwt.sign({
    userId: user.id,
    email: user.email,
    role: user.role
}, JWT_SECRET);

// 9. Validate JWT structure
function isValidJWTFormat(token) {
    const parts = token.split('.');
    if (parts.length !== 3) return false;
    
    try {
        JSON.parse(Buffer.from(parts[0], 'base64').toString());
        JSON.parse(Buffer.from(parts[1], 'base64').toString());
        return true;
    } catch {
        return false;
    }
}

// 10. Monitor for suspicious activity
async function detectSuspiciousActivity(userId, token) {
    const decoded = jwt.decode(token);
    const currentIp = req.ip;
    
    // Check for IP changes
    const lastIp = await redis.get(`user:${userId}:lastIp`);
    if (lastIp && lastIp !== currentIp) {
        await sendSecurityAlert(userId, 'IP address changed');
    }
    
    await redis.setex(`user:${userId}:lastIp`, 3600, currentIp);
    
    // Check for multiple concurrent sessions
    const activeSessions = await db.refreshTokens.count({ userId });
    if (activeSessions > 5) {
        await sendSecurityAlert(userId, 'Multiple active sessions');
    }
    
    // Log authentication event
    await db.auditLog.create({
        userId,
        action: 'token_verified',
        ip: currentIp,
        userAgent: req.headers['user-agent'],
        timestamp: new Date()
    });
}
```

JWT VS SESSION COMPARISON:

```
┌─────────────────────────────────────────────────────────────┐
│              JWT vs SESSION                                  │
└─────────────────────────────────────────────────────────────┘

SESSION-BASED:
┌─────────┐         ┌─────────┐         ┌─────────┐
│ Client  │         │ Server  │         │Database │
└────┬────┘         └────┬────┘         └────┬────┘
     │                   │                   │
     │ Login             │                   │
     ├──────────────────>│                   │
     │                   │ Store session     │
     │                   ├──────────────────>│
     │ Session ID        │                   │
     │<──────────────────┤                   │
     │                   │                   │
     │ Request + ID      │                   │
     ├──────────────────>│                   │
     │                   │ Lookup session    │
     │                   ├──────────────────>│
     │                   │ Session data      │
     │                   │<──────────────────┤
     │ Response          │                   │
     │<──────────────────┤                   │

JWT-BASED:
┌─────────┐         ┌─────────┐
│ Client  │         │ Server  │
└────┬────┘         └────┬────┘
     │                   │
     │ Login             │
     ├──────────────────>│
     │ JWT token         │
     │<──────────────────┤
     │                   │
     │ Request + JWT     │
     ├──────────────────>│
     │            Verify JWT
     │            (No DB lookup!)
     │ Response          │
     │<──────────────────┤

COMPARISON:

Storage:
├─ Session: Server stores state
└─ JWT: Client stores token (stateless)

Scalability:
├─ Session: Need shared session store
└─ JWT: Works across any server

Database:
├─ Session: Query on every request
└─ JWT: No query needed (faster)

Revocation:
├─ Session: Easy (delete from DB)
└─ JWT: Hard (need blacklist or short expiry)

Size:
├─ Session: Small ID (few bytes)
└─ JWT: Large token (hundreds of bytes)

Cross-domain:
├─ Session: Difficult (cookies)
└─ JWT: Easy (any header/storage)
```

JWT BEST PRACTICES SUMMARY:

✓ Use strong, random secret (64+ bytes)
✓ Short expiration for access tokens (15-60 minutes)
✓ Longer expiration for refresh tokens (7-30 days)
✓ Store refresh tokens in database
✓ Validate signature, expiration, and claims
✓ Use HTTPS only
✓ Store tokens in httpOnly cookies (web)
✓ Implement token rotation
✓ Use refresh token for getting new access token
✓ Implement blacklist for revocation
✓ Don't store sensitive data in JWT
✓ Add jti claim for tracking
✓ Rate limit authentication endpoints
✓ Log authentication events
✓ Monitor for suspicious activity
```

### OAuth 2.0 and OpenID Connect

```
┌────────────────────────────────────────────────────────────────┐
│                 OAUTH 2.0                                       │
└────────────────────────────────────────────────────────────────┘

OAuth 2.0 = Authorization framework
NOT for authentication (that's OpenID Connect)

REAL-WORLD ANALOGY:

Hotel Valet:
├─ You give valet your key (authorization)
├─ Valet can park car (limited permission)
├─ Valet can't open trunk (restricted)
├─ Valet can't keep car forever (expires)
└─ You can revoke key anytime

VS

OAuth:
├─ User authorizes app to access data
├─ App gets limited permissions
├─ App can't access everything
├─ Access token expires
└─ User can revoke anytime

OAUTH ROLES:

Resource Owner: User who owns the data
Client: Application wanting access
Authorization Server: Issues tokens (e.g., Google, Facebook)
Resource Server: API with protected data (e.g., Google Drive API)

OAUTH GRANT TYPES:

1. Authorization Code Flow (most common)
2. Implicit Flow (deprecated)
3. Client Credentials Flow
4. Resource Owner Password Flow
5. Device Code Flow

AUTHORIZATION CODE FLOW:

Most secure, used for web/mobile apps

```
┌──────────┐          ┌──────────┐          ┌──────────┐
│  User    │          │   App    │          │  OAuth   │
│ Browser  │          │ (Client) │          │ Provider │
└────┬─────┘          └────┬─────┘          └────┬─────┘
     │                     │                      │
     │ 1. Click "Login"    │                      │
     ├────────────────────>│                      │
     │                     │                      │
     │ 2. Redirect to OAuth provider              │
     │                     │ with client_id       │
     │<────────────────────┤                      │
     │                     │                      │
     │ 3. User authorizes app                     │
     ├────────────────────────────────────────────>│
     │                     │                      │
     │ 4. Redirect back with authorization code   │
     │<────────────────────────────────────────────┤
     │                     │                      │
     │ 5. Send code        │                      │
     ├────────────────────>│                      │
     │                     │ 6. Exchange code     │
     │                     │    for access token  │
     │                     ├─────────────────────>│
     │                     │                      │
     │                     │ 7. Access token      │
     │                     │<─────────────────────┤
     │                     │                      │
     │                     │ 8. Use token to      │
     │                     │    access API        │
     │                     ├─────────────────────>│
     │ 9. Return data      │                      │
     │<────────────────────┤                      │
```

IMPLEMENTING OAUTH 2.0 CLIENT:

```javascript
const axios = require('axios');
const crypto = require('crypto');

class OAuth2Client {
    constructor(config) {
        this.clientId = config.clientId;
        this.clientSecret = config.clientSecret;
        this.redirectUri = config.redirectUri;
        this.authorizationEndpoint = config.authorizationEndpoint;
        this.tokenEndpoint = config.tokenEndpoint;
        this.scope = config.scope || 'openid profile email';
    }
    
    // Step 1: Generate authorization URL
    getAuthorizationUrl(state) {
        const params = new URLSearchParams({
            client_id: this.clientId,
            redirect_uri: this.redirectUri,
            response_type: 'code',
            scope: this.scope,
            state: state || crypto.randomBytes(16).toString('hex')
        });
        
        return `${this.authorizationEndpoint}?${params.toString()}`;
    }
    
    // Step 2: Exchange authorization code for tokens
    async exchangeCodeForTokens(code) {
        try {
            const response = await axios.post(
                this.tokenEndpoint,
                new URLSearchParams({
                    grant_type: 'authorization_code',
                    code: code,
                    redirect_uri: this.redirectUri,
                    client_id: this.clientId,
                    client_secret: this.clientSecret
                }),
                {
                    headers: {
                        'Content-Type': 'application/x-www-form-urlencoded'
                    }
                }
            );
            
            return {
                accessToken: response.data.access_token,
                refreshToken: response.data.refresh_token,
                expiresIn: response.data.expires_in,
                tokenType: response.data.token_type,
                scope: response.data.scope
            };
        } catch (error) {
            console.error('Token exchange error:', error.response?.data);
            throw new Error('Failed to exchange code for tokens');
        }
    }
    
    // Step 3: Refresh access token
    async refreshAccessToken(refreshToken) {
        try {
            const response = await axios.post(
                this.tokenEndpoint,
                new URLSearchParams({
                    grant_type: 'refresh_token',
                    refresh_token: refreshToken,
                    client_id: this.clientId,
                    client_secret: this.clientSecret
                }),
                {
                    headers: {
                        'Content-Type': 'application/x-www-form-urlencoded'
                    }
                }
            );
            
            return {
                accessToken: response.data.access_token,
                refreshToken: response.data.refresh_token,
                expiresIn: response.data.expires_in
            };
        } catch (error) {
            console.error('Token refresh error:', error.response?.data);
            throw new Error('Failed to refresh token');
        }
    }
}

// Usage with Express
const oauthClient = new OAuth2Client({
    clientId: process.env.OAUTH_CLIENT_ID,
    clientSecret: process.env.OAUTH_CLIENT_SECRET,
    redirectUri: 'https://myapp.com/auth/callback',
    authorizationEndpoint: 'https://oauth-provider.com/authorize',
    tokenEndpoint: 'https://oauth-provider.com/token',
    scope: 'read write'
});

// Initiate OAuth flow
app.get('/auth/login', (req, res) => {
    const state = crypto.randomBytes(16).toString('hex');
    
    // Store state in session to validate callback
    req.session.oauthState = state;
    
    const authUrl = oauthClient.getAuthorizationUrl(state);
    res.redirect(authUrl);
});

// OAuth callback
app.get('/auth/callback', async (req, res) => {
    try {
        const { code, state } = req.query;
        
        // Validate state (CSRF protection)
        if (state !== req.session.oauthState) {
            return res.status(403).json({ error: 'Invalid state' });
        }
        
        // Exchange code for tokens
        const tokens = await oauthClient.exchangeCodeForTokens(code);
        
        // Store tokens
        req.session.accessToken = tokens.accessToken;
        req.session.refreshToken = tokens.refreshToken;
        
        res.redirect('/dashboard');
    } catch (error) {
        console.error('OAuth callback error:', error);
        res.status(500).json({ error: 'Authentication failed' });
    }
});
```

OAUTH 2.0 WITH GOOGLE:

```javascript
const { OAuth2Client } = require('google-auth-library');

const googleClient = new OAuth2Client(
    process.env.GOOGLE_CLIENT_ID,
    process.env.GOOGLE_CLIENT_SECRET,
    'http://localhost:3000/auth/google/callback'
);

// Generate auth URL
app.get('/auth/google', (req, res) => {
    const url = googleClient.generateAuthUrl({
        access_type: 'offline', // Get refresh token
        scope: [
            'https://www.googleapis.com/auth/userinfo.profile',
            'https://www.googleapis.com/auth/userinfo.email'
        ]
    });
    
    res.redirect(url);
});

// Handle callback
app.get('/auth/google/callback', async (req, res) => {
    try {
        const { code } = req.query;
        
        // Exchange code for tokens
        const { tokens } = await googleClient.getToken(code);
        googleClient.setCredentials(tokens);
        
        // Get user info
        const ticket = await googleClient.verifyIdToken({
            idToken: tokens.id_token,
            audience: process.env.GOOGLE_CLIENT_ID
        });
        
        const payload = ticket.getPayload();
        
        // Find or create user
        let user = await db.users.findOne({ email: payload.email });
        
        if (!user) {
            user = await db.users.create({
                email: payload.email,
                name: payload.name,
                avatar: payload.picture,
                googleId: payload.sub
            });
        }
        
        // Store tokens for future API calls
        await db.oauthTokens.upsert(user.id, {
            provider: 'google',
            accessToken: tokens.access_token,
            refreshToken: tokens.refresh_token,
            expiresAt: new Date(tokens.expiry_date)
        });
        
        // Generate JWT for our app
        const jwt = generateAccessToken(user);
        
        res.redirect(`/dashboard?token=${jwt}`);
    } catch (error) {
        console.error('Google OAuth error:', error);
        res.status(500).json({ error: 'Authentication failed' });
    }
});

// Use Google API with stored tokens
app.get('/api/google/drive/files', authenticateToken, async (req, res) => {
    try {
        const user = await db.users.findById(req.user.userId);
        const tokens = await db.oauthTokens.findOne({
            userId: user.id,
            provider: 'google'
        });
        
        if (!tokens) {
            return res.status(401).json({ error: 'Google not connected' });
        }
        
        // Check if token expired
        if (tokens.expiresAt < new Date()) {
            // Refresh token
            googleClient.setCredentials({
                refresh_token: tokens.refreshToken
            });
            
            const { credentials } = await googleClient.refreshAccessToken();
            
            // Update stored tokens
            await db.oauthTokens.update(tokens.id, {
                accessToken: credentials.access_token,
                expiresAt: new Date(credentials.expiry_date)
            });
            
            tokens.accessToken = credentials.access_token;
        }
        
        // Call Google Drive API
        const response = await axios.get(
            'https://www.googleapis.com/drive/v3/files',
            {
                headers: {
                    Authorization: `Bearer ${tokens.accessToken}`
                }
            }
        );
        
        res.json(response.data);
    } catch (error) {
        console.error('Google API error:', error);
        res.status(500).json({ error: 'Failed to fetch files' });
    }
});
```

OPENID CONNECT (OIDC):

OAuth 2.0 + Authentication layer

```
┌─────────────────────────────────────────────────────────────┐
│              OPENID CONNECT                                  │
└─────────────────────────────────────────────────────────────┘

OAuth 2.0: Authorization (what can app access?)
OpenID Connect: Authentication (who is the user?)

OIDC adds:
├─ ID Token (JWT with user info)
├─ UserInfo endpoint
├─ Standard claims (sub, name, email, etc.)
└─ Discovery endpoint

ID TOKEN STRUCTURE:

{
  // Standard claims
  "iss": "https://auth.example.com",  // Issuer
  "sub": "248289761001",               // Subject (user ID)
  "aud": "s6BhdRkqt3",                 // Audience (client ID)
  "exp": 1311281970,                   // Expiration
  "iat": 1311280970,                   // Issued at
  
  // Profile claims
  "name": "Jane Doe",
  "given_name": "Jane",
  "family_name": "Doe",
  "email": "jane@example.com",
  "email_verified": true,
  "picture": "https://example.com/jane.jpg"
}

OIDC FLOW:

Same as OAuth, but also get ID token
```

IMPLEMENTING OIDC:

```javascript
const { Issuer, generators } = require('openid-client');

async function setupOIDC() {
    // Discover OIDC provider
    const issuer = await Issuer.discover('https://accounts.google.com');
    
    console.log('Discovered issuer:', issuer.metadata);
    
    // Create client
    const client = new issuer.Client({
        client_id: process.env.OIDC_CLIENT_ID,
        client_secret: process.env.OIDC_CLIENT_SECRET,
        redirect_uris: ['http://localhost:3000/auth/callback'],
        response_types: ['code']
    });
    
    return { issuer, client };
}

let oidcClient;

// Initialize OIDC
(async () => {
    const { client } = await setupOIDC();
    oidcClient = client;
})();

// Login
app.get('/auth/login', (req, res) => {
    const codeVerifier = generators.codeVerifier();
    const codeChallenge = generators.codeChallenge(codeVerifier);
    const state = generators.state();
    const nonce = generators.nonce();
    
    // Store in session
    req.session.codeVerifier = codeVerifier;
    req.session.state = state;
    req.session.nonce = nonce;
    
    const authUrl = oidcClient.authorizationUrl({
        scope: 'openid email profile',
        code_challenge: codeChallenge,
        code_challenge_method: 'S256',
        state,
        nonce
    });
    
    res.redirect(authUrl);
});

// Callback
app.get('/auth/callback', async (req, res) => {
    try {
        const params = oidcClient.callbackParams(req);
        
        const tokenSet = await oidcClient.callback(
            'http://localhost:3000/auth/callback',
            params,
            {
                code_verifier: req.session.codeVerifier,
                state: req.session.state,
                nonce: req.session.nonce
            }
        );
        
        console.log('Access Token:', tokenSet.access_token);
        console.log('ID Token:', tokenSet.id_token);
        console.log('Refresh Token:', tokenSet.refresh_token);
        
        // Verify and decode ID token
        const claims = tokenSet.claims();
        console.log('User claims:', claims);
        
        // Get additional user info
        const userinfo = await oidcClient.userinfo(tokenSet.access_token);
        console.log('User info:', userinfo);
        
        // Find or create user
        let user = await db.users.findOne({ email: claims.email });
        
        if (!user) {
            user = await db.users.create({
                email: claims.email,
                name: claims.name,
                avatar: claims.picture,
                oidcSub: claims.sub,
                emailVerified: claims.email_verified
            });
        }
        
        // Generate JWT for our app
        const jwt = generateAccessToken(user);
        
        res.redirect(`/dashboard?token=${jwt}`);
    } catch (error) {
        console.error('OIDC callback error:', error);
        res.status(500).json({ error: 'Authentication failed' });
    }
});

// Refresh tokens
app.post('/auth/refresh', async (req, res) => {
    try {
        const { refreshToken } = req.body;
        
        const tokenSet = await oidcClient.refresh(refreshToken);
        
        res.json({
            accessToken: tokenSet.access_token,
            idToken: tokenSet.id_token,
            refreshToken: tokenSet.refresh_token,
            expiresIn: tokenSet.expires_in
        });
    } catch (error) {
        console.error('Refresh error:', error);
        res.status(403).json({ error: 'Refresh failed' });
    }
});
```

OAUTH/OIDC SECURITY BEST PRACTICES:

✓ Always validate state parameter (CSRF protection)
✓ Use PKCE (Proof Key for Code Exchange) for public clients
✓ Validate ID token signature and claims
✓ Use HTTPS for all OAuth flows
✓ Store tokens securely (encrypted)
✓ Implement token rotation
✓ Validate redirect URI
✓ Use short-lived access tokens
✓ Monitor for token theft
✓ Implement proper error handling
```

---

**Part 2 Summary:**

✅ **JWT Fundamentals** - Structure, generation, validation, and rotation  
✅ **Token Management** - Access/refresh tokens, blacklisting, session management  
✅ **OAuth 2.0** - Authorization code flow, client implementation  
✅ **OpenID Connect** - Authentication layer, ID tokens, userinfo

**Next:** Chapter 7 Part 3 - Encryption and Secrets Management
