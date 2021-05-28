## Déploiement de service.
* Il faut d'abord construire l'image grâce au Dockerfile
  * `docker build -t nomImage:latest ./chemin/vers/dockerfile`
* Ensuite il faut lancer un container grâce à l'image préalablement construite
  * `docker run -idt --name nomContainer -p n°port:n°port nomImage:latest`

* Commande pour voir les images existantes: `docker images`
* Commande pour voir les container: `docker ps -a`
* Commande pour arrêter un container: `docker stop nomContainer`
* Commande pour supprimer un container: `docker rm nomContainer`
* Commande pour supprimer un image: `docker rmi nomImage`
* Commande pour supprimer toutes les images inutilisée: `docker system prune`


