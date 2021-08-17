## Arborescence
![tree-web](https://github.com/MagnesSimon/AdminSystem2021/blob/main/image/tree-web.PNG)

## Organisation des configurations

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

### Procédure pour ajouter, supprimer ou modifier les configurations WEB
1. Ajouter, supprimer ou modifier une page HTML ou PHP dans le dossier /config/www
2. Ajouter, supprimer ou modifier un fichier de configuration de type: `b2c.l1-5.ephec-ti.be.conf`. <br>
Dans ce fichier, on précise le `serverAdmin`, `serverName` et `documentRoot` qui indique le chemin vers la page HTML ou PHP.
3. Dans Docker, copier ces fichiers de configuration aux endroits approprié, site-available pour les fichier.conf et /www pour les pages web.

## Mise à jour des services
* service apache2 stop
* apt update
* apt-get upgrade apache2
* service apache2 start

## Troubleshooting
* La commande `sudo docker logs nomContainer` permet d'afficher les logs au lancement du container.
* le fichier `/var/log/apache2/access.log` contient les logs d'apache2

## Erreur Fréquentes
* Fautes de frappes ou d'inattention.
* Mauvais chemin vers la page HTML ou PHP (documentRoot dans le fichier.conf)
* oubli de la commande `RUN ln -s /etc/apache2/sites-available/l1-5.ephec-ti.be.conf /etc/apache2/sites-enabled`
* Erreur dans la connexion avec la base de données. (mauvais user ou password ou nom de db/ tables)
* Le ports 80 est déjà utiliser par un autres services (serveur web interne par exemple)
* Mauvaise configuration d'un firewall qui peut bloquer le port 80.


