Le but de ce tutoriel est de proposer une manière de lancer un traitement codé dans GeOxygene depuis Qgis.
Pour se faire, on procédera en plusieurs étapes : 
* Coder la partie Java en faisant en sorte que l'application prenne en entrée un fichier pour lire ses paramètres, et la source en entrée (pour l'exemple, ce sera un shapefile)
* En faire un Un Jar exécutable
* Écrire un plugin Qgis qui permette de lancer le code Java sur une couche correspondant à l'entrée du programme, et de visualiser le résultat dans Qgis

## Côté Java
 Pour les besoins du tutoriel, le traitement que l'on va lancer est l'équarissage de polygones (code disponible dans cartagen).
 
 Ce programme prendra en entrée le chemin d'un shapefile de polygones, ainsi qu'un fichier de paramètres pour l'équarissage (sous forme `param=valeur`), et produira en sortie un shapefile de résultats, i.e des polygones équarris.

 Le code est celui correspondant à celui disponible dans le [dépôt](https://github.com/ilokhat/Geox2QgisPlugin/blob/master/src/main/java/fr/ign/cogit/squarer/process/PolySquarer.java).