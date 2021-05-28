## Maintenance 

### Installation docker 

Mettre à jour votre système:<br>
`sudo apt-get update`<br>
`sudo apt-get upgrade`<br>

Installer les paquets pré-requis:<br>
`sudo apt-get install  curl apt-transport-https ca-certificates software-properties-common`<br>

Ajouter les dépôts Docker:<br>
* ajouter la clé GPG: `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`<br>

* Ajouter le dépôt: `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`<br>

Mettre à jour les informations du dépôt: <br>
`sudo apt update`<br>

Installer Docker:<br>
`sudo apt install docker-ce`<br>

### Mise à jours package

pour obtenir des informations sur les dernières versions des packages et leurs dépendances:<br>
`sudo apt-get update`<br>

Pour voir les paquets pouvent être mis à jours:<br>
`sudo apt list --upgradable`<br>

Mettre à jour les packages pouvant l'être:<br>
`sudo apt-get upgrade`<br>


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


