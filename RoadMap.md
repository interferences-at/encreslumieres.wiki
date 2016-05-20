## 2016-04-04 - Semaine du 4 avril 2016
* ~~voir aussi ce qui a été fait pour la démo du 5~~
* ~~blobdetective: fix boolean options parsing~~
* ~~Clear canvas~~
* ~~Avoir plusieurs traits en même temps~~

## 2016-05-01 - Ateliers avec les jeunes: début mai
* ~~multicast~~
* ~~Adresse OSC pour RGB~~
* Alex: Fix bug with strokes that are linked together (probably due to "noteoff" packet loss) See bug #1
* Alex: layers (12 max) - toutes les cannettes sur le même layer. Est-ce possible que chaque utilisateur (canette) puisse choisir son layer de travail? Exemple : canette 1 sur layer 2, canette 2 et 3 sur layer 5, etc... ??
* Louis-Rob: Application mobile pour changer de couleur

## 2016-06-05 - fin de semaine de création du 5 juin
* Alex: trajectory recording (xy/force/size/color,undo/redo)
* Vidéo recording (facultatif, car on peut le faire avec Syphon Recorder)
* Pouvoir choisir la brosse via OSC
* Pouvoir changer l'alpha des couleurs (et que ce soit relié à la pression/force de la canette) - alors que la taille c'est plutôt la distance.
* La pression, et la taille du blob font varier la taille et l'opacité de la brosse.
* Adresse OSC pour "scaler" le mouvement du performeur - zoomer là ou le curseur se trouve
* erase - avoir une brosse invisible avec laquelle on peut effacer des traits.
* ligne droites lorsque une variable est activée (comme shift dans photoshop. Exemple de fonctionnement : on fait un point, on enfonce une touche, et lorsqu'on fait un autre point il se crée une ligne entre les deux. Un peu comme le bug qu'on a mais quand on veut!
* Blobdetective: Background subtraction!!
* Alex: undo/redo (facultatif s'il n,y a plus de bug) Il doit y avoir un undo et un redo pour chacune des canettes. - ctrl-z, shift-ctrl-z, command-z, shift-command-z, osc callback undo/redo

## Futur
* Chaque utilisateur peut choisir le layer sur lequel il travaille
* Correction de lentille
* fonction de masques / pochoirs
* Adresse OSC contrôle pour changer l'orientation que fait varier la forme de la brosse
* L'orientation fait varier la forme de la brosse à l'aide de capteurs supplémentaire ou de 3 LEDS
* Ecrire du GML
* Lire du GML
* coulisses
* blobdetective: trajectory projection for blob tracking
* DIP switch 9 positions pour configurer l'adresse IP pour envoyer les messages / ou broadcast
* DIP switch pour l'indentifiant de spray.
* Faire un PCB custom