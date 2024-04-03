# WEB

***

## nginx.conf
    `events {`
        `# Définissez vos événements ici`
    `}`
    
    `http {`
    	`log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status "$request" $body_bytes_sent';`
    	`access_log /dev/stdout log_per_virtualhost;`
    	`ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;`
    	`ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;`
            `server {`
    		`listen 80;`
    		`server_name www.l2-6.ephec-ti.be;`
    		`return 301 https://$host$request_uri;`
    	`}`
    
    	`server {`
    		`listen 443 ssl;`
    		`server_name www.l2-6.ephec-ti.be;`
    		`index index.html;`
    		`root /var/www/html/www/;`
    		`location ~* \.php$ {`
    			`fastcgi_pass php:9000;`
    			`include fastcgi_params;`
    			`fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;`
    		`}`
    	`}`
    
    	`server {`
    		`listen 80;`
    		`server_name blog.l2-6.ephec-ti.be;`
    		`return 301 https://$host$request_uri;`
    	`}`
    
    	`server {`
    		`listen 443 ssl;`
    		`server_name blog.l2-6.ephec-ti.be;`
    		`index index.html;`
    		`root /var/www/html/blog/;`
    	`}`
    
    `}`

## docker-compose.yml

   services:
     web:
       image: image-web
       container_name: container-web
       hostname: web
       ports:
         - 80:80
       volumes:
         - ./html:/var/www/html
       networks:
         - api
   
     php:
       image: image-php
       container_name: container-php
       hostname: php
       volumes:
         - ./html:/var/www/html
       networks:
         - api
   
     mariadb:
       image: mariadb
       container_name: container-mariadb
       hostname: mariadb
       environment:
         MYSQL_ROOT_PASSWORD: mypass
         MYSQL_DATABASE: woodytoys
         MYSQL_USER: woodytoys
         MYSQL_PASSWORD: woodytoys
       volumes:
         - ./db/sql:/docker-entrypoint-initdb.d
         - ./db/cnf/my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf
       networks:
         - api
   
    networks:
      api: 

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
     $dbname = 'woodytoys';
     $dbuser = 'woodytoys';
     $dbpass = 'woodytoys';
     $dbhost = 'mariadb';
     ;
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