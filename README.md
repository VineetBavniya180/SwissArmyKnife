# Nginx Reverse Proxy Patterns

##### This document contains reusable Nginx configurations for different reverse proxy scenarios. Each section is self-contained and can be adapted to your needs. 

## 1. **Basic Reverse Proxy**

```
server {
    listen 80;
    server_name example.com;
    location / {
        proxy_pass http://localhost:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

``` 
## 2. **Multiple Apps by Path**

```
server {
    listen 80;
    location /app1/ {
        proxy_pass http://localhost:5001/;
    }
    location /app2/ {
        proxy_pass http://localhost:5002/;
    }
}

``` 

## 3. Load Balancing (Round Robin)

```     
upstream myapp {
    server localhost:5001;
    server localhost:5002;
}

server {
    listen 80;
    location / {
        proxy_pass http://myapp;
    }
}

``` 

## 4. Load Balancing (Sticky Sessions - IP Hash)

```
upstream myapp_sticky {
    ip_hash;
    server localhost:5001;
    server localhost:5002;
}
server {
    listen 80;
    location / {
        proxy_pass http://myapp_sticky;
    }
}

``` 

## 5. HTTPS Backend (No SSL Verify)

```
server {
    listen 80;
    location / {
        proxy_pass https://backend.example.com;
        proxy_ssl_verify off;
    }
}

```

## 6. Multiple Domains → Multiple Apps

```
server {
    listen 80;
    server_name app1.com;
    location / {
        proxy_pass http://localhost:5001;
    }
}
server {
    listen 80;
    server_name app2.com;
    location / {
        proxy_pass http://localhost:5002;
    }
}

```
## 7. HTTPS Frontend

```
server {
    listen 443 ssl;
    server_name example.com;
    ssl_certificate /etc/ssl/certs/example.crt;
    ssl_certificate_key /etc/ssl/private/example.key;
    location / {
        proxy_pass http://localhost:5000;
    }
}

```

## 8. WebSocket Support

```
server {
    listen 80;
    location /ws/ {
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}


``` 

## 9. Caching Proxy

```
proxy_cache_path /tmp/nginx_cache levels=1:2 keys_zone=my_cache:10m inactive=60m;

server {
    listen 80;
    location / {
        proxy_cache my_cache;
        proxy_pass http://localhost:5000;
    }
}


```

## 10. Docker Container Reverse Proxy (Same Network)

```
upstream app1_backend {
    server app1:5000;
}

server {
    listen 80;
    location / {
        proxy_pass http://app1_backend;
    }
}

```


# Global Nginx Structure

### Place your chosen reverse proxy config inside the http {} block:

```
events { }

http {
    # your chosen reverse proxy block here
}

```
