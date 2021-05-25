Pour la configuration de notre service DNS, il faut créer et éditer les fichiers suivants:

### Pour le SOA externe, dans le dossier /dns/externe
* Dockerfile va contenir toutes les instructions à suivre pour installer le container.

* Le fichier named.conf est le fichier de configuration principal du serveur DNS. Il nous permet d'ajouter les autres fichier de configuration ci-dessous à la configuration principale.

* Le fichier named.conf.local contient la configuration locale du serveur DNS. Ici, cela nous permettent de définir d'une part, une access-list et d'autre part de l'accessibilité aux réseaux interne et externe ainsi que les zones associée au domaine.

* Le fichier named.conf.option contient l'ensemble des options de configuration du serveur DNS. Il nous permet ici de définir des Forwarders à qui le serveur DNS va transmettre les requêtes qu'il ne sait pas résoudre.

* Le fichier db.l1-5.ephec-ti.be est un enregistrement ou Ressource Record consacré à la résolution de noms pour les services publiques.

### Pour le SOA interne, dans le dossier /dns/interne
* Dockerfile va contenir toutes les instructions à suivre pour installer le container.

* Le fichier named.conf est le fichier de configuration principal du serveur DNS. Il nous permet d'ajouter les autres fichier de configuration ci-dessous à la configuration principale.

* Le fichier named.conf.local contient la configuration locale du serveur DNS. Ici, cela nous permettent de définir d'une part, une access-list et d'autre part de l'accessibilité aux réseaux interne et externe ainsi que les zones associée au domaine.

* Le fichier named.conf.option contient l'ensemble des options de configuration du serveur DNS. Il nous permet ici de définir des Forwarders à qui le serveur DNS va transmettre les requêtes qu'il ne sait pas résoudre.


* Le fichier db.intranet.l1-5.ephec-ti.be est un Ressource Record consacré à la résolution de nom dédié pour le service web interne.
 
 