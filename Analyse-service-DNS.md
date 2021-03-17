## Besoin Technique

Assurer un l'accès des différents postes de la société aux services internes et externes. Il y a également un besoin de résoudre les noms de domaines en adresses ip compréhensible par la machine.

## Identification et comparaison des solutions possibles

### Solutions possibles
* PowerDNS
* Unbound
* Bind9

### Comparatif 
* Les trois logiciels sont opensource et gratuit
* Plusieurs plates-formes: BIND, Unbound
* Serveur de noms faisant autorité et récursif: BIND
* Ligne de commandes: PowerDNS, Unbound, BIND
* Autres Interfaces: Unbound, BIND

### Choix de la solution
Nous avons choisi de travailler avec Bind9 pour les raison suivante:

* Etant encore considéré comme l'un des meilleurs logiciels de serveur DNS avec une grande communautés, nous avons accès à de nombreux documents pour nous aider à la configuration.
* BIND, contrairement à beaucoup d'autres logiciels qui sépare les deux services, peut être utilisé à la fois comme serveur de noms faisant autorité et comme serveur de noms récursif.
* Il possède aussi différentes fonctionnalités avancées comme les transferts IPv6, DNSSEC, TIG,... .
* BIND est disponible sur toutes les plates-formes.

## Source
* https://wiki.debian.org/fr/Bind9
* https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/
