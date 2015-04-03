# Todo

Pour nettoyer les fichiers modifiés/ajoutés et etre au dernier commit sur la branche `master`, dans la ligne de commande executez :  

`git reset --hard && git clean -fd && git checkout master`

1. Modifiez le contenu de la page cv cf. template `pages/cv.html.twig`, ajoutez un "lorem ipsum" ou n'importe quel contenu text/html dans le block `contenu`

2.  Ajoutez une route "/goodies" à votre application

Dans `src/routes.php`, dupliquez le code du "contrôleur" de la page CV :  

```php
$app->get('/mon-cv', function () use ($app) {
    return $app['twig']->render('pages/cv.html.twig');
})->bind('cv');
```

Changez la route `/mon-cv` en `/goodies`  

Créez le template `pages/goodies.html.twig` en s'inspirant de `pages/cv.html.twig` (n'oubliez pas de changer le nom du template et le "binding" (i.e. `->bind('cv')`) dans le contrôleur que vous venez de créer.  
Mettez le contenu que vous voulez dans le template 'pages/goodies.html.twig'

3. Passez un tableau à la vue

Dans le contrôleur que vous avez créer, ajoutez un tableau que vous passez en paramètre à la "vue"  

Ex.:  

```php
    $goodies = [
        "Stickers",
        "T-shirts",
        "what else ?"
    ];
```

4. affichez les éléments dans la vue

à l'aide de la boucle for de twig (cf. doc. http://twig.sensiolabs.org/doc/tags/for.html)


