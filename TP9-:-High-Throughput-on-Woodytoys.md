# Nouveau service web avec Docker Stack  
```
export DH_USER="<ton_user_dockerhub>"
export APP="woodytoys"
export TAG="v1"

docker build -t $DH_USER/$APP:$TAG ./front
docker push $DH_USER/$APP:$TAG

```

## Fichier stack.yml  
```
version: "3.8"
networks:
  appnet:
    driver: overlay

services:
  front:
    image: yourhub/front:v1
    ports:
      - "8080:80"
    networks: [appnet]
    depends_on: [api]
    deploy:
      replicas: 2
      restart_policy: { condition: on-failure }
      update_config: { parallelism: 1, order: start-first, delay: 5s }

  api:
    image: yourhub/api:v1
    networks: [appnet]
    depends_on: [db]
    environment:
      - DB_HOST=db
      - DB_USER=app
      - DB_PASS=secret
      - DB_NAME=woody
      - REDIS_HOST=redis
      - REDIS_TTL=60
    deploy:
      replicas: 1
      restart_policy: { condition: on-failure }
      healthcheck:
        test: ["CMD", "curl", "-fsS", "http://localhost:5000/health"]
        interval: 10s
        timeout: 2s
        retries: 3

  db:
    image: mariadb:11
    networks: [appnet]
    environment:
      - MARIADB_DATABASE=woody
      - MARIADB_USER=app
      - MARIADB_PASSWORD=secret
      - MARIADB_ROOT_PASSWORD=changeme
    volumes:
      - dbdata:/var/lib/mysql
    deploy:
      placement:
        constraints:
          - node.labels.db == true

  redis:
    image: redis:7-alpine
    networks: [appnet]
    deploy:
      replicas: 1

volumes:
  dbdata:

```
## Déploiement  
```
docker node update --label-add db=true <node-name>

docker stack deploy -c stack.yml woody

docker stack ls
docker stack services woody
docker stack ps woody

```

## Scale 
```
 
docker service scale woody_front=4
```

## Cache Redis

```
# app.py (exemple)
import os, redis
from flask import Flask, jsonify
import db_lib  # ton accès DB simulé/limité

r = redis.Redis(host=os.getenv("REDIS_HOST","redis"), port=6379, db=0)
TTL = int(os.getenv("REDIS_TTL","60"))

app = Flask(__name__)

@app.get("/health")
def health(): return "ok"

@app.get("/product/<pid>")
def product(pid):
    key = f"product:{pid}"
    cached = r.get(key)
    if cached:
        return cached, 200, {"X-Cache": "HIT"}
    # cache miss -> DB
    data = db_lib.get_product(pid)      # appel lent / limité
    payload = jsonify(data).get_data(as_text=True)
    r.setex(key, TTL, payload)          # écrire avec expiration
    return payload, 200, {"Content-Type": "application/json", "X-Cache": "MISS"}

```

## CDN pour les statiques  
### Mise en place gcore
Ajoute un CNAME dans la zone  
```
cdn IN CNAME <ton-endpoint-gcore>.

```

### Vérifie  
```
curl -sI https://cdn.tondomaine.tld/chemin/asset | egrep -i 'age|x-cache|via|content-type|cache-control'

```

Le Header "Age" devrait augmenter avec le temps.  

# Base de données  
On ajoute des réplicas qui copies les changements du primaire. Du coup l'appli envoie les lectures vers les réplicas et les écritures vers le primaire.  
On décharge donc le primaire de la majorité des requêtes donc plus de débit et moins de latence.



# Verification  
## Docker Stack (Swarm)  
<img width="1492" height="667" alt="image" src="https://github.com/user-attachments/assets/4e43e7e8-4ec1-4819-85f2-d47b35b8e43c" />  

## Page Home  
<img width="1025" height="188" alt="image" src="https://github.com/user-attachments/assets/59552c0a-638b-4153-aa38-fe39861e9379" />
On peut voir que le temps d'attente est beaucoup moins long grâce au cache.  

## API  
<img width="1133" height="341" alt="image" src="https://github.com/user-attachments/assets/71a75532-a4d5-413b-8116-47320558fd34" />

## CDN (Gcore)  
<img width="655" height="111" alt="image" src="https://github.com/user-attachments/assets/60b3c649-8b65-4574-ae74-02cd6d8305aa" />

