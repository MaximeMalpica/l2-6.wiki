# INTRODUCTION
Ce TP10 est axé sur la scalabilité, nous allons changer dans un premier temps les services via des micro-services. Ensuite nous allons mettre en place une communication asynchrone. Et pour finir nous allons configurer une API Gateway.
![image2134543536](https://github.com/MaximeMalpica/l2-6/assets/147056896/0b7cc4aa-ca09-4ccd-b708-f353a4a96d41)

***

## Microservices
### observations


### analyses
Nous avons séparer le service woody_api en trois micros-services : misc, order et products.
![af](https://github.com/MaximeMalpica/l2-6/assets/147056896/f7dc72ff-3fab-4356-a967-0b44db6598b9)

Voici notre fichier nginx

![ar](https://github.com/MaximeMalpica/l2-6/assets/147056896/08a1cabf-c7a5-4a2a-857b-dae66996fba9)


### conclusions
Grâce aux microservices peut gérer plus finement la scalabilité, en répliquant seulement les microservices qui en ont besoin.

## Communication asynchrone
### observations
etccc

### analyses
etccc

### conclusions
L'architecture avec communication asynchrone permet d'améliorer les performances du site web, car une services n'a plus besoin d'attendre la réponse d'un autre avant de passer à une autre tâche, et donc on ne perd pas de temps "à ne rien faire". Une surcharge sur un service ne bloque plus non plus totalement les autres services.

## API
### observations
etcc

### analyses
![aaa](https://github.com/MaximeMalpica/l2-6/assets/147056896/230d5b2c-41e8-44fa-bf1a-987dab7265e2)
![aab](https://github.com/MaximeMalpica/l2-6/assets/147056896/7eca342c-bed7-4927-8dfb-9fa06f8c650c)


### conclusions
L'API nous protèges des flux trop importants de requête générés en masse en limitant le nombre de requêtes depuis une machine dans un temps donné.

***

# CONCLUSION
Conclusion etc...