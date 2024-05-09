# INTRODUCTION
Voici la page consacré au TP9 : High Throughput on Woodytoys. Elle contient les différentes observations et réflexions sur ce que nous avons mis en place afin de réaliser ce tp au mieux.

***

## Docker stack
### Observations
Cette partie consiste à mettre en commun les ressources (containers) via un docker stack. L'utilisation d'un docker stack nécessite un swarm que nous avons réalisés lors du TP08. 
![image](https://github.com/MaximeMalpica/l2-6/assets/147186523/a38bc20d-a237-44e7-8956-ddc92903988e)
Concernant l'objectif du docker stack de ce TP09, il est demandé de deployer woodytoys sur Swarm, les services woodytoys demandé sont disponible [ici](https://github.com/xavier-dubruille/woodytoys).

Une modification de certains fichier comme le `docker-compose.yml` pour le bon lancement des servcies mais aussi de `build_push.sh` pour publier les images sur un docker hub
Cette étape est donc nécessaire pour déployé correctement les ressources fournis sur notre swarm.

Après la modification de ces fichiers, le lancement des services via notre docker swarm ce fait en ligne commande.

### Analyses
etc...

### Conclusions
etcccc

## Mise en place d’une cache
### Observations
etccc

### Analyses
etccc

### Conclusions
etcc

## CDN
### Observations
Le CDN s'effectue via la solution gratuit 'gcore', cela va nous permettre d'avoir une meilleur diffusion de notre contenu sur Internet via un réseau de servers.
La configuration d'un CDN via 'gcore' ce fait qu’une fois par groupe voici, voici les étapes de cell-ci :
screen1
screen2
screen3

Il faut aussi modifier 2 fichier, le fichier de zone `l2-6.zone`, c'est notre fichier de zone personnel. Ainsi que le fichier `index.html`

### Analyses
Une fois la création du CDN et la modification des fichiers `l2-6.zone` et `index.html`, nous pouvons vérifier la bonne configuration de ceux-ci via etc...

### Conclusions
etccc

## Database
### Observations
La mise en place d'une solution de réplication de bases de données peut considérablement réduire la charge sur le serveur principal, cela permet d'améliorer les performances globales de l'application.

### Analyses
On peut utiliser des systèmes de réplication de bases de données tels que la réplication maître-esclave. Les requêtes de lecture peuvent être dirigées vers des serveurs esclaves, allégeant ainsi la charge sur le serveur maître principal. Cela permet de répondre aux requêtes de lecture ultérieures plus rapidement sans surcharger le serveur principal. De plus, les requêtes d'écriture peuvent être dirigées vers le serveur maître principal, garantissant la cohérence des données tout en répartissant efficacement la charge entre les différents serveurs.
![image](https://github.com/MaximeMalpica/l2-6/assets/147186523/b483818d-3f43-487f-851a-8a2729fcb449)

### Conclusions
En conclusion, l'utilisation de la réplication de bases de données peut améliorer les performances de l'application en réduisant la charge sur le serveur principal et en accélérant les temps de réponse pour les requêtes de lecture. De plus, en dirigeant les requêtes d'écriture vers le serveur maître principal, la cohérence des données est préservée tout en répartissant efficacement la charge sur les serveurs esclaves. 

***

# CONCLUSION
Conclusion etc...