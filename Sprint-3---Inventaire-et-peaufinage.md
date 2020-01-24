## Description du sprint 3
Le sprint 3 est un sprint d'ajout de la fonctionnalité de l'inventaire et terminer la génération procédurale pour faire les déplacements du joueur.

Notre sprint 3 consistera donc à implémenter le système d'inventaire (pouvoir y accéder, en sortir et naviguer dedans), Continuer à travailler sur la génération procédurale pour mettre en fonction les déplacements.

## Consignes : 

Lors du début du projet, nous avons discuté des objectifs avec le PO.

Objectifs (Discussion avec le PO):  
* Rétablir les erreurs et test non satisfaisants du sprint 2
* Protection de données : 
 * Mot de passe "smart"
 * Message d'erreur lors de la déconnexion avec la DB

Objectifs du sprint 2 : 
* Génération du labyrinthe 
 * Génération d'un labyrinthe de façon procédurale
* Interface du jeu
 * Affichage de la carte
* Mouvements
 * Pouvoir se déplacer dans le labyrinthe
  
https://cloud.icescrum.com/p/ARIDCT/#/taskBoard/143383

## Réalisation du projet
Concernant l'inventaire, nous avons mis un système très simple. Dès que le joueur entre dans l'inventaire, les touches WASD lui permettent alors de se déplacer dedans. A chaque interaction, le programme va, en fonction de la picturebox active, changer les images entre "Désactivé" et "Activé" et inversement. Nous avons ajouté un delay de 250ms afin que le joueur ne puisse pas faire perdre le fil au programme, et en sorte que ça ne gène pas le joueur. 

Dans le cadre de la mise en place de l'interface graphique, nous avons modifié la picturebox de la map, en l'adaptant à la taille d'une image pré-faite.

La génération du labyrinthe prends énormément d’énergie à faire...
Par faute de temps, nous avons décidé pour la dernière semaine, afin de se concentrer sur les déplacements du joueur, de faire un labyrinthe fait main. Nous l'avons fait sous Excel en mettant des codes numériques correspondant à une case en particulier. Cela nous faisait un total de 20 codes possibles (5 type de case * 4 orientations).
Nous n'avons malheureusement pas pu finaliser les mouvements comme nous le souhaitions.

### Objectif review
Les objectifs venant du sprint 2  n'ont pas été effectué durant ce sprint. il s'agit des objectifs suivant : 
* Protection de données : 
 * Mot de passe "smart"
 * Message d'erreur lors de la déconnexion avec la DB

Les autres exigences du PO, présents dans l'onglet "Issues" sur github, ont partiellement été faits.