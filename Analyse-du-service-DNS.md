> ### _Carlier Louis_
# Besoins techniques

* Le client a besoin que différents postes de travail dans l'entreprise aient un accès à l'extérieur du réseau. Un service de DNS externe qui répond aux requêtes Internet externes concernant les noms et adresses d’hôtes externes de la société doit alors être mis en place.

* Concevoir et mettre en place un sous-domaine du domaine ephec-ti.be. L'entreprise possède 2 sites Webs (un portail Web public présentant ses produits, et un site de vente en ligne réservé aux revendeurs).

# Identification et comparaison des solutions possibles

## Quel service de DNS choisir ?

1) **CoreDNS**: Il est un serveur / redirecteur DNS, écrit en Go, qui enchaîne les plugins . Chaque plugin exécute une fonction (DNS).

2) **BIND**: Il remplit les deux rôles principaux de serveur DNS, agissant en tant que serveur de noms faisant autorité pour les domaines et agissant en tant que résolveur récursif dans le réseau.

3) **PowerDNS**: est un serveur libre de nom de domaine sous licence GNU GPL. Il permet de gérer des noms de domaines dans une base de données PostgreSQL ou MySQL.

4) **OpenDNS** : est un service gratuit de redirection DNS. Il se consulte via deux serveurs DNS récursifs accessibles sous des IP anycast. Le service permet les corrections automatiques des noms de domaines saisis par l'utilisateur ainsi qu'un service de blocage de certaines catégories de noms de domaines.

### Comparatif des solutions envisagées:

| | Serveur autoritaire | Résolveur récursif | Sécurisation | Documentation | OS supportés | Facilité de configuration |
| :---------------: | :---------------: | :---------------: | :---------------: | :---------------: | :---------------: | :---------------: |
| BIND | Oui | Oui |  | X | X | |
| CoreDNS | Non | Oui | | | | |
| PowerDNS | Non | Non | X | | | X |
| OpenDNS | Non | Oui | |  | | |

# Justification du choix effectué

## BIND9 (dernière version de BIND)
J'ai choisi d'utiliser ce serveur DNS car il est le plus utilisé sur internet (80% DNS monde), spécialement sur les systèmes de type UNIX.
Il possède en conséquent une communauté ainsi qu'une documentation importante, ce qui est utile pour le travail demandé et la configuration des services à implémenter.
De plus BIND est très flexible et peu être installé et utilisé sur de nombreux systèmes d'exploitation.
Ce DNS est également très stable, peut être utilisé à la fois comme serveur faisant autorité et comme résolveur récursif.

Malgré que sa configuration ne soit pas des plus simple, BIND permet donc d'effectuer toutes les demandes du client et c'est pour cela qu'il a été choisi.

# Éléments de configuration 
 * Création/configuration du conteneur Docker.
 * Installation de BIND9.
 * Configuration de BIND9.
 * Configuration du SOA externe (avec BIND9).
 * Configuration du fichier de zone.

<br>

# → [Sources](https://github.com/CarlierLouis/AdminII-Projet-2022/wiki/Sources-li%C3%A9es-au--DNS)
