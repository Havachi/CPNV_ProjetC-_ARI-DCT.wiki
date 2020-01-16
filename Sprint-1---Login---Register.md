## Introduction
Cette page permet de retrouver les informations du travail effectué durant le sprint 1, de référencer les objectifs avec les atteints et non atteints, ainsi que les ressources fournies.

## Consignes
Lors du début du projet, nous avons discutés des objectifs à effectuer pour ce premier sprint.

[Lien Bitbucket - Objectifs et conditions](https://bitbucket.org/NGY_CPNV/projetcsharp_2019_2020/wiki/Home)

Objectifs (Bitbucket) :
* Mettre en place les outils collaboratifs
  * IceScrum
  * Github
* Définir les équipes de développement, Scrum master et Product Owner
* Réalisation de la première étape du projet
  * Inscription d'un nouvel utilisateur
  * Mécanisme de login sécurisé
  * Connectivité avec la base de donnée
  * Utilisation d'un fichier de type JSON pour la configuration de l'application
  * Première publication d'une application C#
  * Réactivation des connaissances en UML (Modélisation du login)
  * Génération de la documentation à l'aide de d'oxygen

Objectifs [(IceScrum)](https://cloud.icescrum.com/p/ARIDCT/#/taskBoard/142526) :
* Login
  * Au lancement de l'application, la page Login s'affiche
  * Respect des maquettes (voir lien bitbucket - objectifs et conditions)
  * Impossibilité de modifier la taille de la fenêtre
* Register
  * Affichage de la fenêtre Register quand on appuie sur le bouton fait pour
  * Respect de la maquette
  * Gestion des erreurs
* Sujet de projet
  * Une structure découpant l'ensemble du projet en étapes
  * Descriptif des fonctionnalités
* Authentification
  * Réactions du programme
  * Gestion d'erreur
* Préférences utilisateurs
  * L'application doit enregistrer sa position et y revenir lors de sa réouverture
* Protection de données
  * Mot de passe encrypté
  * Mot de passe respectant le "SmartPassword"
  * Message d'erreur ne divulguant pas d'informations
  * Interruption avec la DB - Message d'avertissement

## Réalisation du projet

Planification du projet :
Nous avons découpé le projet en 4 sprint de taille égale :
 ![](https://github.com/Havachi/CPNV_ProjetC-_ARI-DCT/blob/master/Project%20Documentations/Planning%20Roadmap.png)

Comme notre projet consiste à faire un jeu, nous avons ajouté un WindowsForm au projet initial, ainsi que des boutons de navigation pour les différentes pages. 

![](https://github.com/Havachi/CPNV_ProjetC-_ARI-DCT/blob/master/Project%20Documentations/Maquette%20interface%20-%20Menu.png)

Ci-dessus, une maquette du MainMenu, qui servira d’accueil au lancement de l'application.
L'encadré MainMenu indique un Label mise en avant plan, qui comme ses semblable affichera sur quelle page nous nous trouvons.
La zone "Background" défini la zone d'un fond d'écran pour notre application, pour le moment non défini.
Le rectangle "Login / Play" Défini un bouton. Ce bouton change de valeur de "Login" à "Play" lorsque un utilisateur est connecté. Si le bouton est "Login", il affichera la page de connexion. Si il est "Play", il affichera, à l'avenir, l'interface de jeu avec le jeu lui-même.

Afin de visionner le code avec une vue d'ensemble, nous avons réalisé un diagramme de flux, expliquant les classes principales et illustrant comment notre code fonctionne dans l'ensemble : [Diagramme de Flux](https://github.com/Havachi/CPNV_ProjetC-_ARI-DCT/blob/master/Project%20Documentations/Diagramme%20de%20Flux.vsdx).

### Objectifs - Review
Dans l'ensemble, presque la totalité des objectifs ont été atteints et les tests concluant. Certains objectifs ont une petite spécificité avec notre projet, ayant ajouté un MainMenu ainsi que un bouton supplémentaire sur chaque page pour naviguer facilement.

Seuls deux objectifs n'ont pas été atteints : 
- Mot de passe respectant le "SmartPassword"
Description de l'objectif : 
Afficher le dernier caractère des password durant une seconde avant qu'il devienne le caractère "*"

Malgré le fait d'avoir essayé de plusieurs manière, nous n'avons pas réussi cet objectif, nous l'avons donc mis sur la liste des objectifs en touche, afin de se concentrer sur les autres.

- Interruption avec la DB - Message d'avertissement
Description de l'objectif : 
Afficher un message d'avertissement quand la connexion avec la DB n'est plus établie

Nous avons mis de côté cet objectif, ne voyant comment l'implémenter et par nécessité de temps sur les autres priorités.

## Sprint Retrospective
Ce chapitre fait office de récapitulatif du sprint 1, mettant en avant les points fort du groupe et les possibilités d'amélioration, suivi d'une brève conclusion qui va achever cette documentation.
Les points fort du groupes : 
* Bonne communication au sein du groupe
* Bonne documentation de code et travail fait
* Bonne symbiose des membres
* Travail même hors des heurs de cours
* Bonne répartition des tâches (Vue|Model)
* On est au taquet !

Les possibilités d'amélioration au sein du groupe : 
* Mauvaise coordination au début du projet
* Pas de coordination sur les noms de variable et la langue du code
* Tout les commits dans Master
* Nom de commit non défini (fr-en)
* On utilise pas assez IceScrum
* On est pas assez au taquet !

Les objectifs pour le sprint 2 sont : 
* Mettre l'interface en Français
* Boutons du menu à désactiver
* Gestion des exceptions buguée à retravailler


Conclusion de ce premier sprint : 
Globalement satisfait du premier sprint, bien passé dans l'ensemble sans de gros accrocs.
Motivés pour la suite !