#Architecture haut-niveau
![OpenIMU-Architecture](https://github.com/introlab/OpenIMU/blob/develop/doc/OpenIMU-Architecture.png)
#Acquisition des données

Les données que nous récupérons de la centrale inertielle sont des fichiers binaires enregistrés sur la carte micro SD de celle-ci. 

À partir de la trame binaire, nous sommes en mesure d'extraire les données de chaque capteur. Chaque capture du wIMU enregistre les données des trois axes sur le fichier binaire dans le format décrit ci-dessous.
![OpenIMU-DataFrame](https://github.com/introlab/OpenIMU/blob/develop/doc/OpenIMU-DataFrame.PNG)

Afin d’éviter le développement d’algorithmes pour chaque format de données, nous avons choisi d’utiliser un format standardisé. Ce dernier est sous le format JSON.

Une capture est donc représentée par chaque axe et le timestamp de son acquisition (en millisecondes). Voir exemple ci-dessous.

![OpenIMU-Accelero](https://github.com/introlab/OpenIMU/blob/develop/doc/OpenIMU-Accelero.PNG)

Le code pour l'acquisition des données se trouve dans le répertoire [acquisition](https://github.com/introlab/OpenIMU/tree/master/applicationOpenimu/app/acquisition), à l'intérieur de la classe WimuAcquisition. 

Cette classe utilise les fichiers du wIMU pour extraire les données et les placer dans des vecteurs.

#Traitement des données

La partie traitement de données (back-end) de l'application s’occupe de communiquer avec la base de données et d’appliquer les différents algorithmes. Nous avons implémenté quatre algorithmes différents pour l’application :
* Compteur de pas
* Filtre de fréquences
* Temps d’activité
* Transformée de fourrier

##Explications
Le module de traitement a été développé en Python. C’est un langage interprété ce qui constitue un grand avantage pour notre projet. En effet notre projet avait comme ambition de faciliter l’importation de modules de traitement et leur édition. 

La lisibilité du code écrit en Python est aussi très intéressante dans le cadre d’un produit axé vers des utilisateurs dont les connaissances techniques en programmation ne sont pas très avancées. Plusieurs membres de l’équipe ont de l’expérience avec Python. 

Aussi plusieurs librairies de traitement de données sont disponibles pour ce langage, faisant de ce dernier un choix très solide pour le développement du module de traitement.

Nous avons choisi Flask comme framework pour notre RESTful API. Ce choix vient de l’expérience de l’équipe avec ce dernier ainsi que sa simplicité et sa puissance.

Nous utilisons Marshmallow pour la sérialisation pour son intégration avec Flask et l’usage des schémas pour décrire les fichiers JSON.

Voir les fichiers dans le répertoire [lib_openimu](https://github.com/introlab/OpenIMU/tree/master/PythonAPI/lib/lib_openimu)

##Service web
Ce module de traitement de données est sous forme de RESTful web service. Chaque requête est donc traitée par une ressource qui va exécuter une tâche très spécifique, et retourner le résultat.

Voir les fichiers dans le répertoire [PythonAPI/src](https://github.com/introlab/OpenIMU/tree/master/PythonAPI/src)

Le tableau ci-dessous décrit chaque ressource et la tâche qu’elle réalise.
Nous avons choisi d’utiliser le format JSON pour la communication avec ce module.
Notre base de données est un serveur MongoDB.

| Ressource              | Description   |
| ---------------------- |:-------------:|
| insertRecord           | Insertion/concaténation des données d'un enregistrement dans la base de données |
| insertAlgorithmResults | Insertion des résultats d'un algorithme dans la base de données|
| getRecords             | Retourne les enregistrements présents en base de données.     |
| getAlgorithmResults    | Retourne les résultats des algorithmes présents en base de données     |
| renameRecord           | Renommer les enregistrements      |
| GetData                | Retourne les données des capteurs pour un enregistrement spécifique      |
| Delete                 | Supprime un enregistrement spécifique     |
| RunAlgo                | Exécute un algorithme spécifique     |
| AlgoList               | Retourne la liste des algorithmes disponibles    |
| Position               | Permet de rajouter des positions de centrale inertielle en base de données (bras, jambe, coup, tête)     |


##Création d'un nouvel algorithme
1. Copier le fichier Python template ''template.py'' situé dans le répertoire [algos](https://github.com/introlab/OpenIMU/tree/master/PythonAPI/lib/algos).
2. Renommer le fichier pour qu'il aille le nom désiré.
3. Modifier et compléter le fichier pour qu'il effectue le traitement voulu. Voir les consignes dans le fichier Python.
Il est aussi possible d'ajouter des paramètres et des spécifier quel type de graphique nous souhaitons avoir à l'affichage (voir self.dispType).
4. Lancer l'application OpenIMU
5. Cliquer sur Algorithme > Ajouter algorithme et choisissez votre fichier Python.
6. La liste des algorithmes existants sera rafraîchie et comprendra votre nouvel algorithme.

 
#Affichage des résultats

Nous avons utilisé la librairie graphique Qt et le langage de programmation C++, afin de réaliser l’interface graphique. 
Ce choix a été fait à la demande du client ; en effet ce dernier désirait une application logicielle multiplateforme, facilement portable. 

De plus notre client qui souhaite continuer le développement d'application, à une équipe familière avec ce langage et cette librairie. 

La partie C++ communique avec le backend et affiche les résultats des traitements.

L'algorithme choisi possède un champ permettant de savoir quel type d'affichage on doit utiliser pour ses résultats (voir self.dispType).

Du côté C++, c'est un différent widget qui sera créé selon le type d'affichage. En ce moment, nous n'avons pas énormément de types d'affichages, mais il ne serait pas compliqué d'en ajouter quelques un. Les widget se trouvent dans le répertoire [widgets](https://github.com/introlab/OpenIMU/tree/master/applicationOpenimu/app/widgets). La classe ResultsTabWidget va se charger de lire le type d'affichage lorsqu'il désérialise les résultats (voir [AlgorithmOutputInfoSerializer](https://github.com/introlab/OpenIMU/blob/master/applicationOpenimu/app/algorithm/AlgorithmOutputInfoSerializer.h))



#Sauvegarde en base de données

Afin d’emmagasiner les données acquises et les résultats des traitements, nous avons choisi d’utiliser une base de données. Nous avons une quantité importante de données (par exemple 50 échantillons de 14 bits par seconde pour chacun des trois capteurs sur trois axes). 

La structure de ces données peut varier selon les types de capteurs utilisés. Il a fallu donc choisir une base de données qui répond le mieux aux exigences de notre projet tout en restant open source.

C'est pour cela que nous avons choisi MongoDB qui est open source et utilise des documents ayant une structure en JSON ce qui donne un schéma dénormalisé et dynamique.

On peut accéder à la base de données directement par Mongo, mais le logiciel utilise l'API Python et les requêtes HTTP pour le faire.
