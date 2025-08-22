# 1) Mise à jour  
`sudo apt update && sudo apt full-upgrade -y && sudo reboot`  

# Sécurisation SSH  
## Créer un user non-root  
`sudo adduser <user>  
sudo usermod -aG sudo,docker <user>`  

## Changer le port SSH  
`Port 2222  
PermitRootLogin no  
PasswordAuthentication no  
PubkeyAuthentication yes`  

## Clés SSH  
`ssh-keygen -t ed25519 -C "<mail>"`  

## Copier la clé  
`ssh-copy-id -p 2222 <user>@<ip_vps>`  

## Redémarrer SSH  
`sudo systemctl restart ssh`  

# Pare-feu  
## UFW  
`sudo apt install -y ufw  
sudo ufw default deny incoming  
sudo ufw default allow outgoing  
sudo ufw allow 2222/tcp  
sudo ufw allow 53               
sudo ufw enable  
sudo ufw status numbered`  

# Fail2Ban  
`sudo apt install -y fail2ban  
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local`  
`sudo systemctl enable --now fail2ban  
sudo fail2ban-client status sshd`  


# Prise en main Docker  
`docker --version`    
`sudo docker run --rm hello-world`  

# Site statique en conteneur  
`site/
├─ docker-compose.yml
└─ html/index.html
`  

# docker-compose.yml  
`services:  
  web:  
    image: nginx:alpine  
    ports:  
      - "80:80"  
    volumes:  
      - ./html:/usr/share/nginx/html:ro  
    restart: unless-stopped`  

# Démarrer  
`docker compose up -d  
sudo ufw allow 80/tcp  
curl -I http://<ip_vps>`  






3.4 Vérification  
`http://<IP_VPS>/ dans le navigateur -> page whoami`