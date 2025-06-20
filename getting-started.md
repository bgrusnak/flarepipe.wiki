# Getting Started with FlarePipe

This guide will help you set up FlarePipe and create your first HTTP tunnel in under 10 minutes.

## Prerequisites

Before you begin, make sure you have:

- **Cloudflare Account** (free tier is sufficient)
- **Node.js 18+** installed on your machine
- **Basic command line knowledge**
- **A local service to tunnel** (like a web server on port 3000)

## Step 1: Deploy the Server

The FlarePipe server runs as a Cloudflare Worker, providing global edge performance.

### 1.1 Clone the Repository

```bash
git clone https://github.com/bgrusnak/flarepipe.git
cd flarepipe/server
```

### 1.2 Install Dependencies

```bash
npm install
```

### 1.3 Login to Cloudflare

```bash
npx wrangler login
```

This opens your browser to authenticate with Cloudflare.

### 1.4 Set Authentication Key

```bash
npm run secret:auth
```

When prompted, enter a secure authentication key (minimum 8 characters):
```
Enter a secret value: your-secure-auth-key-123
```

### 1.5 Deploy to Cloudflare

```bash
npm run deploy
```

You'll see output like:
```
✨ Published flarepipe
   https://flarepipe.your-subdomain.workers.dev
```

**Save this URL** - you'll need it for the client configuration.

## Step 2: Install the Client

The client runs on your local machine and connects to your Cloudflare Worker.

### 2.1 Install Globally

```bash
npm install -g flarepipe-client
```

### 2.2 Verify Installation

```bash
ft --version
```

## Step 3: Create Your First Tunnel

Now let's tunnel a local service to the internet.

### 3.1 Start a Local Service

If you don't have a service running, start a simple one:

```bash
# Option 1: Python HTTP server
python3 -m http.server 3000

# Option 2: Node.js Express server
npx create-react-app my-app && cd my-app && npm start

# Option 3: Any existing service on port 3000
```

### 3.2 Start the Tunnel

```bash
ft --host flarepipe.your-subdomain.workers.dev \
   --auth your-secure-auth-key-123 \
   --forward 3000
```

Replace:
- `flarepipe.your-subdomain.workers.dev` with your Worker URL
- `your-secure-auth-key-123` with your authentication key

### 3.3 Test the Tunnel

You should see output like:
```
🚀 Fast Tunnel Client
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📡 Tunnel Host: flarepipe.your-subdomain.workers.dev
🔑 Auth Key: your***
🎯 Forward Rules:
   • All requests → localhost:3000
⚡ Concurrency: 16 requests
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✅ Tunnel is active and ready to receive requests
   Press Ctrl+C to stop the tunnel
```

### 3.4 Access Your Service

Open your browser and visit:
```
https://flarepipe.your-subdomain.workers.dev
```

You should see your local service accessible from the internet! 🎉

## Step 4: Advanced Configuration

### 4.1 Multiple Services

Route different paths to different ports:

```bash
ft --host flarepipe.your-subdomain.workers.dev \
   --auth your-secure-auth-key-123 \
   --forward 3000:/api \
   --forward 8080:/admin \
   --forward 5000:/websocket
```

This creates:
- `https://your-worker.dev/api/*` → `localhost:3000/api/*`
- `https://your-worker.dev/admin/*` → `localhost:8080/admin/*`  
- `https://your-worker.dev/websocket/*` → `localhost:5000/websocket/*`

### 4.2 Configuration File

Create `tunnel.yaml`:

```yaml
host: flarepipe.your-subdomain.workers.dev
auth: your-secure-auth-key-123
forward:
  - "3000:/api"
  - "8080:/admin"
  - 5000  # Root path
concurrency: 32
open: true
```

Run with:
```bash
ft --config tunnel.yaml
```

### 4.3 Open in Browser

Automatically open the tunnel URL:

```bash
ft --host your-worker.dev --auth your-key --forward 3000 --open
```

## Step 5: Team Collaboration

Share your tunnel with teammates by giving them the public URL:

```
https://flarepipe.your-subdomain.workers.dev
```

They can access your local development environment from anywhere in the world!

## What's Next?

Now that you have FlarePipe running, explore these topics:

### Learn More
- **[How It Works](how-it-works)** - Understand the architecture
- **[Path Routing](path-routing)** - Advanced routing configuration
- **[Security Best Practices](security)** - Secure your tunnels

### Use Cases
- **[Web Development](examples-web-dev)** - Webhook testing and development
- **[API Testing](examples-api-testing)** - External API integration
- **[Microservices](examples-microservices)** - Multi-service architecture

### Advanced Features
- **[Custom Domains](custom-domains)** - Use your own domain
- **[Performance Optimization](performance)** - Handle high traffic
- **[Monitoring](monitoring)** - Monitor tunnel health

## Common Issues

### "Connection refused"
- Verify your local service is running on the specified port
- Check that the port number in `--forward` matches your service

### "Authentication failed"  
- Verify the auth key matches between server and client
- Ensure no extra spaces in the auth key

### "Tunnel not found"
- Check that the server URL is correct
- Verify the server is deployed and accessible

For more help, see [Troubleshooting](troubleshooting).

## Support

- **GitHub Issues** - [Report bugs](https://github.com/bgrusnak/flarepipe/issues)
- **Discussions** - [Ask questions](https://github.com/bgrusnak/flarepipe/discussions)
- **Wiki** - [Browse documentation](https://github.com/bgrusnak/flarepipe/wiki)

---

**Congratulations!** 🎉 You've successfully set up FlarePipe and created your first tunnel. Your local development server is now accessible from anywhere in the world through Cloudflare's global network.