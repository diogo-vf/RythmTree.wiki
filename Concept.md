# 🎶 Rythm tree 🎶

## Concept

Le joueur doit cliquer au bon moment sur la même lettre visible à l'écran.

Des lettres viennent avec un certain rythme depuis le bord de l'écran et il faudra cliquer
au bon moment, quand elle sera au centre dans une forme prédéfinie. Chaque note réussie fera avancer notre personnage, le but est d'aller le plus loin possible dans la partie.

## Créateur de Niveaux

Nous affichons une page demandant de cliquer sur une touche pour démarrer la lecture
des touches. Nous sauvegardons la touche appuyée et le temps entre chaque touche.

> Optionnel: Pouvoir mettre une musique
>            Mettre un mode pour réduire la vitesse du jeu
>            Choisir le type d'arbre et plateformes
>            Activer ou non le mode hardcore (lave qui monte)

## Mode jeu

Pouvoir choisir son personnage.
Choisir la partie, solo ou multi.
sauvegarder chaque moment où le joueur presse une touche avec le temps.

### SOLO

Nous avons un arbre au centre avec notre personnage,
quand nous cliquons au bon moment sur la bonne touche, nous montons d'un cran.

A la fin de la musique nous sauvegardons le score du joueur qui sera visible 
par tout le monde.

### MULTI

Nous affichons chaque arbre de chaque joueur, nous voyons en direct l'avancement 
de toutes les personnes jouant avec nous.

A la fin de la musique, nous affichons au-dessus de chaque branche le rang du joueur correspondant.

## Mode Replay

On regarde le jeu d'un joueur pour une certaine musique à l'aide des touches sauvegardées.

## Technologies

 - Base de données :
    - Redis

 - Back-end :
    - Ruby (API)
 
 - Front-end
    - JavaScript
    - HTML
    - CSS