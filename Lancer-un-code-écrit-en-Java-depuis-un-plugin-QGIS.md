Le but de ce tutoriel est de proposer une manière de lancer un traitement codé dans GeOxygene depuis QGIS.
Pour se faire, on procédera en plusieurs étapes : 
* Coder la partie Java en faisant en sorte que l'application prenne en entrée un fichier pour lire ses paramètres, et la source en entrée (pour l'exemple, ce sera un shapefile)
* En faire un Jar exécutable
* Écrire un plugin QGIS qui permette de lancer le code Java sur une couche correspondant à l'entrée du programme, et de visualiser le résultat dans QGIS

L'ensemble du code est disponible sur [ce dépôt GitHub](https://github.com/ilokhat/Geox2QgisPlugin), architecturé comme un projet Maven : 
 - Le code Java dans [src/main/java](https://github.com/ilokhat/Geox2QgisPlugin/tree/master/src/main/java)
 - Le code Python du plugin QGIS dans [src/main/resources](https://github.com/ilokhat/Geox2QgisPlugin/tree/master/src/main/resources). On peut directement copier le répertoire PolygonSquarer dans le répertoire des plugins de QGIS, il faut juste y mettre le jar exécutable, produit à la section suivante, en le nommant `polysquarer.jar`.
 - Un petit jeu de données de tests (shapefile de bâtiments) dans [les resources](https://github.com/ilokhat/Geox2QgisPlugin/tree/master/src/main/resources/buildings_sample)

La version de QGIS utilisée est la 2.18 (**LTR**).

Pour la version 3 de QGIS, un certain nombre de choses peuvent être adaptées (merci Mickaël !), voir en dernière partie

# Côté Java
 Pour les besoins du tutoriel, le traitement que l'on va lancer est l'équarissage de polygones (code disponible dans [cartagen](https://github.com/IGNF/CartAGen/blob/master/cartagen-core/src/main/java/fr/ign/cogit/cartagen/algorithms/polygon/SquarePolygonLS.java)).
 
Ce programme prendra en entrée le chemin d'un shapefile de polygones, ainsi qu'un fichier de paramètres pour l'équarissage (sous forme `param=valeur`), et produira en sortie un shapefile de résultats, i.e des polygones équarris.
```
#least square polygon simplification params

# no need for this one, it's read from the qgis layer
#inputShape=/home/imran/testoss/97666/parcelle_new.shp

#these are parsed from the java side
outputShape=/home/imran/testoss/sample_bati_squared/bati_squared2.shp
rightTol=10
flatTol=0.11
semiRightTol=7

#this is parsed on the python side, QProcess has a default 30s timeout
timeout_secs=500
javaPath="C:\Program Files\Java\jdk1.8.0_111\bin"
```

Le code est disponible dans le [dépôt](https://github.com/ilokhat/Geox2QgisPlugin/blob/master/src/main/java/fr/ign/cogit/squarer/process/PolySquarer.java).

On peut créer un jar exécutable de plusieurs manières :  soit très simplement, directement depuis Eclipse comme présenté ci-après, ou en utilisant Maven (voir un peu plus loin).

### Créer un Jar depuis Eclipse
On commencera par exécuter le programme depuis Eclipse afin que ce dernier ait une configuration d'exécution déjà disponible pour le programme (ce qui aura pour effet d'afficher un message indiquant qu'il manque comme paramètres le fichier de configuration et le shapefile en entrée dans notre cas, mais ce n'est pas important..).
 
Puis en faisant un click droit sur notre projet, puis "Export", on sélectionne `Java > Runnable JAR File`.

 <img src="images/eclipse_export.png" width=500 />

Apès avoir fait Next, on choisit le "launch configuration" correspondant à notre précédente exécution. Puis on indique un chemin pour le JAR qui va être généré, et  on choisit "Extract required libraries into generated JAR" pour la partie "Library handling". On termine en cliquant sur Finish.
 
 <img src="images/eclipse_runnablejar.png" width=500 />

Eclipse affichera deux fenêtres pour indiquer qu'on doit faire attention aux licences des librairies qu'on a embarqué, et que le processus a généré des warnings, on fait OK aux deux...

 <img src="images/eclipse_warning.png" width=250 />
 <img src="images/eclipse_warning2.png" width=250 />

On obtient donc un fichier Jar exécutable, qu'on peut lancer directement avec une commande comme `java -jar polysquarer.jar param1 param2`.

### Solution Alternative avec Maven
Utiliser Maven, avec le plugin "shade", par exemple quelque chose comme
```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <executions>
        <execution>
            <goals>
                <goal>shade</goal>
            </goals>
            <configuration>
                <filters>
                    <filter>
                        <artifact>*:*</artifact>
                        <excludes>
                            <exclude>META-INF/*.SF</exclude>
                            <exclude>META-INF/*.DSA</exclude>
                            <exclude>META-INF/*.RSA</exclude>
                        </excludes>
                    </filter>
                </filters>
                <shadedArtifactAttached>true</shadedArtifactAttached>
                <transformers>
                    <transformer
                        implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                        <mainClass>fr.ign.cogit.squarer.process.PolySquarer</mainClass>
                    </transformer>
                </transformers>
            </configuration>
        </execution>
    </executions>
</plugin>
```
Ensuite un 
```sh
mvn package
```
suffira à construire le JAR dans le dossier `target` du projet. Il aura pour nom `monprojet-0.0.1-SNAPSHOT-shaded.jar`.

 # Plugin QGIS

 ## Plugin Builder

 Pour créer facilement un template de plugin, on se basera sur l'utilisation du plugin "Plugin Builder" de QGIS :
 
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

À la fin de cet assistant on a donc un template de plugin qui a été créé dans notre répertoire de plugins (typiquement pour une machine sous Linux, dans `/home/user/.qgis2/python/plugins`).

Le répertoire de cet embryon de plugin ressemble à :

<img src="images/plugin_files.png" width=700 />

Les deux fichiers qui vont nous intéresser sont le fichier python correspondant au module de notre plugin (il s'appelle ici `polygon_squarer.py`), ainsi que le fichier correspondant ayant une extension en `.ui` (ici `polygon_squarer_dialog_base.ui`), qui décrit l'interface visuelle du plugin.

## Interface du plugin

Ce fichier `.ui` s'ouvre avec le programme QT Designer, que nous utiliserons pour ajouter des éléments d'interface.
Si QGIS est déjà installé sur la machine, il y a de bonnes chances pour que QT Designer le soit aussi.
Si ce n'est pas le cas, on pourra l'installer à partir des dépôts de sa distribution Linux, ou en le téléchargeant à partir du site [officiel](https://www.qt.io/download-qt-installer?hsCtaTracking=9f6a2170-a938-42df-a8e2-a9f0b1d6cdce%7C6cb0de4f-9bb5-4778-ab02-bfb62735f3e5).

En l’occurrence on va ajouter une liste répertoriant les couches ouvertes dans QGIS, et un bouton pour choisir le chemin vers le fichier de paramètres.
Il suffit de "drag 'n drop" les éléments que l'on souhaite ajouter dans l'interface, ici, une *comboBox*, un champs de texte *lineEdit*, un élément *pushButton*, et des *label*.

<img src="images/qt_designer.png" width=700 />

On notera pour les éléments sur lesquels il y aura à gérer une interaction (comme le *pushButton* ou la *comboBox*), l'*objectName* associé.

## Code python

On ajoutera notre propre code au fichier `polygon_squarer.py`.

Tout d'abord une méthode pour ouvrir une boîte de dialoque permettant de choisir le fichier de paramètres, et de remplir le champs de texte adjacent avec le chemin de ce fichier :

```python
def select_output_file(self):
    filename = QFileDialog.getOpenFileName(self.dlg, "Select conf file ","", '*.conf')
    self.dlg.lineEdit.setText(filename)
```

En n'oubliant pas d'ajouter *QFileDialog* aux imports en début de fichier 
```python
from PyQt4.QtGui import QAction, QIcon, QFileDialog
```

Puis dans la méthode existante `initGui`, on ajoutera un bout de code pour effacer le champs de texte, et ajouter au boutton le comportement que l'on vient de définir. On manipule ces composants graphique avec leur  *objectName*.
```python
def initGui(self):
    """Create the menu entries and toolbar icons inside the QGIS GUI."""

    icon_path = ':/plugins/JavaLauncherTemplate/icon.png'
    self.add_action(
        icon_path,
        text=self.tr(u'PolygonSquarerLS'),
        callback=self.run,
        parent=self.iface.mainWindow())
        # Ajout ici
        self.dlg.lineEdit.clear()
        self.dlg.pushButton.clicked.connect(self.select_output_file)
```

On va ensuite ajouter une méthode pour mettre à jour la *comboBox* avec la liste des layers ouverts dans QGIS :
```python
def getLayers(self):
    layers = self.iface.legendInterface().layers()
    layer_list = []
    for layer in layers:
        layer_list.append(layer.name())
    self.dlg.comboBox.addItems(layer_list)
    return layers
```

Méthode qui sera appelée dans le `run` avant d'afficher la boîte de dialogue :
```python
    def run(self):
        """Run method that performs all the real work"""
        # show the dialog
        layers = self.getLayers()
        self.dlg.show()
        # ....
        # ....
        # ....
```

Le cœur de la manœuvre, consistera à appeler l'interpréteur Java avec les bons paramètres pour lancer le jar exécutable que l'on avait généré auparavant, i.e. quelque chose comme :
```sh
java -jar /home/imran/.qgis2/python/plugins/PolygonSquarer/polysquarer.jar /home/imran/lspolygon.conf /home/imran/testoss/sample_bati/bati_run.shp
```

Sous Windows, QProcess ne lit pas la variable d'environnement qui définit le chemin vers l'interpréteur Java, on doit donc le faire figurer dans notre fichier de configuration (typiquement `javaPath="C:\Program Files\Java\jre1.8.0_144\bin"`). Ce paramètre est ignoré sous Linux.
On écrit une méthode pour construire cette ligne :
```python
    def buildCommandLine(self, pluginPath, confFile, inputFile, outputFile, jPath):
        jarName = 'polysquarer.jar'
        javaPath = 'java'
        if os.name == "nt":
                javaPath = jPath + '/' + javaPath
        cmds = []
        cmds.append(javaPath)
        cmds.append("-jar")
        cmds.append(pluginPath + '/' + jarName)
        cmds.append(confFile)
        cmds.append(inputFile)
        cmd = " ".join(cmds)
        return cmd
```

Cette méthode attend le chemin du plugin, car on suppose avoir rangé le jar exécutable dans le dossier du plugin.
On pourra récupérer ce chemin avec :
```python
plugin_path = os.path.dirname(os.path.realpath(__file__))
```

Le chemin du fichier de paramètres, qu'on lira de l'élément d'interface
```python
confFile = self.dlg.lineEdit.text()
```

Le chemin du shapefile correspondant au layer de polygones sur lequel on souhaite appliquer notre processus. On le récupère de la *comboBox*, en éliminant la partie de la chaîne de caractères parasite grâce à une petite méthode utilitaire (tout ce qui suit le caractère `|`) :
```python
def sanitizePath(self, strPipe):
    pipe_pos = strPipe.index('|')
    return strPipe[:pipe_pos]
```

Puis :
```python
selectedLayerIndex = self.dlg.comboBox.currentIndex()
selectedLayer = layers[selectedLayerIndex]
layerPath = self.sanitizePath(selectedLayer.dataProvider().dataSourceUri())
```


Enfin, le chemin du shapefile des résultats, est lui lu du fichier de paramètres.
Ce fichier au format `cle=valeur` est très facilement parsable en Java, et correspond presque à un fichier facilement parsable en Python. 

Il suffit de lui rajouter un en-tête de section de type `[section]`, ce que l'on fait à la volée dans une petite méthode :
```python
import StringIO
import configparser
#...
#...
def buildCorrectIniFile(self, confFile):
    config = configparser.ConfigParser()
    with open(confFile, 'r') as f:
        cf = '[section]\n' + f.read()
    cfini = StringIO.StringIO(cf)
    config.readfp(cfini)
    return config
```
et on peut ensuite récupérer la valeur de la clé `outputShape` avec :
```python
config = self.buildCorrectIniFile(confFile)
outputPath = config.get('section', 'outputShape')
```

De la même manière, on récupère éventuellement le chemin de l'interpréteur Java sous Windows : 
```python
jPath = config.get('section', 'javaPath')
```

Une fois la ligne de commande correctement construite, il ne reste plus qu'à l'exécuter, ce qu'on fera en utilisant l'objet `QProcess`, en oubliant pas de l'ajouter à la liste d'import
```python
from PyQt4.QtCore import QSettings, QTranslator, qVersion, QCoreApplication, QProcess
#...
#...
#...
cmd = self.buildCommandLine(plugin_path, confFile, layerPath, outputPath, jPath)
process = QProcess(self.iface)
process.start(cmd)
process.waitForFinished(timeout)
```
On remarquera qu'on passe un paramètre de timeout au process, car par défaut il est à 30s. Ce qui peut ne pas être suffisant pour un gros traitement. 

Ce paramètre est lu du fichier de paramètres comme précédemment, et converti en ms :
```python
timeout = float(config.get('section', 'timeout_secs')) * 1000
```

Enfin, on ajoute le shapefile crée comme une nouvelle couche :
```python
from qgis.core import QgsVectorLayer, QgsMapLayerRegistry
#...
#...
resLayer = QgsVectorLayer(outputPath, "result", "ogr")
QgsMapLayerRegistry.instance().addMapLayers([resLayer,], True)
```

La méthode `run` qui effectue tout cela, ressemble au final à :
```python
    def run(self):
        """Run method that performs all the real work"""
        plugin_path = os.path.dirname(os.path.realpath(__file__))
        layers = self.getLayers()
        # show the dialog
        self.dlg.show()
        # Run the dialog event loop
        result = self.dlg.exec_()
        # See if OK was pressed
        if result:
            confFile = self.dlg.lineEdit.text()
            config = self.buildCorrectIniFile(confFile)
            selectedLayerIndex = self.dlg.comboBox.currentIndex()
            selectedLayer = layers[selectedLayerIndex]
            layerPath = self.sanitizePath(selectedLayer.dataProvider().dataSourceUri())
            outputPath = config.get('section', 'outputShape')
            timeout = float(config.get('section', 'timeout_secs')) * 1000
            cmd = self.buildCommandLine(plugin_path, confFile, layerPath, outputPath)
            print cmd
            process = QProcess(self.iface)
            process.start(cmd)
            process.waitForFinished(timeout)
            resLayer = QgsVectorLayer(outputPath, "result", "ogr")
            QgsMapLayerRegistry.instance().addMapLayers([resLayer,], True)
            process.kill()
```

Finalement, on va compiler le fichier de ressources, ce qui peut se faire en lançant juste la commande :
```sh
make
```
à la racine du plugin, pour peu que l'outil `pyrcc4` soit déjà installé. Sinon, il est dans les paquets contenant les outils de développement de PyQT4 (typiquement `pyqt4-dev-tools` sous une Debian/Ubuntu).

Il ne reste plus qu'à charger l'extension dans QGIS

<img src="images/install_plugin.png" width=700 />

et l'exécuter !

<img src="images/squared_result.png" width=700 />

Le code du plugin est disponible dans la partie [resources](https://github.com/ilokhat/Geox2QgisPlugin/tree/master/src/main/resources) du dépôt.

# QGIS 3
Les changements sont essentiellement dus aux montées de versions de Python (de la 2 vers la 3) et Qt (de la branche 4 vers la 5). On pourra se référer à ce fichier `polygon_squarer.py` [modifié](https://github.com/ilokhat/Geox2QgisPlugin/blob/master/src/main/resources/polygon_squarer_qgis3_modified.py).

Les imports changent : 
```python
from PyQt5.QtCore import QSettings, QTranslator, qVersion, QCoreApplication, QProcess
from PyQt5.QtGui import QIcon
from PyQt5.QtWidgets import QAction, QFileDialog
```

La méthode `QFileDialog.getOpenFileName` renvoie désormais un tableau, ce qui fait qu'on modifie  notre méthode `select_output_file(self)` 
```python
def select_output_file(self):
    filename = QFileDialog.getOpenFileName(self.dlg, "Select conf file ","", '*.conf')
    self.dlg.lineEdit.setText(str(filename[0]))
```

On pourra aussi modifier la méthode `getLayers` comme suit, en stockant l'objet layer directement dans la comboBox : 
```python
def getLayers(self):
        layers = QgsProject.instance().mapLayers().values()
        for layer in layers:
            self.dlg.comboBox.addItem(layer.name(),layer)
        return layers
```

Ce qui induit qu'on sélectionne le layer ensuite dans le `run` un peu différemment : 
```python
selectedLayer =  self.dlg.comboBox.itemData(selectedLayerIndex)
```

Enfin, les `print  xxx` ne marchent plus, il faut faire `print(xxx)` !