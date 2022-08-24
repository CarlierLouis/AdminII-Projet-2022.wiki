> ### _Carlier Louis_

# Introduction

Tout service informatique peut se faire attaquer de différentes manières afin de récolter des données, éteindre des serveurs,...

Ici le DNS connait deux grandes familles d'attaques:

* Le DNS spoofing
* Le DNS cache poisoning

Le premier consiste à se faire passer pour quelqu'un d'autre afin de récupérer le numéro d'identification DNS. Le second consiste à une redirection du client vers le pirate ou des sites de pishing.

<br> 

Ici, nous allons utiliser le DNSSEC qui est une sécurisation de l'authentification du DNS en créant des clés publiques et des clés privés. Sans les clés privés, les pirates auront plus de difficultés à détourner le DNS.

# Configuration de la sécurisation DNSSEC

Dans le fichier de configuration de bind "named.conf", il faut ajouter les lignes d'options suivantes: 

```bash
allow-transfert {
        none;    // Refus du transfert de zone
};

dnssec-enable yes;
dnssec-validation auto;
```
 
Cela permettra l'activation du service.

Ensuite nous générons des clés KSK (Key Signing Key) et ZSK (Zone Signing Key) dans le répertoire de bind:

```bash
dnssec-keygen -a RSASHA256 -b 2048 -f KSK mes-b3.ephec-ti.be
dnssec-keygen -a RSASHA256 -b 1024 mes-b3.ephec-ti.be
```

<br>

Il y a donc 2 clés publiques et 2 clés privés. Pour plus de facilité, nous pouvons renommer les clés afin de les retrouver plus facilement dans la suite des configuration.

```bash
mv <clé ksk publique> mes-b3.ephec-ti.be.ksk.key
mv <clé ksk privée> mes-b3.ephec-ti.be.ksk.private
mv <clé zsk publique> mes-b3.ephec-ti.be.zsk.key
mv <clé zsk privée> mes-b3.ephec-ti.be.zsk.private
```

<br>

Après cette étape, nous pouvons indiquer au fichier de zone quelles sont les clés publics:

```bash
$INCLUDE "mes-b3.ephec-ti.be.ksk.key"
$INCLUDE "mes-b3.ephec-ti.be.zsk.key"
````
Ces lignes sont à ajouter à la suite de la configuration.

<br>

Avant de finir, nous devons signer la zone afin de crypter celle-ci et la rendre sécurisé:

```bash
dnssec-signzone -o mes-b3.ephec-ti.be -N INCREMENT -t -k mes-b3.ephec-ti.be.ksk.key mes-b3.ephec-ti.be mes-b3.ephec-ti.be.zsk.key
```

Si tout s'est bien passé, la commande renvoi:

![Capture d’écran 2022-08-24 092609](https://user-images.githubusercontent.com/63374771/186357352-8b37e6be-8549-472c-a62d-cb9312e4cac0.jpg)



Cette commande génère un fichier signé du fichier de zone. Nous devons donc le référer à la place de l'ancien dans le fichier de configuration de bind.

```bash
zone "mes-b3.ephec-ti.be" IN {
   type master;
   // file "/etc/bind/mes-b3.ephec-ti.be";
   file "/etc/bind/mes-b3.ephec-ti.be.signed";
}
```

La configuration est désormais finie, maintenant nous pouvons redémarrer le conteneur afin de relancer le service DNS:

```bash
docker restart soa
```

# Vérification du fonctionnement à l'aide MX Toolbox

![119988476-73abc980-bfc6-11eb-99de-589d628d3e5a](https://user-images.githubusercontent.com/63374771/186366204-d2c43e4c-9a15-4234-ac41-47389e35ce24.png)



<br>

# → [Sources](https://github.com/CarlierLouis/AdminII-Projet-2022/wiki/Sources-li%C3%A9es-au--DNS)