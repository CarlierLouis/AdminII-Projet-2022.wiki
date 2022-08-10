> ### _Carlier Louis_

# Besoins techniques

Dans le cadre de ce projet, nous avons besoin d'une installation de différents services permettant le lien entre un client externe (ou interne) avec un autre client interne à l'entreprise. Pour ce faire, un DNS doit être mis en place (configurer le SOA externe afin qu'il indique le serveur mail), un service SMTP ainsi qu'un service POP3/IMAP. Le service DNS est géré dans les sections "DNS". 

Le service mail fournit une adresse mail à chacun des employés sous la forme de nom.prenom@woodytoys.be. 

Deux adresses sont les références pour l'entreprise :

* contact@woodytoys.be qui est l'adresse du secrétariat.
* b2b@woodytoys.be qui  est l'adresse pour les commerciaux.

Les employés peuvent avoir accès à leurs mail via un client mails dans l'entreprise ou en dehors. Nous avons donc besoin d'un MUA (Mail User Agent).

# Identification et comparaison des solutions possibles

Premièrement, avant de définir quels serveurs et services sont les plus intéressants à utiliser pour notre cas de figure, voici les différents protocoles liés au service Mail que nous allons utiliser:

* IMAP: Le protocole IMAP permet de stocker les e-mails et les pièces jointes sur le serveur de messagerie. Il a l'avantage de permettre de stocker les messages sur le serveur et d'y accéder depuis différentes interfaces. Avec IMAP, tous les dossiers de la boite e-mail sont synchronisées. Ainsi, avec IMAP on dépend pas de l’endroit où on se trouve ni du programme de messagerie pour gérer les e-mails.

* POP3: Il permet de récupérer les messages depuis le serveur puis de les supprimer, ou de pouvoir les y laisser pour une certaine durée. L’accès POP3 est simple et rapide, mais moins flexible que l'IMAP. Seule la boite de réception est synchronisée avec ce protocole (pas les dossiers spam, messages envoyés ou messages supprimés par exemple).

* SMTP: Simple Mail Transfer Protocol est un protocole de communication utilisé pour transférer le courrier électronique vers les serveurs de messagerie électronique. Le fonctionnement de SMTP est assez simple: Premièrement on spécifie l’expéditeur puis le ou les destinataires du message, ensuite on vérifie leurs existences et pour finir on transfère le corps du message.

## Quel services Mail choisir ?

### A) Pour IMAP et POP3

1. **Dovecot**: Il est un serveur IMAP et POP3 pour les systèmes d'exploitation Unix et dérivés, conçu avec comme premier but la sécurité. En juillet 2014, Dovecot était le leader mondial des serveurs IMAP avec près de trois millions de machines, soit 57,16 % du marché.Dovecot convient tant pour des petites que pour des grandes structures. Rapide, simple à installer, il ne nécessite pas une charge d'administration extraordinaire et utilise très peu de mémoire.

2. **Courier Mail Server**: Il est un serveur "mail transfer agent" (MTA) ou serveur de messagerie électronique en français qui fournit des services SMTP, IMAP , POP3 , SMAP , webmail. Il est surtout connu pour son composant serveur IMAP.

### Comparatif des solutions envisagées:

| | | | | |  | |
| :---------------: | :---------------: | :---------------: | :---------------: | :---------------: | :---------------: | :---------------: |
| Dovecot | | |  |  |  | |
| Courier Mail Server| | | | | | |

### B) Pour SMTP

1. **Sendmail**: Il est un serveur de messagerie électronique open source. Il se charge de la livraison et de l'envoi de courriers électroniques. Sendmail est très flexible et supporte un large éventail de moyens de transfert et de livraison de courriers électroniques, incluant le SMTP.

2. **Postfix**: Il est un serveur de messagerie électronique et un logiciel libre. Il se charge de la livraison de courriers électroniques et a été conçu comme une alternative plus rapide, plus facile à administrer et plus sécurisée que l'historique Sendmail.

3. **Exim**: Il est un MTA utilisé sur de nombreux systèmes de type UNIX. Basé au départ sur smail, il a largement évolué pour devenir l'un des serveurs de messagerie électronique les plus flexibles et robustes.



### Comparatif des solutions envisagées:

| | | | | |  | |
| :---------------: | :---------------: | :---------------: | :---------------: | :---------------: | :---------------: | :---------------: |
| Sendmail | | |  |  |  | |
| Postfix | | | | | | |
| Exim | | | | | | |


# Justification du choix effectué

## Dovecot et Postfix

Premièrement, j'ai choisi Dovecot, les premier arguments sont sa popularité, sa gratuité ainsi que sa sécurité. Ensuite il comprend plusieurs protocoles dont SSL, ce qui permet une meilleure fiabilité générale. Il est également très complet et simple à mettre en place. Pour finir, son site internet est très bien fait et comporte beaucoup de documentation.

Deuxièmement, concernant la partie SMTP, j'ai choisi Postfix car il est l'outil intégré à Dovecot et est également très largement utilisé. En effet l'implémentation et l'utilisation de ce serveur est rendue plus facile grâce à sa documentation ainsi qu'a la grande communauté l'utilisant. Enfin, le dernier argument est sa forte sécurisation, ce qui n'est pas négligeable surtout pour un entreprise.


# Éléments de configuration

 * Installation de Postfix (pour l'envoi des mails).
 * Installation de Dovecot (pour la réception des mails).
 * Configuration de Postfix.
 * Configuration de Dovecot.
 * Création des mails de références (contact et b2b)..
 * Création des mails pour les employés.
 * Accès possible au mail depuis l'intérieur du réseau.
 * Accès possible au mail depuis l'extérieur du réseau.

<br>

# → [Sources](https://github.com/CarlierLouis/AdminII-Projet-2022/wiki/Sources-li%C3%A9es-au-Mail)