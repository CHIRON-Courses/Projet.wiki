# Routing

Maintenant que le projet est bien avancé avec l'affichage de plusieurs pages distinctes. Nous allons implémenter un
`router` afin de gérer de manière plus efficace le projet.

## Refactoring

Pour cela nous devrons revoir une bonne partie du code du projet. Nous allons suivre comme organisation de projet celle
du cadre applicatif Symfony qui sera étudié plus tard en prenant quelques libertés.

----------

## Modèle-Vue-Contrôleur

**Modèle-Vue-Contrôleur** ou **MVC** est un motif d'architecture logicielle destiné aux interfaces graphiques lancé en
1978 et très populaire pour les applications web. Le motif est composé de trois types de modules ayant trois
responsabilités différentes : les modèles, les vues et les contrôleurs.

- Un modèle (Model) contient les données à afficher.
- Une vue (View) contient la présentation de l'interface graphique.
- Un contrôleur (Controller) contient la logique concernant les actions effectuées par l'utilisateur.

Ce motif est utilisé par de nombreux frameworks pour applications web tels que Ruby on Rails, Symfony, Laravel ou
AngularJS.

----------

### Structure

Et nous allons commencer par revoir la structure du projet.

    project-name/
    |
    ├─ config/
    ├─ public/
    ├─ src/
    |   |
    |   ├─ Controller/
    |   ├─ Model/
    |   └─ DAO/
    |
    └─ view/

Comme vous le constatez il n'est pas possible par défaut d'obtenir des url personnalisées. Ainsi vous exposez le nom de
vos scripts et êtes limités pour fournir des url user friendly ce qui est une mauvaise pratique.

> Que vous utilisiez l'une ou l'autre des exécutions il nous faut activer la réécriture d'URL, c'est-à-dire le fait de
> pouvoir avoir l'url [http://localhost/user/2](http://localhost/user/2) et qu'on ne tombe pas sur une page objet non
> trouvé. En PHP toutes les url doivent exécuter votre script principal, votre index.php situé à la racine de votre
> dossier public. C'est le point d'entré de votre programme.

----------

## [Composer](https://getcomposer.org/)

### Composer init

La commande `init` permet d'initialiser un projet en créant le `composer.json` de manière interactive. Une série de
questions seront posées dans le terminal avec, pour certains d'entre eux, une valeur par défaut proposée.

### Composer require

La commande `require` permet d'ajouter de nouveaux packages au `composer.json`.

#### L'option --dev

Si un package n'est utile que pendant la phase de développement du projet, alors l'option `--dev` doit être utilisé.
Ainsi, lorsque le projet passera en production, cela permettra d'omettre les packages non-nécessaires.

### Composer dump-autoload

Si vous avez besoin de mettre à jour l'`autoloader`, parce que vous avez rajouté un nouveau chemin dans le
`composer.json` suites à la création de nouvelles classes dans un dossier spécifique, alors vous pouvez utiliser
la commande `dump-autoload` ou `dumpautoload`.

### Composer install

La bonne pratique demande à ne pas versionner le dossier `vendor` par un `VCS`. Dès lors, lorsque qu'une personne ou
vous souhaitez récupérer le projet pour continuer son développement, le dossier `vendor` sera manquant. La commande
`install` ira lire le fichier `composer.json` et installer les dépendances requises dans le dossier `vendor`.

#### L'option -no-dev

Dans le cas d'une mise en production du projet, il est important de ne pas installer les dépendances qui étaient utiles
lors de son développement. Pour cela, l'option `-no-dev` spécifiera à composer de ne pas lire la partie `require-dev` du
`composer.json`.

----------

## Front controller

**Front controller** est un motif d'architecture logicielle qui est lié à la conception d'applications web. C'est un
contrôleur qui gère toutes les requêtes HTTP d'un site web, qui est une structure utile pour les développeurs
d'applications web pour obtenir une flexibilité et une réutilisation sans redondance de code.

----------

### .htaccess

Pour remédier à cela nous allons, dans un fichier, donner des directives au server apache. Le fichier `.htaccess`
contient ces directives.

```
# Deny access to the .htaccess file and will trigger a 403 status code
<Files .htaccess>
    order allow,deny
    deny from all
</Files>
#Turn RewriteEngine to On
RewriteEngine On
#Deliver static file
RewriteCond %{REQUEST_FILENAME} -f
RewriteRule ^ - [L]
#Trigger index.php and add query string append flag
RewriteRule ^(.*)$ index.php [QSA,L]
```

Ce fichier donne les directives suivantes :

- Interdit sa consultation.
- Active le write engine.
- Permet que les fichiers présents sur disque soit délivrés.
- Réécrit toutes les url vers le fichier index.php en lui passant les paramètres d'url s'ils sont présents.
