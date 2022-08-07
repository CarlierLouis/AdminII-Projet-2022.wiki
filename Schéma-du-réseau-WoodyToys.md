![Schéma-réseau-woodytoys](https://user-images.githubusercontent.com/63374771/183286549-7253af6b-e6a1-4507-aecf-d1ba1069b454.png)

Voici le schéma du réseau WoodyToys, il est réparti en 3 zones distinctes, chaque zone contient plusieurs éléments/services à mettre en place :

## La zone Interne :
C'est la zone la plus sécurisée du réseau, dans celle-ci se trouve les services internes ainsi que les données les plus sensibles de l'entreprise.

Donc cette zone contient le SOA interne, le résolveur, le site Web erp ainsi que la base de données.

## La zone DMZ :
DMZ ou "zone démilitarisée" est la zone dans laquelle se trouve les services qui doivent être accessibles à la fois à l'intérieur et à l'extérieur de l'entreprise.

Dans cette zone, nous avons le SOA externe, le service Mail, les 2 sites web de l'entreprise "www.woodytoys.be + b2b.woodytoys.be" ainsi que le service VoIP.

## La zone où sont regroupé les différents postes de travail des différentes sections de la société :
Cette zone se compose de plusieurs sous-réseaux représentant les différentes parties "physiques" de l'entreprise (atelier, hangar, direction ,commerciaux ,compta, secrétariat).

