L'analyse de sécurité du serveur intranet est similaire à [la sécurité du serveur web](https://github.com/MagnesSimon/AdminSystem2021/wiki/S%C3%A9curit%C3%A9-Web)<br>
L'analyse de sécurité su SOA interne est similaire à [la sécurité su SOA externe](https://github.com/MagnesSimon/AdminSystem2021/wiki/S%C3%A9curit%C3%A9-DNS)

## Risques et contre mesure sur la base de données
### Abus de privilèges:
* Un utilisateur ayant des droits sur la base de données peut abuser de ses privilèges à des fins malveillantes. 
* **Solution:** Mettre en place une gestion des droits stricte, n'octroyer que des droits absolument nécessaire à un utilisateur en fonction de son rôle dans la société et de ses besoin quant à l'utilisation de la base de données.

### Injection SQL:
* L’injection SQL est un type d’attaque sur une application web qui permet à un attaquant d’insérer des instructions SQL malveillantes dans l’application web, pouvant potentiellement accéder à des données sensibles dans la base de données ou détruire ces données.
* **Solution:** 
  * superviser la saisie automatique des applications
  * s’assurer de la protection complète du serveur
  * renforcer les bases de données et utiliser des codes sûrs
 