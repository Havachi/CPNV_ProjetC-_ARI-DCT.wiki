# Introduction
Cette page existe dans le but de mettre en évidence les diagrammes effectués lors du projet.

## Diagramme de Use Case
Pour le diagramme de Use Case, il fallait pas aller de midi à quatorze heures.

Nous avons fait un jeu qui sert a... Jouer, et oui.
Mais diverses fonctionnalités opérationnelles étaient aussi accessible comme le montre le diagramme ci-dessous :

![Diagramme Use Case](https://github.com/Havachi/CPNV_ProjetC-_ARI-DCT/blob/master/Project%20Documentations/Diagramme%20UseCase.PNG)

## Diagramme de classe
Le diagramme de classe montre les diverses classes et leur contenu dans la partie métier uniquement.

Voici plusieurs diagramme montrant la globalité du programme, leur contenu et leurs dépendances : 

![Diagramme de classe - Projet](https://github.com/Havachi/CPNV_ProjetC-_ARI-DCT/blob/master/Project%20Documentations/projet.PNG)

![Diagramme de classe - Modèle](https://github.com/Havachi/CPNV_ProjetC-_ARI-DCT/blob/master/Project%20Documentations/model.PNG)

![Diagramme de classe - Dépendances](https://github.com/Havachi/CPNV_ProjetC-_ARI-DCT/blob/master/Project%20Documentations/externe.PNG)

## Diagramme de séquence
Pour illustrer un diagramme de séquence sur une fonctionnalité qui fonctionne, nous avons choisi : L'inventaire.

Pourquoi l'inventaire ? 
Car l'inventaire permet de voir comment le programme fonctionne lors des interactions avec le joueur, et car il est est simple à comprendre.

Lorsque le joueur est dans l'inventaire, il peut se déplacer avec WASD dans celui-ci.
Lorsque le joueur appuie sur D par exemple, le programme va tout d'abord définir que c'est bien la touche D qui a été pressée. il entre dans un switch case qui va envoyer à la classe "InventoryManagement" quel picturebox est active et quelle touche à été pressée.

InventoryManagement reçoit alors l'information, et fait passer le programme dans un switch case (en fonction de la touche pressée). Suite à cela, il exécute un autre switch case qui va regarder quel picturebox est active (reçu depuis FormGame) et va changer l'image dans 2 picturebox. Le changement est simple : mettre l'image active dans l'une et une image non active dans l'autre.

Une fois fait il renvoie le programme à FormGame qui va faire la vérification de la picturebox active.
La vérification se fait avec le test d'un pixel aux coordonnées X qui doit avoir X couleur, c'est une des seules solutions possibles afin de différencier les picturebox non active et celle qui est active.

Voici le diagramme de séquence qui montre le passage entre FormGame et InventoryManagement pour transiter les données : 

![ Diagramme de séquence - InventoryManagement](https://github.com/Havachi/CPNV_ProjetC-_ARI-DCT/blob/master/Project%20Documentations/InventoryManagement.PNG)
