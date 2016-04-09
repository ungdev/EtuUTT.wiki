La première chose à faire avant de pouvoir développer sur le site étudiant est d'installer un environnement propre et pratique.

Chaque plateforme a sa manière de faire, mais nous allons aborder les méthodes les plus classiques pour installer le site étudiant sur votre machine afin que vous soyez apte à développer.

### Linux

Cette doc a été rédigée par un dev sous archlinux. Par conséquent, les commandes sont pour Archlinux, mais si vous commencez une installation sous une debian par exemple, nous vous prions de bien vouloir modifier ce wiki pour ajouter les versions debian des commandes données, car ce wiki devrait pouvoir supporter cette distribution.

#### Système
Afin de faciliter le développement, nous conseillons l'ajout d'un nom de domaine locale, pour rendre accéssible votre version de développement du site etu via une url du type `http://etuutt/`. Cela permettra de travailler sur ce projet, sans monopoliser le domaine `localhost`

Pour cela, modifiez le fichier `/etc/hosts`, et ajoutez y la ligne suivante

```
127.0.0.1       localhost.localdomain   etuutt
```

#### Seveur web

Le serveur web fait l'interface entre le navigateur du client et php. Il faut donc le configurer pour qu'il puisse écouter le client

Pour le moment, seule installation d'un serveur *Nginx* est documentée, mais n'hésitez pas à modifier ce wiki pour ajouter une configuration équivalente d'*Apache*.

##### Nginx

Installez et activez *Nginx*

```
pacman -S nginx
systemctl enable nginx
systemctl start nginx
```

### Windows 

### OSX