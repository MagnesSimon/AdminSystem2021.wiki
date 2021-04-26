
***
# Organisation des configurations

* Composé d'un dossier "www" comportant trois sous-dossiers, b2b, intranet et public qui sont eux composés des fichiers de configuration _index.html_ pour l'affichage de page dans un navigateur web.

* Le fichier b2b.l1-5.ephec-ti.be.conf contient la configuration pour le site web _"b2b"_.

* Le fichier default.conf contient la configuration principale de notre serveur web.

* Le fichier intranet.l1-5.ephec-ti.be.conf contient la configuration pour le site web _"intranet"_.

* Le fichier www.l1-5.ephec-ti.be.conf contient la configuration pour le site web vitrine.

* Ces quatre fichiers de configurations contiennent :
> * **ServerName** indiquant l'hôte utilisé pour la configuration 
> * **ServerAdmin** qui est une adresse mail utilisé pour pouvoir être affiché sur certains messages d'erreur 
> * **DocumentRoot** qui indique la racine du site web, l'emplacement se trouvent nos fichiers.

***

# Maintenance

### Procédure pour lancer le serveur

Il faut d'abord définir le Dockerfile dans le quel on va installer un serveur WEB sous Apache, on y ajoutera nos fichiers de configuration par la suite.

Pour construire le container:<br>
`docker build -t nomImage:latest ./Chemin/Dockerfile/` 

Pour lancer le container: <br>
`docker run -t -d --name nomContainer --net=host nomImage:latest`

Pour arrêter le container:<br>
`docker stop nomContainer`

Pour supprimer le container: <br>
`docker container rm nomContainer`

### Procédure pour modifier les configurations WEB

Il faut d'abord arrêter le container Docker et le supprimer. <br>
`docker stop nomContainer` <br>
`docker container rm nomContainer`

On modifie ensuite les configurations voulues dans les fichiers de configuration. <br>
Il faut reconstruire l'image. <br>
`docker build -t nomImage:latest ./Chemin/Dockerfile/`

Et ensuite lancer un container.
`docker run -t -d --name nomContainer --net=host nomImage:latest`
*[ ]
