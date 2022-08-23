> ### _Carlier Louis_

# Introduction

# Mise en place de la certification SSL

Notre site fonctionnant de base en HTTP, la création et la mise en place d'un certificat SSL permet d'appliquer une couche de chiffrement et de passer le site en HTTPS.

## Certificats auto-signés

Premièrement, il faut installer OpenSSL sur ma machine en local avant de pouvoir effectuer toutes les commandes qui y sont liées.

### La première étape pour cette partie est de générer le certificat d'autorité

* Premièrement, il faut générer une clé RSA (c'est à dire une clé privée basée sur l'algorithme RSA. La clé privée est utilisée pour l'authentification et un échange de clé symétrique lors de l'établissement d'une session SSL/TLS). Pour cela il faut utiliser la commande ```openssl genrsa -aes256 -out ca-key.pem 4096```.


* Il faut ensuite générer un certificat électronique, cela ce fait via la commande ```openssl req -new -x509 -sha256 -days 3650 -key ca-key.pem -out ca.pem```.

* Afin de verifier si les informations de notre certificat sont correctes, on utilise la commande ```openssl x509 -in ca.pem -text```.







