# INTRODUCTION
Voici la page consacré au TP9 : High Throughput on Woodytoys. Elle contient les différentes observations et réflexions sur ce que nous avons mis en place afin de réaliser ce tp au mieux.

***

## Docker stack
### observations
Cette partie consiste à mettre en commun les ressources (containers) via un docker stack. L'utilisation d'un docker stack nécessite un swarm que nous avons réalisés lors du TP08. 
![image](https://github.com/MaximeMalpica/l2-6/assets/147186523/a38bc20d-a237-44e7-8956-ddc92903988e)
Concernant l'objectif du docker stack de ce TP09, il est demandé de deployer woodytoys sur Swarm, les services woodytoys demandé sont disponible [ici](https://github.com/xavier-dubruille/woodytoys).

Une modification de certains fichier comme le `docker-compose.yml` mais aussi de `build_push.sh` est donc nécessaire pour déployé correctement les ressources fournis sur notre swarm.


```
version: "3.9"

services:
  db:
    build: ./database
    cap_add:
      - SYS_NICE
    restart: always
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    ports:
      - '3306:3306'

  api:
    build: ./api
    restart: always
    links:
      - "db"

  front:
    build: ./front

  reverse:
    build: ./reverse-proxy
    ports:
      - "80:8080"
    depends_on:
      - front
      - api
```

```
#/bin/bash

set -e

default_version="3"
version=${1:-"$default_version"}


docker build -t xdubruille/woody_api:"$version" api 
docker tag xdubruille/woody_api:"$version" xdubruille/woody_api:latest

docker build -t xdubruille/woody_rp:"$version" reverse-proxy
docker tag xdubruille/woody_rp:"$version" xdubruille/woody_rp:latest

docker build -t xdubruille/woody_database:"$version" database
docker tag xdubruille/woody_database:"$version" xdubruille/woody_database:latest

docker build -t xdubruille/woody_front:"$version" front
docker tag xdubruille/woody_front:"$version" xdubruille/woody_front:latest


# avec le "set -e" du début, je suis assuré que rien ne sera pushé si un seul build ne c'est pas bien passé

docker push xdubruille/woody_api:"$version"
docker push xdubruille/woody_api:latest

docker push xdubruille/woody_rp:"$version"
docker push xdubruille/woody_rp:latest

docker push xdubruille/woody_front:"$version"
docker push xdubruille/woody_front:latest

docker push xdubruille/woody_database:"$version"
docker push xdubruille/woody_database:latest
```


### analyses
etcccc

### conclusions
etcccc

## Mise en place d’une cache
### observations
etccc

### analyses
etccc

### conclusions
etcc

## CDN
### observations
etcc

### analyses
etcc

### conclusions
etccc

## Database
### observations
etcc

### analyses
etcc

### conclusions
etccc

***

# CONCLUSION
Conclusion etc...