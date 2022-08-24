> ### _Carlier Louis_

<br>

Étant seul dans ce groupe, les configurations demandées ne sont réalisées que pour certains services ( à savoir le DNS externe et le web + base de données). Cependant, les autres services sont mentionnées à divers endroits comme dans les schémas, analyses ou dans la mise en place du fichier de zone du DNS. Cela afin de tout de même avoir une analyse globale du cahier des charges et de la demande même si certains services ne sont pas implémentés.

Voici d'ailleurs le lien vers le schéma complet du réseau WoodyToys si tous les services avaient été implémentés → [Schéma du réseau WoodyToys](https://github.com/CarlierLouis/AdminII-Projet-2022/wiki/Sch%C3%A9ma-du-r%C3%A9seau-WoodyToys)

# Check-list de l'état d'avancement des étapes du projet
### DNS
- [x] Le DNS externe est mis en place afin de rendre disponible les autres services s'y rapportant
- [x] Mise en place du DNSSEC
### Base de données
- [x] La base de données mysql est mise en place et les tables nécessaires sont créés afin de permettre la connexion future au site web de b2b
### Web
- [x] Mise en place du service web
- [x] Disponibilité du site statique www
- [x] Disponibilité du site dynamique b2b
- [x] Création du certificat SSL pour le service web
- [x] Les 2 sites sont accessibles en https
- [x] Protection du site de b2b contre le injections SQL
- [x] Protection contre le Cross-Site Scriptin
- [x] Mise en place de fail2ban sur le VPS




# Organisation du Wiki 

L'organisation du wiki est très intuitive:
* Une sidebar est présente afin de naviguer rapidement entre les différentes sections.
* Chaque section est définie par le titre du service concerné.
* Pour chaque service, différentes pages sont présentes (analyse, configuration, documentation, sécurisation ainsi que les sources consultées) en fonction du plan de répartition prévu dans la page "Home".
* Un schéma global du réseau est également présent dans la section "Schémas", celui comprend tous les services présents dans le cahier des charges, même ceux n'ayant pas été réaliser pour ce groupe.

# Organisation du repository GitHub
Le repository est organisé de manière très simple. Pour chaque service un dossier est présent portant le nom de celui-ci. Ensuite, dans chaque dossier se trouve le Dockerfile du service ainsi que les différents fichiers de configuration. Si ces derniers sont plus nombreux, des sous-dossiers sont présents afin de les structurer davantage comme c'est le cas pour le web par exemple.

# Organisation du VPS

L'organisation sur le VPS n'est pas plus complexe. En effet, dans le répertoire ``` /home ``` se trouve des dossiers ``` web ```, ``` db``` et ``` dnsext ``` et tous les fichiers de configurations y sont placés afin de faciliter l'organisation lors du lancement ou de la modification des fichiers d'un service. 

# Bonnes pratiques liées à la gestion des configurations

Afin d'assurer un suivi clair des configurations en cours de création et de l'historique de celles-ci, de fréquents commits ont été effectués sur le dépôt GitHub. Ces commits sont généralement accompagnés d'un message indiquant les modifications effectué sur les fichiers de configurations.

Au niveau du wiki, même si cela est moins important car je suis seul dans ce groupe, l'état d'avancement a également été mis à jour régulièrement en validant au fur et à mesures les différents points des check lists au niveau des configurations.

De plus, tous les fichiers de configuration sont accompagnés de commentaires à même le fichier afin d'expliquer en un coup d'œil l'utilité de tel ou tel ligne ou commande.

Exemple:

![image](https://user-images.githubusercontent.com/63374771/186162562-4db3ad59-31cf-4052-9151-6d22e933fb11.png)


# Workflow utilisé dans la création et la mise en place des configurations

Les étapes liées à la mise en place des configurations sont semblables pour tous les services sur lesquels j'ai travaillé.

* Premièrement, après m'être documenté afin d'avoir bien en tête tous les éléments et étapes à implémenter, je crée les fichiers concernés dans la partie dédiée au service sur le VPS.

* Je complète une première fois les fichiers configurations.

* Après cela, je complète mon Dockerfile en l'appliquant aux fichiers précédemment crées.

* Je tente ensuite de lancer la construction de mon image Docker (commande ```docker build```), là deux cas de figure peuvent survenir, soit il n'y a aucun soucis précis et l'image se génère correctement, soit une erreur empêchant  la création de celle-ci survient et je dois veiller à la corriger pour que l'image puisse se créer.

* Mon image créée, je tente de lancer mon conteneur (commande ```docker run```) et même déroulé que pour le build de l'image.

* Une fois le conteneur lancé, j'accède à celui-ci grâce à la commande ```docker exec -ti <Nom donné au conteneur> bash```, cela me permet de rentrer directement dans les configurations copiées sur le conteneur et de vérifier si tout c'est bien appliqué comme précisé dans le Dockerfile.

* Pour terminer, je vérifie que mon service marche fonctionnellement parlant et je teste son accessibilité pour les cibles spécifiées dans le cahier des charges. 

<br>

Si je souhaite arrêter mon service, je peux arrêter le conteneur à l'aide de la commande ```docker stop```.

Dans le cas de figure où je souhaiterais créer un nouveau conteneur pour un service mais que le précédent est toujours présent, je peux utiliser la commande ```docker rm <Nom donné au conteneur>```.

On peut faire de même pour les images, grâce à la commande ```docker rmi <Nom donné à l'image>```, cependant cela n'est pas nécessaire car si on "rebuild" une image avec le nom d'une déjà existante, cela remplace l'ancienne par la nouvelle.

Les commandes ```docker ps``` et ```docker images``` sont souvent utilisées car elles permettent de retourner une liste de tous les conteneurs et images créés.





# Lancement des différents services
Les différentes étapes qui suivent sont réalisées à l'aide de l'outil de conteneurisation Docker.
La démarche à suivre reste semblable peu importe le service:
1. Création du fichier _Dockerfile_ permettant d'initialiser l'image selon laquelle le conteneur va être créé.
2. La construction de cette image (build).
3. La création et le lancement du conteneur (run).

Attention à bien se placer dans le dossier relatif aux services avant de commencer les différentes démarches.


* ## DNS

### Dockerfile du DNS:

```bash
#Image ubuntu officielle
FROM ubuntu:latest

#Installation de bind9 et d'outils nécessaires pour le débugging
RUN apt update && apt upgrade -y && apt install bind9 bind9utils dnsutils net-tools -y

#Copie des fichiers à implémenter dans le container docker "dnsext".
COPY named.conf /etc/bind

COPY mes-b3.ephec-ti.be /etc/bind

#Exposition des ports 53 tcp et udp de l'image
EXPOSE 53/udp
EXPOSE 53/tcp

#Commande réalisé au démarrage du conteneur
CMD ["named","-g"]
```

### Construction de l'image _soaimg_:

```bash
sudo docker build -t soaimg -f Dockerfile .
```

### Lancement du conteneur _soa_:

```bash
sudo docker run -d --name soa -p 53:53/udp soaimg:latest
```



* ## Web

### Dockerfile du Web:

```bash
#Image ubuntu officielle
FROM ubuntu:latest

#Installation de bind9 et d'outils nécessaires pour le débugging
RUN apt update && apt upgrade -y && apt install bind9 bind9utils dnsutils net-tools -y

#Copie des fichiers à implémenter
COPY named.conf /etc/bind

COPY mes-b3.ephec-ti.be /etc/bind

#Exposition des ports 53 tcp et udp de l'image
EXPOSE 53/udp
EXPOSE 53/tcp

#Commande réalisé au démarage du conteneur
CMD ["named","-g"]
```

### Construction de l'image _webimg_:

```bash
sudo docker build -t webimg -f Dockerfile .
```

### Lancement du conteneur _web_:

```bash
sudo docker run -d --name web -p 80:80 -p 443:443 -h mes-b3.ephec-ti.be webimg:latest
```




* ## Base de données

### Dockerfile de la base de données mysql:

```bash
# Image mysql offcielle
FROM mysql:8.0.30-debian

# Installation des outils
RUN apt update && apt-get upgrade -y
RUN apt-get install vim -y

# Définition du working directory
WORKDIR /etc/

# Copie du fichier sql de création de la db et des tables nécessaires
COPY db.sql /etc/db/db.sql
```

### Construction de l'image _dbimg_:

```bash
sudo docker build -t dbimg -f Dockerfile .
```

### Lancement du conteneur _db_:

```bash
sudo docker run -it --rm -d -p 3306:3306 --name db -e MYSQL_ROOT_PASSWORD=<MOT DE PASSE> dbimg
```

# Schéma des services implémentés

![Schémas-Page-2 drawio](https://user-images.githubusercontent.com/63374771/186174254-c41df997-406c-435d-860a-4c65dfa43b98.png)

La structure est ici un peu particulière car travaillant seul, les services qu'ils fassent partie de la DMZ ou de l'intranet se trouvent sur le même VPS.

Ainsi la db (présente dans l'intranet au niveau du schéma WoddyToys) et les services web et DNS (présent dans la zone DMZ sur le schéma WoodyToys) se trouvent dans leurs propres conteneurs Docker mais sur le même vps, chose qui n'aurait naturellement pas été pensée de la même manière si plusieurs VPS avaient été à disposition.






