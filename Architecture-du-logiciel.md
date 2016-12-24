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

Ce module de traitement de données est sous forme de RESTful web service. Chaque requête est donc traitée par une ressource qui va exécuter une tâche très spécifique, et retourner le résultat.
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

#Affichage des résultats

#Sauvegarde en base de données
