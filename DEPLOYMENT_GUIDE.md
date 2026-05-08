# 📋 Deployment Guide - Hostinger + Formspree

Complete guide to deploy Frera Safaris on Hostinger with Formspree form management.

## Quick Overview

- **Host**: Hostinger (static file hosting)
- **Forms**: Formspree (form processing & email notifications)
- **Database**: Not required (Formspree handles data)
- **Setup Time**: ~20 minutes

## 🚀 Quick Start

1. Create Formspree account → Get Form IDs
2. Update HTML forms with Form IDs
3. Upload files to Hostinger
4. Test live website
5. Done!

## 📖 Full Setup Instructions

See **[FORMSPREE_SETUP.md](FORMSPREE_SETUP.md)** for:
- Step-by-step Formspree configuration
- Form field setup
- Hostinger file upload process
- Email notification configuration
- Testing and troubleshooting

## ⚡ TL;DR (Fast Version)

### Formspree Setup (5 min)
1. Sign up at formspree.io
2. Create "Booking Form" and "Newsletter Form"
3. Copy Form IDs (short codes like: xpznwdlq)

### Update Website (2 min)
1. Open `booking.html`
   - Find: `action="https://formspree.io/f/YOUR_FORMSPREE_ID"`
   - Replace `YOUR_FORMSPREE_ID` with actual ID

2. Open `index.html`
   - Find: `action="https://formspree.io/f/YOUR_NEWSLETTER_FORMSPREE_ID"`
   - Replace `YOUR_NEWSLETTER_FORMSPREE_ID` with actual ID

### Upload to Hostinger (10 min)
1. Log in to Hostinger hPanel
2. Go to File Manager
3. Upload all files to `public_html`
4. Visit your domain/subdomain

## 📊 What Gets Deployed

✅ **Include:**
- index.html
- tours.html
- about.html
- wellness.html
- booking.html
- privacy.html
- terms.html
- css/ folder
- js/ folder
- images/ folder
- assets/ folder

❌ **Exclude:**
- Documentation files (*.md)
- Backend folder
- Temporary files

## 🔗 Resources

- Full Setup Guide: [FORMSPREE_SETUP.md](FORMSPREE_SETUP.md)
- Formspree Documentation: https://help.formspree.io
- Hostinger Support: https://support.hostinger.com
- [ ] Google Sign-In button displays
- [ ] Click button → Google login appears
- [ ] Login with authorized email
- [ ] Redirects to admin dashboard
- [ ] Admin data loads (bookings, subscribers, analytics)
- [ ] Test logout functionality
- [ ] Test magic link form

---

## Production Deployment

### Pre-Deployment Checklist ⏱️ 15 minutes

#### Security Configuration
- [ ] Generate strong JWT_SECRET (use `openssl rand -base64 32`)
- [ ] Change all placeholder values to production values
- [ ] Remove any demo/test emails from admin-users.json
- [ ] Verify no hardcoded credentials in code
- [ ] Enable HTTPS on production domain
- [ ] Update Google OAuth redirect URIs to production domain

#### Google Cloud Configuration
- [ ] Update Authorized JavaScript origins:
  - [ ] `https://yourdomain.com`
  - [ ] `www.yourdomain.com` (if applicable)
- [ ] Update Authorized redirect URIs:
  - [ ] `https://yourdomain.com/api/auth/callback`
  - [ ] `https://yourdomain.com:5000`

#### Application Configuration
- [ ] Set APP_URL to production domain in .env
- [ ] Set MONGODB_URI to production database
- [ ] Configure email service for production (Gmail App Password recommended)
- [ ] Set NODE_ENV=production in .env
- [ ] Disable debug logs in production

#### Database
- [ ] Create MongoDB Atlas cluster (if not already)
- [ ] Configure network access (whitelist production IPs)
- [ ] Create production database backup
- [ ] Test MongoDB connection from production server

#### Server Configuration
- [ ] Install Node.js on production server
- [ ] Install PM2 for process management: `npm install -g pm2`
- [ ] Create ecosystem.config.js for PM2
- [ ] Set up automatic restarts on crash
- [ ] Configure process logging

#### Domain & SSL
- [ ] Register production domain
- [ ] Configure DNS records
- [ ] Install SSL certificate (Let's Encrypt recommended)
- [ ] Verify HTTPS is working

#### Backup & Monitoring
- [ ] Set up database backups (daily minimum)
- [ ] Enable MongoDB backups in Atlas
- [ ] Set up error logging/monitoring
- [ ] Configure admin activity logs
- [ ] Test error notifications

---

## Deployment Steps

### 1. Prepare Production Server
```bash
# Install Node.js
curl -sL https://rpm.nodesource.com/setup_18.x | sudo bash -
sudo yum install nodejs

# Install PM2 globally
npm install -g pm2

# Create app directory
mkdir -p /var/www/frera-safaris
cd /var/www/frera-safaris
```

### 2. Copy Application Files
```bash
# Copy all files to production server
scp -r /path/to/Frera\ Safaris/* user@server:/var/www/frera-safaris/
```

### 3. Install Dependencies
```bash
cd /var/www/frera-safaris/backend
npm install --production
```

### 4. Configure Environment
```bash
# Create production .env file
cat > .env << EOF
GOOGLE_CLIENT_ID=YOUR_PRODUCTION_CLIENT_ID
GOOGLE_CLIENT_SECRET=YOUR_PRODUCTION_SECRET
JWT_SECRET=$(openssl rand -base64 32)
MONGODB_URI=your_production_mongodb_uri
EMAIL_USER=noreply@yourdomain.com
EMAIL_PASSWORD=your_gmail_app_password
APP_URL=https://yourdomain.com
PORT=5000
NODE_ENV=production
EOF
```

### 5. Create PM2 Configuration
```bash
cat > ecosystem.config.js << EOF
module.exports = {
  apps: [{
    name: 'frera-safaris-api',
    script: './server.js',
    cwd: './backend',
    instances: 'max',
    exec_mode: 'cluster',
    env: {
      NODE_ENV: 'production'
    },
    error_file: './logs/error.log',
    out_file: './logs/out.log',
    log_date_format: 'YYYY-MM-DD HH:mm:ss Z',
    merge_logs: true,
    autorestart: true,
    max_memory_restart: '500M',
    max_restarts: 10,
    min_uptime: '10s',
    listen_timeout: 3000,
    kill_timeout: 5000
  }]
};
EOF
```

### 6. Start Application with PM2
```bash
pm2 start ecosystem.config.js
pm2 save
pm2 startup
```

### 7. Set Up Reverse Proxy (Nginx)
```bash
# Create nginx config
cat > /etc/nginx/sites-available/frera-safaris << 'EOF'
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name yourdomain.com www.yourdomain.com;

    ssl_certificate /path/to/ssl/cert.pem;
    ssl_certificate_key /path/to/ssl/key.pem;

    # Security headers
    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;

    # Frontend (static files)
    location / {
        root /var/www/frera-safaris;
        try_files $uri $uri/ /index.html;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # Backend API
    location /api/ {
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
        proxy_read_timeout 60s;
    }
}
EOF

# Enable site
sudo ln -s /etc/nginx/sites-available/frera-safaris /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

### 8. Verify Deployment
```bash
# Check if API is running
pm2 status

# Check logs
pm2 logs frera-safaris-api

# Test API endpoint
curl https://yourdomain.com/api/health

# Monitor in real-time
pm2 monit
```

---

## Post-Deployment Testing

### Functional Testing
- [ ] Visit https://yourdomain.com/admin-login.html
- [ ] Google Sign-In button loads
- [ ] Login with authorized email
- [ ] Admin dashboard displays
- [ ] All data loads (bookings, subscribers, etc.)
- [ ] Logout works
- [ ] Token expires after 1 hour

### Security Testing
- [ ] HTTPS certificate is valid
- [ ] Unauthorized email gets "Access denied"
- [ ] API endpoints require valid token
- [ ] CORS headers are correct
- [ ] No sensitive data in logs

### Performance Testing
- [ ] Page load time < 2 seconds
- [ ] API responses < 500ms
- [ ] Database queries optimized
- [ ] Memory usage stable

### Error Handling
- [ ] Network errors handled gracefully
- [ ] Invalid tokens redirect to login
- [ ] 404/500 errors display properly
- [ ] Admin gets notified of critical errors

---

## Monitoring & Maintenance

### Daily Checks
- [ ] Application running (`pm2 status`)
- [ ] No error logs (check PM2 logs)
- [ ] Database responding normally
- [ ] Backup jobs completed

### Weekly Checks
- [ ] Review admin access logs
- [ ] Check server disk space
- [ ] Monitor memory usage
- [ ] Verify SSL certificate expiry

### Monthly Checks
- [ ] Database performance review
- [ ] Security updates for Node.js
- [ ] Update npm packages (`npm audit`)
- [ ] Review admin-users.json for inactive accounts

### Quarterly Checks
- [ ] Full security audit
- [ ] Performance optimization review
- [ ] Disaster recovery test
- [ ] Google OAuth credentials rotation

---

## Rollback Plan

If something goes wrong:

```bash
# Stop application
pm2 stop frera-safaris-api

# Restore from backup
# (restore files and database)

# Verify .env is correct
cat backend/.env

# Restart application
pm2 start ecosystem.config.js

# Check logs
pm2 logs frera-safaris-api
```

---

## Monitoring Script

Save as `monitor.sh`:
```bash
#!/bin/bash

echo "=== Frera Safaris Health Check ==="
echo ""
echo "API Status:"
curl -s https://yourdomain.com/api/health | jq

echo ""
echo "PM2 Status:"
pm2 status

echo ""
echo "Disk Space:"
df -h | grep -E "^/dev"

echo ""
echo "Memory Usage:"
free -h

echo ""
echo "Last Errors:"
tail -20 /var/www/frera-safaris/backend/logs/error.log
```

Run with: `bash monitor.sh`

---

## Emergency Contacts

| Issue | Action |
|-------|--------|
| Site down | Restart: `pm2 restart frera-safaris-api` |
| Database error | Check MongoDB connection in .env |
| High memory | Stop PM2: `pm2 stop frera-safaris-api` |
| SSL cert expired | Renew with Let's Encrypt: `certbot renew` |

---

## Summary

✅ Pre-deployment: 45 minutes
✅ Deployment: 30 minutes
✅ Testing: 20 minutes
✅ Monitoring setup: 15 minutes

**Total: ~2 hours from preparation to live deployment**

---

*Safe and secure deployment of Google OAuth admin panel.*
