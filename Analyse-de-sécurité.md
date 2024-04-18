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

1. DOS (Denial Of Service)

Le DOS (Denial Of Service) sur un serveur web consiste à submerger le serveur avec un flux massif de demandes, le rendant indisponible pour les utilisateurs légitimes. Ces attaques paralyse le serveur, ce qui entraîne donc une interruption du service. Voici les facteurs pouvant entraîner cette vulnérabilité : absence de pare-feu efficace, serveurs mal configurés, mauvaise gestion des requêtes.

2. Mauvais contrôle d'accès

Un mauvais contrôle d'accès sur un serveur web peut permettre à des utilisateurs non autorisés d'exploiter des ressources sensibles, d'accéder à des données confidentielles ou de perturber le fonctionnement normal du serveur. Voici les facteurs pouvant entraîner cette vulnérabilité : erreurs de configuration des paramètres de sécurité, Insuffisance des contrôles d'accès basés sur les rôles.

3. Failles cryptographiques

Une faille cryptographique sur un serveur Web est une faiblesse de sécurité qui compromet la confidentialité et l'intégrité des données échangées entre le serveur et les clients. Voici les facteurs pouvant entraîner cette vulnérabilité : utilisation de protocoles obsolètes ou vulnérables, paramètres de chiffrement faibles ou mal configurés, absence total de chiffrement.

4. Attaque par injection

Une attaque par injection sur un serveur web permet d'exploiter des failles de sécurité dans les applications web. Elle implique l'insertion de code malveillant, souvent en langage SQL. Cela peut permettre aux attaquants d'exécuter des commandes malveillantes directement sur la base de données lié a ce server web, compromettant ainsi la sécurité et l'intégrité des données stockées. Voici les facteurs pouvant entraîner cette vulnérabilité : absence de contrôle des données saisies par l'utilisateur.

**2. Le server DNS**

1. L'ID Spoofing

L'ID Spoofing est une vulnérabilité qui attaque le server DNS en falsifiant les réponses DNS. L'attaquant peut prendre l'identité d'un utilisateur légitime en manipulant les données d'identification. Un exemple est la modification de certains fichiers de configuration qui peut entrainer des redirections malveillantes. 
Voici les facteurs pouvant entraîner cette vulnérabilité : défauts de configuration, faible complexité des identifiants, sécurité insuffisante.

2. Cache Poisoning 

Le cache poisoning DNS est une attaque malveillante qui corromps les données stockées dans la cache d'un serveur DNS. Cela peut conduire à la redirection d'un trafic légitime vers un site Web malveillant. Voici les facteurs pouvant entraîner cette vulnérabilité : manque de vérification des réponses DNS, défauts de configuration des serveurs DNS, défauts dans la gestion des autorisations.

3. Déni de service (DDOS)

Le déni de service (DDoS) est une attaque qui submerge un serveur par requêtes, le server est donc en incapacité de répondre aux demandes légitimes. Voici les facteurs pouvant entraîner cette vulnérabilité : amplification DNS, absence de filtrage des paquets, anque de protection contre les attaques par déni de service du côté fournisseur.

**3. Le server MAIL**

A COMPLETER.....

**4. L'hôte docker (VPS)**

A COMPLETER...

***
## Evaluation des risques

**1. Le server Web**

| # | Menace                    | Probabilité | Impact | Estimation du risque | Contre-mesure      |
|---|---------------------------|-------------|--------|----------------------|--------------------|
| 1 | DOS (Denial Of Service)  | Élevée      | Élevé  | Très Élevé           | Utilisation d'un pare-feu pour filtrer le trafic entrant. |
| 2 | Attaque par injection     | Moyenne     | Très Élevé | Élevé           | Validation stricte des entrées utilisateur. |
| 3 | Mauvais contrôle d'accès | Moyenne     | Élevé  | Élevé                | Gestion rigoureuse des autorisations. |
| 4 | Failles cryptographiques | Faible      | Moyen  | Moyen                | Mise à jour régulière des algorithmes de chiffrement. |

**2. Le server DNS**

| # | Menace                    | Probabilité | Impact | Estimation du risque | Contre-mesure      |
|---|---------------------------|-------------|--------|----------------------|--------------------|
| 1 | Déni de service (DDOS)    | Moyenne     | Élevé  | Élevé                | Utilisation de pare-feu pour filtrer le trafic malveillant. Configuration de règles de limitation de taux. Surveillance du trafic réseau. |
| 2 | Cache Poisoning           | Faible      | Fort   | Moyen                | Mise en place de DNSSEC pour sécuriser les enregistrements DNS. |
| 3 | L'ID Spoofing              | Faible      | Moyen  | Faible               | Utilisation de DNSSEC pour l'authentification des réponses DNS. |

**3. Le server MAIL**

A COMPLETER...
 
**4. L'hôte docker (VPS)**

A COMPLETER...

## Choix et mise en oeuvre des contre-mesures pour contrer les risques

**1. Le server Web**

A COMPLETER...

**2. Le server DNS**

A COMPLETER...

**3. Le server MAIL**

A COMPLETER...
 
**4. L'hôte docker (VPS)**

A COMPLETER...

## Prévisions des risques résiduels et organiser la réaction en cas d’incident (détection, réaction et récupération)

**1. Le server Web**

A COMPLETER...

**2. Le server DNS**

A COMPLETER...

**3. Le server MAIL**

A COMPLETER...
 
**4. L'hôte docker (VPS)**

A COMPLETER...

## Evaluation et maintien des contre-mesures

**1. Le server Web**

A COMPLETER...

**2. Le server DNS**

A COMPLETER...

**3. Le server MAIL**

A COMPLETER...
 
**4. L'hôte docker (VPS)**

A COMPLETER...