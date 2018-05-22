Le but de ce tutoriel est de proposer une manière de lancer un traitement codé dans GeOxygene depuis Qgis.
Pour se faire, on procédera en plusieurs étapes : 
* Coder la partie Java en faisant en sorte que l'application prenne en entrée un fichier pour lire ses paramètres, et la source en entrée (pour l'exemple, ce sera un shapefile)
* En faire un Un Jar exécutable
* Écrire un plugin Qgis qui permette de lancer le code Java sur une couche correspondant à l'entrée du programme, et de visualiser le résultat dans Qgis

# Côté Java
 Pour les besoins du tutoriel, le traitement que l'on va lancer est l'équarissage de polygones (code disponible dans cartagen).
 
 Ce programme prendra en entrée le chemin d'un shapefile de polygones, ainsi qu'un fichier de paramètres pour l'équarissage (sous forme `param=valeur`), et produira en sortie un shapefile de résultats, i.e des polygones équarris.

 Le code est celui correspondant à celui disponible dans le [dépôt](https://github.com/ilokhat/Geox2QgisPlugin/blob/master/src/main/java/fr/ign/cogit/squarer/process/PolySquarer.java).

 On peut créer un jar exécutable très simplement, directement depuis Eclipse. 

 On commencera par exécuter le programme depuis Eclipse afin que ce dernier ait une configuration d'exécution déja disponible pour le programme (ce qui aura pour effet d'afficher un message indiquant qu'il manque comme paramètres le fichier de configuration et le shapefile en entrée dans notre cas, mais ce n'est pas important..).
 
 Puis en faisant un click droit sur notre projet, puis "Export", on sélectionne `Java > Runnable JAR File`.

 <img src="images/eclipse_export.png" width=500 />

 Apès avoir fait Next, on choisit le "launch configuration" correspondant à notre précédente exécution. Puis on indique un chemin pour le JAR qui va être généré, et  on choisit "Extract required libraries into generated JAR" pour la partie "Library handling". On termine en cliquant sur Finish.
 
 <img src="images/eclipse_runnablejar.png" width=500 />

 Eclipse affichera deux fenêtres pour indiquer qu'on doit faire attention aux licences des librairies qu'on a embarqué, et que le processus a généré des warnings, on fait OK aux deux...

 <img src="images/eclipse_warning.png" width=250 />
 <img src="images/eclipse_warning2.png" width=250 />

 On obtient donc un fichier Jar exécutable, qu'on peut lancer directement avec une commande comme `java -jar polysquarer.jar param1 param2`.

 # Plugin Qgis

 ## Plugin Builder

 Pour créer facilement un template de plugin, on se basera sur l'utilisation du plugin "Plugin Builder" de Qgis :
 
 <img src="images/plugin_builder.png" width=500 />

 En lançant ce plugin, on a un assistant qui nous permet de remplir des champs correspondant à notre futur plugin (nom de classe, module, auteur, etc..). 
 L'assistant est relativement explicite, et, moyennant des différences dues aux versions utilisées du plugin, on aura une succession d'écran ressemblant à :

 <img src="images/assistant_plugin.png" width=500 />

<img src="images/assistant_plugin2.png" width=500 />

<img src="images/assistant_plugin3.png" width=500 />

<img src="images/assistant_plugin4.png" width=500 />

<img src="images/assistant_plugin5.png" width=500 />

<img src="images/assistant_plugin6.png" width=500 />

<img src="images/assistant_plugin7.png" width=500 />

À la fin de cet assistant on a donc un template de plugin qui a été créé dans notre répertoire de plugins (par exemple ici, sous une machine Linux, dans `/home/imran/.qgis2/python/plugins`), et qu'on va compléter.

## Code python

Le répertoire de notre embryon de plugin ressemble à :

<img src="images/plugin_files.png" width=700 />


Les deux fichiers qui vont nous intéresser sont le fichier python correspondant au module de notre plugin (dans cet exemple il s'appelle `polygon_squarer.py`), ainsi que le fichier correspondant ayant une extension en `.ui` (ici `polygon_squarer_dialog_base.ui`), qui décrit l'interface visuelle du plugin.

Ce fichier `.ui` s'ouvre avec le programme QT Designer, depuis lequel nous pourrons ajouter des éléments d'interface :
