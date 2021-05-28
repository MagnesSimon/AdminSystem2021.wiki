## Etape de configurations
* Au même endroit que le Dockerfile, nous allons créer deux dossier, un dossier postfix et un dovecot.
* Ce trouvera dans le dossier postfix, main.cf qui est le fichier de configuration principal du service.
* Nous retrouverons dans le dossier dovecot, plusieurs des fichiers qui important pour la configuration de ce service:
  * /etc/dovecot/dovecot.conf
* * /etc/dovecot/10-mail.conf
* * /etc/dovecot/10-auth.conf
* * /etc/dovecot/dovecot-sql.conf.ext