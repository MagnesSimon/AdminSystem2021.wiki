## Répartition des services
Pour ce projet, nous sommes 3 et nous possédons 3 vps. Nous avons décider que chacun implémenterais les services dont il est responsable de la configuration sur son vps.
* **Web, DNS, et base de données:** 51.210.44.117 (VPS de Simon)
* **Mail:** 135.125.101.241 (VPS de Thomas)
* **VoIP:** 135.125.101.223 (VPS de François)

Toutes nos configurations sont transposable, chaque configuration de service se trouve dans un dossier spécifique. Pour installer ces services sur d'autres appareils, il suffit de suivre les instructions du wiki pour le service voulu.

## Répartition des subnets
* DMZ 172.19.0.0/24
  * SOA: 172.19.0.1
  * RESOLVEUR: 172.19.0.2
  * WEB: 172.19.0.3
  * MAIL: 172.19.0.4
  * VOIP: 172.19.0.5

  * BASE DE DONNEES: 172.19.1.1/24

* Trusted Zone 172.20.0.0/24
  * DHCP: 172.20.0.1
  * SOA interne: 172.20.0.2

* Production: 172.18.10.0/24
* Direction: 172.18.20.0/24
* Administration: 172.18.30.0/24