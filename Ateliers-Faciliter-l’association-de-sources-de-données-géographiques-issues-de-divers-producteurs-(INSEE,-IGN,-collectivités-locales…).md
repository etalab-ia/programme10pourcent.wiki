# Atelier 1 : "Définition des besoins et cadrage des objectifs finaux" (1 heure)

*L'objectif de cet atelier est de co-construire les objectifs du projet, et de définir son périmètre avec les membres de l'équipe et décrire les usages potentiels.* 

## 1.1 A quels besoins on cherche à répondre / à quel problème on cherche à apporter une solution ?

- Enjeu pour nombreuses administrations (producteurs de données qui mettent à disposition des données géographiques, administrations qui valorisent des données géographiques, recherche)
- Oui, différents SSM, IGN

## 1.2 Les changements apportés par la solution qui vont résoudre le problème

Aujourd'hui, la valorisation de données géographiques peut-être pénible car il faut récupérer des
sources diverses et pas toujours évidentes à apparier. 
De nombreuses administrations ou labos de recherche ont développé des solutions 
pour mettre en ochérence les fichiers géographiques en amont (shapefiles et COG)

- IGN : plateforme pour harmoniser les données de l'Etat (geoplateforme)
- côté millésimes COG : package `COGugaison` fait bien le taf

## 1.3. Cadrage des objectifs finaux : 

- 4 objectifs jouables à court terme:
    * Catalogue des sources IGN et Insee et de la manière dont on peut
les associer : faire connaître existant (geodata.gouv.fr)
    * production de code et d'un site web pour valoriser ça (sélecteurs pour jouer 
la granularité,
l'année, restriction zone géographique). Le site web joue
un peu le rôle de doc vivante. 
    * Recenser et normaliser les solutions qui existent

- Ce qui ne rentre pas dans le périmètre : 
geolocalisation dans un zonage administratif

## 1.4.  Quels objectifs on se donne à fin novembre ? 

1. Recensement des sources et des solutions opensource : Peut aller assez vite
2. Code pour valoriser ce catalogue: temps de développement qui dépend en opensource
3. Packagisation ou APIfication de ce code: relativement rapide si le code est resté simple et propre
4. Sites avec interface de filtre: plus compliqué mais une première version pourrait être tentée

Fonctionnement par petits jalons avec des objectifs 
graduels

## 1.5. Peut-on définir des indicateurs de succès ? Lesquels ? 

- Nombre de réutilisations ou téléchargement est prématuré. 

- A ce stade de projet, pas d'indicateur évident. On va la jouer 
discrétionnaire.

# Atelier 2: "Etat des lieux de l'existant" (1 heure)

*Le but de cet atelier est de faire un état des lieux de l'existant, en partageant ce qui a déjà été fait par les membres de l'équipe et en recensant les ressources disponibles qui pourraient être utiles au projet. *

## 2.1. Qu'est-ce qui a déjà été fait ? 

## Recensement des sources et des API:

- https://cartonumerique.blogspot.com/p/les-donnees.html
- https://www.data.gouv.fr/fr/pages/donnees-geographiques/

### COG

1. COG: purement noms de commune, identifiants

* COG : insee.fr et référencé sur data.gouv
    + Identifié comme un des neufs jeux de données stratégiques de l'open-data par le service public de la donnée).
    + Les autres zonages qui sont non gérés officiellement par l'Insee : IRIS, EPCI, circonscriptions électorales, etc. 
    + Historique des fusions/disparitions de communes ajoute une complexité
* COG: 
    + Disponible par l'API données locales
    + SPARQL 

⚠️ les EPCI sont à cheval sur plusieurs départements

### Base des codes postaux

La poste, dispo sur
`data.gouv`. Peut être la galère car recoupe
pas directement les contours de communes

BAN: donne une adresse (x,y) : associée à la fois
au code postal et au code commune

### Shapefiles de l'IGN.

AdminExpress (nouveau nom
geofla), API de l'IGN sur geoservices: département,
région, EPCI, commune, canton.

Données fournies par un `.shp`en 2154. Enjeu du 
format: geoJSON de plus en plus adapté

Il y a les DROM mais pas les TOM.
Pour les TOM,
où trouve-t-on les shapefiles officiels ?

### Shapefile des IRIS

Fourni par l'Insee. 

### Shapefiles des circonscriptions

Dispo sur data.gouv
mais pas un fournisseur officiel ?


### API découpages administratifs.

COG, contours
communes, codes postaux, population, surface.
Requêtable via API. Pas de stockage pour le moment.
Code en JavaScript. 

### Shapefile des données carroyées

Pas un zonage d'administratif plus compliqué à court terme

Autres zonages d'étude: aire attraction des villes

### Cadastre

Cadastre fourni par la DGFIP à Etalab en .dxf et reconstitué en geojson
Difficile à court terme mais sera intéressant à réfléchir à moyen terme

### Autres

- https://corruss.gitlab.io/pitoolbox/reference/plot_map.html


## Outils

- COGugaison
- COGiter
- Pynsee : requête le COG, ; mais plutôt isoler la partie Géo dans un package dédié
- R-drees : fonctions pour placer les DROM, etc.
- Créacartes
- datawrapper
- flourish

## Personnes

- Charlotte
- Kim A.
- François S.
- Lionel C.
- Sébastien N.
- Julien J.
- ANCT
- Forum 
- Nicolas Berthelot (IGN)
- juliette et mael
- Thomas Gratier (Etalab)


### Faire un synthèse de l'atelier, en résumant l'état des lieux et en listant les solutions à tester à l'avenir 

- recensement de l'existant afin de minimiser la production de nouveau code
    - récolter le besoin utilisateur
    - contacter des experts pour bien lister de manière exhaustive
    - comparer les solutions existantes, avantages et défauts respectifs
- construire un package qui applique les meilleures solutions / astuces
- utiliser des standards (projection, encodage)
- objectifs : API rapide, facile d'utilisation et bien documentée


# Atelier 3 : "Travail sur les livrables attendus à la fin du programme et la méthodologie à utiliser" (2 heures)

Journée: lister les éléments à présenter aux gens (quasi un mail type)

## Calendrier

On commence par la phase de prospection

1️⃣ Recensement des sources et des solutions opensource : 
     + Horizon: mois juin
     + Output: un `markdown` édité de manière collaborative listant les sources brutes (déjà en 
parti fait mais pas oublier de lister les années/millésimes dispos)
et les codes/packages dispos en open-source. 
Pour les codes pas dispo en opensource mais reçu par mail, on pourrait demander
l'autorisation aux auteurs de mettre dans un petit dossier github

On rentre en phase de développement

2️⃣ Code pour valoriser ce catalogue: temps de développement qui dépend en opensource

Les critères pour arbitrer entre deux codes faisant la même chose:

- vitesse
- flexibilité
- documentation

On essaye de fournir un code qui donne un produit normalisé:

- input
- output

On commencerait par deux granularités fondamentales qui ne correspondent pas:

- niveau communal: matching au COG --> permettra les zonages supracommunaux. Commune enclavée: comment c'est géré par l'IGN ? 
- niveau code postal: sources la poste: pas sûr dispo toutes les années ? 

Dans les fonctions niveau utilisateur:

arguments

+ restrictions zones géographiques: département ça marche
+ année: ça dépendra des millésimes dispo de la poste
+ granularité: ça a du sens que pour le zonage administratif

input: nos sources open-data

output:

- intermédiaire: shapefiles en cache sous S3 pour accélérer les téléchargements et/ou 
changements de format
- final: 

Reste en 2154 mais à documenter

3️⃣ Packagisation ou APIfication de ce code: relativement rapide si le code est resté simple et propre

4️⃣ Sites avec interface de filtre: plus compliqué mais une première version pourrait être tentée

_L'objectif de cet atelier est de déterminer au sein de chaque groupe les jalons opérationnels de votre projet, ainsi que la production qui constituera le rendu majeur du projet.
Par exemple, un jalon peut être la mise en place d'une infrastructure, le développement d'un produit intermédiaire (documentation, API, logiciel, base de données, etc.), une contribution à un produit libre déjà existant, la réalisation d'une batterie de tests, etc.
La méthodologie qui sera déterminée pendant cet atelier pourra bien sûr être complétée etr évoluer au fil des projets, l'objectif de cette séance est de se donner un premier guide pour structurer les collaborations._

## Les parties prenantes du projet
#### Qui contribue au projet (noms et principales compétences) ? _TO DO_

#### Avec qui d'autre collaborer pour assurer la réussite du projet ? Pour chaque collaboration envisagée, indiquer la nature de la collaboration (partage de retours d'expériences, mise à disposition de données, écriture de code, etc.) : _TO DO_

### Le livrable final 
#### Nature du livrable (documentation, API, logiciel, base de données, etc.) et description sommaire (technologies) : _TO DO_
#### Les jalons intermédiaires (tests, développements, etc.): 
- Jalon "notre premier jalon" : nature et description
- Jalon "nos premiers tests" : 
- Jalon "notre deuxième jalon" : nature et description
- ...

#### Les premiers "quick wins" par lesquels nous voulons commencer
- ...

### Les sources de données envisagées (en phase d'entraîment, de tests, de production, etc.)
-
-

### Les technologies envisagées
- python3 / R / etc.
- bibliothèques ...
- framework web ...
- BDD ..., index ..., ETL ..., etc.

### L'infrastructure requise
- ...

### Des remarques sur la maintenance à long terme de la solution envisagée ?
- ...

------------
## Atelier 4 : "Recensement des besoins techniques (canal tchap ? repo git ? besoin d’infra ?)" (1 heure)
_Le but de cet atelier est de réfléchir aux canaux de travail collaboratif que vous allez employer._

### Communication interne :
#### Quel canaux de communication allez-vous utiliser préférentiellement ? Tchap, mails, etc. ?

### Planification
#### Comment gérer les tâches et les TO-DO ? Issues et discussions Github, Jira, Notion, etc. ?

### Le code
#### Où héberger le code ?
#### Comment gérer les branches git dans votre projet ?

### Les données
#### Comment partager des fichiers et des données ?
#### Où héberger les éventuelles bases de données ?

### Retour sur l'infrastructure
#### Où héberger quoi ? 
#### Avez-vous besoin de soutien infra ?

_S'il vous reste du temps, vous pouvez commencer à mettre en place ces outils (un salon tchap a déjà été créé pour chacun des projets), et comment à vous répartir des tâches, et pourquoi pas mettre à jour votre calendrier prévisionnel en conséquence._