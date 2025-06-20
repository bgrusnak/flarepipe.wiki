# How FlarePipe Works

Understanding FlarePipe's architecture will help you use it more effectively and troubleshoot issues when they arise.

## Overview

FlarePipe uses a **queue-based tunnel architecture** where:
1. Public requests are received by a Cloudflare Worker
2. Requests are queued in memory and assigned unique IDs
3. Local clients poll for new requests using long-polling
4. Clients proxy requests to local services and return responses
5. Responses are sent back through the tunnel to the original requester

## Architecture Diagram

```
┌─────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Internet  │    │   Cloudflare    │    │  Your Machine   │
│   Request   │───▶│     Worker      │───▶│  (Client App)   │
└─────────────┘    │  (FlarePipe     │    │                 │
                   │   Server)       │    │ ┌─────────────┐ │
┌─────────────┐    │                 │    │ │Local Service│ │
│   Internet  │◀───│ ┌─────────────┐ │◀───│ │ :3000       │ │
│   Response  │    │ │Request Queue│ │    │ └─────────────┘ │
└─────────────┘    │ └─────────────┘ │    └─────────────────┘
                   └─────────────────┘
```

## Components

### 1. Cloudflare Worker (Server)

The server component runs on Cloudflare's edge network and handles:

#### **Tunnel Manager**
- Registers and manages active tunnels
- Routes incoming requests to appropriate tunnels
- Manages tunnel lifecycle and cleanup

#### **Request Queue**
- Buffers incoming HTTP requests in memory
- Assigns unique IDs to each request
- Provides long-polling endpoints for clients
- Handles request timeouts and cleanup

#### **Response Builder**
- Converts tunnel client responses back to HTTP responses
- Handles binary content encoding/decoding
- Manages response headers and status codes

### 2. Local Client

The client component runs on your machine and handles:

#### **Poller**
- Continuously polls the server for new requests
- Uses multiple concurrent connections for high throughput
- Handles connection failures with exponential backoff

#### **Worker Pool**
- Processes multiple requests concurrently
- Manages request timeouts and errors
- Provides backpressure control

#### **Route Matcher**
- Matches incoming requests to local services
- Supports path-based routing rules
- Prioritizes more specific routes

## Request Flow

Let's trace a complete request through the system:

### 1. Request Arrival
```
User makes request: GET https://flarepipe.myclientname.workers.dev/api/users
```

The request hits Cloudflare's edge network and is routed to your Worker.

### 2. Tunnel Resolution
```javascript
// Server finds matching tunnel
const tunnel = tunnelManager.findTunnelByPath('/api/users');
// Returns tunnel with rule: { port: 3000, path: '/api' }
```

### 3. Request Serialization
```javascript
// Server converts HTTP request to data structure
const requestData = {
  id: 'req_abc123',
  method: 'GET',
  path: '/api/users',
  query: '',
  headers: { 'user-agent': '...', 'host': '...' },
  body: '',
  timestamp: 1640995200000
};
```

### 4. Request Queuing
```javascript
// Server queues request and waits for response
const response = await requestQueue.queueRequest(tunnel.id, requestData, 30000);
```

### 5. Client Polling
```javascript
// Client polls server for new requests
const request = await poller.pollOnce();
// Returns the serialized request data
```

### 6. Local Proxying
```javascript
// Client forwards to local service
const response = await fetch('http://localhost:3000/api/users', {
  method: 'GET',
  headers: { /* original headers */ }
});
```

### 7. Response Return
```javascript
// Client sends response back to server
await poller.sendResponse('req_abc123', {
  status: 200,
  headers: { 'content-type': 'application/json' },
  body: '{"users": [...]}'
});
```

### 8. Response Delivery
```javascript
// Server converts response back to HTTP and returns to user
const httpResponse = await responseBuilder.buildResponse(response);
return httpResponse;
```

## Path Routing Logic

FlarePipe uses **prefix matching** without path rewriting:

```javascript
// Example configuration
forward_rules: [
  { port: 3001, path: '/api/v1' },   // Most specific
  { port: 3002, path: '/api' },      // Less specific  
  { port: 3000, path: '/' }          // Catch-all
]

// Request: /api/v1/users
// Matches: { port: 3001, path: '/api/v1' }
// Proxies to: http://localhost:3001/api/v1/users
```

The original path is **preserved completely** - there's no path stripping or rewriting.

## Long Polling Mechanism

FlarePipe uses long-polling to minimize latency:

```javascript
// Client continuously polls with 30-second timeout
while (isRunning) {
  const request = await waitForRequest(tunnelId, 30000);
  
  if (request) {
    // Process request immediately
    processRequest(request);
  } else {
    // No request available, poll again
    continue;
  }
}
```

This approach provides:
- **Low latency** - requests are processed immediately when they arrive
- **Efficient** - no constant polling when there are no requests
- **Reliable** - handles network interruptions gracefully

## Concurrency Model

### Server Side
- **Single Worker instance** handles all requests
- **In-memory queues** store pending requests per tunnel
- **100 request limit** per tunnel queue to prevent memory issues

### Client Side
- **Multiple polling workers** (default: 16) fetch requests concurrently
- **Worker pool** processes requests in parallel
- **Backpressure control** prevents overload

## Memory Management

### Request Lifecycle
1. **Request arrives** → Added to tunnel queue
2. **Client polls** → Request removed from queue
3. **Response sent** → Request data cleaned up
4. **Timeout reached** → Request automatically cleaned up

### Automatic Cleanup
```javascript
// Cleanup runs every minute
setInterval(() => {
  // Remove expired requests
  cleanupExpiredRequests();
  
  // Remove inactive tunnels  
  cleanupInactiveTunnels();
}, 60000);
```

## Security Model

### Authentication
- **Bearer token authentication** for all API endpoints
- **Shared secret** between server and client
- **No data persistence** - requests only live in memory

### Network Security
- **HTTPS-only** communication
- **Cloudflare WAF** protection against attacks
- **Request size limits** prevent abuse

### Isolation
- **Tunnel isolation** - clients only see their own requests
- **Path-based routing** - requests only go to configured services
- **Local-only access** - services remain on localhost

## Performance Characteristics

### Latency
- **Base latency**: ~50-200ms (varies by Cloudflare edge location)
- **Processing overhead**: ~10-50ms for simple requests
- **Total overhead**: Usually under 300ms

### Throughput
- **Limited by**: Local service performance and Cloudflare Worker limits
- **Concurrent requests**: Up to 1000 per Worker instance
- **Client concurrency**: Configurable (default: 16)

### Scalability
- **Horizontal scaling**: Deploy multiple client instances
- **Geographic distribution**: Automatic via Cloudflare edge network
- **Load balancing**: Multiple clients can serve the same tunnel

## Limitations

### Cloudflare Worker Limits
- **CPU time**: 50ms per request (free tier), up to 5 minutes (paid)
- **Memory**: 128MB per request
- **Request size**: 100MB maximum
- **Response size**: 50MB maximum

### FlarePipe Limits
- **Queue size**: 100 requests per tunnel
- **Request timeout**: 30 seconds
- **Binary uploads**: 10MB practical limit
- **Tunnel lifetime**: 10 minutes without heartbeat

## Comparison with Other Approaches

### vs. WebSocket Tunnels
| Aspect | FlarePipe | WebSocket |
|--------|-----------|-----------|
| **Reliability** | ✅ Queue-based | ⚠️ Connection-dependent |
| **Firewall friendly** | ✅ HTTP only | ⚠️ May be blocked |
| **Scalability** | ✅ Multiple clients | ⚠️ Single connection |
| **Complexity** | ⚠️ More complex | ✅ Simpler |

### vs. Direct TCP Tunnels  
| Aspect | FlarePipe | TCP Tunnel |
|--------|-----------|------------|
| **Protocol support** | ⚠️ HTTP only | ✅ Any protocol |
| **Edge distribution** | ✅ Global edge | ⚠️ Single endpoint |
| **Setup complexity** | ✅ Simple deploy | ⚠️ Infrastructure needed |
| **Cost** | ✅ Free tier | ⚠️ Server costs |

## Monitoring Points

Key metrics to monitor:

### Server Side
- Active tunnel count
- Request queue depth
- Response time distribution
- Error rates by type

### Client Side  
- Polling connection health
- Request processing latency
- Local service response times
- Memory usage

For implementation details, see [Monitoring & Logging](monitoring).

---

**Next Steps:**
- Learn about [Path Routing](path-routing) in detail
- Understand [Performance Optimization](performance)
- Set up [Monitoring](monitoring) for your tunnels