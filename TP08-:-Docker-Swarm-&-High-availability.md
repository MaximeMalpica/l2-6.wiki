## Groupe l2-6

# INTRODUCTION 
Cette page est consacrée au TP8 : Docker Swarm & High availability. Nous reprenons ici les observations, analyses et conclusions relatives à ce TP avec les objectifs affichés :
- Pouvoir déployer une image Docker sur DockerHub
- Savoir initialiser un Docker Swarm
- Exécuter et mettre à jour un service (ex : votre serveur web) sur votre cluster


***

## Publier une image Docker sur dockerHub
### Observations

DockerHub est un dépôt distant pour les images Docker. Dans ce TP nous utilisons ce dépôt pour héberger une image docker que nous devons d'abord construire localement et une fois notre image construite, nous l'envoyons simplement vers dockerhub en utilisant la commande `docker push`; Cette étape rend notre image accessible à tout moment et depuis n'importe où, tant que les serveurs DockerHub sont accessibles.  

### Analyses

Pour réaliser cette tache simple de rendre notre image docker accessible sur dockerhub nous pouvons effectuer les commande suivantes ; 
![adminnnn](https://github.com/MaximeMalpica/l2-6/assets/127987331/ccf24b66-b76c-409b-8437-6789e2b362d2)

1. Création d'un fichier Dockerfile spécifiant les instructions pour construire notre image.
2. Construction de l'image en utilisant la commande `docker build`.
3. Taggage de l'image avec notre nom d'utilisateur DockerHub et la version.
4. Connexion à DockerHub en utilisant la commande `docker login`.
5. Publication de l'image sur DockerHub en utilisant la commande `docker push`

Cette série d'étape simple n'est que un moyens proposé pour parvenir à publier une image docker sur docker hub . 

### Conclusions

Cette première partie de TP propose une solution facile pour Déployer une image Docker sur dockerHub rendant donc cette image accessible pour les autres membre de notre groupe dans notre cas ,cela nous permet de nous familiariser à l'utilisation de dockerhub. 
En plus de rendre les images accessibles à notre équipe , DockerHub offre également des fonctionnalités telles que la gestion des versions et des tags, facilitant ainsi le suivi des modifications et des déploiements.

Concernant l'aspect sécurité , La commande docker login utilise un processus sécurisé basé sur le protocole TLS pour établir une connexion sécurisée entre notre machine locale et les serveurs DockerHub, il nous importe cependant de faire attention et de suivre les bonne pratiques pour notamment la création d'images et la gestion de notre mots de passe , ect .

## Mise en place de votre Swarm 
### Observations

Il nous est demandé d'initialiser un Swarm sur l'un de nos VPS pour ensuite joindre les autres VPS à ce Swarm Docker. La gestion des nœuds dans un Swarm est divisée entre les nœuds "manager" et "worker". Chaque VPS dans notre cas sera un nœud manager. Seuls les nœuds "manager" ont le privilège de configurer des paramètres liés au Swarm. Dans un environnement Docker Swarm, il est possible d'avoir plusieurs managers pour des raisons de tolérance aux pannes et de haute disponibilité. Les autres nœuds managers agissent comme des redondances pour assurer la continuité du service en cas de défaillance du nœud manager principal. Nous assurerons donc que nos 3 VPS soient managers pour concrètement avoir un quorum de deux nœuds. Cela signifie qu'au moins deux nœuds managers doivent être disponibles et actifs pour maintenir le quorum et prendre des décisions. Dans notre cas, le cluster est constitué des 3 nœuds, c'est-à-dire nos VPS. Pour résumer, le VPS qui a initié le Swarm avec la commande "docker swarm init" formera un quorum fiable en effectuant la promotion de workers vers managers des deux autres VPS qui ont rejoint le Swarm.

Les services Docker Swarm permettent de regrouper un ou plusieurs conteneurs identiques, appelés tâches, et de les répartir sur les différents nœuds du cluster, il nous est demander de lancer un service de test dans notre swarm et d'observer ces différentes caractéristiques et sont fonctionnement. 


### Analyses

1. Nous démarrons donc notre swarm sur un de nos 3 vps avec la commande `docker swarm init`, ce vps sera manager principal par défaut, ce vps auras donc la responsabilité dans un premier temps de constituer le quorum car dans notre cas la commande `docker swarm join --token xxx ` fournit un token qui nous feras joindre le swarm du manager principale en temp que worker .

2. Nous copions la commande fournit `docker swarm join --token xxx` sur les 2 autres vps qui rejoindrons comme worker.

3. Le manager principal peut vérifie avec la commande `docker node ls` la precense de des autre noeuds du cluster , afin de les promouvoir en manager (si il le veut, il peut également demote un manager en worker) pour former notre quorum avec la commande `docker promote HOSTNAME`.

![adminnnnnnnnnnnnnnnnnnnnnnnnnnn](https://github.com/MaximeMalpica/l2-6/assets/127987331/a1978d80-b4c8-466f-b739-ff0d171e8cdd)

En réalisant c'est étapes nous aurons mise en place un environnement de clustering pour nos applications Docker, effectuer la gestion des noeuds en créant un quorum constituer de 3 manager pour assurer la haute disponibilité des services du cluster.

Pour démarrer un service Docker qui va être exécuté dans notre cluster Swarm, nous pouvons utiliser la commande `docker service create --name web -p 8080:80 --replicas 2 votre_user/votre_image:version`; cette commande va spécifier à docker que l'ont souhait créer un nouveaux service , L'option --replicas spécifie combien de copies du service doivent être exécutées simultanément. Pour assurer la haute disponibilité et la scalabilité des services dans un cluster Swarm. Avec deux répliques dans cet exemple, chaque réplique du service sera déployée sur un nœud distinct du cluster; Si l'une des répliques échoue, Docker Swarm peut redéployer automatiquement une nouvelle réplique pour maintenir le nombre spécifié de répliques (2 dans notre cas) en cours d'exécution.
une fois démarrer il est possible d'inspecter nos service en cours avec divers commandes `docker service` ;

![zeazeaz](https://github.com/MaximeMalpica/l2-6/assets/127987331/14235bfe-4412-418d-8df7-02b86509a866)

Pour assurer la haute disponibilité `docker service update` et `docker service scale` nous permettent entre autre de mettre a jour l'image utiliser pour ou service ou de change sont nombres de replica sans devoir supprimer le service avec `docker service rm votre_service` se qui aurait un impacte négative sur la disponibilités de nos services.
Docker propose également des options plus sophistiqué et directement intégrer , les paramètres de rolling update , spécifiquement sur base de la commande 'docker service update' docker swarm peut mettre a jour nos services avec des consignes particulière pour limité l'impacte sur nos services , on peut spécifie dans les paramètres de rolling update le nombre de répliques mises à jour simultanément, le délai entre les mises à jour, etc. Cela permet d'éviter les temps d'arrêt prolongés et de garantir la haute disponibilités et marche particulièrement bien avec les healthchecks qui sont des mécanismes également intégrés dans Docker Swarm permettant d'analyser l'état de fonctionnement de nos conteneurs.

Réaction à l'arrêt d'un nœud :

Si un nœud sur lequel un service tourne est arrêté, Docker Swarm détecte la défaillance du nœud et redéploie automatiquement les répliques du service sur d'autres nœuds du cluster pour maintenir le nombre spécifié de répliques en cours d'exécution .
Dans le cas ou ont a seulement un replica d'un service et que le nœud sur lequel il tourne est arrêté, le service deviendra inaccessible tant que le nœud ne sera pas relancé ou que la réplique ne sera pas redéployée sur un autre nœud, il est donc crucial d'upscal un service si celui ci n'a pas assez de replica .

### Conclusions

La mise en place d'un Swarm avec Docker offre une solution robuste pour la gestion des applications distribuées, en permettant la répartition efficace des charges de travail sur plusieurs nœuds.
La gestion fine des nœuds et des services permet une adaptation flexible aux besoins spécifiques de l'infrastructure et des applications déployées.
En apprenant à utiliser les commandes docker swarm, docker node, et docker service, nous acquérons une compréhension approfondie de la configuration et de la gestion d'un environnement Docker Swarm.

## DNS Round robin 
### Observations

Il nous est demander de mettre en place un DNS Round Robin pour gérer la résilience de notre environnement Docker Swarm cela permettra de répartir les charges entre plusieurs nœuds et d'éviter les points de défaillance uniques. Concrètement nous aurons plusieurs adresses IP associées à un seul nom de domaine, ce qui permet aux clients d'accéder à notre service en utilisant n'importe laquelle de ces adresses IP (le dns sert ainsi de load balancer mais ne peut pas être facilement configurer / pas être configurer pour des tache de load balancing plus complexe).
Cela contribue à réduire la charge sur chaque nœud individuel, le service reste accessible même si l'une des adresses IP devient inaccessible cependant les clients peuvent toujours accéder à des nœuds indisponibles si une adresse IP est toujours renvoyée par le serveur DNS, même si le nœud associé est hors service. De plus, le DNS Round Robin ne prend pas en compte l'état de santé réel des nœuds du cluster, ce qui peut entraîner des performances inégales si certains nœuds sont surchargés ou indisponibles.
 
C'est donc une solution spécifique a notre cas ; des méthodes alternatives existent telle que:

1. Configuration des nœuds managers pour qu'aucune tâche ne leur soit attribuée à l'exception de son rôle de manager. 
2. Stratégies de basculement (Failover) pour par exemple automatiquement redéployés les services sur des nœuds sains et sous-utilisés. 
3. Des solutions plus avancées, avec des mécanismes de santé intégrés, peuvent être nécessaires pour des cas plus complexes.


### Analyses

Nous avons donc ajouter les lignes suivantes à notre fichier de zone DNS pour réaliser "le DNS Round Robin" ;
![zdfzefzefzefgzergzergze](https://github.com/MaximeMalpica/l2-6/assets/127987331/1062ea72-3b05-4abe-8ebd-f5361cdafb90)

Trois adresses IPv4 différentes (54.37.12.85, 54.37.14.3 et 54.37.13.241) sont associées au nom de domaine swarml2-6; Lorsqu'un client effectue une requête DNS pour résoudre ce nom de domaine en une adresse IP, le serveur DNS renvoie une des adresses IP dans une rotation, alternant entre les différentes adresses IPv4 à chaque requête. Cela permet de répartir la charge entre les différentes adresses IPv4 et les nœuds correspondants de manière équilibrée; le TTL choisie choisie de 150 secondes est arbitraire et devrait être adapter selon les cas.

Après nous être assurer que les enregistrements se sont correctement propagés à travers notre infrastructure DNS. Le DNS Round Robin sera opérationnel et permettra une distribution équilibrée des charges entre les différentes adresses IP de nos 3 vps qui sont tous trois managers dans le swarm ou sont nos services.

### Conclusion

Le DNS Round Robin est une option simple mais viable mais dans notre cas pour améliorer la résilience de notre environnement Docker Swarm, mais il connait des limites .
Combiné avec d'autres mécanismes de gestion des charges et de la santé des nœuds, il peut contribuer à fournir un service fiable et disponible même en cas de défaillance d'un ou plusieurs nœuds du cluster à condition que notre dns soit lui même fiable. 

## Pour aller plus loin:

L'option --opt encrypted  permet de sécuriser les échanges entre les nœuds d'un cluster Docker Swarm en chiffrant le trafic réseau. Dans notre environnement "woodytoys" les nœuds sont accessibles au public il est donc de grandes importance. Cette option utilise le chiffrement TLS pour sécuriser les communications entre les nœuds. Exemple de commande: `docker swarm init --opt encrypte`

Pour éviter d'inclure les configuration nécessaires directement dans l'image Docker ce qui limiterai la flexibilité et pourrait divulgués des information sensible sur notre infrastructure , Docker Swarm propose deux mécanismes pour gérer les configurations de manière séparée des images de conteneurs : docker configs et docker secrets.

Docker Configs : Docker configs est un mécanisme qui permet de gérer les fichiers de configuration de manière séparée des images de conteneurs. Ces fichiers de configuration sont stockés de manière sécurisée sur le nœud manager de Docker Swarm et sont distribués de manière sécurisée aux nœuds worker lors du déploiement d'un service. Ils sont montés dans les conteneurs en tant que fichiers en lecture seule, ce qui permet aux applications de récupérer des configurations dynamiques sans nécessiter une reconstruction de l'image Docker.

Docker Secrets : Docker secrets est un mécanisme similaire à Docker configs, mais il est spécifiquement conçu pour gérer des données sensibles telles que des clés d'API ou plus concrètement dans notre cas les certificats SSL, des mots de passe, etc. Les Docker secrets sont également stockés de manière sécurisée sur le nœud manager de Docker Swarm et sont distribués de manière sécurisée aux nœuds worker lors du déploiement d'un service. Contrairement aux Docker configs, les Docker secrets sont automatiquement supprimés de la mémoire vive du nœud worker après que le conteneur a été arrêté, ce qui renforce la sécurité des données sensibles.

Ce sont donc deux mechanismes indispensable pour la mise en place de notre infrastructure existante "woodytoys" sur notre swarm ; Nous avons rencontrer de nombreux problème pour réaliser cela et n'avons pas réussit pour le moment à mettre en place notre infrastructure existante woodytoys sur notre swarm.

***

# CONCLUSION FINALE

Le TP8 sur Docker Swarm & la haute disponibilité nous a donné un aperçu détaillé de la gestion des conteneurs dans un environnement docker qui est complet et propose de nombreuse options. Nous avons appris à publier des images sur DockerHub, à mettre en place un cluster Docker Swarm et à gérer des services de manière efficace. En explorant des concepts comme la redondance des nœuds, la résilience des services et la sécurisation des échanges, Bien que Docker Swarm soit une solution robuste et que de nombreux mechanisme pour la sécurité et l hautes disponibilités soit proposer dans l'environnent docker, d'autres alternatives comme Kubernetes existent pour repondre à des cas parfois plus complexe. En résumé, ce TP nous a montrer comment déployer et gérer des scénarios simplifier avec pour but Savoir initialiser un Docker Swarm , Exécuter et mettre à jour un service sur notre cluster  pour appliquer cela dans des cas concret telle que déployer woodytoy sur docker swarm.