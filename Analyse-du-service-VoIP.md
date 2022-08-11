> ### _Carlier Louis_

# Besoins techniques

#### Un serveur VoIP doit être mis en place afin de rendre l'entreprise accessible en VoIP depuis internet, de manière à ce que les client puissent la contacter.

* L’adresse de contact de l'entreprise est contact@woodytoys.be et les appels doivent aboutir sur le poste de la secrétaire.


#### La communication doit être assuré pour les employés à l'intérieur de l'entreprise mais également depuis l'extérieur.

* Les ouvriers doivent disposer d'un système de téléphonie IP dans l'atelier et dans le hangar afin de rendre possible la communication avec les autres départements de l'entreprise.

* La secrétaire doit disposer d'un PC avec un softphone afin de pouvoir contacter n'importe qui.

* Le service comptable (divisé en 2 bureaux), doit lui disposer à la fois un numéro unique afin de joindre le premier comptable disponible et d'un numéro spécifique pour chacun  des bureaux. Le service peut joindre l’extérieur et tout le monde en interne à l’exception du directeur.

* Le service commercial (composé d'un seul bureau), doit pouvoir joindre l’extérieur et tout le monde en interne à l’exception du directeur. Ils doivent disposer de smartphones avec lesquels téléphoner en déplacement.

* La direction doit pouvoir contacter l’extérieur et tous mes services en interne. La direction n'est pas joignable directement, la secrétaire doit servir de "passerelle" afin de faire transiter les appels au numéro de la direction.


#### Une boite vocale doit être mise en place pour les employés.

<br>

#### _Dans le cadre de la fusion entre l'entreprise du client avec un autre entreprise concurrente_

* Une fusion doit être faite entre les 2 plans d'adressages, en effectuant le minimum de changement possible.

* Les 2 serveurs doivent être configurés de la sorte qu'ils puissent communiquer en suivant le nouveau plan d'adressage. 

<br>

#### _Fonctionnalités secondaires_

* Configuration d'un système de visio-conférence.

* L' utilisation possible de téléphones ou de passerelles SIP vers la téléphonie classique.



# Identification et comparaison des solutions possibles

## Quel service de VoIP choisir ?

1. **Asterisk**: Il est un autocommutateur téléphonique privé (PABX) libre et propriétaire pour systèmes GNU/Linux. Il permet, entre autres, la messagerie vocale, les files d'attente, les agents d'appels, les musiques d'attente et les mises en garde d'appels ainsi que la distribution des appels.

2. **Elastix**: Il est un logiciel de serveur de communications unifiées qui regroupe les fonctionnalités de PBX IP, de messagerie électronique, de messagerie instantanée, de télécopie et de collaboration. Il dispose d'une interface Web et comprend des fonctionnalités telles qu'un logiciel de centre d'appels avec numérotation prédictive.

1. **3CX**: Il est le système téléphonique d' autocommutateur privé (PBX). 3CX est basé sur la norme SIP et permet aux extensions de passer des appels via le réseau téléphonique public commuté ou via les services VoIP sur site, dans le cloud ou via un service cloud détenu et exploité par la société 3CX. Le système téléphonique 3CX est disponible pour Windows , Linux , Raspberry Pi et prend en charge les téléphones logiciels/matériels SIP standard, les services VoIP, la télécopie, les réunions vocales et Web, ainsi que les lignes téléphoniques PSTN traditionnelles.

4. **FreePBX**: Il est une interface GUI open source basée sur le Web qui gère Asterisk. Il s'agit d'un composant de FreePBX Distro , qui est un système Linux géré de manière indépendante dérivé du code source de la distribution CentOS , avec Asterisk préinstallé. FreePBX est une communauté de développeurs et de contributeurs qui consacrent leur travail à rendre les logiciels de systèmes téléphoniques compliqués faciles à utiliser et fonctionnels.

### Comparatif des solutions envisagées:

| | Documentation | GUI config | Gratuit | Chat| Video | Application mobile |
| :---------------: | :---------------: | :---------------: | :---------------: | :---------------: | :---------------: | :---------------: |
| Asterisk | X  | X |  X | X | X |X |
| Elastix| | X | |X |X |X |
| 3CX  | | X | X  |X | X| X |
| FreePBX | |X  | X|X  | X| X|


# Justification du choix effectué

J'ai choisi d'utiliser le logiciel Asterisk, premièrement car il est gratuit, très populaire et bien documenté. 
 

Il possède à la fois des fonctionnalités PBX classiques ainsi que des fonctionnalités plus poussées telles que les transferts d'appels, la mise en attentes d'appels, etc.  

Astérix permet également les vidéo-conférences, la messagerie instantanée, la conversion de synthèse vocale et pleins d'autres fonctionnalités, ce qui le rend très complet et permet de combler tous les besoins pour ce projet.

Il convient donc parfaitement aux attentes du client. 

# Plan de numérotation

| Département | Numéro | 
| :---------------: | :---------------: |
| Direction | 100 | 
| Secrétariat | 200 |  
| Comptabilité| 300 | 
| Comptabilité (bureau 1)| 301 |  
| Comptabilité (bureau 2)| 302 |  
| Commerciaux | 400 | 
| Ouvriers | 500 |  
| Atelier ("Ouvrier 1") | 501 | 
| Hangar ("Ouvrier 2") |502 | 



# Éléments de configuration

* Création/configuration du conteneur Docker.

* Installation de Astérisk.

* Configuration de sip.conf.

* Configuration de users.conf.

* Configuration de extensions.conf

* Configuration  de voicemail.conf.

*  Liaisons entre les différents départements.

* Accès possible au service depuis l'extérieur du réseau.

<br>

# → [Sources](https://github.com/CarlierLouis/AdminII-Projet-2022/wiki/Sources-li%C3%A9es-au-VoIP)