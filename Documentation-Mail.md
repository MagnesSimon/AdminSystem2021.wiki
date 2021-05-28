## Arborescence
![tree-mail](https://github.com/MagnesSimon/AdminSystem2021/blob/main/image/tree-mail.PNG)

## Organisation des configurations
Les fichiers de configurations pour postfix se trouve dans le répertoire /etc/postfix
* /etc/postfix/main.cf est le fichier important pour la configuration smtp de notre service mail. Toutes modifications et ajout de paramètre se feront dedans.

Les fichiers de configurations pour dovecot se trouve dans le répertoire /etc/dovecot
* /etc/dovecot/dovecot.conf contient les éléments de configurations de base du service.
* /etc/dovecot/10-mail.conf contient la configurations pour la réception des mails.
* /etc/dovecot/10-auth.conf contient les configurations d'authentifaction au service.
* /etc/dovecot/dovecot-sql.conf.ext contient la configurations permettant la connexion à une base de données.


## Maintenance 

## TroubleShooting

Que ce soit pour postfix ou dovecot, un fichier reprenant la totalité des logs existe pour chacun des deux services.
Pour lire le fichier nous allons souvent utiliser "tail /var/log/mail.info" afin de seulement les 10 dernières entrées du fichier de logs. Question de lisibilité.

### Postfix
Fichier logs = /var/log/mail.info

### Dovecot
Fichier logs = /var/log/dovecot.log



## Erreur fréquente