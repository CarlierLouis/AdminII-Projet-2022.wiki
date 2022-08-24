> ### _Carlier Louis_

# Arborescence
### SOA externe
```bash
/
|
--etc
    |
    --bind
        |--named.conf
        |--mes-b3.ephec-ti.be
```

Dans le fichier named.conf se trouve la configuration du serveur.
Le fichier mes-b3.ephec-ti.be est le fichier de zone relié directement au fichier de configuration. <br><br>


# Configuration
### Dockerfile et conteneur
Le Dockerfile :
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

#Commande réalisé au démarage du conteneur
CMD ["named","-g"]
```

Afin de créer l'image à partir du conteneur dans le fichier courant, il faut utiliser la commande suivante :
```bash
sudo docker build -t soaimg -f Dockerfile .

```

Pour démarrer le conteneur docker avec l'image créée:
```bash
sudo docker run -d --name soa -p 53:53/udp soaimg:latest
```

### Configuration du serveur ainsi que de son nom de zone externe
La configuration du DNS n'est pas la plus complexe et tout peut tenir dans le fichier named.conf car la demande en configuration est petite. Dans le cas inverse plusieurs fichiers auraient pu être utilisés.
```bash
options {
	directory "/var/cache/bind";

	//Ecoute sur le port 53 en IPv4
	listen-on { any; };

	//Refus d'écoute en IPv6
	listen-on-v6 { none; };

	dnssec-validation auto;

	allow-query { any; };

	allow-transfer {
		none;
	};

	pid-file "/var/run/named/named.pid";

	//N'est pas le résolveur donc refus de la récursion
	recursion no;
};

//zone du SOA publique
zone "mes-b3.ephec-ti.be" {
    type master;
    file "/etc/bind/mes-b3.ephec-ti.be";
};
};

//Définition du nom de zone ainsi que de sa location
zone "mes-b3.ephec-ti.be" {
    type master;
    file "/etc/bind/mes-b3.ephec-ti.be";
};
```

### Configuration du fichier de zone
Le fichier de zone va reprendre tous les services du réseaux ayant besoin d'un accès distant et les traduire en nom de domaine.
```bash
;$ ORIGIN mes-b3.ephec-ti.be.
$TTL 604800
@       IN      SOA     ns.mes-b3.ephec-ti.be. root.mes-b3.ephec-ti.be. (
                        1           ; Serial
                        604800      ; Refresh
                        86400       ; Retry
                        2419200     ; Expire
                        604800 )    ; Negative Cache TTL

;Attribution du name server
mes-b3.ephec-ti.be.   	IN      NS      ns.mes-b3.ephec-ti.be.
ns.mes-b3.ephec-ti.be.   	IN      A       37.187.225.241			

;Attribution des nom de domaine pour les sites web publics
b2b					IN 		A		37.187.225.241		; Web serveur pour revendeur
www					IN		A		37.187.225.241		; Web serveur pour client de tous les jours

;Attribution du nom de domaine pour le mail
mail				IN		A		37.187.225.241	; Serveur mail
@					IN		MX		10	mail.mes-b3.ephec-ti.be.

voip		IN		A		37.187.225.241		; Serveur voIP

_sip._tcp		86400		IN	SRV		10		100		5060		voip.mes-b3.ephec-ti.be.
_sip._udp		86400		IN	SRV		10		100		5060		voip.mes-b3.ephec-ti.be.
```

Ici, j'ai configuré le nom de domaine "mes-b3.ephec-ti.be" aux différents services du projet : mail, VoIP, Web.

### Comment modifier une configuration ?
Si on souhaite modifier la configuration du DNS, il suffit simplement de le modifier, d'enregistrer les changements et de relancer le service afin que les modifications soient bien prises en compte.<br>
Pour relancer le service DNS il existe deux manières :
```bash
named -g
//ou alors il faut relancer le conteneur
docker stop <nom du conteneur>
docker start <nom du conteneur>
```
# Mise à jour
Pour mettre à jour bind, il est conseillé de copier les fichiers de configurations et d'utiliser les commandes suivantes :
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install bind9
```

Après il suffit de remettre les fichiers copiés.


# Informations nécessaires pour le Troubleshooting
Dans le cas ou un problème survient, il faut vérifier les fichiers de logs ou alors exécuter des commandes spécifiques en fonction du cas.<br>
Premièrement si on change la configuration des fichiers, il faut vérifier la bonne configuration de ceux-ci :
```bash
named-checkconf //Vérifie le fichier de configuration named.conf
named-checkzone mes-b3.ephec-ti.be. mes-b3.ephec-ti.be //Vérifie si le fichier de zone mes-b3.ephec-ti.be donne comme nom de domaine mes-b3.ephec-ti.be
```

Deuxièmement, si rien n'a été modifié, on peut vérifier les logs du serveur depuis l'extérieur du conteneur :
```bash
docker logs <nom du conteneur>
```

Et enfin, on peut regarder dans les fichier de logs du conteneur :
```bash
/var/log/bind/
```

# Erreur trouvé lors de la réalisation de ce service
Lorsque on configure le fichier de zone, il ne faut pas oublier d'ajouter un "." à la fin d'un nom de domaine afin d'avertir le fichier que nous souhaitons nommer un nouveau nom. Cela entraîne une confusion du serveur et peut doubler le nom de domaine.<br> 
Exemple:
```bash
$ORIGIN mes-b3.ephec-ti.be
$ $TTL 604800
@       IN      SOA     ns.mes-b3.ephec-ti.be. root...
```

Le "." est manquant et lors du lancement du service, il pense que le nom de domaine doit être "mes-b3.ephec-ti.be.ns.mes-b3.ephec-ti.be" ce qui est faux.

<br><br><br>

## Les éléments de configuration relatifs à la sécurité se trouvent sur la page dédiée du Wiki → [Sécurisation du service DNS](https://github.com/CarlierLouis/AdminII-Projet-2022/wiki/S%C3%A9curisation-du-service-DNS)


<br>

# → [Sources](https://github.com/CarlierLouis/AdminII-Projet-2022/wiki/Sources-li%C3%A9es-au--DNS)