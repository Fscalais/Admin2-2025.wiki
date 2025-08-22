# Infra DNS / WEB / MAIL (floephec.cloud)  
## Architecture  
### 2 VPS  

* VPS 1 fait web + DNS + mail (51.83.70.8)

* VPS 2 fait DNS secondaire (51.75.141.167).

* Le web tourne en Docker : nginx ↔ php-fpm ↔ MariaDB avec deux réseaux séparés (dmz et db_net).

* Le DNS est autoritaire pour floephec.cloud et signé DNSSEC.

* Le mail est géré par docker-mailserver (Postfix/Dovecot/Amavis/SpamAssassin/OpenDKIM/OpenDMARC).

* Les certificats TLS viennent de Let’s Encrypt pour www/blog/mail.

* SPF + DKIM + DMARC sont en place pour éviter l’usurpation et améliorer la délivrabilité.

* Le PHP n’a que du SELECT sur la DB.

* Les ports exposés sont ceux qu’il faut (80/443 web, 53 dns, 25/465/587/143/993 mail).

* Les risques principaux sont traités (MITM, auth claire SMTP, expo DB).  

## Comment ça marche ?  
* Nginx est l'entrée web. Il redirige le HTTP vers le HTTPS et sert www et blog en HTTPS.
* PHP parle à la DB en privé, il n'est donc pas exposé à Internet.  
* MariaDB stocke les données et l'utilisateur ne peux que lire.  
* DNS autoritaire répond pour floephec.cloud et signe les réponses avec DNSSEC.
* docker-mailserver envoie/reçoit des mails et applique SPF, DKIM, DMARC, filtre les spams et fait du chiffrement.  
* Let's Encrypt fournit les certificats pour chiffrer le web et le mail.  

## Protégé  
### Disponibilité : le site et le mail restent accessibles grâce à des services séparés.  
### Intégrité : les données de la DB ne peuvent pas être accessibles (user limité).  
### Confidentialité : les échanges ne sont pas visibles (clé DKIM, TLS, IMAPS).  


# Vulnérabilités et menaces  
<html>
<body>
<!--StartFragment--><html><head></head><body>
# | Menace | Probabilité | Impact | Estimation du risque | Contre-mesure (mise en œuvre)
-- | -- | -- | -- | -- | --
1 | Accès SSH non autorisé au VPS | Moyenne | Fort | Fort | Auth par clé SSH, désactiver PasswordAuthentication, ufw minimal, Fail2ban sur SSH, mises à jour OS.
2 | Secrets exposés (.env, clé DKIM, clés Let’s Encrypt) | Moyenne | Fort | Fort | Ne pas versionner (.gitignore), droits restrictifs, volumes dédiés, rotation des secrets.
3 | Vulnérabilité Nginx/PHP/MariaDB/Bind (CVE) | Forte | Fort | Fort | Images pinnées + mises à jour, modules minimaux, ports publiés stricts, non-root quand possible.
4 | Certificat TLS expiré | Moyenne | Moyen | Moyen | certbot renew + cron, reload Nginx/MTA, supervision des dates d’expiration.
5 | MITM / trafic Web non chiffré | Moyenne | Fort | Fort | Redirection 80→443, TLS 1.2/1.3, suites fortes, (optionnel: HSTS).
6 | Injection SQL via le site | Moyenne | Fort | Fort | Compte DB read-only limité à php%, requêtes préparées, validation d’entrées, réseau db_net.
7 | Exécution de code via PHP / upload malveillant | Moyenne | Fort | Fort | Restreindre uploads, désactiver fonctions dangereuses, séparer droits, revue de code.
8 | DDoS sur Web/DNS/Mail | Moyenne | Fort | Fort | Anti-DDoS OVH, limites Nginx (limit_req), postfix smtpd_client_message_rate_limit, cache/CDN si possible.
9 | Panne matérielle / perte hôte | Faible | Fort | Moyen | Volumes persistants, backups réguliers + tests de restore, docs de reprise.
10 | DNS indisponible / dépendance à 1 seul NS | Moyenne | Moyen | Moyen | Deux NS sur IP distinctes (ns1 + ns2), TTL adaptés, monitoring.
11 | Compromission de la zone DNS | Faible | Fort | Moyen | RNDC clé, allow-transfer { none; }, DNSSEC signé, droits fichiers bind corrects.
12 | Usurpation d’identité par mail | Moyenne | Moyen | Moyen | SPF (v=spf1 mx -all), DKIM signé, DMARC p=reject; adkim=s; aspf=s; rua=….
13 | Interception d’e-mails | Moyenne | Moyen | Moyen | Auth obligatoire sous TLS (465/587/993), STARTTLS sur 587, opportunistic TLS sur 25.
14 | Open-relay / bruteforce SMTP | Moyenne | Fort | Fort | Submission authentifiée, reject_unauth_destination, mots de passe forts, Fail2ban SMTP, limites de débit.
15 | Corruption / perte des données DB | Faible | Fort | Moyen | Dumps compressés + rétention, restauration testée, sauvegarde hors hôte.

</body></html><!--EndFragment-->
</body>
</html>

