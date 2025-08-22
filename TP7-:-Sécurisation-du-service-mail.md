# Préparatif DNS  
A → mail.tondomaine.tld → IP du VPS  
MX → priorité 10, cible mail.tondomaine.tld.  
PTR de l’IP → mail.tondomaine.tld

## Ouvrir port 25, 465, 587, 993  

# Récupérer docker-mailserver  
```
DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master"
wget "$DMS_GITHUB_URL/compose.yaml"
wget "$DMS_GITHUB_URL/mailserver.env"

```

# Modifier le docker-compose.yml  
hostname: mail.tondomaine.tld  
Dans mailserver.env : SSL_TYPE=letsencrypt  
```
volumes:
  - /etc/letsencrypt:/etc/letsencrypt:ro
```

## Démarrer et créer les comptes 
``` 
docker compose up -d
docker exec -ti mailserver setup email add alice@tondomaine.tld 'motdepasse'
docker exec -ti mailserver setup email add bob@tondomaine.tld   'motdepasse'
docker exec -ti mailserver setup alias add postmaster@tondomaine.tld alice@tondomaine.tld
```

## Authentifier le domaine (SPF, DKIM et DMARC)  
### Dans la zone DNS  
```
@ IN TXT "v=spf1 mx -all"
```

### Dans DNS  
```
_dmarc IN TXT "v=DMARC1; p=quarantine; rua=mailto:dmarc@tondomaine.tld; ruf=mailto:dmarc@tondomaine.tld; adkim=s; aspf=s; fo=1"
```

## Anti-spam  
### Dans mailserver.env  
```
ENABLE_SPAMASSASSIN=1

```

# Vérification  
## Conteneur tourne  
<img width="1816" height="77" alt="image" src="https://github.com/user-attachments/assets/82ee9446-e95a-485c-b40a-23cc7622c516" />  
Port exposé : 25, 465, 587, 993 et le tag healthy  

## DNS : MX, A, PTR, SPF, DKIM, DMARC  
### MX du domaine  
<img width="657" height="36" alt="image" src="https://github.com/user-attachments/assets/db27c941-bd34-4281-a162-40015cd6ef62" />  

### A du MX  
<img width="696" height="42" alt="image" src="https://github.com/user-attachments/assets/2f46879a-06e1-41b5-8832-6bcb64f7e8a0" />  

### PTR de l'ip publique  
<img width="634" height="39" alt="image" src="https://github.com/user-attachments/assets/a1c373b2-6c25-4898-8b84-e6bce0d37f8d" />

### SPF  
<img width="730" height="40" alt="image" src="https://github.com/user-attachments/assets/ac99e11d-8706-4cb4-a1ae-7d48f946a114" />

### DKIM  
<img width="1810" height="81" alt="image" src="https://github.com/user-attachments/assets/34847b95-6839-46c9-b676-6406976c2c66" />

### DMARC  
<img width="1353" height="42" alt="image" src="https://github.com/user-attachments/assets/534d112a-3eb3-4d30-a186-602defda90fd" />

## TLS  
### SMTP (STARTTLS) sur port 25  
<img width="691" height="226" alt="image" src="https://github.com/user-attachments/assets/bc0aa1d0-0835-4cf5-9b3a-b87b5e1f16c5" />

### SMTP et IMAP  
<img width="1743" height="285" alt="image" src="https://github.com/user-attachments/assets/753b8bd4-c9c3-4fec-9a0a-c45db362e219" />

## Test avec swaks  
### Mail entrant (port 25)  
<img width="615" height="704" alt="image" src="https://github.com/user-attachments/assets/01f0f31b-90ae-4467-9a65-d9973a4c4b6a" />

### Mail sortant  
<img width="1147" height="934" alt="image" src="https://github.com/user-attachments/assets/b8fcfed1-090c-4935-8ac8-76f6d7fa2465" />
<img width="637" height="339" alt="image" src="https://github.com/user-attachments/assets/0a94d63e-df5b-4666-aaa8-6876c52a44d5" />
<img width="1022" height="417" alt="image" src="https://github.com/user-attachments/assets/8ba4bb9c-a14b-48c1-92d2-3d220e76620f" />

### Filtrage du spam  
<img width="958" height="334" alt="image" src="https://github.com/user-attachments/assets/8a0b771c-ee93-424c-ac7f-9dcd2b127d0e" />



