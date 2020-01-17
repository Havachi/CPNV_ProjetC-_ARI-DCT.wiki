# Introduction
## Description du sprint 2
Le sprint 2 est un sprint avec un sujet libre choisi par les participants et accepté par le PO.

Notre sprint 2 consistera à mettre en place la génération du labyrinthe, faire une interface graphique et gérer les interaction du joueur, via un clavier.

## Consignes : 

Lors du début du projet, nous avons discuté des objectifs avec le PO.

Objectifs (Discussion avec le PO):  
* Rétablir les erreurs et test non satisfaisants du sprint 1
 * Login - l'utilisateur peut se connecter en échouant la connexion, fenêtre redimensionnable via les boutons
 * Register : L'utilisateur peut créer un compte en échouant les tests , fenêtre redimensionnable via les boutons
 * Interface : La langue ne respecte pas la maquette.
* Protection de données : 
 * Mot de passe "smart"
 * Message d'erreur lors de la déconnexion avec la DB

Objectifs du sprint 2 : 
* Génération du labyrinthe 
 * Génération d'un labyrinthe de façon procédurale
 * Le labyrinthe doit être différent à chaque partie
* Interface du jeu
 * Interface d'aide au joueur via le menu
 * Affichage de la carte
* Mouvements
 * Pouvoir se déplacer dans le labyrinthe
  
https://cloud.icescrum.com/p/ARIDCT/#/taskBoard/143383

## Réalisation du projet
Pour la réalisation de ce sprint, nous avons planifiés comment faire l'interface du jeu : 
![Interface jeu](https://github.com/Havachi/CPNV_ProjetC-_ARI-DCT/blob/master/Project%20Documentations/Maquette%20interface%20-%20Jeu.png)

Dans le cadre de la mise en place de l'interface graphique, nous avons utilisé des PictureBox. Dans l'idée, nous chargeons les images en fonction du besoin. 
Nous avons choisi une dimension de 1280x720 pour le jeu, 600x600 pour la carte et 1280x300 pour l'inventaire.

Les mouvements seront représenté sous forme d'écouteur de touche (KeyListener), en fonction de la situation du joueur, appuyer sur une touche aura un effet différent permettant d'avoir des touches dans la logique des joueurs. Dans le cas d'un déplacement du joueur, le jeu va demander quel type de case se trouve à côté du joueur et quelle orientation elle a, avant de charger la photo (fait main) correspondante.

La génération du labyrinthe se fais lors du chargement du FormGame, avant son affichage. Le labyrinthe ne peut pas être aléatoire, car cela peut créer un labyrinthe qui ne peut être fini. Nous devons donc opter pour créer des patterns, des schémas qui serviront de support à la génération.

### Objectif review
Les objectifs venant du sprint 1  n'ont pas été effectué durant ce sprint. il s'agit des objectifs suivant : 
* Protection de données : 
 * Mot de passe "smart"
 * Message d'erreur lors de la déconnexion avec la DB

Les autres exigences du PO ont été résolu lors du commit "Hotfixe".

* Génération du labyrinthe 
 * Génération d'un labyrinthe de façon procédurale
la génération procédurale 


## Sprint Retrospective