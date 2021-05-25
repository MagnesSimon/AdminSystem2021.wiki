## Intranet:
La configuration du site web intranet est similaire à la configuration du site www.

## SOA interne:
La configuration du SOA interne est similaire à la configuration du SOA externe à la différence qu'il faut définir une access-list "ip_interne" reprenant les utilisateurs autorisé à faire des requêtes sur le SOA interne. Grâce à l'option `allow-query {ip_interne}`, on peut autoriser les requêtes venant uniquement de l'access-list.

## Base de données:
Pour la configuration de la base de données, on créer une base de données avec un mot de passe, on ajoute des utilisateurs avec mots de passe.<br>
grâce au code suivant, on peux injecter une tables et des données dans ces tables.

![sql](https://github.com/MagnesSimon/AdminSystem2021/blob/main/image/sql.png)

