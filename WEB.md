# WEB

***

## nginx.conf

## docker-compose.yml

## dockerfile (nginx)
```
FROM nginx:latest
COPY ./nginx.conf /etc/nginx/nginx.conf
COPY ./html /var/www/html
RUN apt update
```
Ce fichier permet de créer une image nginx depuis une vrai image nginx:latest. 
Elle copie le fichier nginx.conf et le dossier html vers un repertoire dans l'image.

## dockerfile (php)
```
FROM php:8.3-fpm
RUN docker-php-ext-install mysqli
````
Ce fichier permet de créer une image php depuis l'image php:8.3-fpm

## products.php

## my-resolve.conf
```
[mariadb]
disable-skip-name-resolve=1
```
Ce fichier permet d'autoriser la résolution de noms dans la configuration.

## woodytoys.sql
```
USE woodytoys;

CREATE TABLE products(
	id mediumint(8) unsigned NOT NULL auto_increment,
	name varchar(255) default NULL,
	price varchar(255) default NULL,
	PRIMARY KEY (id)) AUTO_INCREMENT=1;

INSERT INTO products(name, price) VALUES
	("Set de 100 cubes multicolores","50"),
	("Yoyo","10"),
	("Circuit de billes","75"),
	("Arc à flèches","20"),
	("Maison de poupées","150");
```

Ce fichier permet de créer les tables dans la base de données.


