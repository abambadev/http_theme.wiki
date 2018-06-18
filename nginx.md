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
     2.1-Avantages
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
* configuration simple et sa faible consommation de ressources.
     2.2-Inconvenients

###  3-Installation et Configuration

<b>>>Installation sous Windows</b><br/>
Téléchargeons Nginx et plaçons le dans un dossier de notre choix (D:\Nginx par exemple)
Afin de spécifier le "DocumentRoot" voulu (répertoire racine des fichiers Web),
Il faut modifier le fichier nginx/conf/nginx.conf afin que la section server (listen 80) possède l'emplacement
voulu. <br/>
<b>location / {<br/>
root D:\gitlocal\web; # <-- ligne modifiée<br/>
index index.html index.htm;<br/>
}</b><br/>
 <b>>>Configuration sous Windows</b><br/>
Il faut tout d’abord télécharger et installer PHP.
Ensuite, rééditer le fichier nginx.conf et modifier les lignes en commentaires qui sont en rapport avec PHP
FastCGI.<br/>
Démarrer PHP et Nginx pour terminer
 Installation sous Linux
1. Avant tout manipulation, il faut se loger en utilisateur root
1.  Sous Debian Weezy, pour avoir la dernière version stable de Nginx il faut d’abord ajouter les sources du
1. dépôt DotDeb et ensuite récupérer la clé pour accéder au dépôt
1.  Et y ajouter les lignes suivantes :
1.  Récupération de la clé de dépôt
1.  Nous pouvons ensuite installer Nginx : commande d’installation en linux
1.  Démarrage de Nginx
1. La page de démarrage de Nginx se trouve dans le dossier /usr/share/nginx/html<br/>
 Configuration sous Linux
La configuration de Nginx est morcelée en plusieurs fichiers qui se situent tous dans le dossier /etc/nginx :
- Le fichier nginx.conf contient la configuration générale
- Le fichier conf.d/.conf (ou sites-enabled/.conf) contient la configuration des différents ‘‘servers’’
