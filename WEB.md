# WEB

***

## nginx.conf

## docker-compose.yml

## products.php

## my-resolve.conf
```
[mariadb]
disable-skip-name-resolve=1
```
Ce fichier permet d'autoriser la résolution de noms dans la configuration.

## dockerfile
```
FROM nginx:latest
COPY ./nginx.conf /etc/nginx/nginx.conf
COPY ./html /var/www/html
RUN apt update
```
Ce fichier permet de créer une image nginx depuis une vrai image nginx:latest. 
Elle copie le fichier nginx.conf et le dossier html vers un repertoire dans l'image.

## 