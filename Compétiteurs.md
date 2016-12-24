Comme mentionné dans la section [''À propos''](https://github.com/introlab/OpenIMU/wiki/%C3%80-propos-d'OpenIMU) , les solutions proposées sur le marché sont des solutions propriétaires assez dispendieuses ou compliquées à utiliser (l'utilisateur doit effectuer du traitement de signal).

Voici une brève liste suivie d'une description des principaux compétiteurs.

* Fitbit 
* XSENS
* Shimmer
* Delsys
* APDM

#Fitbit

La première catégorie de compétiteurs regroupe les bracelets de sport tels que [Fitbit](https://www.fitbit.com/ca). Ceux-ci permettent de suivre l’utilisateur pendant sa journée et de récolter des données pertinentes telles que le nombre de pas qu’il a effectué, son temps d’activité, le rythme cardiaque et ses heures de sommeil. 

Suite à cela, ces données peuvent servir à trouver un nombre de calories perdues dans la journée ou encore la distance parcourue. Ce type d’appareil est généralement accompagné d’une application mobile permettant de visualiser l’ensemble des données, effectuer un suivi ou encore partager nos résultats.

Toutefois, le type de données récoltées est relativement limité puisqu’il y a peu de capteurs (généralement un accéléromètre et capteur de rythme cardiaque). De plus, le traitement de données n’est jamais dévoilé et il n’y a pas de moyen de valider les résultats, de comparer différents algorithmes ou encore de manipuler les données brutes.

#Shimmer et XSENS

La compagnie [Shimmer](http://www.shimmersensing.com/) développe des IMUs semblables au wIMU avec un logiciel appelé Consensys et offre aussi des kits de développement logiciel. le logiciel, Consensys, permet de transférer les données vers l’ordinateur, d’afficher des données brutes, de configurer les IMUs et aussi de traiter les données selon certains algorithmes populaires. Il y a aussi une mode de visualisation de données en temps réel. Leur seul problème est que le logiciel permet seulement de visualiser des signaux de données et non d’afficher des mesures concrètes. C’est donc encore trop bas niveau pour le clinicien.

De plus, il n’est pas open source, ne permet pas d’effectuer de scripting et n’était pas disponible lorsque le projet wIMU a débuté.

Le même type de solution est aussi disponible chez [XSENS](https://www.xsens.com/), qui développe aussi du matériel, du logiciel et des kits de développement pour intégrer à des applications (C++, C#, .NET). Les inconvénients sont les mêmes que pour Shimmer.

#Delsys

[Delsys](http://www.delsys.com/) est une compagnie qui offre plusieurs capteurs ainsi qu’un logiciel appelé EMGWorks. Ce serait probablement le produit le plus proche de nos besoins puisque leur solution offre non seulement du matériel varié et intéressant, mais aussi un logiciel permettant d’effectuer d’analyse de données.

Il est possible d’utiliser différentes sources de données, différents graphiques, appliquer des filtres et des routines préfaites tout comme modifier des existantes avec du code C++. Le prix du logiciel est 500 $ par licence, ce qui reste assez abordable. Bien que le logiciel ne soit pas open source, il offre beaucoup de flexibilité et reste assez bas niveau, donc il y aurait probablement moyen de créer et partager des routines d’analyse. 

Toutefois, le majeur problème reste qu’il est un peu trop bas niveau et qu’il sert à manipuler les données directement. Aussi, les plateformes matérielles de Delsys sont généralement assez dispendieuses.

#APDM

La compagnie [APDM Wearable Technologies](http://www.apdm.com/) offre une solution comportant leur propre IMU et un logiciel qui l’accompagne. Il est possible de se procurer un ou l’autre, ou les deux. 

Les IMUs ont une grande capacité de stockage de données, un haut taux d’échantillonnage (1280 Hz) en plus de synchroniser leurs IMUs entre eux. Ils développent aussi des logiciels permettant d’analyser les données de façon très poussée. 

Le logiciel de base est celui de Gait and Balance qui analyse la démarche et l’équilibre du patient. Il y a aussi une possibilité de faire développer un logiciel qui répondra à nos besoins. Mais ceci serait donc très dispendieux et ne serait pas Open source. De plus, il prendrait surement beaucoup de temps à se faire développer.

En ce qui concerne l'affichage des résultats, cette solution est la plus appropriée pour notre problème.


