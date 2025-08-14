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

