<h1 style"text-align:center">SERVEUR NGINX</h1>

###  1-Definition
Le logiciel de serveur NGINX, développé par le programmeur Igor Sysoev, a été distribué en 2004. L’attention
était à l’époque centrée sur le besoin d’un serveur de haute performance, pouvant servir simultanément autant de
clients Web que possible, et qui ne soit pas trop gourmand en ressources.
Etant donné la propagation croissante de son serveur Web, NGINX a depuis développé, en parallèle de la version
libre gratuite, une version payante nommée NGINX Plus avec une assistance intégrée et des fonctionnalités
supplémentaires comme un <b>équilibreur de charge</b>, ou <b>load balancer</b> (serveur/know-how/load-balancer-repartitionde-charge-sur-un-serveur/)
en anglais. NGINX présente, tout comme Apache, une interface modulaire.
Cela signifie que différentes fonctions sont proposées sur les modules correspondants, que les administrateurs
choisissent d’activer ou non.<br/>
Vous avez par exemple le choix entre ces différentes fonctionnalités :
1. Application Acceleration (accélération de l’application) : permet un chargement plus rapide des contenus.
1.  Reverse Proxying (proxy inverse) : permet d’utiliser NGINX comme proxy inverse (http, TCP, UDP) pour
1. l’accélération des chargements Web ou l’utilisation d’un proxy email (IMAP, POP3, SMTP).
1.  Chiffrement TLS : permet un échange de données sécurisé.
1.  Gestion de la bande passante : associe la bande passante optimale pour chaque service proposé.
1.  Load Balancing (équilibreur de charge) : répartit les demandes de manière à décharger le serveur principal.
1.  Videostreaming (streaming vidéo) : offre une haute performance pour le streaming de fichiers MP4 et FLV
###  2-Avantages et Inconvenients
     ### 2.1-Avantages
 Gère un grand nombre de connexions simultanées. Nginx traite plus de 10000 connexions simultanées
alors qu’Apache n’est limité qu’à seulement 256 connexions simultanées.
*  Extrêmement rapide grâce au pattern REACTOR
*  Léger grâce à son modèle Thread Driven
*  Configuration plus facile que celle d’Apache car seuls les paramètres utiles sont disponibles
*  Un serveur proxy inverse pour le protocole HTTP, HTTPS, SMTP, POP3 et IMAP
*  Un équilibreur de charge et un cache HTTP
*  Un proxy de frontend pour Apache et d'autres serveurs Web, exemple la combinaison entre la flexibilité
* d'Apache et la bonne performance de contenu statique de NGINX
*  NGINX est connu pour sa haute performance, sa stabilité, son riche ensemble de fonctionnalités, sa
* configuration simple et sa faible consommation de ressources.<br/>
     ### 2.1-Inconvenients
*  Moins configurable qu’Apache
*  Fonctionnalités limités - Impossibilité de rajouter des modules via ligne de commande.
* Il faut nécessairement recompiler Nginx pour avoir les modules souhaités
*  Un hébergement partagé de domaines protégés par un mot de passe ou attribué en interne peut être difficile à réaliser.
*  Les réécritures (rewriting) que cela implique ne peuvent qu’être mises dans le dossier principal de configuration et le serveur doit être relancé par la suite.
*  Des erreurs peuvent avoir des conséquences sur tous les acteurs d’un hébergement partagé. Alors qu’un serveur Apache apporte quant à lui un avantage non négligeable, celui d’attribuer des fichiers .htaccess individuels séparés.
###  3-Installation et Configuration
### 3.1 Windows
<b>>>Installation sous Windows</b><br/><br/>
Téléchargeons Nginx et plaçons le dans un dossier de notre choix (D:\Nginx par exemple)
Afin de spécifier le "DocumentRoot" voulu (répertoire racine des fichiers Web),
Il faut modifier le fichier nginx/conf/nginx.conf afin que la section server (listen 80) possède l'emplacement
voulu. <br/>
<b>location / {<br/>
root D:\gitlocal\web; # <-- ligne modifiée<br/>
index index.html index.htm;<br/>
}</b><br/><br/>
 <b>>>Configuration sous Windows</b><br/><br/>
Il faut tout d’abord télécharger et installer PHP.
Ensuite, rééditer le fichier nginx.conf et modifier les lignes en commentaires qui sont en rapport avec PHP
FastCGI.<br/>
<b>location ~ \.php$ {<br/>
root D:\gitlocal\web; # <-- Ligne modifiée<br/>
fastcgi_pass 127.0.0.1:9123;<br/>
fastcgi_index index.php;<br/>
fastcgi_param SCRIPT_FILENAME /scripts$fastcgi_script_name;<br/>
include fastcgi.conf; # <-- Ligne modifiée<br/>
}</b>
<br/>
Démarrer PHP et Nginx pour terminer<br/>
### 3.2-Linux
 <b>>>Installation sous Linux<b/><br/><br/>
 Avant tout manipulation, il faut se loger en utilisateur root
1.  Sous Debian Weezy, pour avoir la dernière version stable de Nginx il faut d’abord ajouter les sources du
 dépôt DotDeb et ensuite récupérer la clé pour accéder au dépôt
<br/><b>$ vim /etc/apt/sources.list</b><br/>
1.  Et y ajouter les lignes suivantes :
<br/><b>Dev http://packages.dotdeb.org wheezy all
<br/>Dev-src http://packages.dotdeb.whezzy all</b><br/>
1.  Récupération de la clé de dépôt
<br/><b>$ wget http://www.dotdeb.org/dotdeb.gpg
<br/>$ cat dotdeb.gpg | sudo apt-key add -</b><br/>
1.  Nous pouvons ensuite installer Nginx : commande d’installation en linux
<br/><b>$ apt-get update
<br/>$ apt-get install nginx</b><br/>
1.  Démarrage de Nginx
<br/><b>$ service nginx start</b><br/>
1. La page de démarrage de Nginx se trouve dans le dossier <b>/usr/share/nginx/html</b>.<br/><br/>
 <b>>>Configuration sous Linux<b/><br/><br/>
La configuration de Nginx est morcelée en plusieurs fichiers qui se situent tous dans le dossier /etc/nginx :
- Le fichier <b>nginx.conf</b> contient la configuration générale
- Le fichier <b>conf.d/*.conf</b> (ou <b>sites-enabled/.conf</b>) contient la configuration des différents ‘‘servers’’
