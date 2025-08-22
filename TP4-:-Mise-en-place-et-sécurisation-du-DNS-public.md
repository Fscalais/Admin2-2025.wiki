1) Préparation sur le VPS  
1.1 Arborescence  
`mkdir -p ~/services/dns/{zones,keys,state}`  

1.2 Variables  
`export IP_VPS="51.83.70.8"
export ZONE="floephec.cloud"` 

1.2 Pare-feu  
`sudo ufw allow 53/udp
sudo ufw allow 53/tcp
sudo ufw status verbose
`  

1.3 Fichier de zone  
`$TTL 3600
@   IN  SOA ns1.floephec.cloud. hostmaster.floephec.cloud. (
        2025081406 ; serial
        3600       ; refresh
        900        ; retry
        1209600    ; expire
        300 )      ; minimum

; Serveurs de noms autoritatifs
    IN  NS   ns1.floephec.cloud.
    IN  NS   ns2.floephec.cloud.

; Glue (A des NS)
ns1 IN  A    51.83.70.8
ns2 IN  A    51.83.70.8

; Hôtes publics
@    IN  A   51.83.70.8
www  IN  A   51.83.70.8
ZONE`  

1.4 Droit au suer bind  
`sudo chown -R 53:53 state
sudo chmod 640 state/db.floephec.cloud
sudo chmod 750 state`  

1.5 Configuration Bind  
`options {
  directory "/var/cache/bind";
  key-directory "/etc/bind/keys";
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "floephec.cloud." {
  type master;
  file "/var/cache/bind/db.floephec.cloud";
  inline-signing yes;
  dnssec-policy default;
  allow-transfer { none; };
};`  

1.6 Lancement conteneur Bind9  
`sudo chown -R 53:53 keys state
sudo chmod 750 keys state  
docker rm -f dns 2>/dev/null || true
docker run -d --name=dns \
  -p 53:53/udp -p 53:53/tcp \
  --restart unless-stopped \
  -v "$(pwd)/named.conf:/etc/bind/named.conf:ro" \
  -v "$(pwd)/keys:/etc/bind/keys:rw" \
  -v "$(pwd)/state:/var/cache/bind:rw" \
  internetsystemsconsortium/bind9:9.18 \
  -g -u bind -c /etc/bind/named.conf
`  
<img width="1091" height="437" alt="image" src="https://github.com/user-attachments/assets/5c9da667-a6bc-4287-9be5-4c6bdf2cfc83" />  
<img width="1098" height="453" alt="image" src="https://github.com/user-attachments/assets/8bae8f8a-3f5a-4c85-862d-49d85ae9c7d0" />

<img width="821" height="1173" alt="floephec cloud-2025-08-14-17_14_41-UTC" src="https://github.com/user-attachments/assets/23fa64f1-5173-46c0-b1f5-36a880950ee8" />


# Verification  
## DNS  
### dig renvoie une ip  
<img width="659" height="37" alt="image" src="https://github.com/user-attachments/assets/8f2d52ab-994a-4947-857f-a747d424d472" />  

### Zonemaster  
<img width="1132" height="606" alt="image" src="https://github.com/user-attachments/assets/e357118f-1bd3-458f-a20c-01b21a4d04e6" />  

### DNSSEC  
<img width="1832" height="466" alt="image" src="https://github.com/user-attachments/assets/b3841e8a-8d66-4fe2-8cda-47270294488c" />  

### named.conf + fichier de zone  
<img width="772" height="438" alt="image" src="https://github.com/user-attachments/assets/2b5118a9-1683-4838-8c43-227e49175193" />  
<img width="1889" height="764" alt="image" src="https://github.com/user-attachments/assets/32dd629d-72e8-467a-baf6-84e2986da5fa" />  

## WEB  
### www et blog accessible  
<img width="733" height="264" alt="image" src="https://github.com/user-attachments/assets/4183d059-47b9-43d0-a353-637dcc3d569e" />  

### /products.php liste les produits  
<img width="1900" height="156" alt="image" src="https://github.com/user-attachments/assets/084aad64-84d2-4f22-af0a-9aba72203232" />  

### VPS sécurisé  
<img width="471" height="476" alt="image" src="https://github.com/user-attachments/assets/24f89bd7-b3f5-4950-9620-f3b4c3aa9b4c" />  

### utilisateur non privilégié  

<img width="1074" height="394" alt="image" src="https://github.com/user-attachments/assets/1d2c6d16-7657-421c-8b67-4b5d37aadfd6" />


### DB isolé de nginx  

<img width="1036" height="976" alt="image" src="https://github.com/user-attachments/assets/3dd21cb7-c684-4109-9ce3-98fdbdff982c" />

<img width="1051" height="963" alt="image" src="https://github.com/user-attachments/assets/cce75b21-215a-412e-a4df-0cab34e4ff80" />


### www et blog : certificats valides  
<img width="572" height="407" alt="image" src="https://github.com/user-attachments/assets/352e8f30-f7bf-44a1-96d6-bee0597bc452" />

<img width="615" height="133" alt="image" src="https://github.com/user-attachments/assets/f1b0571c-675f-4e2f-8e5e-0694a8c12437" />





