Groupe l2-6

# INTRODUCTION 
Cette page est consacré au TP8 : Docker Swarm & High availability; Nous reprenons ici les observations , analyses et conclusions relative a ce TP avec les objectifs afficher :
    -Pouvoir déployer une image Docker sur dockerHub
    -Savoir initialiser un Docker Swarm
    -Exécuter et mettre à jour un service (ex : votre serveur web) sur votre cluster


***

## 1. Publier une image Docker sur dockerHub
### observations

DockerHub est un dépôt distant pour les images Docker. Dans ce TP nous utilisons ce dépôt pour héberger une image docker que nous devons d'abord construire localement et une fois notre image construite, nous l'envoyons simplement vers dockerhub en utilisant la commande `docker push`; Cette étape rend notre image accessible à tout moment et depuis n'importe où, tant que les serveurs DockerHub sont accessibles.  

### analyses

Pour réaliser cette tache simple de rendre notre image docker accessible sur dockerhub nous pouvons effectuer les commande suivantes ; 
![adminnnn](https://github.com/MaximeMalpica/l2-6/assets/127987331/ccf24b66-b76c-409b-8437-6789e2b362d2)

1. Création d'un fichier Dockerfile spécifiant les instructions pour construire notre image.
2. Construction de l'image en utilisant la commande `docker build`.
3. Taggage de l'image avec notre nom d'utilisateur DockerHub et la version.
4. Connexion à DockerHub en utilisant la commande `docker login`.
5. Publication de l'image sur DockerHub en utilisant la commande `docker push`

Cette série d'étape simple n'est que un moyens proposé pour parvenir à publier une image docker sur docker hub . 

### conclusions

Cette première partie de TP propose une solution facile pour Déployer une image Docker sur dockerHub rendant donc cette image accessible pour les autres membre de notre groupe dans notre cas ,cela nous permet de nous familiariser à l'utilisation de dockerhub. 
En plus de rendre les images accessibles à notre équipe , DockerHub offre également des fonctionnalités telles que la gestion des versions et des tags, facilitant ainsi le suivi des modifications et des déploiements.

Concernant l'aspect sécurité , La commande docker login utilise un processus sécurisé basé sur le protocole TLS pour établir une connexion sécurisée entre notre machine locale et les serveurs DockerHub, il nous importe cependant de faire attention et de suivre les bonne pratiques pour notamment la création d'images et la gestion de notre mots de passe , ect .

## 2. Mise en place de votre Swarm 
### observations

Il nous est demander d'initialiser un Swarm sur un de nos vps pour finalement joindre les autre vps dans ce swarm docker , La gestion des nœuds dans un Swarm est divisée entre les nœuds "manager" et "worker", chaque vps dans notre cas sera un nœud manager. Seuls les nœuds "manager" ont le privilège de configurer des paramètres liés au Swarm, dans environnement docker de fait dans un cluster Swarm, il est possible d'avoir plusieurs managers pour des raisons de tolérance aux pannes et de haute disponibilité. Les autres nœuds manager agissent comme des redondances pour assurer la continuité du service en cas de défaillance du nœud manager principal, nous assureront donc que nos 3 vps soit managers pour concretement avoir un quorum de deux nœuds. Cela signifie qu'au moins deux nœuds managers doivent être disponibles et actifs pour maintenir le quorum et prendre des décisions. Dans un cluster de trois nœuds, même si un nœud manager échoue, le quorum est toujours maintenu, permettant au cluster de continuer à fonctionner normalement; le cluster est dans notre cas les 3 noeuds que sont no vps; pour résumer notre manager principal (concretement le vps qui a fait la commande 'docker init') va former un quorum fiable en effectuant une promotion de worker vers manager des deux autre vps qui on join swarm .

Les services Docker Swarm permettent de regrouper un ou plusieurs conteneurs identiques, appelés tâches, et de les répartir sur les différents nœuds du cluster, il nous est demander de lancer un service de test dans notre swarm et d'observer ces différentes caractéristiques. 


### analyses

1. Nous démarrons donc notre swarm sur un de nos 3 vps avec la commande `docker swarm init`, ce vps sera manager principal par default, ce vps auras donc la responsabilité dans un premier temps de constituer le quorum car dans notre cas la commande `docker swarm join --token xxx ` fournit un token qui nous feras joindre le swarm du manager principale en temp que worker .

2. Nous copions la commande fournit `docker swarm join --token xxx` sur les 2 autres vps qui rejoindrons comme worker.

3. Le manager principal vérifie avec la commande `docker node ls` la precense de des autre noeuds du cluster , afin de les promouvoirs pour former notre quorum avec la commande `docker promote HOSTNAME`.

![adminnnnnnnnnnnnnnnnnnnnnnnnnnn](https://github.com/MaximeMalpica/l2-6/assets/127987331/a1978d80-b4c8-466f-b739-ff0d171e8cdd)

En réalisant c'est étapes nous aurons mise en place un environnement de clustering pour nos applications Docker, effectuer la gestion des noeuds en creant un quorum constituer de 3 manager pour assurer la haute disponibilité des services du cluster.

### conclusions

La mise en place d'un Swarm avec Docker offre une solution robuste pour la gestion des applications distribuées, en permettant la répartition efficace des charges de travail sur plusieurs nœuds.
La gestion fine des nœuds et des services permet une adaptation flexible aux besoins spécifiques de l'infrastructure et des applications déployées.
En apprenant à utiliser les commandes docker swarm, docker node, et docker service, nous acquérons une compréhension approfondie de la configuration et de la gestion d'un environnement Docker Swarm.

## 3. DNS Round robin 
### observations
etcc

### analyses
etcc

## 4. Pour aller plus loin:
 
## Conclusions finale
etccc

***

# CONCLUSION
Conclusion etc...