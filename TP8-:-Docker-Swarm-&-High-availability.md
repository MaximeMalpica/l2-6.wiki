# INTRODUCTION 
Cette page est consacré au TP8 : Docker Swarm & High availability; Nous reprenons ici les observations , analyses et conclusions relative a ce TP .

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

Il nous est demander de 

### analyses
etccc

### conclusions
etcc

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