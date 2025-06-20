Complete command-line interface reference for the FlarePipe client (`ft`).

## Synopsis

```bash
ft [OPTIONS] --host <HOST> --auth <AUTH_KEY> --forward <RULE>...
ft --config <CONFIG_FILE> [OPTIONS]
ft --help
ft --version
```

## Global Options

### Required Options

| Option | Alias | Description | Example |
|--------|-------|-------------|---------|
| `--host <HOST>` | `-h` | Tunnel server hostname or URL | `worker.dev` |
| `--auth <KEY>` | `-a` | Authentication key | `secret-key-123` |
| `--forward <RULE>` | `-f` | Port forwarding rule | `3000:/api` |

### Optional Options

| Option | Alias | Description | Default | Example |
|--------|-------|-------------|---------|---------|
| `--concurrency <N>` | `-c` | Max concurrent requests | `16` | `64` |
| `--local-host <HOST>` | `-l` | Local host to forward to | `localhost` | `127.0.0.1` |
| `--prefix <PREFIX>` | `-p` | Server API prefix | `""` | `tunnel` |
| `--config <FILE>` | | Configuration file path | | `tunnel.yaml` |
| `--open` | `-o` | Open tunnel URL in browser | `false` | |
| `--help` | | Show help and exit | | |
| `--version` | | Show version and exit | | |

## Commands

### Basic Usage

#### Start Tunnel
```bash
ft --host worker.dev --auth secret123 --forward 3000
```

Start a tunnel forwarding all requests to localhost:3000.

#### Multiple Services
```bash
ft --host worker.dev --auth secret123 \
   --forward 3000:/api \
   --forward 8080:/admin \
   --forward 5000
```

Forward different paths to different local services.

#### Using Configuration File
```bash
ft --config tunnel.yaml
```

Load settings from a YAML configuration file.

#### Open in Browser
```bash
ft --host worker.dev --auth secret123 --forward 3000 --open
```

Start tunnel and automatically open the public URL in your default browser.

## Forward Rules

Forward rules define how incoming requests are routed to local services.

### Rule Syntax

```bash
# Port only (root path)
--forward <PORT>

# Port with path
--forward <PORT>:<PATH>
```

### Examples

```bash
# Root path forwarding
--forward 3000                    # All requests → localhost:3000

# Path-based forwarding  
--forward 3000:/api               # /api/* → localhost:3000/api/*
--forward 8080:/admin             # /admin/* → localhost:8080/admin/*

# Multiple rules (order matters - most specific first)
--forward 3001:/api/v2 \
--forward 3002:/api \
--forward 3000:/
```

### Path Matching Rules

- **Exact match**: `/api` matches exactly `/api`
- **Prefix match**: `/api` matches `/api/users`, `/api/posts`, etc.
- **Root match**: `/` matches all requests (catch-all)
- **No path rewriting**: `/api/users` → `localhost:3000/api/users`

### Rule Priority

Rules are matched by **longest path first**:

```bash
# Configuration
--forward 3001:/api/v1/users
--forward 3002:/api/v1  
--forward 3003:/api
--forward 3000:/

# Request routing
/api/v1/users/123     → localhost:3001/api/v1/users/123
/api/v1/posts         → localhost:3002/api/v1/posts
/api/auth             → localhost:3003/api/auth
/dashboard            → localhost:3000/dashboard
```

## Configuration File

Use YAML files for complex configurations.

### Basic Configuration

```yaml
# tunnel.yaml
host: worker.dev
auth: secret-key-123
forward:
  - "3000:/api"
  - "8080:/admin"
  - 5000
```

### Advanced Configuration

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

### Configuration Precedence

Settings are applied in this order (highest to lowest priority):

1. **Command line arguments**
2. **Configuration file values**
3. **Default values**

```bash
# CLI args override config file
ft --config tunnel.yaml --concurrency 128 --open
```

## Environment Variables

Use environment variables for sensitive data:

```bash
# Set environment variables
export FLAREPIPE_HOST=worker.dev
export FLAREPIPE_AUTH=secret-key-123

# Reference in config file
# tunnel.yaml
host: ${FLAREPIPE_HOST}
auth: ${FLAREPIPE_AUTH}
forward:
  - "3000:/api"
```

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | General error |
| `2` | Invalid arguments |
| `3` | Configuration error |
| `4` | Authentication failed |
| `5` | Network error |
| `6` | Service unavailable |

## Examples

### Web Development

#### React Development Server
```bash
ft --host worker.dev --auth key123 --forward 3000 --open
```

#### API Development with Hot Reload
```bash
ft --host worker.dev --auth key123 --forward 8000:/api
```

### Microservices

#### Multiple Services
```bash
ft --host worker.dev --auth key123 \
   --forward 3001:/auth \
   --forward 3002:/users \
   --forward 3003:/orders \
   --forward 3000:/app
```

#### High Concurrency
```bash
ft --host worker.dev --auth key123 \
   --forward 3000:/api \
   --concurrency 128
```

### Team Collaboration

#### Shared Development Environment
```bash
ft --host team-tunnel.company.com \
   --auth team-key-123 \
   --prefix dev/john \
   --forward 3000 \
   --open
```

#### Configuration File for Team
```yaml
# team-tunnel.yaml
host: team-tunnel.company.com
auth: ${TEAM_AUTH_KEY}
prefix: dev/${USER}
forward:
  - "3000:/app"
  - "3001:/api"
concurrency: 32
```

### Production-Like Testing

#### Staging Environment
```bash
ft --host staging-tunnel.company.com \
   --auth staging-key-456 \
   --forward 8080:/api \
   --forward 8081:/admin \
   --concurrency 64
```

### IoT and Edge Computing

#### Device API Exposure
```bash
ft --host iot.company.com \
   --auth device-key-789 \
   --prefix devices/sensor-001 \
   --forward 8080:/sensors \
   --local-host 192.168.1.100
```

## Advanced Usage

### Custom Local Host

```bash
# Forward to different local host
ft --host worker.dev --auth key123 \
   --forward 3000 \
   --local-host 192.168.1.50
```

### Multiple Client Instances

```bash
# Terminal 1: API services
ft --host worker.dev --auth key123 \
   --forward 3000:/api \
   --concurrency 32

# Terminal 2: Admin services  
ft --host worker.dev --auth key123 \
   --forward 8080:/admin \
   --concurrency 16
```

### Prefix Configuration

```bash
# Without prefix
ft --host worker.dev --auth key123 --forward 3000
# API endpoints: /register, /poll, /response

# With prefix
ft --host worker.dev --auth key123 --prefix tunnel --forward 3000  
# API endpoints: /tunnel/register, /tunnel/poll, /tunnel/response
```

## Debugging and Monitoring

### Verbose Output

```bash
# Enable debug logging (if implemented)
DEBUG=flarepipe* ft --host worker.dev --auth key123 --forward 3000
```

### Status Monitoring

The client displays real-time statistics:

```
🚀 Fast Tunnel Client
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📡 Tunnel Host: worker.dev
🔑 Auth Key: key1***
🎯 Forward Rules:
   • /api/* → localhost:3000
⚡ Concurrency: 16 requests
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✅ Tunnel is active and ready to receive requests
   Press Ctrl+C to stop the tunnel

[12:34:56] Processed 5 requests (Total: 123, Success: 98.4%)
```

### Health Checks

```bash
# Check if tunnel client is running
ps aux | grep ft

# Test local service
curl http://localhost:3000/health

# Test through tunnel
curl https://worker.dev/health
```

## Validation and Error Handling

### Input Validation

The CLI validates all inputs:

```bash
# ❌ Invalid examples
ft --auth short              # Auth key too short (<8 chars)
ft --forward 99999           # Invalid port (>65535)
ft --forward 3000:api        # Missing leading slash in path
ft --concurrency 0           # Concurrency must be >0

# ✅ Valid examples
ft --auth secret-key-123     # Valid auth key
ft --forward 3000           # Valid port only
ft --forward 3000:/api      # Valid port with path
ft --concurrency 64         # Valid concurrency
```

### Error Messages

The CLI provides helpful error messages:

```bash
# Missing required option
$ ft --auth key123 --forward 3000
❌ Missing required option --host

# Invalid auth key format
$ ft --host worker.dev --auth "key with spaces" --forward 3000
❌ Invalid auth key. Must be 8-128 characters, alphanumeric with _, -, . allowed

# Invalid forward rule
$ ft --host worker.dev --auth key123 --forward api:3000  
❌ Invalid forward rule: "api:3000". Use PORT or PORT:PATH format
```

## Shell Integration

### Bash Completion

```bash
# Add to ~/.bashrc
_ft_completion() {
    local cur prev opts
    COMPREPLY=()
    cur="${COMP_WORDS[COMP_CWORD]}"
    prev="${COMP_WORDS[COMP_CWORD-1]}"
    
    opts="--host --auth --forward --concurrency --local-host --prefix --config --open --help --version"
    
    if [[ ${cur} == -* ]]; then
        COMPREPLY=( $(compgen -W "${opts}" -- ${cur}) )
        return 0
    fi
}

complete -F _ft_completion ft
```

### Shell Aliases

```bash
# Add to ~/.bashrc or ~/.zshrc

# Quick development tunnel
alias ftdev='ft --host dev-worker.company.com --auth $DEV_AUTH_KEY --open'

# Production tunnel with high concurrency
alias ftprod='ft --host prod-worker.company.com --auth $PROD_AUTH_KEY --concurrency 128'

# Team tunnel with user prefix
alias ftteam='ft --host team-worker.company.com --auth $TEAM_AUTH_KEY --prefix dev/$USER'
```

### Environment Setup

```bash
# ~/.tunnel-env
export FLAREPIPE_HOST=worker.dev
export FLAREPIPE_AUTH=secret-key-123
export FLAREPIPE_PREFIX=tunnel

# Load environment
source ~/.tunnel-env
ft --host $FLAREPIPE_HOST --auth $FLAREPIPE_AUTH --forward 3000
```

## Scripting and Automation

### Shell Scripts

```bash
#!/bin/bash
# start-tunnel.sh

set -e

# Configuration
HOST="${FLAREPIPE_HOST:-worker.dev}"
AUTH="${FLAREPIPE_AUTH:-secret-key-123}"
PORT="${1:-3000}"

# Validate local service is running
if ! curl -f "http://localhost:$PORT" >/dev/null 2>&1; then
    echo "Error: Service not running on port $PORT"
    exit 1
fi

# Start tunnel
echo "Starting tunnel for port $PORT..."
ft --host "$HOST" --auth "$AUTH" --forward "$PORT" --open
```

### Systemd Service

```ini
# /etc/systemd/system/flarepipe.service
[Unit]
Description=FlarePipe Tunnel Client
After=network.target

[Service]
Type=simple
User=tunnel
Group=tunnel
WorkingDirectory=/home/tunnel
ExecStart=/usr/local/bin/ft --config /etc/flarepipe/tunnel.yaml
Restart=always
RestartSec=10
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```

### Docker Integration

```bash
# Run client in Docker
docker run --rm -it \
  -e FLAREPIPE_HOST=worker.dev \
  -e FLAREPIPE_AUTH=secret-key-123 \
  --network host \
  node:18 sh -c "
    npm install -g flarepipe-client && 
    ft --host \$FLAREPIPE_HOST --auth \$FLAREPIPE_AUTH --forward 3000
  "
```

## Troubleshooting CLI Issues

### Common Problems

#### "Command not found"
```bash
# Check installation
which ft
npm list -g flarepipe-client

# Reinstall if needed
npm uninstall -g flarepipe-client
npm install -g flarepipe-client
```

#### "Permission denied"
```bash
# Fix permissions (macOS/Linux)
sudo npm install -g flarepipe-client

# Or use a Node version manager
nvm use 18
npm install -g flarepipe-client
```

#### "Invalid arguments"
```bash
# Check argument format
ft --help

# Validate configuration
ft --config tunnel.yaml --dry-run  # If implemented
```

For more troubleshooting help, see the [Troubleshooting Guide](troubleshooting).

---

**See Also:**
- [Configuration Reference](configuration) - Detailed configuration options
- [Getting Started](getting-started) - Quick start guide
- [Examples](examples) - Real-world usage examples