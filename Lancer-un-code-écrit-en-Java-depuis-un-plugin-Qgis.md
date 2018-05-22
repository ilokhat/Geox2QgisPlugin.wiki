Le but de ce tutoriel est de proposer une manière de lancer un traitement codé dans GeOxygene depuis Qgis.
Pour se faire, on procédera en plusieurs étapes : 
* Coder la partie Java en faisant en sorte que l'application prenne en entrée un fichier pour lire ses paramètres, et la source en entrée (pour l'exemple, ce sera un shapefile)
* En faire un Un Jar exécutable
* Écrire un plugin Qgis qui permette de lancer le code Java sur une couche correspondant à l'entrée du programme, et de visualiser le résultat dans Qgis

