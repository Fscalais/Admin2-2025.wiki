# Publier image sur Docker Hub  
## Construire une image  
```
cat > index.html <<'HTML'
<!doctype html><h1>Hello from Swarm v1</h1>
HTML

cat > Dockerfile <<'DOCKER'
FROM nginx:1.25.4
COPY ./index.html /usr/share/nginx/html/index.html
DOCKER

```

## Build et test  
```
export DH_USER="<ton_login_dockerhub>"
export IMG="swarm-demo"
export VER="v1"

docker build -t $DH_USER/$IMG:$VER .
docker run --rm -p 8080:80 $DH_USER/$IMG:$VER

```

## Push sur Docker Hub  
```
docker login
docker push $DH_USER/$IMG:$VER

```

# Initialiser le Swarm  
## Manager  
```
docker swarm init --advertise-addr <ip_vps1>
```

## Sur le worker  
```
docker swarm join --token <token_worker> <ip_vps1>:2377
```

## Sur manager  
```
docker info | grep -A2 "Swarm:"
docker node ls

```

# Déployer un service web en haute dispo  
## Sur manager  
```
docker service create \
  --name web-ha \
  -p 8080:80 \
  --replicas 2 \
  $DH_USER/$IMG:$VER

```

## Scale  
```
docker service scale web-ha=3
docker service ps web-ha

```