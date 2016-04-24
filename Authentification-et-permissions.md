Tout le système d'identification d'EtuUTT utilise le composant *Security* de Symfony. On utilise donc le système de *roles*.

Un Rôle est tout simplement une permission ou un groupe de permissions. L'avantage de ces rôles, c'est qu'on peut lui faire hériter d'autres rôles. Sur EtuUTT nous avons choisis de faire trois types de rôles :
* Les groupes de permissions : Administrateur, modérateur, etc.
* Les droits élémentaires : le droit de voir les photos d'argentique, le droit de les administrer, etc.
* Les rôles automatiques : Il sont générés automatiquement en fonction du type de compte.

Dans le code, on ne vérifiera donc que les rôles élémentaires et parfois les rôles automatiques. Si vous ajoutez une nouvelle fonctionnalité, il suffira d'ajouter un nouveau rôle.

### Attribuer un groupe de permission à un membre
Vous devez disposer du droit élémentaire `ROLE_CORE_ADMIN_ROLES` pour faire cela (il est donné par `ROLE_ADMIN`.

Rendez vous sur le profil du compte que vous souhaitez modifier. (en le recherchant sur le trombi par exemple). Puis cliquez sur le bouton *Modifier ses permissions*. Sur cette page vous pourrez attribuer des groupes de permissions en en cochant les cases, ou voir les droits élémentaires associés en cliquant sur le nom.

Vous pouvez aussi passer par la console pour sela avec les commandes `etu:users:set-admin` et `etu:users:grant`

### Vérifier les rôles de l'utilisateur dans le code
Pour vérifier si un utilisateur a le droit de faire quelque chose, il y a plusieurs méthodes en fonction de la situation.

#### Dans un contrôleur
Pour tester si l'utilisateur connecté dispose d'un droit :
```php
// Qui a le drooooit ?
if ($this->isGranted('ROLE_XXXXX')) {
    // Oui !
}
```

Sinon, si votre but est d'interdire totalement l'accès et de
* Rediriger vers la page de connexion si l'utilisateur n'est pas connecté
* Renvoyer à la page d'accueil avec un message d'erreur si l'utilisateur est connecté mais n'a pas le droit

Alors la fonction suivante est faite pour vous, et elle fait tout en une ligne :+1: 
```php
$this->denyAccessUnlessGranted('ROLE_XXXX'));
```

#### Dans un template
Dans un template twig, encore une fois, c'est très simple, il vous suffit de faire

```twig
{% if is_granted('ROLE_XXXX') %}
   Oui ! Tu as le droit de XXXX !
{% endif %}
```
#### Dans un service
La ça se complique ! Dans le fichier où vous avez enregistré votre service (`service.yml`), ajoutez le parametre `@security.authorization_checker`. Pour que ça ressemble à un truc comme ça :

```yaml
services:
    exemple_manager:
        class:     AppBundle\Exemple\ExempleManager
        arguments: ['@security.authorization_checker']
```

Ensuite dans le fichier de classe de votre service, ajoutez un attribut pour stocker `AutorizationChecker` et enregistré le au moment de la construction de l'objet.

Vous pourrez ensuite accéder à `$this->authorizationChecker->isGranted` pour vérifier les permissions.

```php
namespace AppBundle\Example;

use Symfony\Component\Security\Core\Authorization\AuthorizationCheckerInterface;

class ExampleManager
{
    protected $authorizationChecker;

    public function __construct(AuthorizationCheckerInterface $authorizationChecker)
    {
        $this->authorizationChecker = $authorizationChecker;
    }

    public function arbeit()
    {
        if ($this->authorizationChecker->isGranted('ROLE_NEWSLETTER_ADMIN')) {
            // oui
        }
    }
}
```

### Voir et modifier la hiérarchie des rôles

Sur EtuUTT en bas de la page [admin/users/permissions](http://etu.utt.fr/admin/users/permissions), vous pouvez voir la hiérarchie des roles. Cette hiérarchie fait en sorte que lorsqu'on est dans un *role de groupe* ou dans un *role automatique*, on hérite de toutes les permissions élémentaires qui y sont associés.

Pour modifier la hiérarchie des rôles, il faut modifier `app/config/security.yml`.

Notez que tout role créé **doit commencer par `ROLE_`** sinon il ne sera pas valide. (imposé par symfony)

Si vous souhaitez ajouter un nouveau rôle (que ce soit un groupe de permission ou un droit élémentaire), alors il vous suffit de l'ajouter au fichier `app/config/security.yml`. Puis ajouter sa description dans `src/Etu/Core/UserBundle/Resources/translations/messages.fr.yml` à la catégorie `user.admin.userRoles`.

Récupération des infos de l'utilisateur courant
-----------------------------------------------
Sur EtuUTT, il existe trois types d'utilisateurs :
* Les utilisateurs anonymes (non connectés)
* [Les utilisateurs classiques](Entité-User) (étudiants, membres de l'UTT, exterieurs, etc.)
* [Les organisations](Entité-Organization) (associations, clubs et élus).

Cette différence est très importante, car bien que ce sont tous des utilisateurs, et que pour les deux derniers, on accèdera à l'objet qui les représente de la même façon, l'objet ne comporte pas du tout les mêmes champs (il n'est pas stocké dans la même table de la BDD) et on ne peut donc pas les traiter de la même façon.

Il existes 3 roles automatiques concernant les types de comptes:
* `IS_AUTHENTICATED_FULLY` : Ce rôle spécial, permet de savoir si le visiteur **n'est pas** anonyme.
* `ROLE_USER` : Ce rôle est donné à tout compte `User`
* `ROLE_ORGA` : Ce rôle est donné à tout compte `Organization`

Une fois que vous savez que votre utilisateur est connecté en tant qu'un utilisateur ou une organisation, vous pouvez accéder à ses informations :

#### Dans un contrôleur
#### Dans un template
#### Dans un service



L'authentification
------------------

Il existe deux façon pour un utilisateur de se connecter : via le CAS ou par mot de passe.


Les permissions
---------------

EtuUTT et plus précisément le EtuUserBundle met en place un système de permissions simple
pour vérifier l'accès aux ressources.

### Vérification de permissions

Afin de vérifier qu'un utilisateur a une permission spécifique, il suffit d'utiliser la méthode
`hasPermission($permissionName)`.

**Note :** La méthode `hasPermission` existe dans l'entité `Organization` mais elle renvoit
toujours false (les associations n'ont pas de permission spécifique).

**Note :** La méthode `hasPermission` renvoit toujours true si l'utilisateur connecté est
administrateur global (`isAdmin == true`).

### Ajout de permissions

Pour ajouter une permission (ne fonctionne que sur une entité `User`) :

	``` php
	<?php
	$user->addPermission($permissionName);

	$em->persist($user);
	$em->flush();

### Suppression de permissions

Pour supprimer une permission (ne fonctionne que sur une entité `User`) :

	``` php
	<?php
	$user->removePermission($permissionName);

	$em->persist($user);
	$em->flush();

### Les permissions dans les modules

Vos modules peuvent bien évidemment mettre en place leurs propres permissions.
Cependant, afin de faciliter l'ajout de permissions en proposant un accès depuis
l'interface d'administration, il est intéressant de les déclarer auprès du
CoreBundle. Pour cela, votre module doit mettre en place un méthode
`getAvailablePermissions` renvoyant un tableau contenant les permissions
mises en place par le module.

Il existe deux types de permissions : celle activées par défaut et désactivables et
celle désactivées par défaut et activables. Par exemple, la permission `bug.add` est
active par défaut, car chaque utilisateur a par défaut la possibilité de commenter
un bug, mais la permission `bug.admin` est désactivée par défaut car réservée aux
administrateurs et aux développeurs.

La gestion des permissions de EtuUTT prend en compte ces deux possibilités au travers
de la classe `Etu\Core\CoreBundle\Framework\Definition\Permission` :

	``` php
	<?php
	use Etu\Core\CoreBundle\Framework\Definition\Permission;

	// ...

	public function getAvailablePermissions()
	{
		return array(
							// Nom           Active ou inactive par défaut       Description
			new Permission( 'bugs.add',      Permission::DEFAULT_ENABLED,        'Peut ajouter/commenter un bug'),
			new Permission( 'bugs.admin',    Permission::DEFAULT_DISABLED,       'Peut administrer les bugs'),
		);
	}
	```

De cette manière, dans l'interface d'administration, les administrateurs pourront
facilement ajouter/supprimer des permissions aux différents membres sans utiliser
la ligne de commande et sans chercher dans le code.

### Les permissions d'associations

Afin de donner des droits aux membres sur les différentes associations, il existe
des *permissions d'associations*. Ces permissions sont une liste des possibilités
à restreindre de chaque associations (accès au dailymail, envoit de notifications,
etc.).

Elles se définissent de la même manière que les permissions classiques exceptés
qu'elles utilisent la classe OrgaPermission :

	``` php
	<?php
	use Etu\Core\CoreBundle\Framework\Definition\OrgaPermission;

	// ...

	public function getAvailablePermissions()
	{
		return array(
							    // Nom                 Description
			new OrgaPermission( 'dailymail.send',      'Peut modifier le dailymail de l\'association'),
		);
	}
	```

Chaque association aura ensuite la possibilité de donner cette permission à ses
membres au travers de l'interface d'administration.
