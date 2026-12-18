# Turbolucent — Deployment Guide

## Server Details

| Item | Value |
|------|-------|
| **Server** | Oracle Cloud Compute Instance (`d2c-turbolucent`) |
| **Public IP** | `68.233.98.84` |
| **OS** | Ubuntu 22.04 (Canonical) |
| **SSH User** | `ubuntu` |
| **SSH Key** | `C:\Users\oracle\ssh-key-2026-06-22.key` (Windows) |
| **Domain** | `shop.turbolucent.xyz` |
| **DNS/CDN** | Cloudflare (account: `turbolucent.xyz`) |
| **Web Server** | Apache2 with Let's Encrypt SSL |

## Project Info

| Item | Value |
|------|-------|
| **GitHub Repo** | `https://github.com/kizzor/studio.git` |
| **Branch** | `oracle` |
| **Local Dev Path** | `C:\Users\admin\studio` |
| **Server Path** | `/home/ubuntu/studio` |
| **Build Output** | `dist/` (index.html + assets/) |

## Architecture

```
Cloudflare (shop.turbolucent.xyz)
    ↓ HTTPS
Apache2 (port 80 → redirect to 443)
    ↓
/var/www/html/
    ├── index.php          → WordPress / WooCommerce backend
    ├── index.html         → React app (Turbolucent frontend)
    ├── turbolucent-index.html → React app (SPA fallback)
    └── assets/            → Built CSS/JS from Vite
```

- WordPress runs at `/var/www/html/` (backend + WooCommerce API)
- React SPA is served as `/var/www/html/index.html`
- Apache rewrite rule: all non-file, non-WordPress paths → `turbolucent-index.html` (SPA routing)
- WooCommerce API: `https://shop.turbolucent.xyz/wp-json/wc/v3`

## Deployment Steps (When Code Changes)

### 1. SSH into the Server

```powershell
# From Windows PowerShell
ssh -i "C:\Users\oracle\ssh-key-2026-06-22.key" ubuntu@68.233.98.84
```

### 2. Pull Latest Code

```bash
cd /home/ubuntu/studio
git pull origin oracle
```

### 3. Build

```bash
npm install    # only if package.json changed
npm run build
```

### 4. Deploy to Apache

```bash
# Copy React build to Apache document root
sudo cp /home/ubuntu/studio/dist/index.html /var/www/html/index.html
sudo cp /home/ubuntu/studio/dist/index.html /var/www/html/turbolucent-index.html
sudo cp -r /home/ubuntu/studio/dist/assets/* /var/www/html/assets/

# Verify
cat /var/www/html/index.html
ls /var/www/html/assets/
```

### 5. Purge Cloudflare Cache

1. Go to https://dash.cloudflare.com
2. Select **turbolucent.xyz** → **Caching** → **Configuration**
3. Click **"Purge Everything"**
4. Hard-refresh browser: `Ctrl + Shift + R`

## Apache Config

Location: `/etc/apache2/sites-enabled/turbolucent.conf`

Key rewrite rules for the React SPA:
```apache
RewriteCond %{REQUEST_URI} !^/deploy/webhook
RewriteCond %{REQUEST_URI} !^/wp-(json|admin|login|includes|content)
RewriteCond %{REQUEST_URI} !^/xmlrpc
RewriteCond %{REQUEST_URI} !^/assets/
RewriteCond %{REQUEST_URI} !^/index\.(php|html)$
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^ /turbolucent-index.html [L]
```

## Environment Variables

None required — API keys are hardcoded in source:

- **WooCommerce**: `src/woocommerceClient.ts` (consumer key + secret)
- **Supabase**: `src/supabaseClient.ts` (URL + anon key)
- **Gemini AI**: Configured via `.env` / `GEMINI_API_KEY`

## Useful Server Commands

```bash
# Check what's serving on port 80/443
sudo ss -tlnp | grep -E ':80|:443'

# Restart Apache (after config changes)
sudo systemctl restart apache2

# Check Apache error logs
sudo tail -f /var/log/apache2/error.log

# Check Apache access logs
sudo tail -f /var/log/apache2/access.log

# List Apache enabled sites
sudo ls /etc/apache2/sites-enabled/

# View site config
sudo cat /etc/apache2/sites-enabled/turbolucent.conf
```

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Site shows old content | Purge Cloudflare cache + hard refresh |
| Site shows WordPress instead of React | Ensure `/var/www/html/index.html` is the React build |
| React routes (e.g. `/product/123`) show 404 | Check Apache rewrite rules in `turbolucent.conf` |
| WooCommerce API returns errors | Check consumer key/secret in `src/woocommerceClient.ts` |
| SSH connection denied | Use key: `ssh -i "C:\Users\oracle\ssh-key-2026-06-22.key" ubuntu@68.233.98.84` |
| Build fails on server | Check Node.js version: `node --version` (need v18+) |
