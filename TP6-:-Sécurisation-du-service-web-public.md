# Sécurisation du serveur  
```
sudo ufw status
sudo netstat -tulnp  
sudo nmap -sS -p- localhost
```
## Création User privilégié  
```
CREATE USER IF NOT EXISTS 'wt-user'@'php' IDENTIFIED BY 'wt-pwd'; GRANT SELECT ON woodytoys.* TO 'wt-user'@'php'; FLUSH PRIVILEGES;
```  

## Sécurisation des communications avec HTTPS  
```
cat > Dockerfile << 'EOF'
FROM nginx:1.24
```

# Installation de certbot pour Let's Encrypt
```
RUN apt-get update && apt-get install -y certbot python3-certbot-nginx && apt-get clean

COPY config/nginx.conf /etc/nginx/nginx.conf
EXPOSE 80 443
EOF
``` 
## Création du certificat  
```
sudo openssl req -nodes -newkey rsa:4096 -keyout certificate/nginx-selfsigned.key -out certificate/nginx-selfsigned.csr  
sudo openssl x509 -signkey certificate/nginx-selfsigned.key -in certificate/nginx-selfsigned.csr -req -days 365 -out certificate/nginx-selfsigned.crt
```
 
## Modifier nginx.conf pour utiliser le certificat  
```
events {}

http {
  log_format log_per_virtualhost '[$host] $remote_addr [$time_local] $status "$request" $body_bytes_sent';
  access_log /dev/stdout log_per_virtualhost;
  error_log  /dev/stderr warn;

  server {
    listen 80;
    listen [::]:80;
    server_name www.floephec.cloud blog.floephec.cloud;

    location ^~ /.well-known/acme-challenge/ {
      root /var/www/certbot;     # volume: ./certbot-www:/var/www/certbot
      default_type "text/plain";
      try_files $uri =404;
    }

    location / {
      return 301 https://$host$request_uri;
    }
  }

  ssl_protocols TLSv1.2 TLSv1.3;

  server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name www.floephec.cloud;

    ssl_certificate     /etc/letsencrypt/live/www.floephec.cloud/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/www.floephec.cloud/privkey.pem;

    add_header Strict-Transport-Security "max-age=15552000; includeSubDomains" always;

    index index.html;
    root /var/www/html/www/;     # volume: ./html:/var/www/html:ro

    location ~* \.php$ {
      fastcgi_pass php:9000;
      include /etc/nginx/fastcgi_params;
      fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
  }

  server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name blog.floephec.cloud;

    ssl_certificate     /etc/letsencrypt/live/www.floephec.cloud/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/www.floephec.cloud/privkey.pem;

    add_header Strict-Transport-Security "max-age=15552000; includeSubDomains" always;

    index index.html;
    root /var/www/html/blog/;
  }
}
```  

## Certbot  
### Ajouter dans le Compose  
```
web:
  volumes:
    - ./certbot-www:/var/www/certbot
    - ./letsencrypt:/etc/letsencrypt
``` 
### Obtenir le certificat  
```
docker compose up -d
```

# test du webroot
```
mkdir -p ./certbot-www/.well-known/acme-challenge
echo ok > ./certbot-www/.well-known/acme-challenge/ping
curl -I http://www.floephec.cloud/.well-known/acme-challenge/ping  # => 200 OK
```

# cert pour www
```
docker compose exec web certbot certonly --webroot \
  -w /var/www/certbot \
  -d www.floephec.cloud \
  --email he202124@students.ephec.be --agree-tos --non-interactive
```  


## Test  
```
docker compose exec web nginx -t
docker compose restart web  
curl -I https://www.floephec.cloud/
curl -I https://blog.floephec.cloud/  

``` 
