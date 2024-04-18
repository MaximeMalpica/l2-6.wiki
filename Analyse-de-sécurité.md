Groupe : L2-6

Membre : 
* Malpica Arana Maxime (MaximeMalpica)
* Nom Prenom (pseudo github)
* Nom Prenom (pseudo github)

Cours : Administration système et réseau

***
## Schéma


***
## Identification des biens à protéger
**1. Le server Web**

Le server WEB contient plusieurs conteneurs Docker tous crée via un docker compose.

1. Container NGINX, celui ci possède des ports ouverts pour les connexions HTTP et HTTPS (80 et 443 respectivement). Il est connecté a un network 'dmz' pour la communication avec le container PHP. Il possède un volume contenant les certificats TLS et un autre volume contenant les pages HTML des sites web.

2. Container PHP, ce container est connecté aux network 'dmz' et 'db-net. Un volume est également configuré pour récupérer les pages PHP des sites web.

3. Container MARIADB, il est dédié à la gestion de la base de données MariaDB. Il est connecté au nework 'db_net' pour la communication avec les autres conteneurs. Des volumes sont configuré pour transférer les données de configuration et de création de la base de données .

Tout ces containers permettent le bon fonctionnement de deux sites web : www.l1-1.ephec-ti.be et blog.l1-1.ephec-ti.be

**2. Le server DNS**

Le server DNS est un conteneur BIND. Les ports 53 et 853 sont ouverts afin de permettre la gestion du DNS sur le réseau, le port 53 utilisé pour le DNS standard et le port 853 utilisé pour une version sécurisée.

**3. Le server MAIL**

A COMPLETER.....

**4. L'hôte docker (VPS)**

A COMPLETER.....

***
## Liste des vulnérabilités et menaces pesant sur ces biens

**1. Le server Web**

A COMPLETER.....

**2. Le server DNS**

1. L'ID Spoofing

Cette vulnérabilité attaque le server DNS en falsifiant les réponses DNS. L'attaquant peut prendre l'identité d'un utilisateur légitime en manipulant les données d'identification. Un exemple est la modification de certains fichiers de configuration qui peut entrainer des redirections malveillantes. Plusieurs moyens sont possible comme l'utilisation frauduleuse d'adresses IP, d'adresses MAC ou d'autres identifiants. 

2. Cache Poisoning 

ETC..

3. Déni de service (DDOS)

ETC..


**3. Le server MAIL**

A COMPLETER.....

**4. L'hôte docker (VPS)**

A COMPLETER...

***
## Evaluation des risques


## Choix et mise en oeuvre des contre-mesures pour contrer les risques


## Prévisions des risques résiduels et organiser la réaction en cas d’incident (détection, réaction et récupération)


## Evaluation et maintien des contre-mesures