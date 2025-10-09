# 🚀 UAV Dashboard - Production Deployment Guide
## Deploy ke Digital Ocean dengan Domain swarnakasaiteratd.tech

> **Target**: Dashboard dapat diakses dewan juri KRTI 2025 secara real-time dengan semua fungsi (MQTT, GPS tracking, emergency stop) berfungsi optimal seperti di localhost.

---

## 📋 Prerequisites Checklist

✅ **Yang Anda Miliki**:
- [x] Domain: `swarnakasaiteratd.tech` dari .tech domain
- [x] Digital Ocean credit $200 (GitHub Student Pack)
- [x] Dashboard UAV working di localhost (`http://localhost:3003`)
- [x] ESP32 dengan firmware MQTT (publish ke HiveMQ broker)
- [x] Authentication system sudah di-bypass (login system exist)

✅ **Yang Akan Kita Setup**:
- [ ] Ubuntu VPS 22.04 LTS di Digital Ocean
- [ ] Nginx reverse proxy untuk HTTPS + WebSocket
- [ ] SSL Certificate dari Let's Encrypt (gratis, auto-renew)
- [ ] PM2 process manager untuk keep dashboard always running
- [ ] Firewall dengan port yang tepat (80, 443, 3003)

---

## 🏗️ FASE 1: Setup Digital Ocean Droplet

### 1.1 Buat Droplet (VPS)

1. **Login ke Digital Ocean**: https://cloud.digitalocean.com
2. **Create > Droplets**
3. **Pilih Spesifikasi**:
   ```
   📍 Region: Singapore (closest to Indonesia, latency rendah)
   🖼️ Image: Ubuntu 22.04 LTS x64
   💰 Plan: Basic - Regular Intel
       - $12/month (2 GB RAM / 2 CPU / 60 GB SSD / 3 TB Transfer)
       ⚠️ Minimal 2GB RAM untuk Socket.IO + MQTT real-time
   
   🔐 Authentication: SSH Key (RECOMMENDED) atau Password
       - Jika pilih SSH Key, generate di laptop:
         powershell: ssh-keygen -t rsa -b 4096 -C "your@email.com"
         Copy isi file: C:\Users\YourName\.ssh\id_rsa.pub
   
   🏷️ Hostname: uav-dashboard-krti-2025
   ```

4. **Advanced Options** (optional tapi recommended):
   - ✅ Enable monitoring (gratis)
   - ✅ Enable IPv6
   - ✅ User data (paste script di bawah untuk auto-update):
   ```bash
   #!/bin/bash
   apt-get update
   apt-get upgrade -y
   apt-get install -y curl git ufw fail2ban
   ```

5. **Create Droplet** → Tunggu 1-2 menit
6. **Catat IP Address** yang muncul (contoh: `142.93.XXX.XXX`)

---

## 🌐 FASE 2: Konfigurasi Domain DNS

### 2.1 Pointing Domain ke Digital Ocean

1. **Login ke Dashboard .tech domain** (cek email registrasi untuk link)
2. **Navigate ke DNS Management / Nameservers**
3. **Pilih salah satu metode**:

#### **Metode A: Digital Ocean Nameservers (RECOMMENDED)**
```
Ganti nameservers domain ke Digital Ocean:
ns1.digitalocean.com
ns2.digitalocean.com
ns3.digitalocean.com
```

Lalu di Digital Ocean:
- **Networking > Domains > Add Domain**
- Masukkan: `swarnakasaiteratd.tech`
- **Add A Record**:
  ```
  Type: A
  Hostname: @ (root domain)
  Will Direct To: [Pilih droplet: uav-dashboard-krti-2025]
  TTL: 3600
  ```
- **Add A Record** untuk www:
  ```
  Type: A
  Hostname: www
  Will Direct To: [Pilih droplet: uav-dashboard-krti-2025]
  TTL: 3600
  ```

#### **Metode B: Custom DNS Records**
Di dashboard .tech domain, tambahkan:
```
Type    Name    Value                   TTL
A       @       142.93.XXX.XXX         3600
A       www     142.93.XXX.XXX         3600
```

### 2.2 Verifikasi DNS Propagation

Tunggu 5-60 menit, lalu cek:
```powershell
# Di PowerShell laptop Anda
nslookup swarnakasaiteratd.tech

# Harusnya return IP droplet Anda:
# Server:  dns.google
# Address:  8.8.8.8
# Name:    swarnakasaiteratd.tech
# Address: 142.93.XXX.XXX
```

Online tool: https://dnschecker.org/#A/swarnakasaiteratd.tech

---

## 🔧 FASE 3: Setup Server Environment

### 3.1 Connect ke VPS

```powershell
# Di PowerShell laptop
ssh root@142.93.XXX.XXX
# Atau jika pakai SSH key:
ssh -i C:\Users\YourName\.ssh\id_rsa root@142.93.XXX.XXX

# Atau pakai domain (setelah DNS propagate):
ssh root@swarnakasaiteratd.tech
```

**SEMUA COMMAND SELANJUTNYA DIJALANKAN DI VPS** (kecuali yang ditandai "Local")

### 3.2 Update System & Install Dependencies

```bash
# Update package list
sudo apt update && sudo apt upgrade -y

# Install essentials
sudo apt install -y curl git build-essential ufw nginx certbot python3-certbot-nginx

# Install Node.js 18 LTS (required untuk dashboard)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Verify installations
node -v   # Should show v18.x.x
npm -v    # Should show 9.x.x
nginx -v  # Should show nginx/1.18.x or higher

# Install PM2 (process manager untuk keep app running)
sudo npm install -g pm2

# Setup PM2 startup script (auto-restart on VPS reboot)
pm2 startup systemd
# Copy-paste command yang muncul (biasanya: sudo env PATH=...)
```

### 3.3 Setup Firewall (UFW)

```bash
# Allow SSH (IMPORTANT! Jangan sampai locked out)
sudo ufw allow OpenSSH
sudo ufw allow 22/tcp

# Allow HTTP & HTTPS
sudo ufw allow 'Nginx Full'
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Allow Node.js app port (internal, optional)
sudo ufw allow 3003/tcp

# Enable firewall
sudo ufw enable
# Confirm: y

# Check status
sudo ufw status verbose
```

### 3.4 Create Deployment User (Security Best Practice)

```bash
# Jangan run app sebagai root
adduser deploy
# Isi password, info lainnya bisa enter-enter saja

# Add to sudo group
usermod -aG sudo deploy

# Switch to deploy user
su - deploy
```

---

## 📦 FASE 4: Deploy Dashboard Code

### 4.1 Upload Code ke Server

**Opsi A: Git Clone (RECOMMENDED)**
```bash
# Di VPS sebagai user deploy
cd ~
git clone https://github.com/Arrsahzyy/KRTI-MQTT-TD-2025.git
cd KRTI-MQTT-TD-2025/DASHBOARD

# Install dependencies
npm install --production
```

**Opsi B: Manual Upload via SCP (dari laptop)**
```powershell
# Di PowerShell laptop (Local)
cd "E:\PROJECT\UAV DASHBOARD LAST"

# Compress DASHBOARD folder
Compress-Archive -Path "DASHBOARD\*" -DestinationPath dashboard-deploy.zip

# Upload via SCP
scp dashboard-deploy.zip deploy@swarnakasaiteratd.tech:~/

# Lalu di VPS:
# unzip dashboard-deploy.zip -d ~/uav-dashboard
# cd ~/uav-dashboard
# npm install --production
```

### 4.2 Create Production .env File

```bash
# Di VPS: ~/KRTI-MQTT-TD-2025/DASHBOARD/
nano .env
```

Paste konfigurasi berikut (sesuaikan nilai):
```bash
# =============================================================================
# SERVER CONFIGURATION
# =============================================================================
NODE_ENV=production
PORT=3003

# =============================================================================
# SECURITY CONFIGURATION
# =============================================================================

# CORS - Allow domain production
ALLOWED_ORIGINS=https://swarnakasaiteratd.tech,https://www.swarnakasaiteratd.tech,http://swarnakasaiteratd.tech

# JWT Secret - GANTI dengan random string 32+ karakter
JWT_SECRET=krti2025-uav-dashboard-super-secret-jwt-key-change-this-production

# Session Secret - GANTI dengan random string 32+ karakter
SESSION_SECRET=krti2025-session-secret-key-ultra-secure-change-in-production

# Connection limits
MAX_CONNECTIONS_PER_IP=50

# Rate limiting (lebih generous untuk juri)
RATE_LIMIT_WINDOW=60000
RATE_LIMIT_MAX=200

# =============================================================================
# TELEMETRY CONFIGURATION
# =============================================================================

# Connection timeout (milliseconds)
CONNECTION_TIMEOUT=15000

# Monitoring interval
MONITOR_INTERVAL=5000

# Data retention
MAX_HISTORY_SIZE=2000
DATA_RETENTION_HOURS=48

# Payload limits
MAX_PAYLOAD_SIZE=2048

# Deduplication
DEDUP_WINDOW_MS=3000

# =============================================================================
# MQTT CONFIGURATION (HiveMQ Broker - Tetap sama seperti di local)
# =============================================================================

MQTT_BROKER=wss://broker.hivemq.com:8884/mqtt
MQTT_ENABLED=true
MQTT_CLIENT_ID=uav-dashboard-production-krti2025
MQTT_RECONNECT_PERIOD=5000
MQTT_CONNECT_TIMEOUT=30000

# MQTT Topics (sesuai ESP32 firmware - JANGAN DIUBAH)
MQTT_TOPIC_GPS=awikwokgps
MQTT_TOPIC_VOLTAGE=awikwoktegangan
MQTT_TOPIC_CURRENT=awikwokarus
MQTT_TOPIC_POWER=awikwokdaya
MQTT_TOPIC_RELAY=awikwokrelay
MQTT_TOPIC_EMERGENCY=awikwokemergency
MQTT_TOPIC_SPEED=awikwokkecepatan

# =============================================================================
# LOGGING & MONITORING
# =============================================================================

LOG_LEVEL=info
ENABLE_METRICS=true
ENABLE_DEBUG=false

# =============================================================================
# DUMMY DATA (DISABLE di production!)
# =============================================================================

DUMMY_DATA_ENABLED=false
```

**Generate secure secrets** (di VPS):
```bash
# Generate JWT_SECRET
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

# Generate SESSION_SECRET
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

# Copy hasil dan paste ke .env di baris JWT_SECRET dan SESSION_SECRET
```

Save: `Ctrl+X` → `Y` → `Enter`

### 4.3 Update ecosystem.config.js untuk Production

```bash
nano ecosystem.config.js
```

Update bagian `deploy` dan `env_production`:
```javascript
module.exports = {
  apps: [{
    name: 'uav-dashboard',
    script: './server_fixed.js',
    
    instances: 1,
    exec_mode: 'fork',
    
    env_production: {
      NODE_ENV: 'production',
      PORT: 3003
    },
    
    // Logging
    log_date_format: 'YYYY-MM-DD HH:mm:ss Z',
    error_file: './logs/error.log',
    out_file: './logs/out.log',
    
    // Auto-restart config
    autorestart: true,
    watch: false,
    max_memory_restart: '1G',
    restart_delay: 4000,
    
    // Graceful shutdown
    kill_timeout: 10000,
    listen_timeout: 5000,
    
    // Monitoring
    min_uptime: '10s',
    max_restarts: 10,
    
    node_args: '--max-old-space-size=1024'
  }]
};
```

### 4.4 Create logs directory

```bash
mkdir -p logs
chmod 755 logs
```

### 4.5 Test Run Server

```bash
# Test manual dulu (jangan langsung PM2)
node server_fixed.js
```

Expected output:
```
🚀 Server starting in production mode...
✅ MQTT Bridge initialized successfully
✅ Connected to MQTT Broker: wss://broker.hivemq.com:8884/mqtt
🔒 Security middleware enabled: helmet, CORS, rate limiting
🎯 Server running on http://localhost:3003
```

**Jika ada error**, cek:
- Dependencies installed: `npm list mqtt socket.io express`
- .env file exists: `ls -la .env`
- Port 3003 available: `netstat -tulpn | grep 3003`

Press `Ctrl+C` untuk stop.

### 4.6 Start dengan PM2

```bash
# Start app dengan PM2
pm2 start ecosystem.config.js --env production

# Check status
pm2 status

# View logs real-time
pm2 logs uav-dashboard

# Save PM2 process list (auto-start on reboot)
pm2 save

# Enable startup script
pm2 startup
# Copy-paste command yang muncul jika ada
```

PM2 Commands cheat sheet:
```bash
pm2 restart uav-dashboard   # Restart app
pm2 stop uav-dashboard       # Stop app
pm2 delete uav-dashboard     # Remove from PM2
pm2 logs uav-dashboard       # View logs
pm2 monit                    # Real-time monitoring
pm2 reload uav-dashboard     # Zero-downtime reload
```

---

## 🔒 FASE 5: Setup SSL Certificate (HTTPS)

**Mengapa HTTPS wajib?**
- WebSocket MQTT (`wss://`) hanya berfungsi jika dashboard pakai HTTPS
- Browser modern block mixed content (HTTPS page → WS connection)
- Keamanan data telemetry ESP32 ↔ Dashboard

### 5.1 Install Let's Encrypt Certificate

```bash
# Pastikan Nginx sudah running
sudo systemctl status nginx

# Dapatkan SSL certificate (otomatis configure Nginx)
sudo certbot --nginx -d swarnakasaiteratd.tech -d www.swarnakasaiteratd.tech

# Ikuti prompt:
# 1. Email: (masukkan email Anda untuk renewal notifications)
# 2. Agree to Terms: Y
# 3. Share email: N (optional)
# 4. Redirect HTTP to HTTPS: 2 (pilih option ini - auto redirect)
```

Expected output:
```
Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/swarnakasaiteratd.tech/fullchain.pem
Key is saved at:         /etc/letsencrypt/live/swarnakasaiteratd.tech/privkey.pem
```

### 5.2 Test Auto-Renewal

```bash
# Test renewal (dry-run, tidak benar-benar renew)
sudo certbot renew --dry-run

# Setup auto-renewal cron job (certbot biasanya auto-install ini)
sudo crontab -e
# Add line (pilih editor nano):
0 12 * * * /usr/bin/certbot renew --quiet
```

---

## 🌐 FASE 6: Configure Nginx Reverse Proxy

Nginx akan:
- Handle HTTPS (port 443)
- Proxy requests ke Node.js app (port 3003)
- Upgrade WebSocket connections (Socket.IO + MQTT)
- Serve static files efisien
- Load balancing (jika scale nanti)

### 6.1 Create Nginx Config

```bash
# Backup default config
sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default.backup

# Create new site config
sudo nano /etc/nginx/sites-available/uav-dashboard
```

Paste konfigurasi berikut:
```nginx
##
# UAV Dashboard - Nginx Configuration
# KRTI 2025 - Production
##

# Redirect HTTP to HTTPS
server {
    listen 80;
    listen [::]:80;
    
    server_name swarnakasaiteratd.tech www.swarnakasaiteratd.tech;
    
    # Let's Encrypt ACME challenge
    location /.well-known/acme-challenge/ {
        root /var/www/html;
    }
    
    # Redirect all other traffic to HTTPS
    location / {
        return 301 https://$server_name$request_uri;
    }
}

# HTTPS Server
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    
    server_name swarnakasaiteratd.tech www.swarnakasaiteratd.tech;
    
    # SSL Configuration (managed by Certbot)
    ssl_certificate /etc/letsencrypt/live/swarnakasaiteratd.tech/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/swarnakasaiteratd.tech/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
    
    # Security Headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    
    # Logging
    access_log /var/log/nginx/uav-dashboard-access.log;
    error_log /var/log/nginx/uav-dashboard-error.log warn;
    
    # Max upload size (untuk telemetry data)
    client_max_body_size 10M;
    
    # Timeouts untuk long-polling connections
    proxy_read_timeout 300s;
    proxy_connect_timeout 75s;
    
    # Root location - Proxy ke Node.js app
    location / {
        proxy_pass http://localhost:3003;
        proxy_http_version 1.1;
        
        # Preserve original request info
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # WebSocket support (CRITICAL untuk Socket.IO)
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        
        # Buffering
        proxy_buffering off;
        proxy_cache_bypass $http_upgrade;
    }
    
    # Socket.IO specific endpoint
    location /socket.io/ {
        proxy_pass http://localhost:3003/socket.io/;
        proxy_http_version 1.1;
        
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # WebSocket upgrade headers
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        
        # Socket.IO specific timeouts
        proxy_read_timeout 300s;
        proxy_send_timeout 300s;
        
        # No buffering untuk real-time
        proxy_buffering off;
    }
    
    # Static files (jika ada assets folder)
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        proxy_pass http://localhost:3003;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
    
    # Health check endpoint
    location /health {
        proxy_pass http://localhost:3003/health;
        access_log off;
    }
    
    # API endpoints
    location /api/ {
        proxy_pass http://localhost:3003/api/;
        proxy_http_version 1.1;
        
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # Timeout untuk API calls
        proxy_read_timeout 60s;
    }
    
    # Deny access to hidden files
    location ~ /\. {
        deny all;
        access_log off;
        log_not_found off;
    }
}
```

Save: `Ctrl+X` → `Y` → `Enter`

### 6.2 Enable Site & Test Config

```bash
# Create symlink to enable site
sudo ln -s /etc/nginx/sites-available/uav-dashboard /etc/nginx/sites-enabled/

# Remove default site (optional)
sudo rm /etc/nginx/sites-enabled/default

# Test Nginx configuration
sudo nginx -t

# Expected output:
# nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
# nginx: configuration file /etc/nginx/nginx.conf test is successful
```

### 6.3 Restart Nginx

```bash
# Reload Nginx dengan config baru
sudo systemctl reload nginx

# Check status
sudo systemctl status nginx

# Jika ada error, check logs:
sudo tail -f /var/log/nginx/error.log
```

---

## 🛸 FASE 7: Update ESP32 Firmware (TIDAK PERLU UBAH MQTT!)

**PENTING**: HiveMQ broker (`wss://broker.hivemq.com:8884/mqtt`) adalah **public broker**, jadi ESP32 TIDAK perlu diubah sama sekali! Dashboard production akan subscribe ke topic yang sama.

### Yang Perlu Diverifikasi di ESP32:

1. **WiFi credentials** (`sodiq.ino` lines 11-12):
   ```cpp
   // Pastikan ESP32 connect ke WiFi yang sama dengan environment saat demo
   const char* ssid = "WiFi-Venue-KRTI";
   const char* password = "password-wifi-venue";
   ```

2. **MQTT broker** (TETAP SAMA - jangan diubah):
   ```cpp
   const char* mqtt_server = "broker.hivemq.com";
   const int mqtt_port = 1883; // Port TCP biasa untuk ESP32
   ```

3. **MQTT topics** (hardcoded, JANGAN DIUBAH):
   ```cpp
   Topics yang ESP32 publish:
   - awikwokgps
   - awikwoktegangan
   - awikwokarus
   - awikwokdaya
   - awikwokkecepatan
   - awikwokrelay (echo status)
   
   Topics yang ESP32 subscribe:
   - awikwokemergency (listen untuk emergency stop dari dashboard)
   ```

### Testing ESP32 Connection:

```bash
# Di VPS, cek apakah server menerima data dari ESP32
pm2 logs uav-dashboard --lines 50

# Harusnya muncul log seperti:
# ✅ MQTT Message received - Topic: awikwoktegangan, Value: 12.45
# ✅ MQTT Message received - Topic: awikwokarus, Value: 2.30
# ✅ Broadcasting telemetry to X clients
```

**Jika ESP32 tidak connect**:
1. Cek Serial Monitor ESP32 @ 115200 baud
2. Pastikan WiFi connected: log `"Terhubung ke WiFi"`
3. Pastikan MQTT connected: log `"Terhubung!"` (ke HiveMQ)
4. Ping HiveMQ dari ESP32 network: `ping broker.hivemq.com`

---

## 🧪 FASE 8: Testing & Verification

### 8.1 Test Dashboard Access

**Dari laptop/HP Anda**:
1. Buka browser: `https://swarnakasaiteratd.tech`
2. **Expected**:
   - Login page muncul (jika auth enabled)
   - Atau langsung dashboard (jika bypass)
   - HTTPS lock icon muncul (hijau/aman)
   - No certificate errors

3. **Test Login** (jika ada auth):
   ```
   Default credentials (cek auth-db.js untuk list lengkap):
   Username: admin
   Password: (check file atau bypass jika sudah setup)
   ```

### 8.2 Test Real-Time Telemetry

1. **Power ON ESP32** dengan GPS + INA219 sensor connected
2. **Di dashboard**, cek:
   - [ ] Status indicator berubah "Connected to ESP32" (hijau)
   - [ ] Voltage/Current/Power chart updating setiap 1 detik
   - [ ] GPS marker bergerak di map jika GPS fix
   - [ ] Speed indicator showing data
   - [ ] Battery stats updating

3. **Open browser console** (F12):
   ```javascript
   // Harusnya muncul logs:
   [Socket.IO] Connected to server
   [MQTT] Connected to broker
   [TelemetryUpdate] Received data: {battery_voltage: 12.45, ...}
   [GPS-Update] New position: {lat: -5.xxx, lng: 105.xxx}
   ```

### 8.3 Test Multi-User Access

**Simulasi dewan juri** (buka 5+ tabs/devices):
1. Laptop Anda: `https://swarnakasaiteratd.tech`
2. HP Anda: `https://swarnakasaiteratd.tech`
3. Minta teman buka dari HP/laptop mereka
4. Semua device harusnya:
   - Terima data real-time simultaneously
   - Chart update synchronized
   - No lag/delay >2 detik
   - GPS tracking sama untuk semua

**Check server load**:
```bash
# Di VPS
pm2 monit

# Check connected clients
pm2 logs uav-dashboard | grep "Client connected"
# Harusnya muncul: "Client connected: 5 total clients"
```

### 8.4 Test Emergency Stop System

**CRITICAL - Test dengan ESP32 nyala!**

1. Di dashboard, klik **"Emergency Stop"** button
2. Confirm di modal
3. **Expected behavior**:
   - Modal countdown 5 detik
   - ESP32 relay turn OFF (LED indicator mati jika ada)
   - Dashboard show success toast
   - Log di PM2:
     ```bash
     pm2 logs uav-dashboard --lines 20
     # Output:
     # ⚠️ Emergency stop triggered by user XXX
     # 📤 Publishing MQTT: awikwokemergency = "on"
     ```
   - Serial Monitor ESP32:
     ```
     Relay: ON -> OFF
     Emergency mode activated
     ```

4. **Recovery**: Reload dashboard atau publish `awikwokemergency: "off"` manual

### 8.5 Performance Benchmarks

**Expected metrics** (untuk 10-20 concurrent users):
```bash
# Check PM2 metrics
pm2 monit

# CPU usage: <50%
# Memory: <800 MB (dari 2 GB available)
# Event loop latency: <50ms
# Connected clients: 10-20
```

**Load test** (optional - dari laptop):
```powershell
# Install Apache Bench (Windows)
# Download dari: https://www.apachelounge.com/download/

# Test HTTP load
ab -n 1000 -c 10 https://swarnakasaiteratd.tech/

# Expected:
# Requests per second: >100
# Time per request: <100ms
# Failed requests: 0
```

---

## 🔧 TROUBLESHOOTING GUIDE

### Problem: Dashboard tidak bisa diakses

**Check list**:
```bash
# 1. Check Nginx running
sudo systemctl status nginx
# Fix: sudo systemctl restart nginx

# 2. Check Node.js app running
pm2 status
# Fix: pm2 restart uav-dashboard

# 3. Check firewall
sudo ufw status
# Should show: 80/tcp, 443/tcp, 22/tcp ALLOW

# 4. Check DNS
nslookup swarnakasaiteratd.tech
# Should return VPS IP

# 5. Check SSL certificate
sudo certbot certificates
# Should show valid until date

# 6. Check Nginx logs
sudo tail -f /var/log/nginx/error.log

# 7. Check app logs
pm2 logs uav-dashboard --err
```

### Problem: Login berhasil tapi kembali ke halaman login

**Gejala**: Username/password + bypass code diterima (response `success: true`), tetapi page reload ke `/login.html` dan dashboard tidak terbuka.

**Penyebab umum**: Cookie session tidak tersimpan karena request HTTPS melewati reverse proxy (Nginx) namun Express tidak percaya terhadap proxy tersebut sehingga `secure` cookie tidak dikirim.

**Langkah perbaikan**:

```bash
# 1. Pastikan situs diakses lewat HTTPS
curl -I https://swarnakasaiteratd.tech | head -n 1
# Output harus: HTTP/2 200

# 2. Pastikan NODE_ENV=production di file .env
grep NODE_ENV ~/KRTI-MQTT-TD-2025/DASHBOARD/.env

# 3. Cek log server - harus muncul pesan berikut setelah restart PM2:
pm2 logs uav-dashboard --lines 30 | grep "Trust proxy enabled"
# Jika tidak ada, jalankan: pm2 restart uav-dashboard

# 4. Validasi header dari Nginx mengirim X-Forwarded-Proto=https
sudo tail -n 20 /var/log/nginx/uav-dashboard-access.log | grep login

# 5. Test cookie dari browser
#   - Buka DevTools → Application → Cookies → https://swarnakasaiteratd.tech
#   - Harus ada cookie bernama "uav.session.id"
```

Jika cookie masih tidak muncul:

- Pastikan blok `location /` di `/etc/nginx/sites-enabled/uav-dashboard` memiliki `proxy_set_header X-Forwarded-Proto $scheme;` (lihat template repo).
- Akses hanya melalui `https://` (bukan `http://`). Jika masih menggunakan HTTP saja untuk debugging, sementara jalankan `NODE_ENV=development` sehingga cookie tidak `secure`, lalu kembalikan ke `production` setelah HTTPS aktif.

### Problem: WebSocket/Socket.IO tidak connect

**Symptoms**: Dashboard stuck "Connecting...", no real-time data

**Fix**:
```bash
# 1. Check Nginx WebSocket config
sudo nginx -t
# Pastikan ada: proxy_set_header Upgrade $http_upgrade;

# 2. Check browser console
# Error: "WebSocket connection failed"
# → Check CORS in .env: ALLOWED_ORIGINS harus include https://swarnakasaiteratd.tech

# 3. Test WebSocket langsung
# Install wscat: npm install -g wscat
wscat -c wss://swarnakasaiteratd.tech/socket.io/?EIO=4&transport=websocket

# 4. Check Socket.IO endpoint
curl https://swarnakasaiteratd.tech/socket.io/?EIO=4&transport=polling
# Should return binary response (not 404)
```

### Problem: MQTT data tidak masuk

**Check**:
```bash
# 1. Check MQTT bridge di server
pm2 logs uav-dashboard | grep MQTT
# Expected: "✅ Connected to MQTT Broker"

# 2. Test subscribe manual (di VPS)
npm install -g mqtt
mqtt sub -h broker.hivemq.com -t 'awikwokgps' -t 'awikwoktegangan' -v

# 3. Check ESP32 Serial Monitor
# Expected: "Tegangan : 12.45 V" setiap 1 detik
# If not publishing → check ESP32 WiFi/MQTT connection

# 4. Check MQTT topics in code
grep -r "awikwok" ~/KRTI-MQTT-TD-2025/DASHBOARD/
# Pastikan topic names match ESP32 firmware
```

### Problem: SSL certificate error

**Fix**:
```bash
# Re-generate certificate
sudo certbot delete --cert-name swarnakasaiteratd.tech
sudo certbot --nginx -d swarnakasaiteratd.tech -d www.swarnakasaiteratd.tech

# Check certificate files exist
sudo ls -la /etc/letsencrypt/live/swarnakasaiteratd.tech/
# Should have: fullchain.pem, privkey.pem

# Test SSL
openssl s_client -connect swarnakasaiteratd.tech:443 -servername swarnakasaiteratd.tech
```

### Problem: High CPU/Memory usage

**Diagnosis**:
```bash
# 1. Check process stats
pm2 monit

# 2. Check connected clients
pm2 logs uav-dashboard | grep "total clients"

# 3. Increase PM2 memory limit
pm2 stop uav-dashboard
# Edit ecosystem.config.js: max_memory_restart: '2G'
pm2 start ecosystem.config.js --env production

# 4. Enable PM2 monitoring
pm2 install pm2-logrotate
pm2 set pm2-logrotate:max_size 10M
pm2 set pm2-logrotate:retain 7
```

### Problem: Dashboard lambat/lag

**Optimize**:
```bash
# 1. Enable Nginx gzip compression
sudo nano /etc/nginx/nginx.conf
# Add in http block:
gzip on;
gzip_vary on;
gzip_proxied any;
gzip_comp_level 6;
gzip_types text/plain text/css text/xml text/javascript application/json application/javascript application/xml+rss;

sudo systemctl reload nginx

# 2. Check telemetry update rate
# Di browser console:
window.telemetryDataManager.currentData
# Frekuensi update harusnya 1Hz (1000ms)

# 3. Reduce chart history
# Edit script.js: CLIENT_CONFIG.UI.CHART_POINTS = 30 (dari 50)

# 4. Monitor network
# Browser DevTools → Network tab
# Check payload sizes < 5KB per message
```

---

## 📊 MONITORING & MAINTENANCE

### Daily Checks (Selama Kompetisi)

```bash
# SSH ke server
ssh deploy@swarnakasaiteratd.tech

# 1. Check app status
pm2 status

# 2. Check logs untuk errors
pm2 logs uav-dashboard --lines 100 --err

# 3. Check disk space
df -h
# / should have >5GB free

# 4. Check memory
free -h
# Available should be >500MB

# 5. Check connected users
pm2 logs uav-dashboard | grep "total clients" | tail -1

# 6. Check SSL certificate expiry
sudo certbot certificates
# Valid until: (should be >30 days)

# 7. Test access
curl -I https://swarnakasaiteratd.tech
# HTTP/2 200 OK
```

### Log Management

```bash
# View real-time logs
pm2 logs uav-dashboard

# View specific log files
pm2 logs uav-dashboard --err  # Errors only
pm2 logs uav-dashboard --out  # Output only

# Clear old logs
pm2 flush uav-dashboard

# Archive logs (sebelum kompetisi)
cp ~/KRTI-MQTT-TD-2025/DASHBOARD/logs/error.log ~/logs-backup/error-$(date +%Y%m%d).log

# Auto log rotation (PM2 module)
pm2 install pm2-logrotate
pm2 set pm2-logrotate:max_size 10M
pm2 set pm2-logrotate:retain 7
pm2 set pm2-logrotate:compress true
```

### Backup Strategy

**Before Competition Day**:
```bash
# 1. Backup database (auth users)
cp ~/KRTI-MQTT-TD-2025/DASHBOARD/auth.db ~/backup/auth-$(date +%Y%m%d).db
cp ~/KRTI-MQTT-TD-2025/DASHBOARD/sessions.db ~/backup/sessions-$(date +%Y%m%d).db

# 2. Backup .env
cp ~/KRTI-MQTT-TD-2025/DASHBOARD/.env ~/backup/.env-$(date +%Y%m%d)

# 3. Backup Nginx config
sudo cp /etc/nginx/sites-available/uav-dashboard ~/backup/nginx-$(date +%Y%m%d).conf

# 4. Create full snapshot
# Di Digital Ocean dashboard → Droplets → uav-dashboard → Snapshots
# Create snapshot: "pre-competition-$(date +%Y%m%d)"
```

### Emergency Rollback

Jika terjadi error critical saat demo:

```bash
# 1. Restart app
pm2 restart uav-dashboard

# 2. Jika masih error, restore dari backup
pm2 stop uav-dashboard
cd ~/KRTI-MQTT-TD-2025/DASHBOARD
git reset --hard HEAD~1  # Undo last commit
npm install
pm2 start ecosystem.config.js --env production

# 3. Nuclear option: Restore snapshot
# Di Digital Ocean dashboard → Droplets → Restore from snapshot
# Pilih snapshot terakhir yang working
```

---

## 🎯 FINAL PRE-COMPETITION CHECKLIST

**1 Week Before**:
- [ ] Domain DNS fully propagated (test dari 3+ devices/networks)
- [ ] SSL certificate valid (check: https://www.ssllabs.com/ssltest/analyze.html?d=swarnakasaiteratd.tech)
- [ ] Snapshot/backup created di Digital Ocean
- [ ] Load test dengan 20+ concurrent users
- [ ] Test emergency stop dari 5 different browsers
- [ ] Verify GPS tracking dengan real ESP32 flight
- [ ] Auth bypass working (atau test credentials dengan juri)

**1 Day Before**:
- [ ] Check VPS uptime: `uptime` (should be >7 days)
- [ ] Clear old logs: `pm2 flush`
- [ ] Restart app fresh: `pm2 restart uav-dashboard`
- [ ] Test dari venue WiFi (jika sudah ada akses)
- [ ] Print/save login credentials untuk juri
- [ ] Backup auth.db latest version

**Competition Day Morning**:
- [ ] `pm2 status` → all green
- [ ] `pm2 monit` → CPU <20%, Mem <500MB
- [ ] `curl https://swarnakasaiteratd.tech` → HTTP 200
- [ ] Browser test: chart updating, GPS tracking
- [ ] ESP32 connected dan publishing data
- [ ] Share URL + credentials ke juri

**During Demo**:
- [ ] Monitor PM2 logs: `pm2 logs uav-dashboard`
- [ ] Keep SSH session open di laptop backup
- [ ] Screenshot dashboard sebelum flight (bukti working)
- [ ] Rekam video dashboard real-time selama flight

---

## 💰 COST ESTIMATION

**Monthly Costs** (Digital Ocean):
- Droplet (2GB RAM): **$12/month**
- Bandwidth: Included 3TB (cukup untuk 1000+ users)
- Snapshot backups: **$1/month** (optional)
- **Total: ~$13/month**

**Your $200 Credit** = 15+ bulan gratis hosting! 🎉

Setelah kompetisi selesai:
- Destroy droplet jika tidak diperlukan lagi
- Atau downgrade ke $6/month plan (1GB RAM) untuk portfolio

---

## 🆘 EMERGENCY CONTACTS & RESOURCES

**Jika Stuck**:
1. Digital Ocean Community: https://www.digitalocean.com/community/questions
2. PM2 Docs: https://pm2.keymetrics.io/docs/usage/quick-start/
3. Nginx Docs: https://nginx.org/en/docs/
4. Let's Encrypt Help: https://community.letsencrypt.org/

**Remote Support** (jika minta bantuan teman):
```bash
# Give temporary SSH access
sudo adduser helper
sudo usermod -aG sudo helper
# Share IP + username:password

# Atau pakai TeamViewer/AnyDesk untuk remote laptop Anda
```

**Monitoring Tools**:
- Uptime Robot: https://uptimerobot.com/ (free monitoring, email alert jika down)
- StatusCake: https://www.statuscake.com/ (ping test every 5 min)

---

## 🎓 LESSONS LEARNED & BEST PRACTICES

**Untuk Kompetisi KRTI**:
1. ✅ **Always have backup**: Snapshot VPS sebelum demo
2. ✅ **Test from venue WiFi**: Beberapa WiFi block WebSocket
3. ✅ **Print credentials**: Juri perlu login, pastikan credentials jelas
4. ✅ **Monitor during demo**: Buka PM2 logs di laptop kedua
5. ✅ **Screenshot everything**: Bukti dashboard working sebelum terbang
6. ✅ **Rehearsal**: Simulate full demo flow 2-3 kali sebelum hari H

**Security Notes**:
- Auth bypass OK untuk demo (tapi disable setelah kompetisi)
- HTTPS wajib (MQTT WebSocket tidak jalan tanpa SSL)
- Rate limiting protect dari DDoS/spam
- Jangan expose PM2 web dashboard ke public (port 9615)

**Performance Tips**:
- Nginx caching untuk static files
- PM2 cluster mode jika scale >50 users (edit ecosystem: instances: 2)
- CDN untuk assets (optional): Cloudflare gratis
- Database cleanup cronjob jika ada session lama menumpuk

---

## 📞 NEXT STEPS

**Sekarang Anda harus**:

1. **Buat Droplet** di Digital Ocean (FASE 1)
2. **Point domain** ke IP droplet (FASE 2)
3. **SSH dan setup environment** (FASE 3)
4. **Upload code** (FASE 4)
5. **Configure SSL** (FASE 5)
6. **Setup Nginx** (FASE 6)
7. **Test everything** (FASE 8)

**Estimated Time**: 2-3 jam untuk first-time setup

**Jika ada pertanyaan**, reply dengan:
- Screenshot error messages
- Output dari command yang gagal
- PM2 logs: `pm2 logs uav-dashboard --lines 50`
- Nginx error logs: `sudo tail -50 /var/log/nginx/error.log`

---

## ✅ SUCCESS CRITERIA

Dashboard berhasil deploy jika:
- ✅ Dapat diakses via `https://swarnakasaiteratd.tech` (HTTPS, no cert errors)
- ✅ 10+ user bisa buka simultaneously tanpa lag
- ✅ Real-time telemetry dari ESP32 muncul (<2 detik latency)
- ✅ GPS tracking updating di map setiap 1 detik
- ✅ Emergency stop button trigger relay OFF di ESP32
- ✅ Chart voltage/current/power updating smooth tanpa flicker
- ✅ Speed calculation dari GPS accurate
- ✅ Auth login/bypass working
- ✅ Server uptime >24 jam tanpa restart

**Jika semua checklist di atas terpenuhi** → Anda siap untuk KRTI 2025! 🚀

Good luck! 🏆

---

*Last Updated: 2025-10-08*  
*Author: GitHub Copilot AI Assistant*  
*Project: UAV Dashboard KRTI 2025 - Swarakarsa ITERA TD*
