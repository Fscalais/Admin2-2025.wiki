# Introduction
## Contexte  
* Infra Docker Compose : web (Nginx), php (PHP-FPM), db (MariaDB)  
* www.floephec.cloud (php), blog.floephec.cloud (statique)  
* DNS déjà OK : www.floephec.cloud --> 51.83.70.8

## Objectif  
Emettre un certificat Let's Encrypt depuis le conteneur Nginx pour www.floephec.cloud et blog.floephec.cloud.  
Au début Nginx servait bien le site en HTTP. J'ai voulu passer en HTTPS en lançant Certbot depuis le conteneur.  


## Symptôme  
J'ai d'abord essayer le rentre automatique Certbot pour qu'il modifie la conf Nginx.
```
docker compose exec web certbot --nginx \
  -d www.floephec.cloud \
  --email he202124@students.ephec.be --agree-tos

```
Mais j'ai eu une erreur : Could not open file for writing  

### Solution  

Ne pas le faire automatiquement. J'ai donner un webroot et je sert le répertoire ACME.  
```
docker compose exec web certbot certonly --webroot \
  -w /var/www/html/www \
  -d www.floephec.cloud \
  --email he202124@students.ephec.be --agree-tos --non-interactive

```  
Erreur : Certbot ne pouvait pas écrire son token dans .well-known/acme-challenge/…   

## Hypothèse et test  
1. DNS correcte ?  
```
dig @1.1.1.1 www.floephec.cloud A +noall +answer
www.floephec.cloud. 3600 IN A 51.83.70.8

```   
2. Nginx répond en HTTP ?   
```
curl -sI -H "Host: www.floephec.cloud" http://51.83.70.8/ | head -n1
HTTP/1.1 200 OK

```

3. La route ACME est-elle servie ?   
Dans ma conf nginx.conf il n'y avait pas de bloc location /.well-known/acme-challenge/. Cela explique l'erreur 404.  

4. Le webroot est in en écriture ?   

Le message Read-only file system montre que non.   


# Correctif   
## Créer un webroot ACME et le monter dans Nginx  
```
mkdir -p ~/web/certbot-www/.well-known/acme-challenge

```

## Ajoute le volume dans le docker-compose.yml  
```
volumes:
  - ./html:/var/www/html
  - ./nginx/nginx.conf:/etc/nginx/nginx.conf
  - ./letsencrypt:/etc/letsencrypt
  - ./certbot-www:/var/www/certbot

```
## Route ACME dans Nginx  
```
server {
  listen 80;
  server_name www.floephec.cloud blog.floephec.cloud;

  # ACME challenge
  location ^~ /.well-known/acme-challenge/ {
    root /var/www/certbot;
    default_type "text/plain";
    try_files $uri =404;
  }

  # Rediriger tout le reste vers HTTPS
  location / { return 301 https://$host$request_uri; }
}

```

## Redémarrer  
```
docker compose restart web

```
## Lancer Certbot en mode webroot  
```
docker compose exec web certbot certonly --webroot \
  -w /var/www/certbot \
  -d www.floephec.cloud \
  --email he202124@students.ephec.be --agree-tos --non-interactive

```
## HTTP/1.1 200 ok 
<img width="1123" height="382" alt="image" src="https://github.com/user-attachments/assets/91217143-958d-4ee7-a5b5-92fd4bdfe970" />
