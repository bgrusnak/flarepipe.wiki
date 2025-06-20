# Installation Guide

This comprehensive guide covers installing both the FlarePipe server and client components.

## Overview

FlarePipe consists of two components:
- **Server** - Cloudflare Worker that handles public requests
- **Client** - Local application that connects your services to the tunnel

## Server Installation

The server runs as a Cloudflare Worker, providing global edge performance.

### Prerequisites

- **Cloudflare account** (free tier sufficient)
- **Node.js 18+** and npm
- **Git** for cloning the repository
- **Basic command line knowledge**

### Step 1: Get the Code

#### Option A: Clone from GitHub
```bash
git clone https://github.com/bgrusnak/flarepipe.git
cd flarepipe/server
```

#### Option B: Download ZIP
1. Download the [latest release](https://github.com/bgrusnak/flarepipe/releases)
2. Extract and navigate to the `server/` directory

### Step 2: Install Dependencies

```bash
npm install
```

This installs:
- **Wrangler** - Cloudflare's command-line tool
- **Development dependencies** for local testing

### Step 3: Authenticate with Cloudflare

```bash
npx wrangler login
```

This opens your browser to authenticate. Grant the necessary permissions.

### Step 4: Configure Your Worker

#### Review wrangler.toml
```toml
name = "flarepipe"
main = "src/index.js"
compatibility_date = "2024-12-01"

[env.production]
name = "flarepipe"

[env.development]  
name = "flarepipe-dev"
```

#### Customize Worker Name (Optional)
Edit `wrangler.toml` to change the worker name:
```toml
[env.production]
name = "my-tunnel-server"  # Your custom name
```

### Step 5: Set Authentication Key

Set a secure authentication key that clients will use:

```bash
npm run secret:auth
```

When prompted, enter a strong key (minimum 8 characters):
```
Enter a secret value: my-super-secure-key-2024
```

**Important**: Save this key - you'll need it for client configuration.

### Step 6: Set URL Prefix (Optional)

If your application routes might conflict with FlarePipe's API endpoints, set a prefix:

```bash
npm run secret:prefix
```

Enter a prefix (or empty string for no prefix):
```
Enter a secret value: tunnel
```

This changes API endpoints from `/register` to `/tunnel/register`.

### Step 7: Deploy to Cloudflare

#### Development Deploy
```bash
npm run deploy:dev
```

#### Production Deploy
```bash
npm run deploy
```

You'll see output like:
```
✨ Successfully published your worker
   https://flarepipe.your-subdomain.workers.dev
```

**Save this URL** - it's your tunnel server endpoint.

### Step 8: Verify Deployment

Test that your worker is running:

```bash
curl https://flarepipe.your-subdomain.workers.dev/
```

You should get a "Not Found" response, which means the worker is deployed correctly.

## Client Installation

The client runs on your local machine and connects your services to the tunnel.

### Prerequisites

- **Node.js 16+** and npm
- **Network access** to Cloudflare (HTTPS outbound)
- **Local services** to tunnel (e.g., web servers)

### Option 1: Global Installation (Recommended)

Install the client globally for easy command-line access:

```bash
npm install -g flarepipe-client
```

Verify installation:
```bash
ft --version
```

### Option 2: Local Installation

Install in a project directory:

```bash
npm install flarepipe-client
```

Run with npx:
```bash
npx ft --version
```

### Option 3: Run from Source

For development or customization:

```bash
git clone https://github.com/bgrusnak/flarepipe.git
cd flarepipe/client
npm install
npm run dev -- --version
```

## Environment Setup

### Development Environment

For local development and testing:

#### Server Setup
```bash
cd server
npm run dev  # Starts local development server
```

#### Client Setup
```bash
cd client
# Point to local development server
ft --host localhost:8787 --auth dev-secret-key-123 --forward 3000
```

### Production Environment

#### Environment Variables
Create a `.env` file for your client configuration:

```bash
# .env
FLAREPIPE_HOST=flarepipe.your-subdomain.workers.dev
FLAREPIPE_AUTH=your-production-auth-key
FLAREPIPE_PREFIX=tunnel
```

Load with:
```bash
source .env
ft --host $FLAREPIPE_HOST --auth $FLAREPIPE_AUTH --forward 3000
```

## Configuration Files

### Server Configuration

The server is configured via `wrangler.toml` and Cloudflare secrets:

```toml
# wrangler.toml
name = "flarepipe"
main = "src/index.js"
compatibility_date = "2024-12-01"

[env.production]
name = "flarepipe"

[env.staging]
name = "flarepipe-staging"

[env.development]
name = "flarepipe-dev"
```

**Secrets** (set via Wrangler):
- `AUTH_KEY` - Authentication key for clients
- `PREFIX` - URL prefix for API endpoints (optional)

### Client Configuration

Create a configuration file for complex setups:

```yaml
# tunnel.yaml
host: flarepipe.your-subdomain.workers.dev
auth: your-production-auth-key
prefix: tunnel
forward:
  - "3000:/api"
  - "8080:/admin"
  - 5000
concurrency: 32
localHost: localhost
open: true
```

Use with:
```bash
ft --config tunnel.yaml
```

## Multiple Environments

### Setting Up Staging

Deploy a staging environment:

```bash
# Set staging secrets
npm run secret:auth:staging
npm run secret:prefix:staging

# Deploy to staging
npm run deploy:staging
```

### Environment Management

Use different configurations for each environment:

```yaml
# production.yaml
host: flarepipe.your-subdomain.workers.dev
auth: prod-auth-key
prefix: ""

# staging.yaml  
host: flarepipe-staging.your-subdomain.workers.dev
auth: staging-auth-key
prefix: tunnel

# development.yaml
host: localhost:8787
auth: dev-secret-key-123
prefix: ""
```

## Custom Domains

### Setup Custom Domain

1. **Add domain to Cloudflare**:
   - Add your domain to Cloudflare DNS
   - Update nameservers to Cloudflare

2. **Create Worker Route**:
   ```bash
   wrangler route publish tunnel.yourdomain.com/* flarepipe
   ```

3. **Update client configuration**:
   ```bash
   ft --host tunnel.yourdomain.com --auth your-key --forward 3000
   ```

### SSL Certificate

Cloudflare automatically provides SSL certificates for custom domains. Ensure your domain has:
- **Proxy status**: Enabled (orange cloud)
- **SSL mode**: Full or Full (strict)

## Docker Installation

For containerized deployments:

### Server (Development)
```dockerfile
# Dockerfile.server
FROM node:18-alpine
WORKDIR /app
COPY server/package*.json ./
RUN npm install
COPY server/ .
CMD ["npm", "run", "dev"]
```

### Client
```dockerfile
# Dockerfile.client
FROM node:18-alpine
RUN npm install -g flarepipe-client
ENTRYPOINT ["ft"]
```

Run with:
```bash
docker run -it flarepipe-client \
  --host your-worker.workers.dev \
  --auth your-key \
  --forward 3000
```

## Platform-Specific Notes

### Windows

Use PowerShell or Command Prompt:
```cmd
npm install -g flarepipe-client
ft --host your-worker.workers.dev --auth your-key --forward 3000
```

### macOS

Install via Homebrew (if available):
```bash
brew install flarepipe-client
```

Or use npm:
```bash
npm install -g flarepipe-client
```

### Linux

For system-wide installation:
```bash
sudo npm install -g flarepipe-client
```

Or use a Node version manager like nvm:
```bash
nvm use 18
npm install -g flarepipe-client
```

## Troubleshooting Installation

### Common Issues

#### "Wrangler command not found"
```bash
# Install wrangler globally
npm install -g wrangler

# Or use npx
npx wrangler login
```

#### "Authentication failed"
```bash
# Re-authenticate with Cloudflare
wrangler logout
wrangler login
```

#### "Worker deployment failed"
- Check your Cloudflare account limits
- Verify the worker name is unique
- Check for syntax errors in `wrangler.toml`

#### "ft command not found"
```bash
# Check global npm installation
npm list -g flarepipe-client

# Reinstall if necessary
npm uninstall -g flarepipe-client
npm install -g flarepipe-client
```

### Verification Commands

Test your installation:

```bash
# Check server deployment
curl https://your-worker.your-subdomain.workers.dev/

# Check client installation
ft --version

# Test authentication
ft --host your-worker.your-subdomain.workers.dev --auth your-key --help
```

### Debug Mode

Enable debug logging for troubleshooting:

```bash
# Server debug logs
cd server && npm run tail

# Client debug mode
ft --host your-worker.your-subdomain.workers.dev --auth your-key --forward 3000 --verbose
```

## Security Considerations

### Authentication Key Security

- **Use strong keys**: Minimum 32 characters with mixed case, numbers, symbols
- **Rotate regularly**: Change keys monthly in production
- **Environment variables**: Never commit keys to version control

```bash
# Generate secure key
openssl rand -base64 32

# Example: kJ8n2mP9vL3qR7sT6wX1yZ4aB5cD8eF2gH9iJ0kL3mN6oP
```

### Network Security

- **HTTPS only**: All communication is encrypted
- **Firewall rules**: Allow outbound HTTPS (port 443)
- **Private networks**: Keep local services on localhost/127.0.0.1


## Performance Optimization

### Server Optimization

```toml
# wrangler.toml - Enable performance features
[env.production]
name = "flarepipe"
workers_dev = false  # Use custom domain for better performance
```

### Client Optimization

```bash
# Increase concurrency for high traffic
ft --host your-worker.your-subdomain.workers.dev \
   --auth your-key \
   --forward 3000 \
   --concurrency 64
```

## Monitoring Setup

### Basic Monitoring

Monitor your tunnel with built-in status:

```bash
# Client shows real-time stats
✅ Tunnel is active and ready to receive requests
[12:34:56] Processed 5 requests (Total: 123, Success: 98.4%)
```

### Advanced Monitoring

Set up Cloudflare Analytics:

1. Enable **Worker Analytics** in Cloudflare dashboard
2. Set up **Custom Events** for tunnel metrics
3. Configure **Alerts** for error rates

### Health Checks

Monitor tunnel health:

```bash
# Server health check
curl -H "Authorization: Bearer your-key" \
  https://your-worker.your-subdomain.workers.dev/tunnel/heartbeat

# Client status
ps aux | grep ft  # Check if client is running
```

## Backup and Recovery

### Configuration Backup

Backup your configuration:

```bash
# Server configuration
cp wrangler.toml wrangler.toml.backup
wrangler secret list > secrets.backup.txt

# Client configuration  
cp tunnel.yaml tunnel.yaml.backup
```

### Disaster Recovery

1. **Server recovery**:
   ```bash
   # Redeploy from backup
   npm run deploy
   
   # Restore secrets
   npm run secret:auth
   npm run secret:prefix
   ```

2. **Client recovery**:
   ```bash
   # Reinstall client
   npm install -g flarepipe-client
   
   # Restore configuration
   ft --config tunnel.yaml.backup
   ```

## Scaling Considerations

### Horizontal Scaling

Run multiple client instances:

```bash
# Terminal 1
ft --host your-worker.your-subdomain.workers.dev --auth your-key --forward 3000 --concurrency 32

# Terminal 2  
ft --host your-worker.your-subdomain.workers.dev --auth your-key --forward 3001 --concurrency 32
```

### Load Balancing

Use multiple workers for high availability:

```toml
# Deploy to multiple workers
[env.production-us]
name = "flarepipe-us"

[env.production-eu]  
name = "flarepipe-eu"
```

## Upgrade Guide

### Server Upgrades

```bash
# Backup current deployment
wrangler secret list > secrets.backup.txt

# Update code
git pull origin main
cd server
npm install

# Deploy update
npm run deploy

# Verify deployment
curl https://your-worker.your-subdomain.workers.dev/
```

### Client Upgrades

```bash
# Check current version
ft --version

# Update to latest
npm update -g flarepipe-client

# Verify upgrade
ft --version
```

## Next Steps

Now that FlarePipe is installed:

1. **[Getting Started](getting-started)** - Create your first tunnel
2. **[Configuration](configuration)** - Learn advanced configuration
3. **[Path Routing](path-routing)** - Set up complex routing rules
4. **[Security](security)** - Implement security best practices

## Support

If you encounter issues during installation:

- **[Troubleshooting Guide](troubleshooting)** - Common problems and solutions
- **[GitHub Issues](https://github.com/bgrusnak/flarepipe/issues)** - Report bugs 

---

**Installation Complete!** 🎉 

You now have FlarePipe installed and ready to use. Continue with [Getting Started](getting-started) to create your first tunnel.