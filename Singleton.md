# Singleton pattern

Le singleton est un patron de conception dont l'objectif est de restreindre l'instanciation d'une classe à un seul
objet. Il est utilisé lorsqu'on a besoin exactement d'un objet pour coordonner des opérations dans un système. Le modèle
est parfois utilisé pour son efficacité, lorsque le système est plus rapide ou occupe moins de mémoire avec peu d'objets
qu'avec beaucoup d'objets similaires.

Nous l'utiliserons pour ne créer qu'une seule instance de connexion à la base de données.

> Avant de nous lancer dans le code, il faut comprendre, qu'au départ, le Singleton a été créé sur Java. Java est un
> langage compilé, tout comme C, C++ et C#. C'est-à-dire qu'une fois compilé et démarré sur le serveur, il n'y aura
> qu'une seule et unique instance de cet objet.
>
> Dans les langages interprétés, comme php, le concept de Singleton est biaisé ou erroné. Car une page PHP est lu et
> interprété à chaque fois qu'un utilisateur accède à la page. Autrement dit, un objet Singleton sera créé à chaque fois
> qu'un utilisateur accède à une page.
>
> Exemple, 10000 utilisateurs veulent afficher la page d'accueil. Pour PHP, chaque utilisateur créera un objet Singleton
> et on aurait alors 10000 objets Singleton. Par contre, pour Java, seul le premier utilisateur aura accès au Singleton,
> les autres devront attendre leur tour.
