> ### _Carlier Louis_

# Besoins techniques

L'entreprise a besoin de 2 sites web "publics" destinés à ses clients:
* Un site web statique en HTML/CSS pour le site vitrine destinée à la présentation de produits (www.woodytoys.be).
* Un site web b2b dynamique, en PHP interagissant avec une base de données MySQL pour la vente de jouets aux revendeurs (b2b.woodytoys.be).

<br>

Un service web doit alors être mis en place afin de rendre accessibles des 2 sites web.

Une service de base de données doit également être implémenté afin de stocker certaines données du site de b2b.

# Identification et comparaison des solutions possibles

## Quel service Web choisir ?

1. **Apache**: Il est un logiciel de serveur web gratuit et open-source qui alimente environ 46% des sites web  à travers le monde. Apache est conçu pour prendre en charge de nombreux modules lui donnant des fonctionnalités supplémentaires. Les possibilités de configuration d'Apache sont une fonctionnalité phare.

2. **NGINX**: Il est un logiciel libre de serveur Web ainsi qu'un proxy inverse. C'est depuis avril 2019, le serveur web le plus utilisé au monde. NGINX est très modulaire : un noyau minimal et de nombreux modules, venant compléter les fonctions de base.

3. **lighttpd**: lighttpd est un logiciel de serveur Web sécurisé, rapide et flexible. C'est un logiciel libre écrit en C. Sa rapidité vient du fait qu'il a une plus petite empreinte mémoire que d'autres serveurs HTTP ainsi qu'une gestion intelligente de la charge CPU.

### Comparatif des solutions envisagées:


|  | Documentation | Facilité de configuration | Configuration avec PHP | |
|  :---------------: | :---------------: | :---------------: |  :---------------: | :---------------: |
| Apache  | X | X | X | + Très populaire et complet |
| NGINX  | X | X |  | + Rapide |
| lighttpd   |   | X | X | + Léger |

# Justification du choix effectué

## Apache

J'ai choisi d'utiliser le serveur web Apache car il est très populaire, très performent et sa documentation est la plus complète des 3 choix analysés.

De plus, la flexibilité de configuration de Apache est un point fort, notamment vis à vis de sa gestion des modules, plus particulièrement pour celui de PHP dont l'utilisation et la configuration est plus complexe avec NGINX ou lighttpd.

En conclusion Apache est totalement adéquat dans le cas de figure de la configuration demandée.

# Éléments de configuration

* Création/configuration des conteneurs Docker pour le service web ainsi que pour la base de données.
* Installation de Apache, PHP, MySQL et des différents utilitaires nécessaires dans leur conteneurs respectifs.
* Configuration de Apache et des _Virtual Hosts_.
* Configuration de MySQL (création db + tables).
* Élaboration des fichiers HTML et PHP pour les 2 sites + liaison avec la base de données.

<br>

# → [Sources](https://github.com/CarlierLouis/AdminII-Projet-2022/wiki/Sources-li%C3%A9es-au-Web)