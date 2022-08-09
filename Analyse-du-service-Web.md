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

1. **Apache**

2. **NGINX**

3. **lighttpd**

### Comparatif des solutions envisagées:


|  | Documentation | Facilité de configuration | Configuration avec PHP | |
|  :---------------: | :---------------: | :---------------: |  :---------------: | :---------------: |
| Apache  | X | X | X | + Très populaire et complet |
| NGINX  | X | X |  | + Rapide |
| lighttpd   |   | X | X | + Léger |

# Justification du choix effectué

# Éléments de configuration

* Création/configuration des conteneurs Docker pour le service web ainsi que pour la base de données.
* Installation de Apache, PHP, MySQL et des différents utilitaires nécessaires dans leur conteneurs respectifs.
* Configuration de Apache et des _Virtual Hosts_.
* Configuration de MySQL (création db + tables).
* Élaboration des fichiers HTML et PHP pour les 2 sites + liaison avec la base de données.