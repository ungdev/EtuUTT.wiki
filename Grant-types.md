Pour accéder à l'API, il faut vous identifier voire même identifier l'utilisateur
connecté pour accéder à ses données. Il vous faut donc utiliser OAuth, comme nous l'avons
vu précédemment. Or, il existe plusieurs manière de s'authentifier avec OAuth : ces
méthodes s'appellent les ``grant_types``.

Le but de chacun de ces ``grant_type`` est d'obtenir un ``access_token``, un token d'accès à
l'API. Selon ce dont vous avez besoin dans votre application, vous devrez générer cet
``access_token`` différemment.