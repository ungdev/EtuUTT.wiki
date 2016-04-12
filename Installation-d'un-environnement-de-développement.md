La première chose à faire avant de pouvoir développer sur le site étudiant est d'installer un environnement propre et pratique. Attention, cette page décris un environnement de développement et non un environnement de production. Merci donc de ne pas l'utiliser lors du déploiement du site, car cette installation ,'est ni sécurisée, ni optimisée.

Nous documentons deux types d'installations sur linux :
* Une très classique constitué d'un Debian et d'Apache comme serveur web
* Une plus atypique avec Archlinux comme OS et Nginx comme serveur web

On espère que vous trouverez votre bonheur peu importe votre installation (Oui, vous avez le droit d'utiliser Nginx sur Debian :wink:). Si vous faites une installation sur Windows ou mac, nous vous encourageons à compléter cette documentation pour présenter la façon dont vous installer le site etu.

### Linux, Debian, Apache, Php7, MySQL

### Linux, Archlinux, Nginx, PHP7-FPM, MariaDB

#### Système
Afin de faciliter le développement, nous conseillons l'ajout d'un nom de domaine locale, pour rendre accessible votre version de développement du site etu via une url du type `http://etuutt/`. Cela permettra de travailler sur ce projet, sans monopoliser le domaine `localhost`.

Pour cela, modifiez le fichier `/etc/hosts`, et ajoutez y la ligne suivante

```
127.0.0.1       localhost.localdomain   etuutt
127.0.0.1       localhost.localdomain   phpmyadmin
```

Nous avons aussi ajouté une ligne pour *PhpMyAdmin*, si vous ne souhaitez pas l'installer, vous pouvez ne pas la mettre.

Ajoutez aussi l'utilisateur qui va coder au groupe `http`. Cela vous permettra de modifier les sources du site sans avoir de problèmes de droits.

```sh
sudo usermod -aG http [USERNAME] # Remplacez [USERNAME] par votre username
```

#### Nginx, le seveur web

```sh
sudo pacman -S nginx
sudo systemctl enable nginx
sudo systemctl start nginx
```

Il faut préciser sous quel utilisateur sera lancé nginx. Modifiez le fichier `/etc/nginx/nginx.conf`. Remplacez la ligne contenant `user` par
```
user http http
```

Afin d'avoir une installation plus propre pouvant contenir plusieurs *sites virtuels* (phpmyadmin et le site etu), nous ajoutons le dossier `/etc/nginx/conf.d` aux fichiers de conf de nginx.

```sh
sudo mkdir /etc/nginx/conf.d
```

Modifiez le fichier `/etc/nginx/nginx.conf` et ajoutez la ligne suivante à la fin du bloc `http{}`

```
include conf.d/*.conf;` 
```

Créez le fichier `/etc/nginx/conf.d/etuutt.conf` avec le contenu suivant

```
server {
    listen 80;
    server_name etuutt;
    root /var/www/etuutt/web;

    location / {
        try_files $uri /app.php$is_args$args;
    }
    location ~ ^/(app_dev|config)\.php(/|$) {
        fastcgi_pass unix:/var/run/php-fpm/php-fpm.sock;
        fastcgi_split_path_info ^(.+\.php)(/.*)$;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME  $realpath_root$fastcgi_script_name;
        fastcgi_param DOCUMENT_ROOT $realpath_root;
    }
}
```

Relancez *Nginx*

```
sudo systemctl restart nginx
```

S'il n'y a pas d'erreurs lors du redémarrage d'*Nginx*, alors nous pouvons passer à la suite !

#### PHP7

* Installation de PHP 7

**Sur Debian :** Suivez les instructions disponibles [ici](https://memo-linux.com/debian-8-installer-php7-simplement-avec-les-depots-dotdeb). Puis exécutez la commande suivante
```sh
sudo apt-get install php7.0-fpm php7.0
sudo systemctl enable php7.0-fpm
sudo systemctl start php7.0-fpm
```

**Sur Archlinux :** Exécutez la commande suivante
```sh
sudo pacman -S php-fpm php php-mcrypt
suod systemctl enable php-fpm
sudo systemctl start php-fpm
```

* Activation des modules

**Sur Debian :** Modifiez le fichier ` /etc/php7.0/fpm/php.ini`
**Sur Archlinux :** Modifiez le fichier `/etc/php/php.ini`

Décommettez-y les lignes suviantes :
```
extension=mcrypt.so
```

* Configuration du domaine virtuel

**Sur Debian :** Créez et modifiez le fichier `/etc/php7.0/fpm/pool.d/etuutt.conf`
**Sur Archlinux :** Créez et modifiez le fichier `/etc/php/php-fpm.d/etuutt.conf`

Mettez-y le contenu suivant:
```
[etuutt]

user = www-data
group = www-data

listen = /var/run/php-etuutt.sock

listen.owner = www-data
listen.group = www-data

pm = ondemand
pm.max_children = 5
pm.process_idle_timeout = 10s

request_terminate_timeout = 35
```

* Redémarrage de *PHP-FPM*

```
# Debian
sudo systemctl restart php7.0-fpm
# Archlinux
sudo systemctl restart php-fpm
```

S'il n'y a pas d'erreurs lors du redémarrage de *php-fpm*, alors nous pouvons passer à la suite !

#### MySQL (ou MariaDB)

* Installation de Mysql

```
# Debian
 sudo apt-get install mysql-server mysql-client

# Archlinux
sudo pacman -S mariadb
sudo mysql_install_db --user=mysql --basedir=/usr --datadir=/var/lib/mysql
```

* Démarrage du serveur MySQL

```
# Debian
sudo systemctl enable mysql
sudo systemctl start mysql

# Archlinux
sudo systemctl enable mysqld
sudo systemctl start mysqld
```
#### PhpMyAdmin (facultatif)
PhpMyAdmin permet de modifier directement votre base de donnée depuis une interface web. Ce n'est pas nécessaire pour développer sur le site etu, mais c'est très utile d'avoir un client comme celui là.

* Installation

```
# Debian
sudo apt-get install phpmyadmin

# Archlinux
sudo pacman -S phpmyadmin
```

Créez les fichiers suivants

* `/etc/nginx/conf.d/phpmyadmin.conf`
```
server {
    listen 80;
    server_name phpmyadmin;
    root /usr/share/webapps/phpMyAdmin;
    index index.php;

    location ~* \.php$ 
    {
        fastcgi_pass unix:/var/run/php-fpm.sock;
        fastcgi_index index.php;
        fastcgi_split_path_info ^(.+\.php)(.*)$;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME  $realpath_root$fastcgi_script_name;
    }
}
*


#### Composer
Composer nous permet de gérer les dépendances du site etu et de les télécharger automatiquement. Ils nous faut donc l'installer.

```
# Debian
cd /usr/src
sudo apt-get install curl php5-cli
curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer

# Archlinux
sudo pacman -S php-composer
```

#### Bower
Bower gère les assets comme les scripts javascript qui seront envoyés au client.

```
# Debian
curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo npm install -g bower

# Archlinux
sudo pacman -S bower
```



#### EtuUTT

* Récupération du code source

Installez `git` si nécessaire puis exécutez les commandes suivantes
```sh
sudo mkdir -p /var/www
cd /var/www
sudo git clone https://github.com/ungdev/EtuUTT.git etuutt
sudo chown -R www-data:www-data /var/www
sudo chmod g+rw -R /var/www
```

* Installation des dépendances

```sh
cd /var/www/etuutt
composer install
bower install
```

Si vous avez des problèmes de droits, redémarrez puis vérifiez à l'aide de la commande `groups` que vous faites bien partie du groupe `www-data`. Si ce n'est pas le cas, regardez la partie *Système* de cette doc.