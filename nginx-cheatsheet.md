# 🌐 NGINX Cheatsheet (Reverse Proxy, Load Balancer, SSL)

> Practical guide for setting up NGINX as a reverse proxy, load balancer, and SSL terminator using Certbot.

---

# Table of Contents

- [Installation](#-1.-📦-Installation)
- [Basic Config](#-2.-⚙️-Basic-Configuration-Structure)
- [Reverse Proxy](#-3.-🔁-Reverse-Proxy)
- [Load Balancing](#-4.-⚖️-Load-Balancing)
- [SSL (Certbot)](<#-5.-🔐-SSL-with-Certbot-(Let's-Encrypt)>)
- [Common Patterns](#-6.-🧩-Common_Patterns)
- [Nginx Docker](#-7.-🐳-NGINX-with-Docker)
- [Debugging](#-8.-🔍-Debugging)
- [Production Tips](#-9.-🚀-Production-Tips)
- [Full Stack Example](<#-10.-🏗️-Full-Stack-Example-(NGINX-+-Docker-+-App-+-DB)>)

---

# 1. 📦 Installation

<details>
<summary>Click to expand</summary>

```bash
# Ubuntu / Debian
sudo apt update
sudo apt install nginx

# Start
sudo systemctl start nginx

# Enable on boot
sudo systemctl enable nginx

# Status
sudo systemctl status nginx
```

</details>

---

# 2. ⚙️ Basic Configuration Structure

<details>
<summary>Click to expand</summary>

```bash
/etc/nginx/
├── nginx.conf
├── sites-available/
├── sites-enabled/
```

### Test config

```bash
sudo nginx -t
```

### Reload

```bash
sudo systemctl reload nginx
```

</details>

---

# 3. 🔁 Reverse Proxy

<details>
<summary>Click to expand</summary>

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### Multiple services

```nginx
location /api/ {
    proxy_pass http://localhost:5000/;
}

location /app/ {
    proxy_pass http://localhost:3000/;
}
```

</details>

---

# 4. ⚖️ Load Balancing

<details>
<summary>Click to expand</summary>

```nginx
upstream backend {
    server localhost:3000;
    server localhost:3001;
    server localhost:3002;
}

server {
    listen 80;

    location / {
        proxy_pass http://backend;
    }
}
```

### Algorithms

```nginx
# Default: round-robin

# Least connections
least_conn;

# IP hash
ip_hash;
```

</details>

---

# 5. 🔐 SSL with Certbot (Let's Encrypt)

<details>
<summary>Click to expand</summary>

```bash
sudo apt install certbot python3-certbot-nginx

# Obtain certificate
sudo certbot --nginx -d example.com -d www.example.com

# Auto renew test
sudo certbot renew --dry-run
```

### Force HTTPS redirect

```nginx
server {
    listen 80;
    server_name example.com;
    return 301 https://$host$request_uri;
}
```

</details>

---

# 6. 🧩 Common Patterns

<details>
<summary>Click to expand</summary>

### Static files

```nginx
location /static/ {
    root /var/www/app;
}
```

### Gzip

```nginx
gzip on;
gzip_types text/plain text/css application/json application/javascript;
```

### Rate limiting

```nginx
limit_req_zone $binary_remote_addr zone=one:10m rate=10r/s;

location / {
    limit_req zone=one burst=20;
}
```

</details>

---

# 7. 🐳 NGINX with Docker

<details>
<summary>Click to expand</summary>

```yaml
version: "3"

services:
  nginx:
    image: nginx:latest
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
```

### Reverse proxy to container

```nginx
proxy_pass http://app:3000;
```

</details>

---

# 8. 🔍 Debugging

<details>
<summary>Click to expand</summary>

```bash
# Logs
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log

# Test config
sudo nginx -t
```

### Common issues

- 502 Bad Gateway → backend not running
- 404 → wrong root/path
- Permission denied → file permissions

</details>

---

# 9. 🚀 Production Tips

<details open>
<summary>Click to expand</summary>

- Use HTTPS everywhere
- Enable gzip
- Use caching headers
- Use separate upstream blocks
- Monitor logs

</details>

---

---

# 10. 🏗️ Full Stack Example (NGINX + Docker + App + DB)

<details>
<summary>Click to expand</summary>

## 📁 Project Structure

```bash
project-root/
├── docker-compose.yml
├── nginx/
│   └── default.conf
├── app/
│   ├── Dockerfile
│   ├── package.json
│   └── src/
└── .env
```

## 🧩 docker-compose.yml (root)

```yaml
version: "3.9"

services:
  nginx:
    image: nginx:latest
    ports:
      - "80:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - app

  app:
    build: ./app
    expose:
      - "3000"
    environment:
      - NODE_ENV=production
      - DB_HOST=db
      - DB_USER=postgres
      - DB_PASSWORD=postgres

  db:
    image: postgres:15
    restart: always
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    volumes:
      - db-data:/var/lib/postgresql/data

volumes:
  db-data:
```

## 🌐 NGINX Config (nginx/default.conf)

```nginx
server {
    listen 80;
    server_name localhost;

    location / {
        proxy_pass http://app:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## 🐳 App Dockerfile (app/Dockerfile)

```Dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000
CMD ["npm", "start"]
```

## ⚙️ Example App Notes

- App listens on **port 3000**
- Uses `DB_HOST=db` to connect to Postgres
- No ports exposed externally (NGINX handles traffic)

## 🚀 Run the Stack

```bash
docker compose up --build
```

Then open:

```
http://localhost
```

## 🧠 Key Concepts

- NGINX acts as entry point (reverse proxy)
- App is internal (only exposed to Docker network)
- DB persists data using volumes
- Services communicate via service names (`app`, `db`)

</details>

---
