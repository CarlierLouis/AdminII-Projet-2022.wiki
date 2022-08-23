> ### _Carlier Louis_

# Introduction

Les vulnérabilités liées à un site et à un service web sont nombreuses et il est important d'établir certaines protections et sécurisations liées à ceux-ci. 


# Mise en place de la certification SSL

Notre site fonctionnant de base en HTTP, la création et la mise en place d'un certificat SSL permet d'appliquer une couche de chiffrement et de passer le site en HTTPS.


Avant toute chose, il faut installer OpenSSL sur ma machine en local avant de pouvoir effectuer toutes les commandes qui y sont liées.

### La première étape pour cette partie est de générer le certificat d'autorité

* Premièrement, il faut générer une clé RSA (c'est à dire une clé privée basée sur l'algorithme RSA. La clé privée est utilisée pour l'authentification et un échange de clé symétrique lors de l'établissement d'une session SSL/TLS). Pour cela il faut utiliser la commande ```openssl genrsa -aes256 -out ca-key.pem 4096```.


* Il faut ensuite générer un certificat électronique, cela ce fait via la commande ```openssl req -new -x509 -sha256 -days 3650 -key ca-key.pem -out ca.pem```.

* Afin de verifier si les informations de notre certificat sont correctes, on utilise la commande ```openssl x509 -in ca.pem -text```.


### La seconde étape est la génération du certificat

* Création de la clé RSA, via la commande ```openssl genrsa -out cert-key.pem 4096```.

* Ensuite, il faut créer une CSR (Certificate Signing Request) donc une demande de signature de certificat, il faut uliliser ```openssl req -new -sha256 -subj "/CN=mes-b3.ephec-ti.be" -key cert-key.pem -out cert.csr``` pour cela.

* Après cela, nous allons créer un fichier "extfile" qui contiendra notre nom de domaine et l'adresse IP de notre VPS sur lequel tourne le service web. Il faut pour cela utiliser la commande ```echo "subjectAltName=DNS:mes-b3.ephec-ti.be,IP:37.187.225.241" >> extfile.cnf```.

* Enfin, il faut créer notre certificat. Attention pour cette étape, il faut bien s'assurer que notre fichier "extfile.conf" soit au format UTF-8. La commande est ```openssl x509 -req -sha256 -days 3650 -in cert.csr -CA ca.pem -CAkey ca-key.pem -out cert.pem -extfile extfile.cnf -CAcreateserial```

<br>

Nous pouvons vérifier si le certificat que nous venons de créer est bien valide via la commande ```openssl verify -CAfile ca.pem -verbose cert.pem```. 

Si tout c'est passé comme prévu la commande reverra:

![verif-certificat-ssl](https://user-images.githubusercontent.com/63374771/186259297-dfee5849-7de6-4b54-9820-2e3115fbd48b.jpg)

### Pour finir, il faut installer la certification du certificat d'autorité en tant que certificat d'autorité racine de confiance

* Il faut utiliser pour cette dernière étape: ```Import-Certificate -FilePath "ca.pem" -CertStoreLocation Cert:\LocalMachine\Root```.


<br>

# → [Sources](https://github.com/CarlierLouis/AdminII-Projet-2022/wiki/Sources-li%C3%A9es-au-Web)


