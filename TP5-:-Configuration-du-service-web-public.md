#  Création de l'environnement de travail  
```
mkdir -p ~/web/{html/{www,blog},php,config}
```  


# Configuration serveur web  
## Site web statique  
### index.html  
```
<!doctype html><h1>WoodyToys — WWW (TP5)</h1><p>Groupe: floephec</p>
```  

### nginx.conf  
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

### Dockerfile  
```
FROM nginx:1.27
RUN apt-get update && apt-get install -y --no-install-recommends \
      certbot python3-certbot-nginx ca-certificates \
    && rm -rf /var/lib/apt/lists/*  
```  

## Site web dynamique  
### Installation MariaDB  
```
sudo apt update  
sudo apt install mariadb-client -y  
```

### Lancement container MariaDB  
```
docker run --name db -e MYSQL_ROOT_PASSWORD=mypass --rm -d mariadb
```  

### Création DB avec User privilégié  
```
CREATE DATABASE IF NOT EXISTS woodytoys;
USE woodytoys;
CREATE TABLE IF NOT EXISTS products (
  id MEDIUMINT(8) UNSIGNED NOT NULL AUTO_INCREMENT,
  product_name VARCHAR(255) DEFAULT NULL,
  product_price VARCHAR(255) DEFAULT NULL,
  PRIMARY KEY (id)
);
INSERT INTO products (product_name,product_price) VALUES
 ("Set de 100 cubes multicolores","50"),
 ("Yoyo","10"),
 ("Circuit de billes","75"),
 ("Arc à flèches","20"),
 ("Maison de poupées","150")
ON DUPLICATE KEY UPDATE product_name=VALUES(product_name), product_price=VALUES(product_price);



CREATE USER IF NOT EXISTS 'wt-user'@'php' IDENTIFIED BY 'wt-pwd';
GRANT SELECT ON `woodytoys`.* TO 'wt-user'@'php';
FLUSH PRIVILEGES;
```  
  
### Dockerfile pour PHP  
```
FROM php:8.3-fpm
RUN docker-php-ext-install mysqli
WORKDIR /var/www/html
```  

### Script PHP  
```
<?php
$dbname = getenv('MARIADB_DATABASE');
$dbuser = getenv('MARIADB_USER');
$dbpass = getenv('MARIADB_PASSWORD');
$dbhost = getenv('MARIADB_HOST');

$connect = mysqli_connect($dbhost, $dbuser, $dbpass);
if (!$connect) { http_response_code(500); die("DB connect failed: ".mysqli_connect_error()); }
if (!mysqli_select_db($connect,$dbname)) { http_response_code(500); die("DB select failed"); }

$result = mysqli_query($connect,"SELECT id, product_name, product_price FROM products");
?>
<!doctype html>
<title>Catalogue WoodyToys</title>
<h1>Catalogue WoodyToys</h1>
<table border="1" cellpadding="8" cellspacing="0">
<tr><th>#</th><th>Produit</th><th>Prix</th></tr>
<?php while ($row = mysqli_fetch_row($result)) {
  printf("<tr><td>%s</td><td>%s</td><td>%s</td></tr>",
    htmlspecialchars($row[0]), htmlspecialchars($row[1]), htmlspecialchars($row[2]));
} ?>
</table>
```  

### Lancement container PHP  
```
docker run --name php --rm -d --mount type=bind,source=$(pwd)/html/www,target=/var/www/html/www php
```   

### Docker Compose  
```
services:
  db:
    image: mariadb:11
    container_name: db
    restart: unless-stopped
    env_file:
      - db/root.env
      - db/db.env
    volumes:
      - dbdata:/var/lib/mysql
      - ./sql:/docker-entrypoint-initdb.d:ro
      - ./db/my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf:ro
    networks:
      - db_net

  php:
    build: ./php
    container_name: php
    restart: unless-stopped
    env_file:
      - db/db.env
    volumes:
      - ./html:/var/www/html:ro
    depends_on:
      - db
    networks:
      - dmz
      - db_net

  web:
    build: ./nginx
    container_name: web
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./html:/var/www/html:ro
      - ./certs:/etc/ssl/local:ro
      - ./letsencrypt:/etc/letsencrypt
      - ./certbot-www:/var/www/certbot
    depends_on:
      - php
    networks:
      - dmz

networks:
  dmz:
  db_net:

volumes:
  dbdata:
```  

### Démarrer le Docker Compose  
```
docker compose up -d 
 ```

### Vérification  
```
curl -H "Host: www.m1-3.ephec-ti.be" http://localhost  
curl -H "Host: blog.m1-3.ephec-ti.be" http://localhost  
curl -H "Host: www.m1-3.ephec-ti.be" http://localhost/products.php
```  


