> ### _Carlier Louis_

# Arborescence
### Code html et php des sites
```bash
/
|
--var
    |
    --www
        |--html
             |--index.html
        |--b2b
             |--index.php
```
Dans le fichier index.html se trouve le code html du site vitrine www.mes-b3.ephec-ti.be.<br>
Dans le fichier index.php se trouve le code html/php du site dynamique b2b.mes-b3.ephec-ti.be.<br><br>

### Fichiers de configurations apache afin "d'activer" et de mettre en ligne les 2 sites
```bash
/
|
--etc
    |
    --apache2
            |--apache2.conf
            |--sites-available
                             |--www.conf
                             |--b2b.conf
```
Dans le fichier apache2.conf se trouve la configuration principale d'apache<br>
Dans le dossier sites-available se trouvent www.conf et b2b.conf, les fichiers de configurations des "Virtuals Hosts" nécessaires afin d'activer ou de désactiver les sites.
# Ajout, modification et suppression
### Comment ajouter un nouveau site ?
Pour ajouter un site il suffit d'ajouter un fichier .conf dans le dossier sites-availables, et de configurer l'hôte virtuel.<br>
Exemple de configuration d'hôte virtuel:
```bash
# Fichier de configuration de l'hôte virtuel "b2b" permettant d'activer ou de désacriver le site "b2b.mes-b3.ephec-ti.be".

<VirtualHost *:80>
      ServerName b2b.mes-b3.ephec-ti.be                        # Nom du serveur.
	    ServerAdmin he201798@students.ephec.be  # Administrateur du site.
	    Redirect permanent / https://b2b.mes-b3.ephec-ti.be

    <Directory />
        Options FollowSymLinks				     # La directive "FollowSymLinks" indique au serveur de suivre les liens symboliques dans le répertoire concerné (c'est la directive par défaut).
        AllowOverride all                                    # Permet d'autoriser toute directive valable dans le Contexte .htaccess pour les fichiers .htaccess.
    </Directory>

    <Directory /var/www/b2b/>
        Options Indexes FollowSymLinks MultiViews            # La directive "Indexes" indique que si une URL requise correspond au répertoire concerné,
							     # et si aucun DirectoryIndex (par exemple index.html) n'est défini pour ce répertoire,
							     # le module mod_autoindex va renvoyer un listing formaté du répertoire.
        AllowOverride all 
        Order allow,deny                                     # Définit l'ordre dans lequel seront traités les règles (ici allow et ensuite deny).
        allow from all                                       # Tout hôte a un accès au site.
    </Directory>
	
	ErrorLog ${APACHE_LOG_DIR}/error.log              # Enregistrement des événements qui on été gérés par le serveur apache
	CustomLog ${APACHE_LOG_DIR}/access.log combined

</VirtualHost>

<VirtualHost *:443>
	ServerAdmin he201798@students.ephec.be
	ServerName b2b.mes-b3.ephec-ti.be
	DocumentRoot /var/www/b2b/                      # Répertoire dans lequel se trouve le code du site.

</VirtualHost>
```
Ensuite lorsque le fichier est configuré et enregistré, il faut exécuter les commandes suivantes:
```bash
cd /etc/apache2/sites-available
a2ensite [nom du fichier de configuration (ici www.conf)]
service apache2 reload
```

### Comment désactiver un site ?
Pour désactiver un site, il suffit d'exécuter les commandes suivantes:
```bash
cd /etc/apache2/sites-available
a2dissite [nom du fichier de configuration]
service apache2 reload
```
De cette manière, le site sera désactivé tout en ne supprimant aucun fichier de configuration, ainsi on pourra le réactiver à tout moment rapidement en utilisant les commandes vues au dessus.<br>
Cependant si on désire supprimer définitivement un site, il suffit simplement de supprimer tous les fichiers de configuration lié à celui-ci (code html/php ou autre, fichier .conf ainsi que les déclarations dans le DNS si toute fois on souhaite supprimer le nom de domaine).

### Comment modifier une configuration ?
Si on souhaite modifier la configuration d'un hôte virtuel ou le code d'un site, il suffit simplement de le modifier, d'enregistrer les changements et de relancer le service afin que les modifications soient bien prises en compte. Si le site en question était déjà activé, les changement apportés ne le désactiveront pas.<br>
Pour relancer le service apache:
```bash
service apache2 reload
```
# Mise à jour 
Pour mettre à jour apache il faut exécuter les commandes suivantes:
```bash
sudo apt-get update && sudo apt-get upgrade
sudo apt install apache2
```
# Informations nécessaires pour le Troubleshooting
Si une panne survient et que le site ou le service ne fonctionne plus comme il le devrait, il faut se pencher sur les fichiers .logs (error.log et access.log) qui contiennent probablement la cause de l'erreur.<br>
Pour se rendre dans le fichier où se trouve les logs, il faut exécuter la commande suivante:
```bash
cd /var/log/apache2
```
Là se trouve nos 2 fichiers:
* access.log: est un fichier texte généré par Apache à chaque requête. Il se compose d'une multitude de lignes , chaque ligne correspondant à une requête.
* error.log: est le journal des erreurs du serveur. C'est dans celui-ci que le démon Apache httpd va envoyer les informations de diagnostic et enregistrer toutes les erreurs qui surviennent lors du traitement des requêtes
 
# Erreurs fréquentes
* Vérifier que le site est bien activé, il suffit juste de lancer la commande d'activation d'un site et si celui-ci était bien activé, un message l'indiquera. Au contraire, si rien ne s'affiche s'est que le soucis venait bien de là et qu'il est à présent opérationnel.<br>
Exemple:
```bash
/etc/apache2/sites-available# a2ensite www.conf
Site www already enabled
```
* Erreur lors de la configuration des hôtes virtuels, ces erreurs sont fréquentes, c'est pourquoi il est important de bien vérifier les points suivant:
1. Le "ServerName" est correct.
2. Le "DocumentRoot" est bien le répertoire dans lequel se trouve le code du site dont on souhaite configurer l'hôte virtuel.
3. Le paramètre du "<Directory [chemin du répertoire]>" correspond au répertoire dans lequel on veut appliquer les directives présentes.
* Si le service refuse de se lancer correctement, c'est peut être parce que le port qu'il souhaite utiliser est déjà occupé. La commande "Netstat" peut alors être d'une grande utilité afin de détecter quel autre service utilise ce port.<br>
Par exemple, la commande `netstat -a` affiche toutes les connexions TCP actives et les ports TCP et UDP sur lesquels l'ordinateur écoute.<br>
Ou encore la commande `netstat -tlnp |grep :[numéro de port]` permet de déterminer le service qui écoute le port choisi.<br><br>
Ensuite, si on souhaite "tuer" un processus afin de libérer un port et de pouvoir le réallouer, on peut utiliser la commande `kill [numéro de port]`<br>

<br><br><br>

## Les éléments de configuration relatifs à la sécurité se trouvent sur la page dédiée du Wiki → [Sécurisation du service Web](https://github.com/CarlierLouis/AdminII-Projet-2022/wiki/S%C3%A9curisation-du-service-Web)

<br>

# → [Sources](https://github.com/CarlierLouis/AdminII-Projet-2022/wiki/Sources-li%C3%A9es-au-Web)