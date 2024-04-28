Groupe : L2-6

Membre : 
* Malpica Arana Maxime (MaximeMalpica)
* Abraham Louis (louis-ab)
* Jacobs Alexis (Ajkll)

Cours : Administration système et réseau 2

***
## Schéma réseau

![ADMIN2](https://github.com/MaximeMalpica/l2-6/assets/127987331/0fbb53ca-3686-40a3-8fb6-f46d7afa09b4)


Le schéma réseau représente les connexions et éléments actif sur le VPS.
Le VPS est protégé par un pare-feu qui doit bloquer les connexions avant même qu'elles n'arrivent sur notre serveur. 
Notre VPS possédant l'adresse IP 54.37.13.241 est représenter par le rectangle vert et est accessible via Internet en passant au préalable par le par-feu qui laisse passer le trafic à destination des ports publiés de nos container docker représenter par des carrer orange plein à bord noir) et du port d’administration de notre vps qui n'est pas indiquer sur le schéma pour des raison de sécurité , les serveurs sont gérés par des conteneurs Docker qui tourne sur le vps et sont repris dans le rectangle violet (Docker crée par défaut un réseau isolé pour les conteneurs sur un même hôte, ici il port le nom de network net). Le serveur WEB communique avec le PHP via les réseaux dmz et le PHP communique avec la DB via le réseaux db-net. Les clients peuvent communiquer directement avec le serveur web , dns et mail via les ports publiés. Les serveurs possèdent des ports publiés qui sont les même que ceux précisés pour accéder au vps en traversant le par-feu (les ports publiés : 80/443 pour le serveur web , 53/853 pour le serveur DNS , 25/143/465/587/993 pour le serveur mail  .

***
## Identification des biens à protéger

### **1. Le server Web**

Le server WEB contient plusieurs conteneurs Docker tous crée via un docker compose et représenter dans notre schéma réseau par un rectangle orange plein .

1. Container NGINX, celui ci possède des ports publiés pour les connexions HTTP et HTTPS (80 et 443 respectivement). Il est connecté a un network 'dmz' pour la communication avec le container PHP. Il possède un volume contenant les certificats TLS et un autre volume contenant les pages HTML des sites web.

2. Container PHP, ce container est connecté aux network 'dmz' et 'db-net. Un volume est également configuré pour récupérer les pages PHP des sites web.

3. Container MARIADB, il est dédié à la gestion de la base de données MariaDB. Il est connecté au nework 'db_net' pour la communication avec les autres conteneurs. Des volumes sont configuré pour transférer les données de configuration et de création de la base de données .

Tout ces containers permettent le bon fonctionnement de deux sites web : www.l1-1.ephec-ti.be et blog.l1-1.ephec-ti.be

### **2. Le server DNS**

Le server DNS est un conteneur BIND. Les ports publiés sont les ports: 53 et 853 ils sont ouverts afin de permettre la gestion du DNS sur le réseau, le port 53 utilisé pour le DNS standard et le port 853 utilisé pour une version sécurisée. Il est également représenter dans notre schéma réseau par un rectangle orange plein.

### **3. Le server MAIL**

Représenter dans notre schéma réseau par un rectangle orange plein; Le serveur mail tourne dans un conteneur Docker aussi créé avec docker compose. Les ports publiés sont les ports:  25 (SMTP), 143 (IMAP4), 465 (ESMTP), 587 (ESMTP) et 993 (IMAP4). Il utilise plusieurs volumes mappés comme ceci :

      - ./docker-data/dms/mail-data/:/var/mail/

      - ./docker-data/dms/mail-state/:/var/mail-state/

      - ./docker-data/dms/mail-logs/:/var/log/mail/

      - ./docker-data/dms/config/:/tmp/docker-mailserver/

      - /etc/localtime:/etc/localtime:ro

      - ../certificate:/etc/letsencrypt/live/mail.l2-6.ephec-ti.be/


### **4. L'hôte docker (VPS)**

VPS appartenant à OVH, qui tourne sous Debian en faisant régulièrement des mises à jour, il est représenter sur notre shéma réseau par un rectangle VERT.

***
## Liste des vulnérabilités et menaces pesant sur ces biens

### **1. Le server Web**

1. DOS (Denial Of Service)

Le DOS (Denial Of Service) sur un serveur web consiste à submerger le serveur avec un flux massif de demandes, le rendant indisponible pour les utilisateurs légitimes. Ces attaques paralyse le serveur, ce qui entraîne donc une interruption du service. Voici les facteurs pouvant entraîner cette vulnérabilité : absence de pare-feu efficace (un pare-feu efficace dans notre cas devrai comme indiquer dans le schémas réseau bloquer le trafic avant qu'il n'atteigne notre vps), serveurs mal configurés, mauvaise gestion des requêtes.

2. Mauvais contrôle d'accès

Un mauvais contrôle d'accès sur un serveur web peut permettre à des utilisateurs non autorisés d'exploiter des ressources sensibles, d'accéder à des données confidentielles ou de perturber le fonctionnement normal du serveur. Voici les facteurs pouvant entraîner cette vulnérabilité : erreurs de configuration des paramètres de sécurité, Insuffisance des contrôles d'accès basés sur les rôles.

3. Failles cryptographiques

Une faille cryptographique sur un serveur est une faiblesse de sécurité qui compromet la confidentialité et l'intégrité des données échangées entre le serveur et les clients, la compromission de la clé privée du certificat TLS pourrait permettre à un attaquant de se faire passer pour le serveur légitime;
Facteurs de risque : utilisation de protocoles obsolètes ou vulnérables, paramètres de chiffrement faibles ou mal configurés, absence total de chiffrement.



4. Attaque par injection

Une attaque par injection sur un serveur web permet d'exploiter des failles de sécurité dans les applications web. Elle implique l'insertion de code malveillant, souvent en langage SQL. Cela peut permettre aux attaquants d'exécuter des commandes malveillantes directement sur la base de données lié a ce server web, compromettant ainsi la sécurité et l'intégrité des données stockées. Voici les facteurs pouvant entraîner cette vulnérabilité : absence de contrôle des données saisies par l'utilisateur.

5. Https - Confiance des Utilisateurs

Le protocole HTTPS est essentiel pour établir la confiance des utilisateurs envers un site web. En garantissant le chiffrement des données échangées entre l'utilisateur et le site, HTTPS protège la confidentialité des informations sensibles et est donc primordial.

### **2. Le server DNS**

1. L'ID Spoofing

L'ID Spoofing est une vulnérabilité qui attaque le server DNS en falsifiant les réponses DNS. L'attaquant peut prendre l'identité d'un utilisateur légitime en manipulant les données d'identification. Un exemple est la modification de certains fichiers de configuration qui peut entrainer des redirections malveillantes. 
Voici les facteurs pouvant entraîner cette vulnérabilité : défauts de configuration, faible complexité des identifiants, sécurité insuffisante.

2. Cache Poisoning 

Le cache poisoning DNS est une attaque malveillante qui corromps les données stockées dans la cache d'un serveur DNS. Cela peut conduire à la redirection d'un trafic légitime vers un site Web malveillant. Voici les facteurs pouvant entraîner cette vulnérabilité : manque de vérification des réponses DNS, défauts de configuration des serveurs DNS, défauts dans la gestion des autorisations.

3. Déni de service (DDOS)

Le déni de service (DDoS) est une attaque qui submerge un serveur par requêtes, le server est donc en incapacité de répondre aux demandes légitimes. Voici les facteurs pouvant entraîner cette vulnérabilité : amplification DNS, absence de filtrage des paquets, manque de protection contre les attaques par déni de service du côté fournisseur.

### **3. Le server MAIL**

1. Confidentialité

La confidentialité peut être rompue à plusieurs endroits : Au poste de la personne qui envoie le mail, au poste de celle qui le reçoit, sur un de leur serveur mail, ou sur les serveurs intermédiaires. Une personne qui réussi à s'introduire sur une de ces machines, ou si le mail est chiffré sur un des postes clients, pourra lire du contenu confidentiel.

2. Intégrité du service

Une atteinte à l'intégrité consiste à soit modifier le contenu d'un mail, soit envoyer un mail en se faisant passer pour un autre client mail (spoofing). L'intégrité peut être brisée par un attaquant qui pénètre sur un des serveurs mail, ou exploite une mauvaise configuration d'un serveur.

3. Disponibilité

- Une attaque DDOS : Un attaquant envoie un nombre important de requêtes qui surcharge le serveur mail.

- Une mauvaise configuration faisant du serveur un Open Relay : le serveur accepte toutes le requêtes de forwarding de mail et peut être utilisé par des acteurs malveillants pour générer du SPAM. Alors en plus du traffic généré notre serveur va être bloqué par les autres pour se défendre du SPAM.

4. SPAM

Il s'agit d'un grand nombre de mails, souvent générés automatiquement, et qui contiennent des pubs ou autres que les utilisateurs ne désirent pas. Il peut avoir un grand impact sur l'espace de stockage et les autres ressources du serveur, et empêcher les utilisateurs d'utiliser efficacement leur boite mail voir les exposer à du pishing.

5. Failles cryptographiques

une faille cryptographique peut rendre les communications SMTP, IMAP4 et ESMTP vulnérables à l'interception, compromettant ainsi la confidentialité des e-mails échangés.

### **4. L'hôte docker (VPS)**

1. Contrôle d'accès

Comme le serveur Web, le VPS lui-même peut être exploité par des utilisateurs non autorisés. Cela peut ce produire soit parce qu'il n'est pas assez sécurisé du point de vue de la configuration (mot de passe faible etc), soit parce qu'il y a une faille de sécurité dans un des programmes.

2. Logiciel malveillant

Un logiciel malveillant peut effectuer des actions non désirées par l'utilisateur (vol de données, utilisation dans un botnet, etc). Généralement ces logiciels essayent de se camoufler et peuvent donc être difficiles à repérer. Ils peuvent être introduits soit parce qu'on a installé quelque chose depuis une source non fiable, soit parce qu'une source à priori fiable c'est elle-même fait piratée.


***
## Evaluation des risques

### **1. Le server Web**

| # | Menace                    | Probabilité | Impact | Estimation du risque | Contre-mesure      |
|---|---------------------------|-------------|--------|----------------------|--------------------|
| 1 | DOS (Denial Of Service)  | Élevée      | Élevé  | Très Élevé           | Utilisation d'un pare-feu pour filtrer le trafic entrant, configuration d'un système de prévention des intrusions au vps comme fail2ban ( fail2ban n'est pas conçu spécifiquement pour contrer le DOS) |
| 2 | Attaque par injection     | Moyenne     | Très Élevé | Élevé           | Validation stricte des entrées utilisateur. |
| 3 | Mauvais contrôle d'accès | Moyenne     | Élevé  | Élevé                | Gestion rigoureuse des autorisations. |
| 4 | Failles cryptographiques | Faible      | Moyen  | Moyen                | Mise à jour régulière des algorithmes de chiffrement. |
| 5 | Https Confiance des Utilisateurs envers votre Site Web | Faible      | Fort  | Faible              | Mise à jour régulière, Configuration de HTTPS avec un certificat SSL/TLS valide |

### **2. Le server DNS**

| # | Menace                    | Probabilité | Impact | Estimation du risque | Contre-mesure      |
|---|---------------------------|-------------|--------|----------------------|--------------------|
| 1 | Déni de service (DDOS)    | Moyenne     | Élevé  | Élevé                | Utilisation de pare-feu pour filtrer le trafic malveillant, configuration d'un système de prévention des intrusions au vps comme fail2ban ( fail2ban n'est pas conçu spécifiquement pour contrer le DOS) |
| 2 | Cache Poisoning           | Faible      | Fort   | Moyen                | Mise en place de DNSSEC pour sécuriser les enregistrements DNS. |
| 3 | L'ID Spoofing              | Faible      | Moyen  | Faible               | Utilisation de DNSSEC pour l'authentification des réponses DNS. |

### **3. Le server MAIL**

| # | Menace                    | Probabilité | Impact | Estimation du risque | Contre-mesure      |
|---|---------------------------|-------------|--------|----------------------|--------------------|
| 1 | Confidentialité           | Moyenne     | Moyen  | Moyen                | Chiffrement TLS, chiffrement de bout en bout. |
| 2 | Intégrité des mails       | Faible      | Fort   | Moyen                | Chiffrement, signatures cryptographiques. |
| 3 | Intégrité du serveur      | Moyenne     | Fort   | Élevé                | Vérification des configuration, bonnes pratiques de sécurité. |
| 4 | Déni de service           | Moyenne     | Faible | Faible               | Système de surveillance, blocage des adresses.configuration d'un système de prévention des intrusions au vps comme fail2ban ( fail2ban n'est pas conçu spécifiquement pour contrer le DOS |
| 5 | Mauvaise configuration    | Moyenne     | Moyen  | Moyen                | Vérification des configurations, tests. |
| 6 | SPAM                      | Élevée      | Faible | Moyen                | Filtres. |
| 7 | Failles cryptographiques                     | Faible      | Fort | Faible                | Utilisation d'encryption TLS moderne. |
 
### **4. L'hôte docker (VPS)**

| # | Menace                    | Probabilité | Impact | Estimation du risque | Contre-mesure      |
|---|---------------------------|-------------|--------|----------------------|--------------------|
| 1 | Accès non autorisé | Faible | Fort | Moyen | Mises à jour régulières, vérification des configurations de sécurité, pare-feu, clé SSH. |
| 2 | Malware | Moyenne | Fort | Élevé | Isolation des services, vérification des sources de logiciel. |

# **Choix et mise en oeuvre des contre-mesures pour contrer les risques**

### **1. Le server Web**

1. DDOS

Installation et configuration d'un pare-feu (ufw) qui laisse passer le trafic des ports publié présent dans notre schéma réseau (le/les port(s) d'administration est(sont) également autorisé(s) a passer le par-feu)
  
2. Attaque par injection

Si on avait des inputs utilisateurs, alors validation des entrées avant de soumettre à la base de données.

3. Mauvais contrôle d'accès

Vérification des configurations et autorisations pour les conteneur Web PHP et SQL, minimisation des accès à la base de données avec un seul réseau la reliant au conteneur PHP.Pourvoir une certaines Isolation de la base de données (comme représenter dans notre schéma réseau) et appliquer la politique du moindre privilège, seuls les ports nécessaires (HTTP, HTTPS) devraient être ouverts.

4. Failles cryptographiques 

Utilisation pour NGINX d'algorithmes de chiffrement modernes et sécurisés telle que (TLS v1.3), vérifier la validité et la robustesse des certificat utilisé par le serveur web et en assuré la mises a jour. 
Désactivé les protocoles obsolètes.

5. https

Configuration de HTTPS avec un certificat SSL/TLS valide.
Redirection du trafic HTTP vers HTTPS.

### **2. Le server DNS**

1. DDOS

Intallation d'un pare-feu, voir Web.

2. Cache Poisoning

Mise en place de DNSSEC et vérification de son fonctionnement grâce à des outils en ligne, telle que [DNSSEC Debugger](https://dnssec-analyzer.verisignlabs.com/). Si un problème majeur survient , effacer/désactiver le cache DNS temporairement pour résoudre le problème . 

3. ID Spoofing

Authentification par DNSSEC, voir Cache Poisoning.Si un problème majeur survient, Vérification de l'authentification DNSSEC et autres configurations.

4. contrôle d’accès
 
Le conteneur BIND devrait être configuré avec des privilèges minimaux pour la gestion du DNS. Seuls les ports nécessaires pour les communications DNS devraient être ouverts, et les permissions pour accéder aux zones DNS devraient être correctement configurées.

### **3. Le server MAIL**

1. Confidentialité

Chiffrement TLS pour les communications entre machines mis en place par la configuration du container. Le chiffrement de bout en bout est à mettre en place par les clients.
Il faut donc sensibiliser les clients et leurs demander de chiffrer leurs mails si ils sont confidentiels et important.En cas de problème majeur, Vérification du TLS. Éventuellement mise hors ligne en attendant.


2. Intégrité des mails

Configuration SPF de DKIM dans le conteneur. Chiffrement de bout en bout et signatures cryptographiques à mettre en place par les clients.
Si un incident majeur survient, réinstallation du container mail et vérification de sa sécurité.

3. Intégrité du serveur

Vérification des configurations du conteneur mail, mises à jour.

4. Déni de service

Pour l'instant pas de contre-mesure à par le pare-feu du VPS car risque faible.
Cependant Si il y a un déni de service majeur, mise hors ligne du container mail en attendant de pouvoir régler le problème.

5. Mauvaise configuration du serveur

Mise en place de SPF dans le DNS, vérification de la configuration.
Risque toujours présent. Mise hors ligne et correction de la configuration en cas de problème majeurs.

6. SPAM

Activation de SpamAssassin dans la configuration du conteneur.
À surveiller en permanence , si nécessaire adopter un réglage plus strict des filtres.

7. Failles cryptographiques

Utilisation de certificat suffisamment robuste et correctement configurer pour les protocole (SMTP),(ESMTP) (IMAP4).

8. contrôle d'accès

Le conteneur Mail doit également suivre la politique du moindre privilège. Seuls les ports nécessaires pour les services SMTP, IMAP et ESMTP devraient être ouverts, et les volumes devraient avoir les autorisations minimales requises.
 
### **4. L'hôte docker (VPS)**

1. Accès non autorisé

Mises à jour du système Debian, login par clé SSH, pare feu ufw.
Configuration de Fail2Ban pour la prévention des intrusions au niveau de l'hôte.
En cas de problème majeur: Reconfiguration des clés SSH, analyse du problème, vérification du pare-feu.

2. Malware

Isolation des services par Docker, on installe des logiciels uniquement par docker hub et les dépots de Debian. Si Malware détecté, réinstallation du système, à voir avec le fournisseur et professeurs.


## Prévisions des risques résiduels et organiser la réaction en cas d’incident (détection, réaction et récupération)

1. DDOS

Si une attaque DDOS surcharge malgré tout notre serveur WEB,MAIL ou DNS, mise hors ligne du service en question pour maintenir les autres services, vérification des contres-mesures et éventuellement blocages de certaines connections, améliorer la configuration de fail2ban.

2. Failles zero-day 

Ces vulnérabilités, qui ne sont pas encore connues ou pour lesquelles aucun correctif n'a été publié, représentent un risque résiduel important.
Ces faille nécessitent une amélioration continue , il faut donc rester à l’écoutes des correctifs et conseilles spécifiques pour la correction/limiter l'impacte de chaque nouvelles failles qui viendrais à être découvertes .

3. Compromission de l'hôte 

Bien que des mesures de sécurité soient mises en place sur l'hôte Docker (VPS), il existe toujours un risque résiduel de compromission de l'hôte par le biais de failles de sécurité non détectées ou de pratiques de sécurité inadéquates.

4. Défaut de l'hébergeur et ses intervenants

Peu probable ; Néanmoins l'hébergeur (OVH) ou des intervenants (contracteur de ovh) peuvent être la source de Failles de sécurité, leaks de données, performances réduites, ect ; il peut être envisageable de ne pas héberger tous les biens chez le même fournisseur et éventuellement héberger en local se qui peut l’être pour réduire les risques potentielles.   

5. Défaut physique du matérielle

Peu probable également ; Le matérielles pouvant subir des problèmes telle que des incendie , problèmes réseau , ect ; les impactes peuvent se faire ressentir sur la sécurisation de nos biens ; une solution simple qui peut ne pas toujours suffire est d'assurer la redondance du matérielle (avoir tout en quantités suffisante pour évités les single point of failur/ la surcharge du matérielles ); de manière générale des servers de backup et des procédures strictes et tester doivent être mise en place pour limités l'impacte de telle situation; ovh propose également des option de backup [OVH backup options](https://help.ovhcloud.com/csm/en-ie-vps-using-automated-backups?id=kb_article_view&sysparm_article=KB0047755).


## Evaluation et maintien des contre-mesures

### **1. Le server Web**

Étant donné que notre site ne permet pas d'input des utilisateurs les contre-mesure ici semblent suffisantes. On veillera quand même à garder les logociels à jour.

### **2. Le server DNS**

Le bon fonctionnement du DNS et du pare-feu doivent être régulièrement vérifier. DNSSEC offre une assez bonne protection.

### **3. Le server MAIL**

C'est probablement le plus à surveiller car il y a plus d'interactions avec l'extérieur. On vérifie régulièrement l'état et les données du serveur.
 
### **4. L'hôte docker (VPS)**

À surveiller de près car tous les services dépendent de lui. Mises à jour régulières.

