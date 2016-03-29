Toutes les URL de données publiques sont préfixées de ``/api/public``, par exemple :

    .. code:: text

        /api/public/users
        /api/public/orgas


Il existe de nombreuses données publiques mises à disposition des étudiants par l'UTT,
principalement concernant ses étudiants et son personnel (via l'annuaire *LDAP*).
Cependant, cet accès est limité à l'intérieur de l'UTT et ne permet donc pas de
développer aisément des applications ou des sites internet en les utilisant.

L'API d'EtuUTT résoud ce problème en proposant ces données et d'autres récoltées à partir
des étudiants eux-même directement à travers OAuth.

Ces données publiques sont en lecture seule (vous ne pouvez y accéder que par la méthode *GET*)
et ne requierent aucun scope spécial.