# Gestionnaire de rendu

Le gestionnaire de rendu, appelé `Renderer`, permet, grâce aux fonctions de bufferisation de sortie, de générer le rendu
d'un contenu pour l'afficher ensuite dans une page de base, appelé soit `layout` ou `base`.

## [Fonctions de bufferisation de sortie](https://www.php.net/manual/fr/ref.outcontrol.php)

Les fonctions de bufferisation de sortie vont permettre debufferiser (mettre en mémoire tampon) tout élément de sortie
qui serai envoyé au client jusqu'à ce qu'on `flush` ce qui a été mis en tampon.

### [ob_start](https://www.php.net/manual/fr/function.ob-start.php)

La fonction `ob_start()` enclenche la temporisation de sortie.

```php
ob_start();

echo "Ce texte a été mis en mémoire tampon";
```

### [ob_end_flush](https://www.php.net/manual/fr/function.ob-end-flush.php)

La fonction `ob_end_flush` envoie les données du tampon de sortie et éteint la temporisation de sortie.

```php
ob_start();

echo "Le texte qui s'affiche à présent a été mis en mémoire tampon";

ob_end_flush();
```

### [ob_end_clean](https://www.php.net/manual/fr/function.ob-end-clean.php)

La fonction `ob_end_clean` détruit les données du tampon de sortie et éteint la temporisation de sortie

```php
ob_start();

echo "Ce texte ne s'affiche jamais car il a été supprimé de la mémoire tampon";

ob_end_clean();
```
