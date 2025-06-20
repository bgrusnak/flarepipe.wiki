Complete reference for configuring both FlarePipe server and client components.

## Server Configuration

The server runs as a Cloudflare Worker and is configured through `wrangler.toml` and environment variables.

### wrangler.toml

```toml
name = "flarepipe"
main = "src/index.js"
compatibility_date = "2024-12-01"
compatibility_flags = ["nodejs_compat_v2"]

# Production environment
[env.production]
name = "flarepipe"

# Staging environment  
[env.staging]
name = "flarepipe-staging"

# Development environment
[env.development]
name = "flarepipe-dev"
```

#### Configuration Options

| Setting | Description | Required | Default |
|---------|-------------|----------|---------|
| `name` | Worker name (must be unique) | ✅ | - |
| `main` | Entry point file | ✅ | `src/index.js` |
| `compatibility_date` | Cloudflare runtime version | ✅ | `2024-12-01` |
| `compatibility_flags` | Runtime feature flags | ❌ | `["nodejs_compat_v2"]` |

### Environment Variables

Set via Wrangler secrets:

```bash
# Required: Authentication key
wrangler secret put AUTH_KEY --env production

# Optional: URL prefix  
wrangler secret put PREFIX --env production
```

#### AUTH_KEY

**Required** - Authentication key for tunnel clients.

- **Format**: Alphanumeric string with `_`, `-`, `.` allowed
- **Length**: 8-128 characters
- **Security**: Use cryptographically secure random strings

```bash
# Generate secure key
openssl rand -base64 32

# Set in production
wrangler secret put AUTH_KEY --env production
# Enter: kJ8n2mP9vL3qR7sT6wX1yZ4aB5cD8eF2gH9iJ0kL3mN6oP
```

#### PREFIX

**Optional** - URL prefix for API endpoints.

- **Format**: Alphanumeric with `.`, `-` allowed, no leading/trailing slashes
- **Default**: Empty (no prefix)
- **Example**: `tunnel` changes `/register` to `/tunnel/register`

```bash
wrangler secret put PREFIX --env production
# Enter: tunnel
```

### API Endpoints

Based on PREFIX configuration:

#### Without Prefix (default)
```
POST /register      - Register tunnel
POST /unregister    - Unregister tunnel  
GET  /poll          - Poll for requests
POST /response      - Submit response
POST /heartbeat     - Keep tunnel alive
```

#### With Prefix = "tunnel"
```
POST /tunnel/register    - Register tunnel
POST /tunnel/unregister  - Unregister tunnel
GET  /tunnel/poll        - Poll for requests  
POST /tunnel/response    - Submit response
POST /tunnel/heartbeat   - Keep tunnel alive
```

### Performance Settings

Built-in limits and timeouts:

```javascript
// Request processing limits
const MAX_REQUEST_SIZE = 10 * 1024 * 1024;  // 10MB
const MAX_RESPONSE_SIZE = 50 * 1024 * 1024; // 50MB
const REQUEST_TIMEOUT = 30000; // 30 seconds
const TUNNEL_TIMEOUT = 10 * 60 * 1000; // 10 minutes
const MAX_QUEUE_SIZE = 100; // Requests per tunnel
```

## Client Configuration

The client can be configured via command line arguments, configuration files, or environment variables.

### Command Line Interface

#### Basic Syntax
```bash
ft --host <host> --auth <key> --forward <rule> [options]
```

#### Required Arguments

| Argument | Alias | Description | Example |
|----------|-------|-------------|---------|
| `--host` | `-h` | Tunnel server URL | `worker.dev` |
| `--auth` | `-a` | Authentication key | `secret123` |
| `--forward` | `-f` | Port forwarding rule | `3000:/api` |

#### Optional Arguments

| Argument | Alias | Description | Default | Example |
|----------|-------|-------------|---------|---------|
| `--concurrency` | `-c` | Max concurrent requests | `16` | `32` |
| `--local-host` | `-l` | Local host to forward to | `localhost` | `127.0.0.1` |
| `--prefix` | `-p` | Server API prefix | `""` | `tunnel` |
| `--config` | | Configuration file path | | `tunnel.yaml` |
| `--open` | `-o` | Open URL in browser | `false` | |

### Forward Rules

Forward rules define how requests are routed to local services.

#### Rule Format

```bash
# Port only (root path)
--forward 3000

# Port with path
--forward 3000:/api

# Multiple rules
--forward 3000:/api --forward 8080:/admin --forward 5000
```

#### Rule Matching

Rules are matched by **longest path first**:

```bash
# Configuration
--forward 3001:/api/v1
--forward 3002:/api  
--forward 3000:/

# Request routing
/api/v1/users    → localhost:3001/api/v1/users
/api/posts       → localhost:3002/api/posts
/dashboard       → localhost:3000/dashboard
```

#### Path Preservation

**Important**: FlarePipe preserves the full path - no path stripping occurs.

```bash
# Rule: --forward 3000:/api
# Request: /api/users
# Proxied to: http://localhost:3000/api/users (not /users)
```

### Configuration File

For complex setups, use a YAML configuration file:

#### Basic Configuration
```yaml
# tunnel.yaml
host: flarepipe.your-subdomain.workers.dev
auth: your-secure-auth-key
forward:
  - "3000:/api"
  - "8080:/admin"
  - 5000
```

#### Advanced Configuration
```yaml
# advanced-tunnel.yaml
host: flarepipe.your-subdomain.workers.dev
auth: your-secure-auth-key
prefix: tunnel
forward:
  - "3001:/api/v1"
  - "3002:/api"
  - "8080:/admin"
  - "5000:/websocket"
  - 3000  # Catch-all
concurrency: 64
localHost: 127.0.0.1
open: true
```

#### Configuration Precedence

Settings are applied in this order (highest to lowest priority):

1. **Command line arguments**
2. **Configuration file values**
3. **Default values**

```bash
# Override config file values
ft --config tunnel.yaml --concurrency 128 --open
```

### Environment Variables

Use environment variables for CI/CD and containerized deployments:

```bash
# Set environment variables
export FLAREPIPE_HOST=flarepipe.your-subdomain.workers.dev
export FLAREPIPE_AUTH=your-secure-auth-key
export FLAREPIPE_PREFIX=tunnel

# Use in configuration file
# tunnel.yaml
host: ${FLAREPIPE_HOST}
auth: ${FLAREPIPE_AUTH}
prefix: ${FLAREPIPE_PREFIX}
forward:
  - "3000:/api"
```

### Advanced Client Options

#### Performance Tuning

```yaml
# High-performance configuration
concurrency: 128        # Max concurrent requests
localHost: 127.0.0.1    # Use IP instead of hostname
requestTimeout: 60000   # 60 second timeout
maxRequestSize: 50MB    # Larger upload limit
```

#### Development Options

```yaml
# Development configuration  
host: localhost:8787    # Local development server
auth: dev-secret-key-123
prefix: ""              # No prefix for development
forward:
  - 3000
open: true              # Auto-open browser
```

#### Production Options

```yaml
# Production configuration
host: tunnel.yourdomain.com
auth: ${PRODUCTION_AUTH_KEY}
prefix: api
forward:
  - "3000:/app"
  - "3001:/auth"
  - "3002:/admin"
concurrency: 64
localHost: localhost
```

## Validation Rules

### Server Validation

#### AUTH_KEY Validation
```javascript
// Must be 8-128 characters
// Only alphanumeric, underscore, dash, dot allowed
const authKeyRegex = /^[a-zA-Z0-9_.-]{8,128}$/;
```

#### PREFIX Validation
```javascript
// No leading/trailing slashes
// Alphanumeric, dash, dot, slash for nested paths
const prefixRegex = /^[a-zA-Z0-9_.-]+(?:\/[a-zA-Z0-9_.-]+)*$/;
```

### Client Validation

#### Host Validation
```javascript
// Domain name or IP address
const hostRegex = /^[a-zA-Z0-9][a-zA-Z0-9-_.]*[a-zA-Z0-9]$/;
const ipRegex = /^(?:(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$/;
```

#### Forward Rule Validation
```javascript
// Port: 1-65535
// Path: Must start with /
const portRegex = /^([1-9][0-9]{0,3}|[1-5][0-9]{4}|6[0-4][0-9]{3}|65[0-4][0-9]{2}|655[0-2][0-9]|6553[0-5])$/;
const pathRegex = /^\/.*$/;
```

## Configuration Examples

### Single Service

```yaml
# Simple web app
host: flarepipe.your-subdomain.workers.dev
auth: simple-auth-key
forward:
  - 3000
open: true
```

### Microservices Architecture

```yaml
# Multiple services with path routing
host: flarepipe.your-subdomain.workers.dev  
auth: microservices-auth-key
prefix: api
forward:
  - "3001:/auth"        # Authentication service
  - "3002:/users"       # User management
  - "3003:/orders"      # Order processing
  - "3004:/payments"    # Payment processing
  - "3000:/app"         # Frontend application
concurrency: 64
```

### Development Team Setup

```yaml
# Shared development environment
host: dev-tunnel.company.com
auth: ${TEAM_AUTH_KEY}
prefix: dev/${USER}
forward:
  - "3000:/app"
  - "3001:/api"
localHost: localhost
concurrency: 32
```

### High-Traffic Production

```yaml
# Production high-availability setup
host: tunnel.yourdomain.com
auth: ${PRODUCTION_AUTH_KEY}
prefix: ""
forward:
  - "8001:/api/v1"
  - "8002:/api/v2" 
  - "8080:/admin"
  - "3000:/"           # Frontend catch-all
concurrency: 128
localHost: 127.0.0.1
```

### IoT Device Configuration

```yaml
# IoT device tunnel
host: iot.yourdomain.com
auth: ${DEVICE_AUTH_KEY}
prefix: devices/${DEVICE_ID}
forward:
  - "8080:/sensors"
  - "8081:/control"
localHost: 192.168.1.100
concurrency: 8
```

## Configuration Best Practices

### Security

1. **Strong Authentication Keys**
   ```bash
   # Generate secure 32-character key
   openssl rand -base64 32
   ```

2. **Environment Variables**
   ```bash
   # Never commit keys to version control
   echo "*.env" >> .gitignore
   echo "secrets.yaml" >> .gitignore
   ```

3. **Key Rotation**
   ```bash
   # Rotate keys monthly in production
   wrangler secret put AUTH_KEY --env production
   ```

### Performance

1. **Optimal Concurrency**
   ```yaml
   # Start with 16, increase based on load
   concurrency: 16  # Low traffic
   concurrency: 64  # High traffic
   concurrency: 128 # Very high traffic
   ```

2. **Local Host Configuration**
   ```yaml
   # Use IP for better performance
   localHost: 127.0.0.1  # Instead of localhost
   ```

### Reliability

1. **Health Monitoring**
   ```yaml
   # Include health check endpoints
   forward:
     - "3000:/app"
     - "3001:/health"
   ```

2. **Graceful Degradation**
   ```yaml
   # Order rules from specific to general
   forward:
     - "3001:/api/v2"    # Most specific
     - "3002:/api"       # Less specific  
     - "3000:/"          # Catch-all
   ```

## Troubleshooting Configuration

### Common Issues

#### "Invalid auth key"
```bash
# Check key format and length
echo -n "your-key" | wc -c  # Must be 8-128 characters
```

#### "Invalid forward rule"
```bash
# Check port range (1-65535) and path format
--forward 80:/api     ✅ Valid
--forward 0:/api      ❌ Invalid port  
--forward 3000:api    ❌ Missing leading slash
```

#### "Configuration file not found"
```bash
# Use absolute or relative path
ft --config ./tunnel.yaml
ft --config /home/user/config/tunnel.yaml
```

### Debug Configuration

```bash
# Show parsed configuration
ft --config tunnel.yaml --help

# Test configuration without starting tunnel
ft --config tunnel.yaml --dry-run
```

## Migration Guide

### From ngrok

```yaml
# ngrok equivalent: ngrok http 3000
host: flarepipe.your-subdomain.workers.dev
auth: your-auth-key  
forward:
  - 3000

# ngrok equivalent: ngrok http 3000 --subdomain=myapp  
# Use custom domain instead
host: myapp.yourdomain.com
auth: your-auth-key
forward:
  - 3000
```

### From localtunnel

```yaml  
# localtunnel equivalent: lt --port 3000
host: flarepipe.your-subdomain.workers.dev
auth: your-auth-key
forward:
  - 3000
```

---

**Next Steps:**
- Learn about [Path Routing](path-routing) in detail
- Set up [Security Best Practices](security)
- Explore [Performance Optimization](performance)