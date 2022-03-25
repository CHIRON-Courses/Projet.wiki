# Introduction

Nous nous apprêtons à en découvrir davantage sur le langage PHP, je vous invite à le faire en visant des objectifs
fonctionnels.

> Alors ce cours n'est pas à proprement parler un cours. Il s'agit plutôt d'une mise en pratique, dans un cadre
> structuré, les connaissances acquises d'un cours.
>
> De la même manière que sont les Mini-TPs pour les chapitres, ce **Projet fil rouge** viendra confirmer les
> connaissances abordées de l'intégralité d'un cours dans un projet concret.

De ce fait, nous allons développer un projet que vous pourrez continuer à faire évoluer par la suite, au fur et à mesure
de votre apprentissage du langage PHP.

Pour cela, nous serons amenés à utiliser plusieurs outils :

## [Git](https://git-scm.com/)

Git est un logiciel de versioning, open source et gratuit.

----------

## [include](https://www.php.net/manual/fr/function.include.php)

L'instruction de langage `include` inclut et exécute le fichier spécifié. Il ne possède pas de valeur de retour et en
cas de fichier non trouvé il déclenche un `warning`.

Les variables sont disponibles dans le fichier inclut.

```php
include './../library/article_sql.php';
```

L'instruction du langage `require` est similaire, mais il possède une valeur de retour et provoque une `fatal error` si
le fichier n'est pas trouvé.

----------

## [Composer](https://getcomposer.org/)

Composer est le package manager pour écosystème PHP, les packages installables reposent sur le site associé
[Packagist](https://packagist.org/).

Il sera utile pour installer des dépendances comme une librairie, un framework, pour initialiser un projet afin que sa
version de PHP soit explicite ou encore pour charger vos classes...