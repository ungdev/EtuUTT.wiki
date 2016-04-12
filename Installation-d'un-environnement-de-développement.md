La première chose à faire avant de pouvoir développer sur le site étudiant est d'installer un environnement propre et pratique. Attention, cette page décris un environnement de développement et non un environnement de production. Merci donc de ne pas l'utiliser lors du déploiement du site, car cette installation ,'est ni sécurisée, ni optimisée.

### Linux, Nginx, PHP7-FPM, MySQL

Les distributions Linux supportés par cette documentation sont *Debian 8* et *Archlinux*. Nous avons fait le choix d'utiliser cette configuration pour développer ce projet, mais si vous en faites un autre, pensez à modifier cette page pour ajouter votre environnement de développement.

#### Système
Afin de faciliter le développement, nous conseillons l'ajout d'un nom de domaine locale, pour rendre accessible votre version de développement du site etu via une url du type `http://etuutt/`. Cela permettra de travailler sur ce projet, sans monopoliser le domaine `localhost`

Pour cela, modifiez le fichier `/etc/hosts`, et ajoutez y la ligne suivante

```
127.0.0.1       localhost.localdomain   etuutt
```

Ajoutez aussi l'utilisateur qui va coder au groupe `www-data`. Cela vous permettra de modifier les sources du site sans avoir de problèmes de droits.

```sh
sudo useradd -r www-data # Création du groupe et de l'utilisateur s'il n'existe pas déjà (Archlinux)
sudo usermod -aG www-data [USERNAME] # Remplacez [USERNAME] par votre username
```

#### Nginx, le seveur web

* Installation
```sh
# Debian
sudo apt-get install nginx
# Archlinux
sudo pacman -S nginx
```
* Lancer *Nginx* au démarrage de votre système
```sh
sudo systemctl enable nginx
sudo systemctl start nginx
```
* **Sur Archlinux :** il faut préciser sous quel utilisateur sera lancé nginx
```sh
sudo nano /etc/nginx/nginx.conf
# Remplacez la ligne contenant `user` par
user www-data www-data
```

* **Sur Archlinux :** il faut ajouter manuellement le dossier de `/etc/nginx/conf.d`
```sh
sudo nano /etc/nginx/nginx.conf
# Ajoutez `include conf.d/*.conf;` à la fin du bloc `http{}`
sudo mkdir /etc/nginx/conf.d
```

* Ajoutez le fichier `/etc/nginx/conf.d/etuutt.conf` avec le contenu suivant

```
server {
    listen 80;
    server_name etuutt;
    root /var/www/etuutt/web;

    location / {
        try_files $uri /app.php$is_args$args;
    }

    location ~ ^/(app_dev|config)\.php(/|$) {
        fastcgi_pass unix:/var/run/php-etuutt.sock;
        fastcgi_split_path_info ^(.+\.php)(/.*)$;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        fastcgi_param DOCUMENT_ROOT $realpath_root;
    }
}
```

* Redémarrage de *Nginx*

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