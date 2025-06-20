Complete reference for FlarePipe YAML configuration files.

## Overview

FlarePipe uses YAML configuration files to define tunnel settings. Configuration files provide a clean way to manage complex setups and are especially useful for:

- **Team environments** - Shared configuration files
- **Multiple services** - Complex routing rules
- **Production deployments** - Consistent, repeatable configurations
- **CI/CD pipelines** - Automated tunnel setup

## Basic Structure

```yaml
# tunnel.yaml - Basic configuration
host: flarepipe.your-subdomain.workers.dev
auth: your-secure-auth-key
forward:
  - "3000:/api"
  - "8080:/admin"
  - 5000
```

## Schema Reference

### Root Properties

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| `host` | String | ✅ | Tunnel server hostname or URL | `worker.dev` |
| `auth` | String | ✅ | Authentication key | `secret-key-123` |
| `forward` | Array | ✅ | Port forwarding rules | `["3000:/api"]` |
| `prefix` | String | ❌ | Server API prefix | `tunnel` |
| `concurrency` | Number | ❌ | Max concurrent requests | `64` |
| `localHost` | String | ❌ | Local host to forward to | `127.0.0.1` |
| `open` | Boolean | ❌ | Open tunnel URL in browser | `true` |

### Host Configuration

```yaml
# Domain name (recommended)
host: flarepipe.your-subdomain.workers.dev

# Custom domain
host: tunnel.yourdomain.com

# With protocol (optional)
host: https://tunnel.yourdomain.com

# IP address (not recommended for production)
host: 203.0.113.10
```

#### Host Validation Rules

- Must be a valid domain name or IP address
- Protocol is optional (defaults to HTTPS)
- No trailing slashes
- Port numbers not supported (always uses 443/HTTPS)

### Authentication Configuration

```yaml
# Simple auth key
auth: my-secure-auth-key-123

# Environment variable (recommended)
auth: ${FLAREPIPE_AUTH_KEY}

# From file (not recommended - security risk)
auth: secret-from-file
```

#### Auth Key Requirements

- **Length**: 8-128 characters
- **Characters**: Alphanumeric, underscore (`_`), dash (`-`), dot (`.`)
- **Security**: Use cryptographically secure random strings
- **Rotation**: Change regularly in production

#### Generating Secure Keys

```bash
# Generate 32-character random key
openssl rand -base64 32

# Generate UUID-based key
uuidgen | tr -d '-'

# Generate with specific length
openssl rand -hex 16  # 32 characters
```

### Forward Rules

Forward rules define how incoming requests are routed to local services.

#### Basic Syntax

```yaml
forward:
  # Port only (root path)
  - 3000
  - "3000"  # String format also works
  
  # Port with path
  - "3000:/api"
  - "8080:/admin"
  
  # Mixed rules
  - "3001:/api/v1"
  - "3002:/api"
  - 3000  # Catch-all (must be last)
```

#### Rule Types

**Port-only rules:**
```yaml
forward:
  - 3000    # All requests → localhost:3000
  - 8080    # All requests → localhost:8080 (if 3000 not matched)
```

**Path-specific rules:**
```yaml
forward:
  - "3000:/api"      # /api/* → localhost:3000/api/*
  - "8080:/admin"    # /admin/* → localhost:8080/admin/*
  - "5000:/ws"       # /ws/* → localhost:5000/ws/*
```

**Complex routing:**
```yaml
forward:
  - "3001:/api/v2"     # Most specific
  - "3002:/api/v1"     # Less specific
  - "3003:/api"        # Even less specific
  - "8080:/admin"      # Different path
  - 3000               # Catch-all (root path)
```

#### Rule Priority

Rules are matched by **longest path first**:

```yaml
# Request: /api/v1/users
# Matches: "3002:/api/v1" (not "3003:/api")

forward:
  - "3001:/api/v1/admin"   # /api/v1/admin/*
  - "3002:/api/v1"         # /api/v1/*
  - "3003:/api"            # /api/*
  - 3000                   # /*
```

#### Path Validation

- **Must start with `/`**: Use `/api`, not `api`
- **No trailing slashes**: Use `/api`, not `/api/`
- **No query parameters**: Use `/api`, not `/api?param=value`
- **No fragments**: Use `/api`, not `/api#section`

**Valid paths:**
```yaml
forward:
  - "3000:/"           # Root path
  - "3000:/api"        # Simple path
  - "3000:/api/v1"     # Nested path
  - "3000:/health"     # Single segment
```

**Invalid paths:**
```yaml
forward:
  - "3000:api"         # ❌ Missing leading slash
  - "3000:/api/"       # ❌ Trailing slash
  - "3000:/api?v=1"    # ❌ Query parameter
  - "3000:/api#docs"   # ❌ Fragment
```

### Advanced Configuration

#### Complete Configuration

```yaml
# advanced-tunnel.yaml
host: flarepipe.your-subdomain.workers.dev
auth: ${FLAREPIPE_AUTH_KEY}
prefix: tunnel
forward:
  - "3001:/api/v2"
  - "3002:/api/v1" 
  - "3003:/api"
  - "8080:/admin"
  - "8081:/debug"
  - "5000:/websocket"
  - 3000  # Frontend catch-all
concurrency: 128
localHost: 127.0.0.1
open: true
```

#### Environment Variables

Use environment variables for sensitive data and dynamic configuration:

```yaml
# Environment-based configuration
host: ${FLAREPIPE_HOST}
auth: ${FLAREPIPE_AUTH_KEY}
prefix: ${FLAREPIPE_PREFIX:-}  # Default to empty if not set
forward:
  - "${API_PORT:-3000}:/api"
  - "${ADMIN_PORT:-8080}:/admin"
concurrency: ${CONCURRENCY:-16}
localHost: ${LOCAL_HOST:-localhost}
```

**Environment file (.env):**
```bash
FLAREPIPE_HOST=tunnel.company.com
FLAREPIPE_AUTH_KEY=super-secure-key-123
FLAREPIPE_PREFIX=api
API_PORT=3000
ADMIN_PORT=8080
CONCURRENCY=64
LOCAL_HOST=127.0.0.1
```

#### Conditional Configuration

Create different configurations for different environments:

```yaml
# base-config.yaml
host: ${FLAREPIPE_HOST}
auth: ${FLAREPIPE_AUTH_KEY}
forward:
  - "3000:/app"
  - "3001:/api"
```

**Development:**
```yaml
# dev-config.yaml
extends: base-config.yaml  # Not supported, manual inheritance
host: dev-tunnel.company.com
auth: ${DEV_AUTH_KEY}
prefix: dev
concurrency: 16
open: true
```

**Production:**
```yaml
# prod-config.yaml
host: tunnel.company.com
auth: ${PROD_AUTH_KEY}
prefix: ""
concurrency: 128
localHost: 127.0.0.1
```

## Configuration Examples

### Single Service

#### Simple Web Server
```yaml
# simple.yaml
host: tunnel.company.com
auth: simple-key-123
forward:
  - 3000
open: true
```

#### API Service
```yaml
# api.yaml
host: api-tunnel.company.com
auth: api-key-456
forward:
  - "3000:/api"
  - "3000:/docs"  # API documentation
concurrency: 32
```

### Multi-Service Applications

#### Microservices Setup
```yaml
# microservices.yaml
host: microservices.company.com
auth: ${MICROSERVICES_AUTH_KEY}
prefix: api
forward:
  # Authentication service
  - "3001:/auth"
  
  # User management
  - "3002:/users"
  
  # Order processing
  - "3003:/orders"
  
  # Payment processing
  - "3004:/payments"
  
  # File uploads
  - "3005:/uploads"
  
  # Admin dashboard
  - "8080:/admin"
  
  # Frontend application (catch-all)
  - 3000
  
concurrency: 64
localHost: 127.0.0.1
```

#### E-commerce Platform
```yaml
# ecommerce.yaml
host: shop-dev.company.com
auth: ${SHOP_AUTH_KEY}
forward:
  # Product catalog API
  - "3001:/api/products"
  
  # Shopping cart API
  - "3002:/api/cart"
  
  # Checkout API
  - "3003:/api/checkout"
  
  # User accounts API
  - "3004:/api/users"
  
  # Admin API
  - "3005:/api/admin"
  
  # Webhook endpoints
  - "3006:/webhooks"
  
  # Static assets (if needed)
  - "3007:/assets"
  
  # Main storefront
  - 3000

concurrency: 96
```

### Development Environments

#### Team Development
```yaml
# team-dev.yaml
host: dev-tunnel.company.com
auth: ${TEAM_AUTH_KEY}
prefix: dev/${USER}
forward:
  - "3000:/app"
  - "3001:/api"
  - "8080:/admin"
concurrency: 32
localHost: localhost
open: true
```

#### Full-Stack Development
```yaml
# fullstack-dev.yaml
host: fullstack.company.com
auth: ${FULLSTACK_AUTH_KEY}
prefix: ${DEVELOPER_NAME}
forward:
  # Frontend (React/Vue/Angular)
  - "3000:/app"
  
  # Backend API
  - "3001:/api"
  
  # Database admin (phpMyAdmin, Adminer)
  - "8080:/db-admin"
  
  # Redis admin
  - "8081:/redis-admin"
  
  # Mail server (MailHog, etc.)
  - "8025:/mail"
  
  # Documentation
  - "8000:/docs"

concurrency: 48
open: true
```

### Production-Like Testing

#### Staging Environment
```yaml
# staging.yaml
host: staging.company.com
auth: ${STAGING_AUTH_KEY}
prefix: ""  # No prefix for staging
forward:
  - "8001:/api/v1"
  - "8002:/api/v2"
  - "8080:/admin"
  - 3000
concurrency: 128
localHost: 127.0.0.1
```

#### Load Testing
```yaml
# load-test.yaml
host: loadtest.company.com
auth: ${LOADTEST_AUTH_KEY}
forward:
  - "3000:/api"
concurrency: 256  # High concurrency for load testing
localHost: 127.0.0.1
```

### IoT and Edge Computing

#### IoT Device Gateway
```yaml
# iot-gateway.yaml
host: iot.company.com
auth: ${IOT_DEVICE_KEY}
prefix: devices/${DEVICE_ID}
forward:
  # Sensor data endpoints
  - "8080:/sensors"
  
  # Device control endpoints
  - "8081:/controls"
  
  # Status and health
  - "8082:/status"
  
  # Firmware updates
  - "8083:/firmware"

concurrency: 16
localHost: 192.168.1.100  # Device IP
```

#### Industrial Monitoring
```yaml
# industrial.yaml
host: factory.company.com
auth: ${FACTORY_AUTH_KEY}
prefix: factory/${LOCATION}
forward:
  # Machine monitoring
  - "8080:/machines"
  
  # Environmental sensors
  - "8081:/environment"
  
  # Safety systems
  - "8082:/safety"
  
  # Production metrics
  - "8083:/production"

concurrency: 32
localHost: 10.0.1.50  # Industrial network IP
```

### Specialized Use Cases

#### Game Development
```yaml
# game-dev.yaml
host: game-dev.company.com
auth: ${GAME_AUTH_KEY}
forward:
  # Game API
  - "3000:/api"
  
  # Player authentication
  - "3001:/auth"
  
  # Leaderboards
  - "3002:/leaderboard"
  
  # Game assets
  - "3003:/assets"
  
  # Admin tools
  - "8080:/admin"

concurrency: 64
```

#### Mobile App Backend
```yaml
# mobile-backend.yaml
host: mobile-api.company.com
auth: ${MOBILE_AUTH_KEY}
forward:
  # Mobile API v1
  - "3001:/api/v1"
  
  # Mobile API v2
  - "3002:/api/v2"
  
  # Push notifications
  - "3003:/push"
  
  # File uploads
  - "3004:/uploads"
  
  # Analytics
  - "3005:/analytics"

concurrency: 96
```

## Validation and Error Handling

### Schema Validation

The configuration file is validated when loaded:

```yaml
# ❌ Invalid configuration examples

# Missing required fields
host: tunnel.company.com
# ❌ Missing 'auth' and 'forward'

# Invalid host format
host: "not a valid host!"
auth: key123
forward: [3000]

# Invalid auth key
host: tunnel.company.com
auth: "short"  # ❌ Too short (< 8 characters)
forward: [3000]

# Invalid forward rules
host: tunnel.company.com
auth: valid-key-123
forward:
  - "99999"     # ❌ Invalid port (> 65535)
  - "3000:api"  # ❌ Missing leading slash in path
```

### Error Messages

Common validation errors and their meanings:

```
❌ Invalid host format
→ Use a valid domain name or IP address

❌ Auth key must be 8-128 characters
→ Use a longer authentication key

❌ Auth key contains invalid characters
→ Use only alphanumeric, _, -, . characters

❌ Invalid forward rule format
→ Use "PORT" or "PORT:PATH" format

❌ Port must be between 1 and 65535
→ Use a valid port number

❌ Path must start with /
→ Add leading slash to path

❌ Concurrency must be between 1 and 1000
→ Use a reasonable concurrency value
```

## Best Practices

### Security

1. **Use environment variables for secrets:**
   ```yaml
   auth: ${FLAREPIPE_AUTH_KEY}  # ✅ Good
   auth: my-secret-key          # ❌ Bad (exposed in file)
   ```

2. **Don't commit secrets to version control:**
   ```bash
   echo "*.env" >> .gitignore
   echo "secrets.yaml" >> .gitignore
   ```

3. **Use strong authentication keys:**
   ```bash
   # Generate secure key
   openssl rand -base64 32
   ```

### Organization

1. **Use descriptive file names:**
   ```
   tunnel-dev.yaml          # Development environment
   tunnel-staging.yaml      # Staging environment
   tunnel-prod.yaml         # Production environment
   microservices.yaml       # Microservices setup
   ```

2. **Comment your configuration:**
   ```yaml
   # Production tunnel configuration
   host: tunnel.company.com
   auth: ${PROD_AUTH_KEY}
   
   forward:
     # Main API (v2 - latest)
     - "3001:/api/v2"
     
     # Legacy API (v1 - deprecated)
     - "3002:/api/v1"
     
     # Admin dashboard
     - "8080:/admin"
     
     # Frontend application (catch-all)
     - 3000
   ```

3. **Group related rules:**
   ```yaml
   forward:
     # API endpoints
     - "3001:/api/v1"
     - "3002:/api/v2"
     
     # Admin interfaces
     - "8080:/admin"
     - "8081:/monitoring"
     
     # Frontend
     - 3000
   ```

### Performance

1. **Order rules by specificity:**
   ```yaml
   forward:
     - "3001:/api/v1/admin"  # Most specific first
     - "3002:/api/v1"        # Less specific
     - "3003:/api"           # Even less specific
     - 3000                  # Catch-all last
   ```

2. **Use appropriate concurrency:**
   ```yaml
   # Low traffic
   concurrency: 16
   
   # Medium traffic
   concurrency: 64
   
   # High traffic
   concurrency: 128
   ```

3. **Use IP addresses for local-host:**
   ```yaml
   localHost: 127.0.0.1  # ✅ Faster than localhost
   localHost: localhost  # ❌ Requires DNS lookup
   ```

### Maintainability

1. **Use consistent naming:**
   ```yaml
   # Good naming convention
   forward:
     - "3001:/api/users"
     - "3002:/api/orders"
     - "3003:/api/payments"
   ```

2. **Document port assignments:**
   ```yaml
   # Port assignments:
   # 3000 - Frontend (React)
   # 3001 - User API
   # 3002 - Order API
   # 3003 - Payment API
   # 8080 - Admin Dashboard
   
   forward:
     - "3001:/api/users"
     - "3002:/api/orders"
     - "3003:/api/payments"
     - "8080:/admin"
     - 3000
   ```

## Configuration Templates

### Basic Template
```yaml
# Basic tunnel configuration template
host: ${FLAREPIPE_HOST}
auth: ${FLAREPIPE_AUTH_KEY}
forward:
  - "${PORT:-3000}"
concurrency: ${CONCURRENCY:-16}
open: ${OPEN_BROWSER:-false}
```

### Development Template
```yaml
# Development environment template
host: ${DEV_TUNNEL_HOST}
auth: ${DEV_AUTH_KEY}
prefix: dev/${USER}
forward:
  - "${FRONTEND_PORT:-3000}:/app"
  - "${API_PORT:-3001}:/api"
  - "${ADMIN_PORT:-8080}:/admin"
concurrency: ${DEV_CONCURRENCY:-32}
localHost: localhost
open: true
```

### Production Template
```yaml
# Production environment template
host: ${PROD_TUNNEL_HOST}
auth: ${PROD_AUTH_KEY}
prefix: ""
forward:
  - "${API_V1_PORT:-3001}:/api/v1"
  - "${API_V2_PORT:-3002}:/api/v2"
  - "${ADMIN_PORT:-8080}:/admin"
  - "${FRONTEND_PORT:-3000}"
concurrency: ${PROD_CONCURRENCY:-128}
localHost: 127.0.0.1
```

---

**See Also:**
- [CLI Reference](cli-reference) - Command line options 