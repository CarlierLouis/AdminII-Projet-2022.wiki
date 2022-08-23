> ### _Carlier Louis_

# Introduction

Tout service informatique peut se faire attaquer de différentes manières afin de récolter des données, éteindre des serveurs,...

Ici le DNS connait deux grandes familles d'attaques:

* Le DNS spoofing
* Le DNS cache poisoning

Le premier consiste à se faire passer pour quelqu'un d'autre afin de récupérer le numéro d'identification DNS. Le second consiste à une redirection du client vers le pirate ou des sites de pishing.

<br> 

Ici, nous allons utiliser le DNSSEC qui est une sécurisation de l'authentification du DNS en créant des clés publiques et des clés privés. Sans les clés privés, les pirates auront plus de difficultés à détourner le DNS.

# Configuration de la sécurisation du DNSSEC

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
dnssec-keygen -a 
dnssec-keygen -a 
```

Il y a donc 2 clés publiques et 2 clés privés. Pour plus de facilité, nous pouvons renommer les clés afin de les retrouver plus facilement dans la suite des configuration.

```bash
$ INCLUDE "mes-b3.ephec-ti.be.ksk.key"
$ INCLUDE "mes-b3.ephec-ti.be.zsk.key"
````
 Ces lignes son à ajouter à la suite de la configuration.


<br>

# → [Sources](https://github.com/CarlierLouis/AdminII-Projet-2022/wiki/Sources-li%C3%A9es-au--DNS)