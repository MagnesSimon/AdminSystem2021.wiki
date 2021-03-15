## Besoins Techniques
L'entreprise à besoin de serveur web permettant l'hébergement des trois sites internet pré-existant. Nous avons:
- Un site vitrine public static présentant les produits (HTML/CSS).
- Un outils ERP Web en dynamique qui sera uniquement accessible sur le réseau interne de l'entreprise (PHP/MySQL).
- Un site de vente en ligne et dynamique qui sera réservé aux revendeurs (PHP/MySQL).
## Identification et comparaison des solutions
### Solutions possibles
* Nginx
* Apache

### Comparatif
**Architecture**: Nginx possède une architecture plus légère qu'Apache. <br>
**Contenu statique**: Les deux peuvent traiter le contenu statique mais Nginx est préféré dans ce genre de cas pour sa rapidité.<br>
**Contenu dynamique**: Apache peut gérer de base, le contenu dynamique ce qui n'est pas le cas de Nginx.<br>
**Le support du système d'exploitation**: Apache est préférable car tourne sur plus d'OS que Nginx et de façon plus stable. <br>
**Configuration**: Apache permet la mise en place de configuration additionnelles et pas Nginx.<br>
**Interprétation des requêtes**: Nginx passe par URI pour interpréter les requêtes ce qui le rend plus rapide et donc meilleur que Apache sur ce point.<br>
**Modules complémentaires**: Apache possèdent des modules officiels chargeables dynamiquement.<br>

### Choix de la solution
Nous avons choisi de travailler avec Apache. Il est vrai que Nginx est plus performant au niveau du fonctionnement mais est moins polyvalent que ce soit dans sa mise en place ou dans sa configuration. De plus Apache est connu pour sa facilité d'utilisation et a l'avantage d'exister depuis plus longtemps ce qui nous permet d'avoir une grande quantité de ressources pour nous aider dans la mise en place de ce service web.                                               