Dans cette partie, nous allons vous présenter point par point l'ensemble des traitements qui ont été réalisés sur nos jeux de données. Premièrement, les jeux de données que nous avons transformé sont les suivants :
- Jeu de données des ghostbikes obtenus à l'aide d'une requête overpass (données qui seront utilisées en tant qu'accidents mortels dans le fichier des accidents de vélo),
- Jeu de données des accidents de vélo provenant du site data.gouv.

## III.1. Jeu de données des ghostbikes

Pour donner du contexte à ce jeu de données, un ghostbike représente une stèle sous forme d'un vélo blanc en hommage aux victimes d'accidents de la route à vélo.

Comme précédemment expliqué, ce jeu de données provient d'une requête overpass qui nous renvoie un fichier geojson comportant l'ensemble des données des ghostbikes. Afin de le traiter facilement, nous avons ciblé les données à conserver. Celles-ci correspondent aux coordonnées géographiques (longitudes, latitudes) et à la date de l'accident. Puis, nous avons enregistré le nouveau fichier filtré au format csv. Pour finir, nous avons ajouté une variable statut à ce jeu de données permettant d'identifier que l'accident a été mortel.

## III.2. Jeu de données des accidents

Ce jeu de données publique est composé de l'ensemble des accidents de vélo recensé de 2005 à 2019 en France. Dans le cadre de notre analyse, nous avons commencé par filtrer les données selon le code INSEE de la commune de Grenoble, Bordeaux, Strasbourg et Annecy. En faisant cela, nous avons réduit le jeu de données afin d'améliorer les performances du traitement. Pour la commune de Grenoble, ce jeu de données est composé de 337 accidents entre 2005 et 2019. En analysant plus précisemment le jeu de données, celui-ci est composé de 39 variables ayant toutes des caractéristiques particulières. Quelques variables possèdent des valeurs manquantes. Aucun traitement ne sera réalisé sur ces données manquantes car ce sont des variables catégorielles et les données seront conservées car, au vue du peu de données que nous avons, chaque observation est très importante pour évaluer les accidents.
Ensuite, nous avons remplacé le séparateur des décimales "," par des "." afin de rendre les données numériques traitables par la machine. Ce remplacement de valeurs a été réalisé sur les longitudes et les latitudes.

Puis, nous avons décidé de créer deux variables permettant de piloter la qualité des données. La création de variables pour mesurer la qualité des données est une étape importante car nous avons basé nos analyses sur deux axes, l'axe général des accidents et l'axe géographique. En revanche, nous avons remarqué que beaucoup de données étaient composées de dates et de coordonnées géographiques erronnées : 
* Certaines heures sont incohérentes car elles ne respectent pas le format attendu (entre 00:00 et 23:59)
* Les latitudes et longitudes sont parfois nulles ou incohérentes 

Il est donc nécéssaire, pour filtrer les données pertinentes ou non, d'avoir accès à des variables de qualité. Nous avons donc crée un statut pour les heures et les cordonnées "latitude" et "longitude". Après analyses :
- Pour grenoble et pour les données horaires, nous avons 241 accidents avec des heures cohérentes et 96 avec des heures incohérentes,
- Pour grenoble et pour les données géographiques, nous avons seulement 64 accidents avec des coordonnées cohérentes, tandis que nous en avons 273 avec des coordonnées incohérentes.
Nous pouvons voir que l'analyse de l'axe géographique sera plus pauvre en quantité de données.

Après avoir réalisé l'ensemble des étapes précédentes, nous avons décidé remplacé les données d'échelles des variables identifiées comme les plus importantes par leur valeur réelle à l'aide du fichier "accidents-velos-schema.json" qui représente les métadonnées. En faisant cela, les résultats du tableau de bord seront plus lisibles et compréhensibles par les lecteurs/utilisateurs.

Pour compléter le nettoyage et la préparation des données, nous avons ajouté manuellement les informations concernant les deux ghost bikes à notre jeu de données des accidents nettoyé, en indiquant l’attribut « Tué » pour la gravité de l’accident. Pour ces deux cas, nous avons également enrichi les données autant que possible grâce à des recherches dans les actualités locales (âge, date, type de trajet…). Voici les sources utilisées : 
* https://actu.fr/auvergne-rhone-alpes/grenoble_38185/grenoble-alek-14-ans-jeunecycliste-fauche-par-une-voiture-est-mort_51891223.html
* https://www.ledauphine.com/societe/2022/03/26/isere-grenoble-un-hommage-aflorence-cycliste-decedee-il-y-a-un-an-a-l-angle-liberation-foch 

Au terme de cette étape, nous avons obtenu un jeu de données sur les accidents enrichis avec des informations supplémentaires, intégrant notamment les données des ghost bikes. Pour la commune de Grenoble, nous avons donc 339 accidents avec l'ajout des ghostbikes.

## III.3. Utiliser le fichier jupyter de nettoyage

