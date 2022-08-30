> ### _Carlier Louis_

# Introduction

Les vulnérabilités liées à un site et à un service web sont nombreuses et il est important d'établir certaines protections et sécurisations liées à ceux-ci. 

Ici, premièrement je vais mettre en place un certificat SSL pour nos 2 sites afin d'appliquer une couche de chiffrement afin de protéger les données échangées des interceptions illicites. Cela permet également d'assurer l'intégrité de nos données et de protéger nos sites contre les attaques de type MITM (man in the middle).

Ensuite, il va falloir respecter certaines choses au niveau de notre code PHP afin d'empêcher les injections SQL (Une attaque qui permet d'injecter dans la requête SQL en cours un morceau de requête non prévu par le système).

De plus, une sécurisation doit être mise en place afin d'empêcher le Cross-Site Scripting (une faille de sécurité permettant d'injecter du contenu dans une page, provoquant ainsi des actions sur les navigateurs web visitant la page).

Pour finir, nous pouvons également citer les attaques DDoS (attaque par déni de service) où le but est de rendre indisponible de service attaqué, ainsi que les attaques par brute force où l'attaquant va tester une à une, toutes les combinaisons possibles.

 
# Dépôt GitHub

Une des premières erreurs récurrentes lorsqu'on travaille avec un repository public comme c'est le cas ici, est de laisser de données sensibles (typiquement des identifiants de base de données pour notre cas) dans le code source disponible.

C'est pourquoi ces données ont été remplacées par des valeurs génériques:

![image](https://user-images.githubusercontent.com/63374771/186387895-9c5bf1ca-4cbc-470d-bec6-59faa88199ef.png)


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

Si tout s'est déroulé correctement, le certificat devrait être appliqué et considéré comme valide sur les 2 sites:

![image](https://user-images.githubusercontent.com/63374771/186389047-06dff1cf-a521-42b2-ac99-fb8ba99f6968.png)


# Protection contre les injections SQL

Le site de b2b établit une connexion avec notre base de données et nous avons depuis celui-ci la possibilité d'ajouter de nouveaux jouets à la db. C'est pourquoi les risques liés à une attaque par injection SQL ne sont pas négliger.

Quelque soit la base de données utilisée, une bonne façon d'éviter les menaces liées aux injections SQL est de séparer les données de SQL. De cette manière, les données restent des données et ne seront jamais interprétées comme des commandes.

L'instruction ```prepare``` est très utiles afin de contourner les injections SQL, car les valeurs des paramètres, qui sont transmises ultérieurement à l'aide d'un protocole différent, n'ont pas besoin d'être correctement échappées. Si le modèle d'instruction d'origine n'est pas dérivé d'une entrée externe, l'injection SQL ne peut pas se produire.


Partie du code du fichier _index.php_ concernée:

```bash
# Boucle permettant l'affichage en "liste" des différents jouets présents dans la base de données.
while ($row = mysqli_fetch_array($affichage)) {
echo $row['id'] . ': ' . $row['nom'] . ' ' . $row['prix'] . ' <br />';
}
        
# Condition permettant lors du "submit" du boutton du formulaire html en dessous, d'envoyer les données rentrées dans ce formulaire dans la base de données.
if (isset($_POST['submit'])) {
     
$nom = $_POST["nom"];      # Définit les variables en fonction des valeurs rentrées pour nom et prix dans le formulaire avec la méthode POST.
$prix = $_POST["prix"]; 
      
$sql = "INSERT INTO jouets (nom, prix) VALUES (?,?)";     # Directive sql permettant d'insérer un nouvel élément dans la table "jouets" de la base de données.
$stmt= $db->prepare($sql);
$stmt->bind_param("si", $nom, $prix);                     # Le premier paramètre de "bind_param()" ici "si" permet de spécifier le type de chacune des variables(s = string, i = integer).   
$stmt->execute();					  # Exécution de la dirctive sql.
            
} 
```

# Protection contre le Cross-Site Scripting

Afin de prévenir le Cross-Site Scripting, j'ai activé la protection X-XSS dans la configuration de apache.

Le fichier de configuration global de Apache se trouve ici: ```/etc/apache2/apache2.conf```.

Avant de modifier la configuration, il faut s'assurer que le "mod_headers" soit bien activé, pour cela il faut utiliser la commande ```a2enmod headers```. 

Chose faite, on ajoute l'en-tête "X-XSS-Protection" et on met sa valeur à 1 et on met également le "mode" en mode "block":

```bash
# Ajout du Header de sécurité
<IfModule mod_headers.c>
    # Protection contre les attaques XSS 
    Header set X-XSS-Protection "1; mode=block"
</IfModule>
```

Si une attaque de Cross-Site Scripting est détectée, le navigateur nettoiera la page et empêchera également le rendu de la page.

Après cela, on redémarre le service afin d'appliquer les modifications: ```service apache2 reload```.

# Protection du serveur contre les attaques par brute force

Fail2Ban est un petit utilitaire qui permet de configurer le pare-feu iptables à la volée et qui analyse les logs de divers services.

On lui défini une liste de règles qui vont lui permettre de détecter si quelqu’un tente de bruteforcer le SSH.

Premièrement, il faut installer fail2ban sur le VPS, on utilise pour cela la commande ```sudo apt install fail2ban```.

Le fichier de configuration global ```/etc/fail2ban/fail2ban.conf``` ne contient pas grand chose à modifier.

Ici, la configuration est simple et on active seulement les "jails" par default dans le fichier ```/etc/fail2ban/jail.d/defaults-debian.conf```:

```bash
[sshd]
enabled = true

[sshd-ddos]
enabled = true

[recidive]
enabled = true

[apache]
enabled = true
```

Les commandes de base de Fail2Ban sont simples: ```fail2ban2-client``` suivi de ```start, reload, stop, status, ping, help```. 

<br>

Le logging est une partie importante de Fail2Ban, car sans logs, l’outil ne pourrait pas fonctionner.

Fail2Ban génére lui-même ses logs voici quelques commandes intéressantes: ```fail2ban2-client``` suivi de  ```get logtarget``` qui retourne le chemin du fichier de log, ```set loglevel``` qui défini le niveau de logging, ```get loglevel``` qui retourne le niveau de logging et ```set logtarget``` qui définit la cible des logs. 

<br>

# → [Sources](https://github.com/CarlierLouis/AdminII-Projet-2022/wiki/Sources-li%C3%A9es-au-Web)


