# INTRODUCTION
Voici la page consacré au TP9 : High Throughput on Woodytoys. Elle contient les différentes observations et réflexions sur ce que nous avons mis en place afin de réaliser ce TP09 au mieux. L'objectif de ce TP09 est dans un premier temps de configurer un docker stack. Ensuite de mettre en place une cache. Par la suite de configurer un CDN. Et pour finir d'expliquer une solutions possible de database.

***

## Docker stack
### Observations
Cette partie consiste à mettre en commun les ressources (containers) via un docker compose, docker stack nous permet donc de faire cela.
![image](https://github.com/MaximeMalpica/l2-6/assets/147186523/a38bc20d-a237-44e7-8956-ddc92903988e)
Concernant l'objectif du docker stack de ce TP09, il est demandé de deployer woodytoys sur Swarm, les services woodytoys demandé sont disponible [ici](https://github.com/xavier-dubruille/woodytoys).

Une modification de certains fichier comme le `docker-compose.yml` pour le bon lancement des servcies mais aussi de `build_push.sh` pour publier les images sur un docker hub
Cette étape est donc nécessaire pour déployé correctement les ressources fournis sur notre swarm.

Après la modification de ces fichiers, le lancement des services via notre docker swarm ce fait en ligne commande.

Concernant les performances de notre infrastructure, nous pourrions utiliser la commande time wget -r <votre_url> pour mesurer le temps nécessaire pour récupérer les ressources de l'URL demandée. Cela nous permettrait d'avoir une idée de la réactivité de notre système. En combinant cette commande de mesure de temps avec des outils ou des techniques qui simulent un trafic important, nous pourrions observer la réaction de notre infrastructure.

Nous pourrions également envisager d'augmenter le nombre de réplicas ou de changer/modifier l'image pour un service à l'aide des commandes vues dans le TP08, notamment docker service update et docker service scale. Toutefois, il est important de noter qu'ajouter trop de réplicas pourrait certainement alourdir la charge du cluster sans nécessairement résoudre les problèmes de performance.

Une approche pour tester artificiellement les performances consisterait à inclure des ralentissements artificiels dans l'application afin de simuler une surcharge. Cependant, cette approche ne fournirait pas une représentation exhaustive de l'ensemble des problèmes possibles et de leurs caractéristiques réelles.

Une approche plus réaliste consisterait à ajouter des healthchecks, un mécanisme directement intégré à Docker Swarm, qui permettent de surveiller la réactivité et la santé des conteneurs. Les healthchecks peuvent être configurés pour être exécutés régulièrement, ce qui permet à Docker Swarm de réagir en cas de détection de problèmes sur l'un des conteneurs.

En combinaison avec des logs qui vérifient ce qui se passe à l'intérieur des conteneurs, nous pourrions mettre en place des stratégies complètes et performantes. Les stratégies de cache utilisées et l'emplacement de nos conteneurs dans le cluster joueront également un rôle important. En effet, si l'infrastructure est mal configurée, tous les plans de redémarrage de conteneurs ou autres mesures correctives pourraient ne pas être efficaces, voire inutiles. 


 
### Analyses

![ac](https://github.com/MaximeMalpica/l2-6/assets/147056896/b2cda36d-5bca-4307-96c1-3a96b7635a46)

Les services qui gèrent le site woodytoys peuvent effectivement être répliqués. Cependant pour assurer les performance de notre infrastructure "Woodytoys" il est nécessaire d'utilisés des mechanismes de surveillances automatique des container 'healthcare' en combinaison avec des logs sur nos container et  des contraintes de placements optimale de nos containers dans le cluster , sans oublier bien sure un suivit humains.

### Conclusions

Répartir le stack sur plusieurs VPS avec un docker swarm à deux grands avantages :

* Le site peut gérer une charge plus importante car la charge est répartie sur plusieurs machines.

* Le site est plus robuste car il y a plus de redondance et il peut continuer à tourner si une des machines rencontre un problème ; les autres prendront le relais.

## Mise en place d’une cache
### Observations
Le but de cette étape est d'accélérer le site woodytoys avec la mise en place d'un cache pour les réponses de la base de données. Si une donnée avait été renvoyée récemment par la base de donnée et qu'on la demande à nouveau, le cache l'aura stockée et pourra l'envoyer à la place de la base de donnée.

### Analyses
On utilise Redis car c'est une base de données rapide adapter pour de la cache.

Dans le fichier main.py on crée une fonction pour se connecter à la base de donnée

![egezrgezrgezrgzer](https://github.com/MaximeMalpica/l2-6/assets/127987331/564312a1-57f1-4a77-8416-8318079185fe)

Et on adapte les fonctions get_heavy() et get_last_product() pour qu'elles utilisent le cache avec une stratégie dite de cache aside qui permet a l'application de demander a la cache directement si elle a l'information que l'ont cherche sinon l'application a nouveaux va aller chercher cela dans la base de données et par la suite mettre cette information dans la cache qui a l'avantage d’être bien plus rapide qu'une base de données (des algorithme approprier vont choisir comment gérer l'espace memoir limiter de notre cache (ex FIFO , LRU, ...) ) ;

![fezfzefzefze](https://github.com/MaximeMalpica/l2-6/assets/127987331/758a25df-bec7-4cd6-8445-2d4899820d1f)

![c](https://github.com/MaximeMalpica/l2-6/assets/147056896/72d7abbc-554a-4d0f-8d08-98bd27428f20)
![d](https://github.com/MaximeMalpica/l2-6/assets/147056896/7713bb1e-bc34-4131-9b0f-cf917abb380a)

Si la donnée n'est pas dans le cache on utilise la base de donnée et on ajoute le résultat dans le cache.

Ensuite on ajoute un servis Redis au docker-compose.yml, et on le relance.

![yeryereryery](https://github.com/MaximeMalpica/l2-6/assets/127987331/afce6d0f-afae-4f51-b149-dc61ac4fc019)

On vois ici que la première requête nous prends 15 secondes environ puis l'information est mises en cache par l'application , les réponse un fois l'information mise en cache dures au alentour des 70 ms se qui est bien plus rapide.

![e](https://github.com/MaximeMalpica/l2-6/assets/147056896/d47a540f-0772-4749-8db6-e24af06ed316)


### Conclusions

Le cache ajoute de la complexité à l'infrastructure, mais peut accélérer beaucoup la récupération de données pour le site.

## CDN
### Observations
Le CDN (Content Delivery Network) est un réseau de serveurs distribués géographiquement. Il met en cache les différente ressources de notre serveur comme les pages HTML, les fichiers JavaScript, les feuilles de style, les images et les vidéos.

Avantages : 
* Le contenu est livré plus rapidement, réduisant ainsi la latence
* Améliore l'expérience de l'utilisateur
* Accélere la diffusion de contenu sur Internet

La mise en place d'un CDN via la solution gratuite 'gcore' permet donc d'optimiser la diffusion de notre contenu sans avoir besoin de gérer la zone DNS, ce qui simplifie le processus.

### Analyses
La configuration du CDN via 'gcore' s'effectue une seule fois par groupe et nécessite la création d'un compte et le suivi d'une procédure spécifique. 

Cette configuration implique la modification de deux fichiers : le fichier de zone personnel `l2-6.zone` et le fichier `index.html`.

![f](https://github.com/MaximeMalpica/l2-6/assets/147056896/552e0214-2fc5-4014-92b5-f62e15f6a5f3)
![g](https://github.com/MaximeMalpica/l2-6/assets/147056896/0cd472e4-696b-4585-b649-97b5fe143bec)


Une fois la configuration terminée, il est important de vérifier que les fichiers ont été correctement modifiés et que le CDN fonctionne comme prévu. 

Des outils de mesure peuvent être utilisés pour évaluer l'impact de l'utilisation du CDN sur les performances du site web.

Nous pouvons vérifier cela via les outils proposé de gcore, il permet de vérifier si le CDN est bien configurer.
![image](https://github.com/MaximeMalpica/l2-6/assets/147186523/d5b97e6b-8a3a-4b6e-b421-75c4bb2465c8)
![image](https://github.com/MaximeMalpica/l2-6/assets/147186523/4e98114b-ec49-4781-9f55-e07c6df41195)


### Conclusions
La mise en place d'un CDN via 'gcore' améliore la vitesse de diffusion du contenu de notre site web en le distribuant via un réseau de serveurs. 

En utilisant cette solution, on évite la gestion complexe de la zone DNS et on peut. On remarque qu'il est essentiel de suivre attentivement les étapes de configuration notamment au niveau de "gcore".

## Database
### Observations
La mise en place d'une solution de réplication de bases de données peut considérablement réduire la charge sur le serveur principal, cela permet d'améliorer les performances globales de l'application.

### Analyses
On peut utiliser des systèmes de réplication de bases de données tels que la réplication maître-esclave. 

![image](https://github.com/MaximeMalpica/l2-6/assets/147186523/eea5eb6d-3489-4cdc-81f1-112d6e16ca90)

Les requêtes de lecture peuvent être dirigées vers des serveurs esclaves, allégeant ainsi la charge sur le serveur maître principal. Cela permet de répondre aux requêtes de lecture ultérieures plus rapidement sans surcharger le serveur principal. De plus, les requêtes d'écriture peuvent être dirigées vers le serveur maître principal, garantissant la cohérence des données tout en répartissant efficacement la charge entre les différents serveurs.
![image](https://github.com/MaximeMalpica/l2-6/assets/147186523/b483818d-3f43-487f-851a-8a2729fcb449)

### Conclusions
En conclusion, l'utilisation de la réplication de bases de données peut améliorer les performances de l'application en réduisant la charge sur le serveur principal et en accélérant les temps de réponse pour les requêtes de lecture. De plus, en dirigeant les requêtes d'écriture vers le serveur maître principal, la cohérence des données est préservée tout en répartissant efficacement la charge sur les serveurs esclaves. 

les avantages principaux sont :
* Amélioration des performances
* Réduction de la latence
* Moins de ressources nécessaires

les inconvéniants principaux sont :
* Problèmes de cohérence
* Gestion de la taille de la cache
* Expiration des données

Un point important a souligné est qu'il est donc nécessaire d'avoir une bonne compréhension du comportement de la base de données.

***

# CONCLUSION FINALE
 
Le TP09 sur High Throughput on Woodytoys nous a permis de tester et constater comment améliorer les performances de notre infrastructure Docker Swarm.
En déployant les services Woodytoys sur notre Swarm via docker stack, nous avons réparti la charge sur plusieurs machines, assurant ainsi une redondance en cas de panne.
L'intégration d'une cache a accéléré le site en stockant les réponses de la base de données pour les requêtes récurrentes, cela améliore les performance de woodytoys .
L'utilisation d'un CDN via gcore a optimisé la diffusion du contenu du site et réduit la charge sur notre infrastructure principale.
Enfin, nous avons comprit que la mise en place d'une réplication de bases de données sert à amélioré les performances en réduisant la charge sur le serveur principal.

Ces étapes nous ont permis d'optimiser notre infrastructure pour gérer un trafic important avec des performances correcte . Une surveillance régulière de notre infrastructure est cependant essentielles pour maintenir les performances sur le long terme.
