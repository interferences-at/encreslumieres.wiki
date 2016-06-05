## 2016-06-05 - fin de semaine de création du 5 juin
* ~~Améliorer l'allure du curseur pour qu'il soit mieux visible~~
* ~~clear canvas (per spraycan)~~
* ~~Adresse OSC pour "scaler" le mouvement du performeur - zoomer là ou le curseur se trouve~~
* ~~Pouvoir choisir la brosse via OSC~~
* ~~Alex: Fix bug with strokes that are linked together (probably due to "noteoff" packet loss) See bug #1~~
* ~~Pouvoir changer l'alpha des couleurs~~
* ~~La pression, et la taille du blob font varier la taille et l'opacité de la brosse.~~
* ~~DONE: scaler la zone à éditer pour chaque canette~~
* ~~DONE: add OSC callback for step size~~
* ~~DONE: map force to alpha ratio (WIP)~~
* ~~DONE: brosse qui efface~~
* ~~DONE: Faut que le fond soit transparent dans ce qu'on envoie à Syphon.~~
* ~~NOPE: fusionner tous les calques. Il n'y aura pas de undo. On ne pourra plus effacer par canette.~~

## 2016-06-12 Expérimentations du 12-13-14 juin 2016
* Blobdetective: Background subtraction!!
* TO_TEST: /set/layer ,ii - and order the rendering order of the spray cans with this. (10 layers)
* TODO: step size default to 1?
* NICETOHAVE: be able to hide all cursors
* NICETOHAVE: asynchronous stack of osc messages instead of commands? (simpler)

## Futur (ou si on a le temps)
* undo/redo
* Alex: trajectory recording (xy/force/size/color,undo/redo)
* Vidéo recording (facultatif, car on peut le faire avec Syphon Recorder)
* Chaque utilisateur peut choisir le layer sur lequel il travaille
* ligne droites lorsque une variable est activée (comme shift dans photoshop. Exemple de fonctionnement : on fait un point, on enfonce une touche, et lorsqu'on fait un autre point il se crée une ligne entre les deux. Un peu comme le bug qu'on a mais quand on veut!
* Alex: undo/redo (facultatif s'il n,y a plus de bug) Il doit y avoir un undo et un redo pour chacune des canettes. - ctrl-z, shift-ctrl-z, command-z, shift-command-z, osc callback undo/redo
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
* Alex: layers (12 max) - toutes les cannettes sur le même layer. Est-ce possible que chaque utilisateur (canette) puisse choisir son layer de travail? Exemple : canette 1 sur layer 2, canette 2 et 3 sur layer 5, etc... ??