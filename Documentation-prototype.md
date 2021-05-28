## Maintenance 

### Installation docker 

Mettre à jour votre système:
sudo apt-get update
sudo apt-get upgrade

Installer les paquets pré-requis:
sudo apt-get install  curl apt-transport-https ca-certificates software-properties-common

Ajouter les dépôts Docker:
* ajouter la clé GPG: `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

* Ajouter le dépôt: `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`

Mettre à jour les informations du dépôt: `sudo apt update`

Installer Docker:
`sudo apt install docker-ce`

### Mise à jours package

pour obtenir des informations sur les dernières versions des packages et leurs dépendances:
`sudo apt-get update`

Pour voir les paquets pouvent être mis à jours:
`sudo apt list --upgradable`

Mettre à jour les packages pouvant l'être:
`sudo apt-get upgrade`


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


