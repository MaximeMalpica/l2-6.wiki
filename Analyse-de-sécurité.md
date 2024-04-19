Groupe : L2-6

Membre : 
* Malpica Arana Maxime (MaximeMalpica)
* Abraham Louis (louis-ab)
* Jacobs Alexis 

Cours : Administration système et réseau 2

***
## Schéma réseau
![image](https://github.com/MaximeMalpica/l2-6/assets/147186523/adda1907-f3f9-4c2f-a658-e8e2f3dc6171)

Dans notre schémas nous trouvons les éléments suivants ;

1. Serveur WEB :
        Le Serveur WEB héberge des sites web via Nginx et PHP.
        Il est connecté au réseau dmz.
        Les connexions entrantes HTTP (port 80) et HTTPS (port 443) sont gérées par ce serveur.
        Il communique avec le Serveur PHP via le réseau dmz.

2. Serveur PHP :
        Le Serveur PHP exécute le code PHP des sites web.
        Il est connecté aux réseaux dmz et db-net.
        Les pages PHP des sites web sont récupérées via un volume partagé.

3. Serveur BDD (MariaDB) :
        Le Serveur BDD gère la base de données MariaDB.
        Il est connecté au réseau db_net.
        Les données de configuration et de création de la base de données sont transférées via des volumes.

4. Flux de Communication :
        Les requêtes HTTP/HTTPS des clients arrivent au Serveur WEB.
        Le Serveur WEB traite ces requêtes et communique avec le Serveur PHP.
        Le Serveur PHP accède à la base de données via la BDD pour récupérer ou stocker des données.

Les serveurs communiquent via les réseaux dmz et db-net, permettant le bon fonctionnement des sites web et de la base de données.
Les serveur docker tournant sur notre vps , Il est donc nécessaire d'ajouter un pare-feu pour protéger l’accès à notre vps.
 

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

Le serveur mail tourne dans un conteneur Docker aussi créé avec docker compose. Les ports 25 (SMTP), 143 (IMAP4), 465 (ESMTP), 587 (ESMTP) et 993 (IMAP4). Il utilise plusieurs volumes mappés comme ceci :

      - ./docker-data/dms/mail-data/:/var/mail/

      - ./docker-data/dms/mail-state/:/var/mail-state/

      - ./docker-data/dms/mail-logs/:/var/log/mail/

      - ./docker-data/dms/config/:/tmp/docker-mailserver/

      - /etc/localtime:/etc/localtime:ro

      - ../certificate:/etc/letsencrypt/live/mail.l2-6.ephec-ti.be/


**4. L'hôte docker (VPS)**

VPS appartenant à OVH, qui tourne sous Debian en faisant régulièrement des mises à jour.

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

1. Confidentialité

La confidentialité peut être rompue à plusieurs endroits : Au poste de la personne qui envoie le mail, au poste de celle qui le reçoit, sur un de leur serveur mail, ou sur les serveurs intermédiaires. Une personne qui réussi à s'introduire sur une de ces machines, ou si le mail est chiffré sur un des postes clients, pourra lire du contenu confidentiel.

2. Intégrité du service

Une atteinte à l'intégrité consiste à soit modifier le contenu d'un mail, soit envoyer un mail en se faisant passer pour un autre client mail (spoofing). L'intégrité peut être brisée par un attaquant qui pénètre sur un des serveurs mail, ou exploite une mauvaise configuration d'un serveur.

3. Disponibilité

- Une attaque DDOS : Un attaquant envoie un nombre important de requêtes qui surcharge le serveur mail.

- Une mauvaise configuration faisant du serveur un Open Relay : le serveur accepte toutes le requêtes de forwarding de mail et peut être utilisé par des acteurs malveillants pour générer du SPAM. Alors en plus du traffic généré notre serveur va être bloqué par les autres pour se défendre du SPAM.

4. SPAM

Il s'agit d'un grand nombre de mails, souvent générés automatiquement, et qui contiennent des pubs ou autres que les utilisateurs ne désirent pas. Il peut avoir un grand impact sur l'espace de stockage et les autres ressources du serveur, et empêcher les utilisateurs d'utiliser efficacement leur boite mail voir les exposer à du pishing.

**4. L'hôte docker (VPS)**

1. Contrôle d'accès

Comme le serveur Web, le VPS lui-même peut être exploité par des utilisateurs non autorisés. Cela peut ce produire soit parce qu'il n'est pas assez sécurisé du point de vue de la configuration (mot de passe faible etc), soit parce qu'il y a une faille de sécurité dans un des programmes.

2. Logiciel malveillant

Un logiciel malveillant peut effectuer des actions non désirées par l'utilisateur (vol de données, utilisation dans un botnet, etc). Généralement ces logiciels essayent de se camoufler et peuvent donc être difficiles à repérer. Ils peuvent être introduits soit parce qu'on a installé quelque chose depuis une source non fiable, soit parce qu'une source à priori fiable c'est elle-même fait piratée.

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
| 1 | Déni de service (DDOS)    | Moyenne     | Élevé  | Élevé                | Utilisation de pare-feu pour filtrer le trafic malveillant. |
| 2 | Cache Poisoning           | Faible      | Fort   | Moyen                | Mise en place de DNSSEC pour sécuriser les enregistrements DNS. |
| 3 | L'ID Spoofing              | Faible      | Moyen  | Faible               | Utilisation de DNSSEC pour l'authentification des réponses DNS. |

**3. Le server MAIL**

| # | Menace                    | Probabilité | Impact | Estimation du risque | Contre-mesure      |
|---|---------------------------|-------------|--------|----------------------|--------------------|
| 1 | Confidentialité           | Moyenne     | Moyen  | Moyen                | Chiffrement TLS, chiffrement de bout en bout. |
| 2 | Intégrité des mails       | Faible      | Fort   | Moyen                | Chiffrement, signatures cryptographiques. |
| 3 | Intégrité du serveur      | Moyenne     | Fort   | Élevé                | Vérification des configuration, bonnes pratiques de sécurité. |
| 4 | Déni de service           | Moyenne     | Faible | Faible               | Système de surveillance, blocage des adresses. |
| 5 | Mauvaise configuration    | Moyenne     | Moyen  | Moyen                | Vérification des configurations, tests. |
| 6 | SPAM                      | Élevée      | Faible | Moyen                | Filtres. |
 
**4. L'hôte docker (VPS)**

| # | Menace                    | Probabilité | Impact | Estimation du risque | Contre-mesure      |
|---|---------------------------|-------------|--------|----------------------|--------------------|
| 1 | Accès non autorisé | Faible | Fort | Moyen | Mises à jour régulières, vérification des configurations de sécurité, pare-feu, clé SSH. |
| 2 | Malware | Moyenne | Fort | Élevé | Isolation des services, vérification des sources de logiciel. |

## Choix et mise en oeuvre des contre-mesures pour contrer les risques

**1. Le server Web**

1. DDOS

Installation et configuration d'un pare-feu (ufw) qui laisse passer le traffic des ports dont on a besoin.

2. Attaque par injection

Si on avait des inputs utilisateurs, alors validation des entrées avant de soumettre à la base de données.

3. Mauvais contrôle d'accès

Vérification des configurations et autorisations pour les conteneur Web PHP et SQL, minimisation des accès à la base de données avec un seul réseau la reliant au conteneur PHP.

4. Failles cryptographiques

Mises à jours fréquentes du conteneur et de l'Hôte.

**2. Le server DNS**

1. DDOS

Intallation d'un pare-feu, voir Web.

2. Cache Poisoning

Mise en place de DNSSEC et vérification de son fonctionnement grâce à des outils en ligne, suivant le TP4.

3. ID Spoofing

Authentification par DNSSEC, voir Cache Poisoning.

**3. Le server MAIL**

1. Confidentialité

Chiffrement TLS pour les communications entre machines mis en place par la configuration du container. Le chiffrement de bout en bout est à mettre en place par les clients.

2. Intégrité des mails

Configuration SPF de DKIM dans le conteneur. Chiffrement de bout en bout et signatures cryptographiques à mettre en place par les clients.

3. Intégrité du serveur

Vérification des configurations du conteneur mail, mises à jour.

4. Déni de service

Pour l'instant pas de contre-mesure à par le pare-feu du VPS car risque faible.

5. Mauvaise configuration du serveur

Mise en place de SPF dans le DNS, vérification de la configuration.

6. SPAM

Activation de SpamAssassin dans la configuration du conteneur.
 
**4. L'hôte docker (VPS)**

1. Accès non autorisé

Mises à jour du système Debian, login par clé SSH, pare feu ufw.

2. Malware

Isolation des services par Docker, on installe des logiciels uniquement par docker hub et les dépots de Debian.

## Prévisions des risques résiduels et organiser la réaction en cas d’incident (détection, réaction et récupération)

**1. Le server Web**

1. DDOS

Si une attaque DDOS surcharge malgré tout notre serveur WEB, mise hors ligne de celui-ci pour maintenir les autres services, vérification des contres-mesures et éventuellement blocages de certaines connections.

2. Attaque par injection

Pas de donnée utilisateur pour l'instant donc pas de risque.

3. Mauvais contrôle d'accès

Redémarrage des conteneurs après comprendre et corriger la faille.

4. Failles cryptographiques

Peu probable ; comprendre la faille et mise à jour des configurations ou logiciels.

**2. Le server DNS**

1. DDOS

Voir Web.

2. Cache Poisoning

Peu probable mais dans ce cas, effacer/désactiver le cache DNS.

3. ID Spoofing

Peu probable. Vérification de l'authentification DNSSEC et autres configurations.

**3. Le server MAIL**

1. Confidentialité et intégrité des mails

Avertissement des utilisateurs du risque, en leur demandent de chiffrer leurs mails si ils sont très confidentiels. Vérification du TLS. Éventuellement mise hors ligne en attendant.

2. Intégrité du serveur

Toujours à surveiller. Si incident, réinstallation du container mail et vérification de sa sécurité.

3. Déni de service

S'il y a déni de service, mise hors ligne du container mail en attendant de pouvoir régler le problème.

4. Mauvaise configuration du serveur

Risque toujours présent. Mise hors ligne et correction de la configuration.

5. SPAM

À surveiller. Réglage plus strict des filtres.
 
**4. L'hôte docker (VPS)**

1. Accès non autorisé

Peu probable mais impact élevé. Reconfiguration des clés SSH, analyse du problème, vérification du pare-feu.

2. Malware

Si Malware détecté, réinstallation du système, à voir avec le fournisseur et professeurs.

## Evaluation et maintien des contre-mesures

**1. Le server Web**

Étant donné que notre site ne permet pas d'input des utilisateurs les contre-mesure ici semblent suffisantes. On veillera quand même à garder les logociels à jour.

**2. Le server DNS**

Le bon fonctionnement du DNS et du pare-feu doivent être régulièrement vérifier. DNSSEC offre une assez bonne protection.

**3. Le server MAIL**

C'est probablement le plus à surveiller car il y a plus d'interactions avec l'extérieur. On vérifie régulièrement l'état et les données du serveur.
 
**4. L'hôte docker (VPS)**

À surveiller de près car tous les services dépendent de lui. Mises à jour régulières.