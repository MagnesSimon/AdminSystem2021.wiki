## Besoins Techniques
Pour les services internes, nous devons mettre en place:
* Un serveur DNS pour un SOA interne et un résolveur
* Un serveur web pour un site intranet
* Un serveur de base de données qui sera lié à la page php b2b.
* Des postes utilisateurs

## Identification et comparaison des solution possible.
* Pour le dns, les choix et la solution choisie sont disponible [ici ](https://github.com/MagnesSimon/AdminSystem2021/wiki/Analyse-service-DNS)
* Pour le serveur web, les choix et la solution choisie sont disponible [ici ](https://github.com/MagnesSimon/AdminSystem2021/wiki/Analyse-service-Web)

### Base de données
* Mysql: MySQL est un serveur de bases de données relationnelles SQL développé dans un souci de performances élevées en lecture, ce qui signifie qu'il est davantage orienté vers le service de données déjà en place que vers celui de mises à jour fréquentes et fortement sécurisées. Il est multi-thread et multi-utilisateur.<br>
C'est un logiciel libre7, open source8, développé sous double licence selon qu'il est distribué avec un produit libre ou avec un produit propriétaire. Dans ce dernier cas, la licence est payante, sinon c'est la licence publique générale GNU (GPL) qui s'applique. Un logiciel qui intègre du code MySQL ou intègre MySQL lors de son installation devra donc être libre ou acquérir une licence payante. Cependant, si la base de données est séparée du logiciel propriétaire qui ne fait qu'utiliser des API tierces (par exemple en C# ou php), alors il n'y a pas besoin d'acquérir une licence payante MySQL. Ce type de licence double est utilisé par d'autres produits comme le framework de développement de logiciels Qt (pour les versions antérieures à la 4.5).

* MariaDB est un système de gestion de base de données édité sous licence GPL. Il s'agit d'un fork communautaire de MySQL : la gouvernance du projet est assurée par la fondation MariaDB4, et sa maintenance par la société Monty Program AB, créateur du projet5. Cette gouvernance confère au logiciel l’assurance de rester libre.

* SQLite est une bibliothèque en langage C qui implémente un petit , rapide , autonome , haute fiabilité , complet , moteur de base de données SQL. SQLite est le moteur de base de données le plus utilisé au monde. SQLite est intégré à tous les téléphones mobiles et à la plupart des ordinateurs et est intégré à d'innombrables autres applications que les gens utilisent chaque jour. Plus d'information.<br> 

| Solution | Utilisation | Sécurité | Prix |
| --- | --- | --- | --- |
| Mysql | 37% | Mot de passe | License gratuite limitée |
| MariaDB | 1.37% |  sécurisation à chaque niveau | Gratuit |
| Sqlite | +- 1% | pas de gestion d'utilisateur | Gratuit |

## Solution utilisée
* **DNS:** La solution utilisée est la même que pour le [SOA externe](https://github.com/MagnesSimon/AdminSystem2021/wiki/Analyse-service-DNS)
* **Intranet:** La solution utilisée est la même que pour le [site web ](https://github.com/MagnesSimon/AdminSystem2021/wiki/Analyse-service-Web)
* **Base de données:** Pour la base de données, nous travaillons avec Mysql, c'est un SGDBR avec lequels nous sommes habitué de travailler, ce qui nous permet de mettre en place sans trop de problème la base de données. Sqlite ne serait pas adapter car ce système ne propose pas de gestion utilisateurs. 

## Etape de configuration
### SOA interne 
* [x] Créer le Dockerfile
* [x] Installer les différents services nécessaire dans le Dockerfile (Bind9, dnsutils, bind9utils, bind9-doc)
* [x] Activation de l'ipv4 grâce à la commande 'sed'
* [x] Création d'un répertoire contenant les fichiers de configurations, éditing de ces fichiers pour que la configuration corresponde aux besoins.
* [x] Création d'un fichier de zone pour le domaine "woodytoys.local"
* [x] Ajout des ressources record pour le ns, web (intranet)
* [x] Rendre le NS joignable sur le port 53 TCP et UDP.
* [x] Faire répondre le NS aux requêtes DNS interne du réseau.
* [x] Ne pas répondre aux requêtes venant de l'extérieur du réseau
* [x] Pas de délégation pour le SOA interne
* [x] Copier les fichier de configuration dans le container docker.
* [x] Lancer le container docker.

### Intranet
* [x] Créer un Dockerfile dans le répertoire web
* [x] Installer les différents service avec le Dockerfile (apache2, php, php-mysql)
* [x] Créer les fichers de configurations, les éditer pour que la configuration convienne aux besoins
* [x] Créer une page HTML pour intranet.
* [x] Configurer le "virtualhost" sur le port 80 avec le serveur name et le "documentRoot" de la page HTML.
* [x] Ajouter ces fichier de configuration dans le répertoire "site-available"
* [x] faire le lien entre "site-available" et "site enable"
* [x] Lancer le container docker

### Base de données
* [x] Installation de mysql
* [x] Création de la base de données
* [x] Ajout de User 
* [x] ajout de table et de données dans la db
* [x] Connecter la DB à la page php du site b2b
