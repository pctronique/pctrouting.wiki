## Comment l'utiliser (img, css, lien) ?

Vous devez utiliser la classe "RouteMain" : 

`$routeMain = new RouteMain();`

### Pour insérer une image ou css sur la page : 

Vous devez entrer un chemin relatif du fichier à partir de la page principale qui utilise le routage.

Exemple : Si vous placez le css dans un dossier du nom "css", il faudra entrer le chemin "css/style.css".

`$css = $routeMain->pathFile("style.css");`

`$img = $routeMain->pathFile("image.png");`

### Pour insérer un lien : 

Vous devez entrer un chemin relatif du lien à partir de la page principale qui utilise le routage.

`$lien = $routeMain->path("page1/item1");`

Le programme va créer le chemin d'accès au fichier, pour que celui-ci soit toujours visible. Qu'il est ou non un routage des pages.

### Exemple d'affichage avec le routage : 

![exemple 3 routage page](https://pctronique.github.io/pctrouting/doc/Screenshot_20240205_093241.png)

### Exemple d'affichage sans le routage : 

![exemple 3 non routage de la page](https://pctronique.github.io/pctrouting/doc/Screenshot_20240205_093418.png)
