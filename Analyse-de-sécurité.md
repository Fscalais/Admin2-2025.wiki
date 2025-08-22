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

<table>
  <thead>
    <tr>
      <th>#</th>
      <th>Menace</th>
      <th>Probabilité</th>
      <th>Impact</th>
      <th>Estimation du risque</th>
      <th>Contre-mesure (mise en œuvre)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>Accès SSH non autorisé au VPS</td><td>Moyenne</td><td>Fort</td><td>Fort</td><td>Auth par clé SSH, désactiver PasswordAuthentication, UFW minimal, Fail2ban sur SSH, mises à jour OS.</td></tr>
    <tr><td>2</td><td>Secrets exposés (.env, clé DKIM, clés Let’s Encrypt)</td><td>Moyenne</td><td>Fort</td><td>Fort</td><td>Ne pas versionner (.gitignore), droits restrictifs, volumes dédiés, rotation des secrets.</td></tr>
    <tr><td>3</td><td>Vulnérabilité Nginx/PHP/MariaDB/Bind (CVE)</td><td>Forte</td><td>Fort</td><td>Fort</td><td>Images pinnées + mises à jour, modules minimaux, ports publiés stricts, non-root quand possible.</td></tr>
    <tr><td>4</td><td>Certificat TLS expiré</td><td>Moyenne</td><td>Moyen</td><td>Moyen</td><td>certbot renew + cron, reload Nginx/MTA, supervision des dates d’expiration.</td></tr>
    <tr><td>5</td><td>MITM / trafic Web non chiffré</td><td>Moyenne</td><td>Fort</td><td>Fort</td><td>Redirection 80→443, TLS 1.2/1.3, suites fortes (optionnel : HSTS).</td></tr>
    <tr><td>6</td><td>Injection SQL via le site</td><td>Moyenne</td><td>Fort</td><td>Fort</td><td>Compte DB read-only limité à php%, requêtes préparées, validation d’entrées, réseau db_net.</td></tr>
    <tr><td>7</td><td>Exécution de code via PHP / upload malveillant</td><td>Moyenne</td><td>Fort</td><td>Fort</td><td>Restreindre uploads, désactiver fonctions dangereuses, séparer droits, revue de code.</td></tr>
    <tr><td>8</td><td>DDoS sur Web/DNS/Mail</td><td>Moyenne</td><td>Fort</td><td>Fort</td><td>Anti-DDoS OVH, limites Nginx (limit_req), postfix smtpd_client_message_rate_limit, cache/CDN si possible.</td></tr>
    <tr><td>9</td><td>Panne matérielle / perte hôte</td><td>Faible</td><td>Fort</td><td>Moyen</td><td>Volumes persistants, backups réguliers + tests de restore, docs de reprise.</td></tr>
    <tr><td>10</td><td>DNS indisponible / dépendance à 1 seul NS</td><td>Moyenne</td><td>Moyen</td><td>Moyen</td><td>Deux NS sur IP distinctes (ns1 + ns2), TTL adaptés, monitoring.</td></tr>
    <tr><td>11</td><td>Compromission de la zone DNS</td><td>Faible</td><td>Fort</td><td>Moyen</td><td>Clé RNDC, allow-transfer { none; }, DNSSEC signé, droits fichiers bind corrects.</td></tr>
    <tr><td>12</td><td>Usurpation d’identité par mail</td><td>Moyenne</td><td>Moyen</td><td>Moyen</td><td>SPF (v=spf1 mx -all), DKIM signé, DMARC p=reject; adkim=s; aspf=s; rua=….</td></tr>
    <tr><td>13</td><td>Interception d’e-mails</td><td>Moyenne</td><td>Moyen</td><td>Moyen</td><td>Auth obligatoire sous TLS (465/587/993), STARTTLS sur 587, opportunistic TLS sur 25.</td></tr>
    <tr><td>14</td><td>Open-relay / bruteforce SMTP</td><td>Moyenne</td><td>Fort</td><td>Fort</td><td>Submission authentifiée, reject_unauth_destination, mots de passe forts, Fail2ban SMTP, limites de débit.</td></tr>
    <tr><td>15</td><td>Corruption / perte des données DB</td><td>Faible</td><td>Fort</td><td>Moyen</td><td>Dumps compressés + rétention, restauration testée, sauvegarde hors hôte.</td></tr>
  </tbody>
</table>

# Schéma réseau  
<img width="805" height="579" alt="image" src="https://github.com/user-attachments/assets/3a9528c1-1276-41fb-ab50-abe58c34db91" />

