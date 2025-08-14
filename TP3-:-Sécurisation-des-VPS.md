1) Authentification SSH par clés (Windows → VPS)  
`ssh-keygen -t ed25519 -C "florian.scalais@hotmail.com" -f $env:USERPROFILE\.ssh\id_ed25519  
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | Set-Clipboard`

1.2 Ajout de la clé sur le serveur via la console OVH
# Pour l’utilisateur courant (ex: ubuntu)
mkdir -p ~/.ssh
nano ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
sudo systemctl reload ssh

1.3 Test de connexion par clé depuis le PC
Start-Service ssh-agent
ssh-add $env:USERPROFILE\.ssh\id_ed25519
ssh -i $env:USERPROFILE\.ssh\id_ed25519 ubuntu@$env:IP_VPS

2) Procédure de sécurisation OVH  
2.1 Créer un utilisateur non-root + sudo  
sudo adduser "$NEW_USER"
sudo usermod -aG sudo "$NEW_USER"

# Copier la clé SSH existante vers le nouvel utilisateur
sudo install -d -m 700 -o "$NEW_USER" -g "$NEW_USER" /home/"$NEW_USER"/.ssh
sudo cp ~/.ssh/authorized_keys /home/"$NEW_USER"/.ssh/authorized_keys
sudo chown "$NEW_USER":"$NEW_USER" /home/"$NEW_USER"/.ssh/authorized_keys
sudo chmod 600 /home/"$NEW_USER"/.ssh/authorized_keys  

2.3 Pare-feu (UFW)  
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow ${SSH_PORT}/tcp
sudo ufw --force enable
sudo ufw status verbose  

2.4 Modifier le port SSH, désactiver root et les mots de passe  
sudo tee /etc/ssh/sshd_config.d/010-hardening.conf >/dev/null <<EOF
Port ${SSH_PORT}
PubkeyAuthentication yes
PasswordAuthentication no
PermitRootLogin no
EOF

sudo systemctl disable --now ssh.socket
sudo systemctl enable --now ssh
sudo systemctl restart ssh

sudo sshd -T | grep -E '^port|^permitrootlogin|^passwordauthentication|^pubkeyauthentication'
sudo ss -tlnp | grep ssh  

2.5 Fail2Ban  
sudo apt -y install fail2ban

sudo tee /etc/fail2ban/jail.d/sshd.local >/dev/null <<'EOF'
[sshd]
enabled  = true
port     = 2222
filter   = sshd
logpath  = /var/log/auth.log
maxretry = 5
findtime = 10m
bantime  = 1h
EOF

# Démarrage & verification
sudo install -d -m 755 -o root -g root /run/fail2ban
sudo systemctl daemon-reload
sudo systemctl enable --now fail2ban
sudo systemctl restart fail2ban
sudo fail2ban-client status
sudo fail2ban-client status sshd  

3) Docker et docker-compose  
3.1 Installation Docker
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu noble stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt -y install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker

sudo usermod -aG docker "$NEW_USER"

3.2 Test Docker « Hello World »
docker run --rm hello-world  

3.3 Déployer un site web statique minimal via docker-compose  
mkdir -p ~/apps/whoami && cd ~/apps/whoami
tee docker-compose.yaml <<'YAML'
services:
  whoami:
    image: traefik/whoami
    restart: unless-stopped
    ports:
      - "80:80"
YAML

# Lancer et ouvrir le pare-feu Web
docker compose up -d
sudo ufw allow 80/tcp

3.4 Vérification  
http://<IP_VPS>/ dans le navigateur -> page whoami