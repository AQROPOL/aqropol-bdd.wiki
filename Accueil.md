# AQROPOL : Serveur et base de données
Ce dépôt Git contient la partie serveur et base de données du projet AQROPOL.
## Serveur
Le serveur utilisé est [Apache2](https://httpd.apache.org/). Il est _théoriquement_ possible de le remplacer par un autre serveur PHP, à condition de se passer ou de pouvoir y transposer les fonctionnalités du fichier [`.htaccess`](https://github.com/AQROPOL/aqropol-bdd/blob/master/www/API/v2/.htaccess).
## Base de données
Le gestionnaire de base de données utilisé est [MySQL](https://www.mysql.com/fr/). Il est _théoriquement_ possible de la remplacer par un autre gestionnaire de base de données SQL, à condition que la syntaxe des requêtes SQL soit compatibles et qu'il soit pris en charge par l'objet [PDO](http://php.net/manual/fr/class.pdo.php) de PHP.