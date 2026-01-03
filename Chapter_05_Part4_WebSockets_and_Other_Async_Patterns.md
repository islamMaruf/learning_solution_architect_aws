# Chapter 5: Asynchronous Communication and Messaging Systems
## Part 4: WebSockets and Other Async Patterns

### Introduction to WebSockets

```
┌────────────────────────────────────────────────────────────────┐
│              WEBSOCKETS                                         │
└────────────────────────────────────────────────────────────────┘

WEBSOCKET = Full-duplex, bidirectional communication protocol

PROBLEM WITH HTTP:

Traditional HTTP (Request-Response):

Client                          Server
  │────── Request ──────────────→│
  │                              │ Process
  │←────── Response ─────────────│
  │                              │
  │ Want updates? Send new request
  │────── Request ──────────────→│
  │←────── Response ─────────────│

Issues:
├─ Client must constantly poll (inefficient)
├─ High latency (new connection each time)
├─ Overhead (headers, handshake)
└─ Server can't push updates

WEBSOCKET SOLUTION:

Client                          Server
  │────── Upgrade Request ──────→│
  │←───── Upgrade Response ──────│
  │                              │
  ╞══════════════════════════════╡ Persistent connection
  │←────── Push ─────────────────│ Server initiates
  │────── Send ─────────────────→│ Client initiates
  │←────── Push ─────────────────│ Bidirectional
  │────── Send ─────────────────→│ Real-time
  │←────── Push ─────────────────│ Low overhead
  ╞══════════════════════════════╡

Benefits:
✓ Persistent connection (no reconnection overhead)
✓ Server can push to client (no polling)
✓ Full-duplex (both directions simultaneously)
✓ Low latency (< 10ms)
✓ Minimal overhead (no headers per message)

REAL-WORLD ANALOGY #1: Phone Call

HTTP (Request-Response):
├─ Like sending letters
├─ Send letter, wait for response
├─ Want update? Send another letter
└─ Slow, inefficient

WebSocket:
├─ Like phone call
├─ Establish connection once
├─ Both parties talk anytime
├─ Real-time conversation
└─ Fast, efficient

REAL-WORLD ANALOGY #2: Chat Room

HTTP Polling:
You: "Any new messages?" (every 5 seconds)
Server: "No"
You: "Any new messages?"
Server: "No"
You: "Any new messages?"
Server: "Yes, here's one"
(Wasteful, annoying)

WebSocket:
You: *connected to chat*
Server: *sends message when available*
Server: "New message from Alice"
You: *types and sends*
Server: *broadcasts to others*
(Natural, efficient)

WEBSOCKET USE CASES:

REAL-TIME CHAT:
├─ Messaging apps (WhatsApp, Slack)
├─ Customer support chat
├─ Gaming chat
└─ Instant updates

LIVE NOTIFICATIONS:
├─ Social media notifications
├─ Email alerts
├─ System alerts
└─ Breaking news

COLLABORATIVE EDITING:
├─ Google Docs
├─ Figma
├─ Code editors (Live Share)
└─ Multiple users edit simultaneously

LIVE DASHBOARDS:
├─ Stock tickers
├─ Sports scores
├─ Server monitoring
└─ Analytics dashboards

GAMING:
├─ Multiplayer games
├─ Real-time position updates
├─ Game state synchronization
└─ Low latency critical

LIVE FEEDS:
├─ Twitter feed
├─ Activity streams
├─ Live comments
└─ Real-time updates

FINANCIAL TRADING:
├─ Stock prices
├─ Order books
├─ Trade execution
└─ Market data

IOT DEVICE CONTROL:
├─ Smart home controls
├─ Sensor readings
├─ Device commands
└─ Status updates

WHEN NOT TO USE WEBSOCKETS:

✗ Simple request-response (use HTTP)
✗ Infrequent updates (use polling or Server-Sent Events)
✗ One-way communication (use SSE or long polling)
✗ Need guaranteed delivery (use message queues)
✗ Large data transfer (use HTTP/REST)
✗ Need message persistence (use Kafka/SQS)

WEBSOCKET vs HTTP:

┌──────────────────┬─────────────────┬─────────────────┐
│    FEATURE       │      HTTP       │   WEBSOCKET     │
├──────────────────┼─────────────────┼─────────────────┤
│ Connection       │ Per request     │ Persistent      │
├──────────────────┼─────────────────┼─────────────────┤
│ Direction        │ Client→Server   │ Bidirectional   │
├──────────────────┼─────────────────┼─────────────────┤
│ Server Push      │ No              │ Yes             │
├──────────────────┼─────────────────┼─────────────────┤
│ Overhead         │ High (headers)  │ Low             │
├──────────────────┼─────────────────┼─────────────────┤
│ Latency          │ Higher          │ Lower           │
├──────────────────┼─────────────────┼─────────────────┤
│ Use Case         │ Request-reply   │ Real-time       │
├──────────────────┼─────────────────┼─────────────────┤
│ Protocol         │ HTTP/1.1, HTTP/2│ WebSocket       │
├──────────────────┼─────────────────┼─────────────────┤
│ Port             │ 80/443          │ 80/443          │
└──────────────────┴─────────────────┴─────────────────┘
```

### WebSocket Protocol Fundamentals

```
┌────────────────────────────────────────────────────────────────┐
│              WEBSOCKET PROTOCOL                                 │
└────────────────────────────────────────────────────────────────┘

WEBSOCKET HANDSHAKE:

1. Client initiates upgrade request (HTTP):

GET /chat HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13

2. Server accepts:

HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=

3. Connection established - switch to WebSocket protocol

WEBSOCKET FRAMES:

After handshake, communication uses WebSocket frames:

Frame Structure:
┌─────────────────────────────────────┐
│ FIN | RSV | Opcode | Mask | Length │
├─────────────────────────────────────┤
│        Masking Key (if masked)      │
├─────────────────────────────────────┤
│        Payload Data                 │
└─────────────────────────────────────┘

Frame Types (Opcodes):
├─ 0x0: Continuation frame
├─ 0x1: Text frame (UTF-8)
├─ 0x2: Binary frame
├─ 0x8: Close frame
├─ 0x9: Ping frame (keepalive)
└─ 0xA: Pong frame (response to ping)

CONTROL FRAMES:

PING/PONG (Keepalive):
Client ──── Ping ──────→ Server
Client ←─── Pong ───────Server

Purpose:
├─ Check connection alive
├─ Prevent idle timeout
└─ Measure latency

CLOSE (Graceful shutdown):
Client ──── Close(1000) ─→ Server
Client ←─── Close(1000) ──Server
Connection closed

Close Codes:
├─ 1000: Normal closure
├─ 1001: Going away (page unload)
├─ 1002: Protocol error
├─ 1003: Unsupported data
├─ 1006: Abnormal closure
└─ 1011: Server error

MESSAGE FRAGMENTATION:

Large messages can be split:

Message: "Hello World"

Frame 1: FIN=0, Opcode=Text, Payload="Hello "
Frame 2: FIN=0, Opcode=Continuation, Payload="Wo"
Frame 3: FIN=1, Opcode=Continuation, Payload="rld"

Receiver reassembles: "Hello World"

SECURITY:

MASKING:
├─ Client→Server: Masked (prevents cache poisoning)
├─ Server→Client: Unmasked
└─ XOR operation with random key

WSS (WebSocket Secure):
├─ WebSocket over TLS/SSL
├─ wss:// (like https://)
├─ Encrypted communication
└─ Default port 443

AUTHENTICATION:
├─ Include token in initial HTTP request
├─ Validate during handshake
├─ Or send auth message after connection
└─ Server closes if unauthorized

SUBPROTOCOLS:
Negotiate application protocol:

Client: Sec-WebSocket-Protocol: chat, superchat
Server: Sec-WebSocket-Protocol: chat

Custom protocols for structured communication
```

### WebSocket Implementation (Node.js)

```
┌────────────────────────────────────────────────────────────────┐
│              WEBSOCKET SERVER (NODE.JS)                         │
└────────────────────────────────────────────────────────────────┘

USING WS LIBRARY:

npm install ws

// Basic WebSocket server
const WebSocket = require('ws');

const wss = new WebSocket.Server({ port: 8080 });

console.log('WebSocket server running on ws://localhost:8080');

wss.on('connection', (ws) => {
    console.log('New client connected');
    
    // Send welcome message
    ws.send('Welcome to the WebSocket server!');
    
    // Receive messages
    ws.on('message', (message) => {
        console.log('Received:', message);
        
        // Echo back
        ws.send(`Echo: ${message}`);
    });
    
    // Handle close
    ws.on('close', () => {
        console.log('Client disconnected');
    });
    
    // Handle errors
    ws.on('error', (error) => {
        console.error('WebSocket error:', error);
    });
});

CLIENT (BROWSER):

// Connect to WebSocket server
const ws = new WebSocket('ws://localhost:8080');

// Connection opened
ws.addEventListener('open', (event) => {
    console.log('Connected to server');
    ws.send('Hello Server!');
});

// Receive messages
ws.addEventListener('message', (event) => {
    console.log('Message from server:', event.data);
});

// Connection closed
ws.addEventListener('close', (event) => {
    console.log('Disconnected from server');
});

// Error handling
ws.addEventListener('error', (error) => {
    console.error('WebSocket error:', error);
});

// Send message
document.getElementById('sendBtn').addEventListener('click', () => {
    const input = document.getElementById('messageInput');
    ws.send(input.value);
    input.value = '';
});

CHAT ROOM IMPLEMENTATION:

// Server
const WebSocket = require('ws');

const wss = new WebSocket.Server({ port: 8080 });

// Store connected clients
const clients = new Set();

wss.on('connection', (ws) => {
    console.log('New client connected');
    clients.add(ws);
    
    // Notify others
    broadcast({
        type: 'user_joined',
        count: clients.size,
        timestamp: Date.now()
    }, ws);
    
    ws.on('message', (data) => {
        try {
            const message = JSON.parse(data);
            
            // Handle different message types
            switch (message.type) {
                case 'chat':
                    handleChatMessage(message, ws);
                    break;
                case 'typing':
                    handleTyping(message, ws);
                    break;
                default:
                    console.log('Unknown message type:', message.type);
            }
        } catch (error) {
            console.error('Error parsing message:', error);
        }
    });
    
    ws.on('close', () => {
        clients.delete(ws);
        console.log('Client disconnected');
        
        // Notify others
        broadcast({
            type: 'user_left',
            count: clients.size,
            timestamp: Date.now()
        });
    });
});

function handleChatMessage(message, sender) {
    const chatMessage = {
        type: 'chat',
        username: message.username,
        text: message.text,
        timestamp: Date.now()
    };
    
    // Broadcast to all clients
    broadcast(chatMessage);
}

function handleTyping(message, sender) {
    const typingNotification = {
        type: 'typing',
        username: message.username,
        isTyping: message.isTyping
    };
    
    // Broadcast to all except sender
    broadcast(typingNotification, sender);
}

function broadcast(message, excludeClient = null) {
    const data = JSON.stringify(message);
    
    clients.forEach((client) => {
        if (client !== excludeClient && client.readyState === WebSocket.OPEN) {
            client.send(data);
        }
    });
}

// Client
const ws = new WebSocket('ws://localhost:8080');

const username = prompt('Enter your username:');
const messagesDiv = document.getElementById('messages');
const messageInput = document.getElementById('messageInput');
const sendBtn = document.getElementById('sendBtn');

ws.addEventListener('open', () => {
    console.log('Connected to chat room');
});

ws.addEventListener('message', (event) => {
    const message = JSON.parse(event.data);
    
    switch (message.type) {
        case 'chat':
            displayMessage(message);
            break;
        case 'user_joined':
            displaySystemMessage(`User joined. ${message.count} users online.`);
            break;
        case 'user_left':
            displaySystemMessage(`User left. ${message.count} users online.`);
            break;
        case 'typing':
            displayTyping(message);
            break;
    }
});

function sendMessage() {
    const text = messageInput.value.trim();
    if (text) {
        ws.send(JSON.stringify({
            type: 'chat',
            username: username,
            text: text
        }));
        messageInput.value = '';
    }
}

sendBtn.addEventListener('click', sendMessage);

messageInput.addEventListener('keypress', (e) => {
    if (e.key === 'Enter') {
        sendMessage();
    }
});

// Typing indicator
let typingTimeout;
messageInput.addEventListener('input', () => {
    ws.send(JSON.stringify({
        type: 'typing',
        username: username,
        isTyping: true
    }));
    
    clearTimeout(typingTimeout);
    typingTimeout = setTimeout(() => {
        ws.send(JSON.stringify({
            type: 'typing',
            username: username,
            isTyping: false
        }));
    }, 1000);
});

function displayMessage(message) {
    const div = document.createElement('div');
    div.className = 'message';
    div.innerHTML = `
        <strong>${message.username}:</strong>
        <span>${message.text}</span>
        <small>${new Date(message.timestamp).toLocaleTimeString()}</small>
    `;
    messagesDiv.appendChild(div);
    messagesDiv.scrollTop = messagesDiv.scrollHeight;
}

function displaySystemMessage(text) {
    const div = document.createElement('div');
    div.className = 'system-message';
    div.textContent = text;
    messagesDiv.appendChild(div);
}

AUTHENTICATION:

// Server with authentication
const WebSocket = require('ws');
const jwt = require('jsonwebtoken');

const wss = new WebSocket.Server({ 
    port: 8080,
    verifyClient: (info, callback) => {
        // Extract token from query string
        const token = new URL(info.req.url, 'http://localhost').searchParams.get('token');
        
        if (!token) {
            callback(false, 401, 'Unauthorized');
            return;
        }
        
        try {
            // Verify JWT token
            const decoded = jwt.verify(token, process.env.JWT_SECRET);
            info.req.user = decoded;
            callback(true);
        } catch (error) {
            callback(false, 401, 'Invalid token');
        }
    }
});

wss.on('connection', (ws, req) => {
    const user = req.user;
    console.log(`User ${user.username} connected`);
    
    ws.user = user;
    
    ws.on('message', (data) => {
        const message = JSON.parse(data);
        // Include user info from authenticated session
        message.userId = user.id;
        message.username = user.username;
        
        broadcast(message);
    });
});

// Client with authentication
const token = localStorage.getItem('authToken');
const ws = new WebSocket(`ws://localhost:8080?token=${token}`);

HEARTBEAT (KEEPALIVE):

// Server with heartbeat
const WebSocket = require('ws');

const wss = new WebSocket.Server({ port: 8080 });

function heartbeat() {
    this.isAlive = true;
}

wss.on('connection', (ws) => {
    ws.isAlive = true;
    ws.on('pong', heartbeat);
    
    ws.on('message', (data) => {
        // Handle messages
    });
});

// Check alive every 30 seconds
const interval = setInterval(() => {
    wss.clients.forEach((ws) => {
        if (!ws.isAlive) {
            console.log('Terminating dead connection');
            return ws.terminate();
        }
        
        ws.isAlive = false;
        ws.ping();
    });
}, 30000);

wss.on('close', () => {
    clearInterval(interval);
});

RECONNECTION (CLIENT):

class ReconnectingWebSocket {
    constructor(url, options = {}) {
        this.url = url;
        this.reconnectDelay = options.reconnectDelay || 1000;
        this.maxReconnectDelay = options.maxReconnectDelay || 30000;
        this.reconnectAttempts = 0;
        this.messageQueue = [];
        
        this.connect();
    }
    
    connect() {
        this.ws = new WebSocket(this.url);
        
        this.ws.onopen = () => {
            console.log('Connected');
            this.reconnectAttempts = 0;
            
            // Send queued messages
            while (this.messageQueue.length > 0) {
                this.ws.send(this.messageQueue.shift());
            }
            
            if (this.onopen) this.onopen();
        };
        
        this.ws.onmessage = (event) => {
            if (this.onmessage) this.onmessage(event);
        };
        
        this.ws.onclose = () => {
            console.log('Disconnected, reconnecting...');
            this.reconnect();
        };
        
        this.ws.onerror = (error) => {
            console.error('WebSocket error:', error);
        };
    }
    
    reconnect() {
        this.reconnectAttempts++;
        
        const delay = Math.min(
            this.reconnectDelay * Math.pow(2, this.reconnectAttempts),
            this.maxReconnectDelay
        );
        
        console.log(`Reconnecting in ${delay}ms...`);
        
        setTimeout(() => {
            this.connect();
        }, delay);
    }
    
    send(data) {
        if (this.ws.readyState === WebSocket.OPEN) {
            this.ws.send(data);
        } else {
            // Queue message for when connection restored
            this.messageQueue.push(data);
        }
    }
}

// Usage
const ws = new ReconnectingWebSocket('ws://localhost:8080');

ws.onopen = () => {
    console.log('Connected to server');
};

ws.onmessage = (event) => {
    console.log('Received:', event.data);
};

ws.send('Hello');
```

### WebSocket with AWS API Gateway

```
┌────────────────────────────────────────────────────────────────┐
│              AWS API GATEWAY WEBSOCKETS                         │
└────────────────────────────────────────────────────────────────┘

AWS API GATEWAY WEBSOCKET API:

Fully managed WebSocket service
├─ Serverless (no server management)
├─ Auto-scaling
├─ Pay per message
└─ Lambda integration

ARCHITECTURE:

Clients ←→ API Gateway WebSocket ←→ Lambda Functions
                    ↓
                DynamoDB (store connections)

ROUTES:

$connect    - Client connects (authentication)
$disconnect - Client disconnects (cleanup)
$default    - Default route (catch-all)
custom      - Custom routes (send_message, join_room, etc.)

CONNECTION MANAGEMENT:

When client connects:
1. API Gateway assigns connectionId
2. Lambda stores connectionId in DynamoDB
3. Can now send messages to that connection

IMPLEMENTATION:

// 1. Create WebSocket API (AWS CLI)
aws apigatewayv2 create-api \
  --name chat-websocket \
  --protocol-type WEBSOCKET \
  --route-selection-expression '$request.body.action'

// 2. $connect Lambda (authentication & store connection)
exports.handler = async (event) => {
    const connectionId = event.requestContext.connectionId;
    
    // Authenticate (check query params or headers)
    const token = event.queryStringParameters?.token;
    if (!token) {
        return { statusCode: 401, body: 'Unauthorized' };
    }
    
    // Validate token
    const user = await validateToken(token);
    if (!user) {
        return { statusCode: 401, body: 'Invalid token' };
    }
    
    // Store connection
    const dynamodb = new AWS.DynamoDB.DocumentClient();
    await dynamodb.put({
        TableName: 'WebSocketConnections',
        Item: {
            connectionId: connectionId,
            userId: user.id,
            username: user.username,
            connectedAt: Date.now()
        }
    }).promise();
    
    return { statusCode: 200, body: 'Connected' };
};

// 3. $disconnect Lambda (cleanup)
exports.handler = async (event) => {
    const connectionId = event.requestContext.connectionId;
    
    // Remove connection
    const dynamodb = new AWS.DynamoDB.DocumentClient();
    await dynamodb.delete({
        TableName: 'WebSocketConnections',
        Key: { connectionId }
    }).promise();
    
    return { statusCode: 200, body: 'Disconnected' };
};

// 4. send_message Lambda (custom route)
exports.handler = async (event) => {
    const connectionId = event.requestContext.connectionId;
    const body = JSON.parse(event.body);
    
    // Get sender info
    const dynamodb = new AWS.DynamoDB.DocumentClient();
    const connection = await dynamodb.get({
        TableName: 'WebSocketConnections',
        Key: { connectionId }
    }).promise();
    
    const sender = connection.Item;
    
    // Build message
    const message = {
        type: 'chat',
        username: sender.username,
        text: body.text,
        timestamp: Date.now()
    };
    
    // Get all connections
    const connections = await dynamodb.scan({
        TableName: 'WebSocketConnections'
    }).promise();
    
    // Send to all connections
    const apiGateway = new AWS.ApiGatewayManagementApi({
        endpoint: `${event.requestContext.domainName}/${event.requestContext.stage}`
    });
    
    await Promise.all(connections.Items.map(async (conn) => {
        try {
            await apiGateway.postToConnection({
                ConnectionId: conn.connectionId,
                Data: JSON.stringify(message)
            }).promise();
        } catch (error) {
            if (error.statusCode === 410) {
                // Connection gone, remove from DB
                await dynamodb.delete({
                    TableName: 'WebSocketConnections',
                    Key: { connectionId: conn.connectionId }
                }).promise();
            }
        }
    }));
    
    return { statusCode: 200, body: 'Message sent' };
};

// 5. Client connection
const ws = new WebSocket('wss://abc123.execute-api.us-east-1.amazonaws.com/production?token=YOUR_TOKEN');

ws.onopen = () => {
    console.log('Connected');
    
    // Send message
    ws.send(JSON.stringify({
        action: 'send_message',
        text: 'Hello everyone!'
    }));
};

ws.onmessage = (event) => {
    const message = JSON.parse(event.data);
    console.log('Received:', message);
};

SENDING MESSAGES FROM BACKEND:

// Lambda function triggered by other events
exports.handler = async (event) => {
    // Get all connections
    const dynamodb = new AWS.DynamoDB.DocumentClient();
    const connections = await dynamodb.scan({
        TableName: 'WebSocketConnections'
    }).promise();
    
    // Broadcast message
    const apiGateway = new AWS.ApiGatewayManagementApi({
        endpoint: 'https://abc123.execute-api.us-east-1.amazonaws.com/production'
    });
    
    const message = {
        type: 'notification',
        text: 'System update available',
        timestamp: Date.now()
    };
    
    await Promise.all(connections.Items.map(conn =>
        apiGateway.postToConnection({
            ConnectionId: conn.connectionId,
            Data: JSON.stringify(message)
        }).promise().catch(error => {
            if (error.statusCode === 410) {
                // Clean up stale connection
                return dynamodb.delete({
                    TableName: 'WebSocketConnections',
                    Key: { connectionId: conn.connectionId }
                }).promise();
            }
        })
    ));
};

PRIVATE MESSAGING:

// Send to specific user
async function sendToUser(userId, message) {
    const dynamodb = new AWS.DynamoDB.DocumentClient();
    
    // Find user's connections (can have multiple tabs)
    const result = await dynamodb.query({
        TableName: 'WebSocketConnections',
        IndexName: 'UserIdIndex',
        KeyConditionExpression: 'userId = :userId',
        ExpressionAttributeValues: { ':userId': userId }
    }).promise();
    
    const apiGateway = new AWS.ApiGatewayManagementApi({
        endpoint: process.env.WEBSOCKET_ENDPOINT
    });
    
    await Promise.all(result.Items.map(conn =>
        apiGateway.postToConnection({
            ConnectionId: conn.connectionId,
            Data: JSON.stringify(message)
        }).promise()
    ));
}

ROOM-BASED MESSAGING:

// DynamoDB schema with rooms
{
    connectionId: 'abc123',
    userId: 'user456',
    roomId: 'room789',
    connectedAt: 1234567890
}

// Send to room
async function sendToRoom(roomId, message) {
    const dynamodb = new AWS.DynamoDB.DocumentClient();
    
    const result = await dynamodb.query({
        TableName: 'WebSocketConnections',
        IndexName: 'RoomIdIndex',
        KeyConditionExpression: 'roomId = :roomId',
        ExpressionAttributeValues: { ':roomId': roomId }
    }).promise();
    
    const apiGateway = new AWS.ApiGatewayManagementApi({
        endpoint: process.env.WEBSOCKET_ENDPOINT
    });
    
    await Promise.all(result.Items.map(conn =>
        apiGateway.postToConnection({
            ConnectionId: conn.connectionId,
            Data: JSON.stringify(message)
        }).promise()
    ));
}

AWS API GATEWAY WEBSOCKET PRICING:

CONNECTION MINUTES:
├─ $0.25 per million minutes
└─ Example: 1000 users × 60 min = 60,000 min = $0.015

MESSAGES:
├─ $1.00 per million messages
└─ Example: 100,000 messages = $0.10

Total for 1000 users, 1 hour, 100 messages each:
- Connection: $0.015
- Messages: $0.01
Total: ~$0.025

Much cheaper than managing EC2 instances!
```

### WebSocket vs Message Queues

```
┌────────────────────────────────────────────────────────────────┐
│         WEBSOCKET vs KAFKA/SQS/SNS                              │
└────────────────────────────────────────────────────────────────┘

COMPARISON:

┌──────────────────┬─────────────────┬─────────────────┐
│    FEATURE       │   WEBSOCKET     │ MESSAGE QUEUES  │
├──────────────────┼─────────────────┼─────────────────┤
│ Communication    │ Real-time       │ Asynchronous    │
├──────────────────┼─────────────────┼─────────────────┤
│ Latency          │ Very low (<10ms)│ Higher (100ms+) │
├──────────────────┼─────────────────┼─────────────────┤
│ Connection       │ Persistent      │ Connectionless  │
├──────────────────┼─────────────────┼─────────────────┤
│ Persistence      │ No (in-memory)  │ Yes (durable)   │
├──────────────────┼─────────────────┼─────────────────┤
│ Guaranteed       │ No              │ Yes             │
│ Delivery         │                 │                 │
├──────────────────┼─────────────────┼─────────────────┤
│ Message Order    │ Yes (per conn)  │ Yes (FIFO)      │
├──────────────────┼─────────────────┼─────────────────┤
│ Replay           │ No              │ Yes (Kafka)     │
├──────────────────┼─────────────────┼─────────────────┤
│ Retention        │ No              │ Yes             │
├──────────────────┼─────────────────┼─────────────────┤
│ Scalability      │ Limited         │ Very high       │
├──────────────────┼─────────────────┼─────────────────┤
│ State            │ Stateful        │ Stateless       │
├──────────────────┼─────────────────┼─────────────────┤
│ Use Case         │ Real-time UI    │ System decoup   │
└──────────────────┴─────────────────┴─────────────────┘

WHEN TO USE WEBSOCKETS:

✓ Real-time user interface updates
✓ Interactive applications (chat, games)
✓ Live dashboards and monitoring
✓ Collaborative editing
✓ Low latency critical (<100ms)
✓ Direct client-server communication
✓ Small number of concurrent connections (<10k)

Examples:
├─ Chat applications
├─ Live sports scores
├─ Stock tickers
├─ Online gaming
└─ Collaborative editing

WHEN TO USE MESSAGE QUEUES (Kafka/SQS/SNS):

✓ System decoupling
✓ Reliable message delivery needed
✓ Message persistence/replay required
✓ High throughput (millions/sec)
✓ Asynchronous processing acceptable
✓ Multiple consumers need same data
✓ Backend-to-backend communication

Examples:
├─ Order processing
├─ Email sending
├─ Data pipeline
├─ Event sourcing
└─ Microservices communication

HYBRID APPROACH:

Often, you use BOTH:

Architecture Example:

User Browser ←WebSocket→ API Server ←Kafka→ Backend Services
                                      ↓
                                   Database

Flow:
1. User action via WebSocket (instant feedback)
2. API server publishes to Kafka (reliable processing)
3. Backend services process (decoupled)
4. Results pushed via WebSocket (real-time update)

Example: Real-time Trading Platform

User ←WebSocket→ Trading API ←Kafka→ Order Service
                     ↓                    ↓
                 Live Price           Database
                  Updates

1. User places order via WebSocket (instant confirmation)
2. Order published to Kafka (guaranteed delivery)
3. Order service processes (with all guarantees)
4. Trade confirmation pushed via WebSocket (immediate notification)

Benefits:
✓ Real-time UI (WebSocket)
✓ Reliable processing (Kafka)
✓ Best of both worlds

DECISION MATRIX:

Need real-time (<100ms)? → WebSocket
Need guaranteed delivery? → Message Queue
Need both? → Hybrid (WebSocket + Queue)

User-facing? → WebSocket
Backend integration? → Message Queue

< 10k connections? → WebSocket
> 10k connections? → Message Queue (with WebSocket gateway)

Stateful interaction? → WebSocket
Stateless processing? → Message Queue

Transient data? → WebSocket
Persistent data? → Message Queue
```

### Other Async Patterns

```
┌────────────────────────────────────────────────────────────────┐
│         OTHER ASYNC COMMUNICATION PATTERNS                      │
└────────────────────────────────────────────────────────────────┘

1. SERVER-SENT EVENTS (SSE):

One-way server→client streaming

Client                          Server
  │────── HTTP Request ─────────→│
  │                              │
  │←────── Event Stream ─────────│ Persistent connection
  │←────── Event ────────────────│ Server pushes
  │←────── Event ────────────────│ One-way only
  │←────── Event ────────────────│

Use Cases:
├─ News feeds
├─ Live scores
├─ Server logs streaming
└─ Activity feeds

Advantages:
✓ Simpler than WebSocket
✓ Built-in reconnection
✓ HTTP-based (easy firewall)
✓ Event IDs (auto-resume)

Limitations:
✗ Server→Client only
✗ Text data only
✗ HTTP/2 limitations

Implementation:

// Server (Node.js)
const express = require('express');
const app = express();

app.get('/events', (req, res) => {
    res.setHeader('Content-Type', 'text/event-stream');
    res.setHeader('Cache-Control', 'no-cache');
    res.setHeader('Connection', 'keep-alive');
    
    // Send event every 2 seconds
    const interval = setInterval(() => {
        const data = {
            time: new Date().toISOString(),
            message: 'Server update'
        };
        
        res.write(`data: ${JSON.stringify(data)}\n\n`);
    }, 2000);
    
    // Cleanup on close
    req.on('close', () => {
        clearInterval(interval);
    });
});

app.listen(3000);

// Client (Browser)
const eventSource = new EventSource('/events');

eventSource.onmessage = (event) => {
    const data = JSON.parse(event.data);
    console.log('Received:', data);
};

eventSource.onerror = (error) => {
    console.error('SSE error:', error);
};

2. LONG POLLING:

Client polls, server holds request until data available

HTTP Polling (inefficient):
Client ──Request→ Server
Client ←─Response──Server (no data)
Wait 5 sec
Client ──Request→ Server
Client ←─Response──Server (no data)
(Wasteful)

Long Polling (efficient):
Client ──Request→ Server
                  Server waits...
                  Server waits...
                  Data available!
Client ←─Response──Server (with data)
Client ──Request→ Server (immediately)

Use Cases:
├─ Chat (before WebSocket)
├─ Notifications
└─ Legacy browser support

Implementation:

// Server
app.get('/poll', async (req, res) => {
    const timeout = 30000; // 30 sec
    const startTime = Date.now();
    
    // Check for new data every 1 second
    const checkInterval = setInterval(async () => {
        const data = await checkForNewData();
        
        if (data || (Date.now() - startTime) > timeout) {
            clearInterval(checkInterval);
            res.json({ data: data || null });
        }
    }, 1000);
});

// Client
async function longPoll() {
    while (true) {
        try {
            const response = await fetch('/poll');
            const result = await response.json();
            
            if (result.data) {
                handleData(result.data);
            }
            
            // Immediately poll again
        } catch (error) {
            // Wait before retry
            await sleep(5000);
        }
    }
}

3. HTTP/2 SERVER PUSH:

Server proactively pushes resources

Browser requests index.html
Server responds with:
├─ index.html
├─ PUSH: style.css (before browser requests it!)
├─ PUSH: script.js (before browser requests it!)
└─ PUSH: logo.png (before browser requests it!)

Use Cases:
├─ Web performance optimization
├─ Critical resource loading
└─ Reduce round-trips

Limitations:
✗ Complex to implement
✗ Cache management issues
✗ Being replaced by HTTP/3

4. GRAPHQL SUBSCRIPTIONS:

Real-time GraphQL updates

// Server (Apollo Server)
const { PubSub } = require('apollo-server');
const pubsub = new PubSub();

const typeDefs = `
  type Subscription {
    messageAdded: Message
  }
  
  type Message {
    id: ID!
    text: String!
    author: String!
  }
`;

const resolvers = {
  Subscription: {
    messageAdded: {
      subscribe: () => pubsub.asyncIterator(['MESSAGE_ADDED'])
    }
  },
  Mutation: {
    addMessage: (_, { text, author }) => {
      const message = { id: Date.now(), text, author };
      pubsub.publish('MESSAGE_ADDED', { messageAdded: message });
      return message;
    }
  }
};

// Client
import { useSubscription } from '@apollo/client';

const MESSAGE_SUBSCRIPTION = gql`
  subscription OnMessageAdded {
    messageAdded {
      id
      text
      author
    }
  }
`;

function ChatRoom() {
  const { data, loading } = useSubscription(MESSAGE_SUBSCRIPTION);
  
  // Auto-updates when new message
}

5. GRPC STREAMING:

Bidirectional RPC streaming

// .proto file
service Chat {
  rpc StreamChat(stream Message) returns (stream Message);
}

message Message {
  string text = 1;
  string author = 2;
}

// Server (Node.js)
function streamChat(call) {
  call.on('data', (message) => {
    console.log('Received:', message);
    
    // Broadcast to all clients
    broadcast(message);
  });
  
  call.on('end', () => {
    call.end();
  });
}

Use Cases:
├─ Microservices communication
├─ High-performance systems
└─ Language-agnostic APIs

COMPARISON:

┌──────────────┬──────────┬──────────┬──────────┬──────────┐
│   Pattern    │Direction │ Latency  │Complexity│Use Case  │
├──────────────┼──────────┼──────────┼──────────┼──────────┤
│ WebSocket    │ Bi-dir   │ Very Low │ Medium   │ Chat     │
├──────────────┼──────────┼──────────┼──────────┼──────────┤
│ SSE          │ Server→  │ Low      │ Low      │ Feeds    │
├──────────────┼──────────┼──────────┼──────────┼──────────┤
│ Long Poll    │ Client→  │ Medium   │ Low      │ Legacy   │
├──────────────┼──────────┼──────────┼──────────┼──────────┤
│ HTTP/2 Push  │ Server→  │ Low      │ High     │ Web      │
├──────────────┼──────────┼──────────┼──────────┼──────────┤
│ GraphQL Sub  │ Server→  │ Low      │ Medium   │ GraphQL  │
├──────────────┼──────────┼──────────┼──────────┼──────────┤
│ gRPC Stream  │ Bi-dir   │ Very Low │ High     │ Backend  │
└──────────────┴──────────┴──────────┴──────────┴──────────┘
```

### Real-World Example: Live Dashboard

```
┌────────────────────────────────────────────────────────────────┐
│         LIVE MONITORING DASHBOARD                               │
└────────────────────────────────────────────────────────────────┘

ARCHITECTURE:

┌──────────────┐
│  Servers     │ Generate metrics
│  (Many)      │
└──────┬───────┘
       ↓
┌──────────────┐
│   Kinesis    │ Stream metrics
│  Data Stream │
└──────┬───────┘
       ↓
┌──────────────┐
│   Lambda     │ Aggregate & process
│  (Consumer)  │
└──────┬───────┘
       ↓
┌──────────────┐
│   DynamoDB   │ Store latest metrics
└──────┬───────┘
       ↓
┌──────────────┐
│   Lambda     │ WebSocket handler
│  (WebSocket) │
└──────┬───────┘
       ↓
┌──────────────────────────┐
│  API Gateway WebSocket   │
└──────┬───────────────────┘
       ↓
┌──────────────┐
│  Dashboard   │ Live updates
│  (Browser)   │
└──────────────┘

IMPLEMENTATION:

// 1. Server sends metrics to Kinesis
const AWS = require('aws-sdk');
const kinesis = new AWS.Kinesis();

setInterval(async () => {
    const metrics = {
        serverId: process.env.SERVER_ID,
        timestamp: Date.now(),
        cpu: getCPUUsage(),
        memory: getMemoryUsage(),
        requests: getRequestCount()
    };
    
    await kinesis.putRecord({
        StreamName: 'server-metrics',
        Data: JSON.stringify(metrics),
        PartitionKey: metrics.serverId
    }).promise();
}, 5000); // Every 5 seconds

// 2. Lambda processes metrics
exports.handler = async (event) => {
    const dynamodb = new AWS.DynamoDB.DocumentClient();
    
    for (const record of event.Records) {
        const data = JSON.parse(
            Buffer.from(record.kinesis.data, 'base64').toString()
        );
        
        // Store latest metrics
        await dynamodb.put({
            TableName: 'ServerMetrics',
            Item: {
                serverId: data.serverId,
                timestamp: data.timestamp,
                cpu: data.cpu,
                memory: data.memory,
                requests: data.requests,
                ttl: Math.floor(Date.now() / 1000) + 3600 // 1 hour TTL
            }
        }).promise();
        
        // Check thresholds and alert
        if (data.cpu > 80) {
            await sendAlert(data.serverId, 'High CPU usage');
        }
        
        // Broadcast to connected dashboards
        await broadcastMetrics(data);
    }
};

// 3. Broadcast via WebSocket
async function broadcastMetrics(metrics) {
    const dynamodb = new AWS.DynamoDB.DocumentClient();
    
    // Get all dashboard connections
    const connections = await dynamodb.scan({
        TableName: 'WebSocketConnections'
    }).promise();
    
    const apiGateway = new AWS.ApiGatewayManagementApi({
        endpoint: process.env.WEBSOCKET_ENDPOINT
    });
    
    const message = JSON.stringify({
        type: 'metrics_update',
        data: metrics
    });
    
    await Promise.all(connections.Items.map(conn =>
        apiGateway.postToConnection({
            ConnectionId: conn.connectionId,
            Data: message
        }).promise().catch(error => {
            if (error.statusCode === 410) {
                // Remove stale connection
                return dynamodb.delete({
                    TableName: 'WebSocketConnections',
                    Key: { connectionId: conn.connectionId }
                }).promise();
            }
        })
    ));
}

// 4. Dashboard (React)
import React, { useEffect, useState } from 'react';

function Dashboard() {
    const [metrics, setMetrics] = useState({});
    const [ws, setWs] = useState(null);
    
    useEffect(() => {
        // Connect WebSocket
        const websocket = new WebSocket(
            'wss://abc123.execute-api.us-east-1.amazonaws.com/production'
        );
        
        websocket.onopen = () => {
            console.log('Connected to metrics stream');
        };
        
        websocket.onmessage = (event) => {
            const message = JSON.parse(event.data);
            
            if (message.type === 'metrics_update') {
                setMetrics(prev => ({
                    ...prev,
                    [message.data.serverId]: message.data
                }));
            }
        };
        
        websocket.onerror = (error) => {
            console.error('WebSocket error:', error);
        };
        
        websocket.onclose = () => {
            console.log('Disconnected, reconnecting...');
            // Implement reconnection logic
        };
        
        setWs(websocket);
        
        return () => {
            websocket.close();
        };
    }, []);
    
    return (
        <div className="dashboard">
            <h1>Server Monitoring Dashboard</h1>
            
            {Object.values(metrics).map(server => (
                <ServerCard key={server.serverId} data={server} />
            ))}
        </div>
    );
}

function ServerCard({ data }) {
    return (
        <div className="server-card">
            <h3>{data.serverId}</h3>
            <div className="metric">
                <label>CPU:</label>
                <ProgressBar value={data.cpu} max={100} />
                <span>{data.cpu}%</span>
            </div>
            <div className="metric">
                <label>Memory:</label>
                <ProgressBar value={data.memory} max={100} />
                <span>{data.memory}%</span>
            </div>
            <div className="metric">
                <label>Requests/sec:</label>
                <span>{data.requests}</span>
            </div>
            <div className="timestamp">
                Last update: {new Date(data.timestamp).toLocaleTimeString()}
            </div>
        </div>
    );
}

BENEFITS:

✓ Real-time updates (< 1 second latency)
✓ Scalable (handles thousands of servers)
✓ Cost-effective (serverless, pay-per-use)
✓ Reliable (Kinesis guarantees delivery)
✓ Persistent (metrics stored in DynamoDB)
✓ Observable (all events logged)

COST ESTIMATE:

100 servers, 1000 dashboard users:

Kinesis:
- 100 servers × 12 metrics/min × 60 min × 24 hours = 1.7M records/day
- 50 shards: $540/month

Lambda:
- Metrics processing: $50/month
- WebSocket handlers: $30/month

API Gateway WebSocket:
- 1000 users × 8 hours/day × 30 days = 240K connection-minutes: $0.06
- Messages: minimal

DynamoDB:
- 100 items, 1 GB: $0.25/month

Total: ~$620/month

Compare to: EC2 instances for WebSocket = $500+/month (just 2 servers)
Plus: No ops overhead!
```

---

## Chapter 5 Complete! Summary

You've completed Chapter 5 on Asynchronous Communication and Messaging Systems:

**Key Takeaways:**

✅ **Apache Kafka** provides distributed event streaming with topics and partitions  
✅ **Stream processing** handles unbounded data in real-time vs batch  
✅ **AWS Kinesis** offers managed streaming with auto-scaling  
✅ **SQS** provides reliable message queues for decoupling  
✅ **SNS** enables pub/sub with fanout to multiple subscribers  
✅ **EventBridge** offers advanced event routing with pattern matching  
✅ **WebSockets** enable full-duplex, real-time communication  
✅ **Choose WebSocket** for user-facing real-time features  
✅ **Choose message queues** for backend integration and reliability  
✅ **Hybrid approach** combines both for best results

**Technology Selection Guide:**
- **Real-time UI** → WebSocket
- **System decoupling** → SQS/SNS
- **Event streaming** → Kafka/Kinesis
- **Complex routing** → EventBridge
- **One-way push** → Server-Sent Events

**Next Chapter:**
- Chapter 6: Architectural Styles and Microservices
