# WEB

***

## nginx.conf

    events {
        # Définissez vos événements ici
    }
    
    http {
    	log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status "$request" $body_bytes_sent';
    	access_log /dev/stdout log_per_virtualhost;
    	ssl_certificate /etc/letsencrypt/archive/www.l2-6.ephec-ti.be/fullchain.pem;
    	ssl_certificate_key /etc/letsencrypt/archive/www.l2-6.ephec-ti.be/privkey.pem;
           
    	server {
    		listen 80;
    		server_name www.l2-6.ephec-ti.be;
    		return 301 https://$host$request_uri;
    	}
    
    	server {
    		listen 443 ssl;
    		server_name www.l2-6.ephec-ti.be;
    		index index.html;
    		root /var/www/html/www/;
    		location ~* \.php$ {
    			fastcgi_pass php:9000;
    			include fastcgi_params;
    			fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    		}
    	}
    
    	server {
    		listen 80;
    		server_name blog.l2-6.ephec-ti.be;
    		return 301 https://$host$request_uri;
    	}
    
    	server {
    		listen 443 ssl;
    		server_name blog.l2-6.ephec-ti.be;
    		index index.html;
    		root /var/www/html/blog/;
    	}
    
    }

On définit le format de log, et on le redirige vers le /dev/stdout du container pour l'envoyer sur l'hôte. Ensuite on indique les fichiers de certificat pour le https.

On définit 4 sections 'server': la première redirige les connections http au port 80 vers le https au pot 443, la deuxième est le www au port 443, et la troisième et la quatrième font la même chose avec le blog. Pour le www on ajoute aussi une directive pour transmettre au container php quand le chemin fini en '.php'.

## docker-compose.yml

     services:
       web:
         image: image-web
         container_name: container-web
         hostname: web
         ports:
           - 80:80
           - 443:443
         volumes:
           - ./html:/var/www/html
           - ../certificate:/etc/letsencrypt/archive/www.l2-6.ephec-ti.be/
         networks:
           - dmz
     
       php:
         image: image-php
         container_name: container-ph
         hostname: php
         environment:
             PHP_USER: ${PHP_USER}
             PHP_PASSWORD: ${PHP_PASSWORD}
             PHP_HOST: ${MARIADB_HOST}
             PHP_DATABASE: ${MARIADB_DATABASE}
         volumes:
           - ./html:/var/www/html
         networks:
           - dmz
           - db_net
     
       mariadb:
         image: mariadb
         container_name: container-mariadb
         hostname: mariadb
         environment:
             MYSQL_ROOT_PASSWORD: ${MARIADB_ROOT_PASSWORD} 
             MYSQL_USER: ${MARIADB_USER}
             MYSQL_PASSWORD: ${MARIADB_USER_PASSWORD}
             MYSQL_DATABASE: ${MARIADB_DATABASE}
         volumes:
           - ./db/sql:/docker-entrypoint-initdb.d
           - ./db/cnf/my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf
         networks:
           - db_net
     
     networks:
       dmz:
       db_net: 

On a 3 container dans deux réseaux comme demandé. Le web mappe les ports 80 et 443 pour recevoir des requêtes http et https et a accès au dossier des pages web et aux certificats (dans des volumes docker). Pour le container php on définit des variables qui seront utilisées dans le script php, et on lui donne aussi accès au volume des pages web. Le container mariadb définit d'autres variables pour que les autres composants puisse trouver les informations sur le mot de passe etc ; et a accès à deux volumes docker pour sa configuration.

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

## products.php

     <html>
     <style>
           table,
           th,
           td {
             padding: 10px;
             border: 1px solid black;
             border-collapse: collapse;
           }
     </style>
     
     <head>
     <title>Catalogue WoodyToys</title>
     </head>
     
     <body>
     <h1>Catalogue WoodyToys</h1>
     
     <?php
     $dbname = getenv('PHP_DATABASE');
     $dbuser = getenv('PHP_USER');
     $dbpass = getenv('PHP_PASSWORD');
     $dbhost = getenv('PHP_HOST');
     $connect = mysqli_connect($dbhost, $dbuser, $dbpass) or die("Unable to connect to '$dbhost'");
     mysqli_select_db($connect,$dbname) or die("Could not open the database '$dbname'");
     $result = mysqli_query($connect,"SELECT id, name, price FROM products");
     ?>
     
     <table>
     <tr>
         <th>Numéro de produit</th>
         <th>Descriptif</th> 
         <th>Prix</th>
     </tr>
     
     <?
     while ($row = mysqli_fetch_array($result)) {
     	printf("<tr><th>%s</th> <th>%s</th> <th>%s</th></tr>",$row[0],$row[1],$row[2]);
     }
     ?>
     
     </table>
     </body>
     </html>

Le script php pour la page products.php qui va se connecter à la base de données et remplir un tableau en fonction du contenu.

