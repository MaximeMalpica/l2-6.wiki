# WEB

***

# nginx.conf
    events {
        # Définissez vos événements ici
    }
    
    http {
    	log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status "$request" $body_bytes_sent';
    	access_log /dev/stdout log_per_virtualhost;
    	ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
    	ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;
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

# docker-compose.yml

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