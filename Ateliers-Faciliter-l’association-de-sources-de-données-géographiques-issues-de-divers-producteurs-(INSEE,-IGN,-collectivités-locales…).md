Notes issues des ateliers du 13 et 14 juin 2020:

- [Atelier 1️⃣ "Définition des besoins et cadrage des objectifs finaux"](#atelier1)
- [Atelier 2️⃣ ](#atelier2)
- [Atelier 3️⃣ ](#atelier3)

----------
# Atelier 1️⃣ "Définition des besoins et cadrage des objectifs finaux" {#atelier1}

*L'objectif de cet atelier est de co-construire les objectifs du projet, et de définir son périmètre avec les membres de l'équipe et décrire les usages potentiels.* 

## :one: A quels besoins on cherche à répondre / à quel problème on cherche à apporter une solution ?

- Enjeu pour nombreuses administrations (producteurs de données qui mettent à disposition des données géographiques, administrations qui valorisent des données géographiques)
- Enjeu pour la recherche et les journalistes

On peut résoudre des difficultés de valorisation de données
géographiques pour tous ces publics

## 2️⃣ Les changements apportés par la solution qui vont résoudre le problème

Aujourd'hui, la valorisation de données géographiques peut-être pénible car il faut récupérer des
sources diverses et pas toujours évidentes à apparier. 
De nombreuses administrations ou labos de recherche ont développé des solutions 
pour mettre en cohérence les fichiers géographiques en amont (shapefiles et COG)^[L'IGN devrait à termes développer une plateforme pour harmoniser les données qu'elle produit (sous le nom geoplateforme) mais ce n'est pas immédiat et ce n'est pas exactement la même chose que nous]. 

Les ressources existantes sont listées [plus bas 👇](#recensement).

L'objectif est de développer un outil léger pour l'utilisateur, user-friendly
avec de la documentation claire et interactive. 

## 3️⃣ Cadrage des objectifs finaux : 

- 4 objectifs consécutifs qui apparaissent jouables à court terme
    * Catalogue des sources IGN et Insee et de la manière dont on peut
les associer : faire connaître existant (geodata.gouv.fr)
    * production de code et d'un site web pour valoriser ça (sélecteurs pour jouer 
la granularité,
l'année, restriction zone géographique). Le site web joue
un peu le rôle de doc vivante. 
    * Recenser et normaliser les solutions qui existent

Pour le calendrier 👇 

⚠️ On peut potentiellement faire rentrer beaucoup de choses dans le projet. On va
restreindre le périmètre pour éviter d'être noyé:
par exemple la geolocalisation dans un zonage administratif
(_donne moi un $(x,y)$ je te donnerai les zonages auquel tu
appartiens_) n'est pas envisagée dans une première version
du projet

## 4️⃣ Quels objectifs on se donne à fin novembre ? 

1. Recensement des sources et des solutions opensource : 
     + Peut aller assez vite
2. Code pour valoriser ce catalogue:
     + temps de développement qui dépend de la phase de prospective/recensement
3. Packagisation ou APIfication de ce code:
     + relativement rapide si le code est resté simple et propre
4. Sites avec interface de filtre:
     + plus compliqué mais une première version pourrait être tentée

Fonctionnement par petits jalons avec des objectifs 
graduels. Plus d'éléments sur le calendrier 👇 
ou la méthode de travail 👇 

## 5️⃣ Peut-on définir des indicateurs de succès ? Lesquels ? 

- Nombre de réutilisations ou téléchargement est prématuré. 

- A ce stade de projet, pas d'indicateur évident. On va la jouer 
discrétionnaire.

-----------------
# Atelier 2️⃣ "Etat des lieux de l'existant" {#atelier2}

*Le but de cet atelier est de faire un état des lieux de l'existant, en partageant ce qui a déjà été fait par les membres de l'équipe et en recensant les ressources disponibles qui pourraient être utiles au projet. *

## 1️⃣ Qu'est-ce qui a déjà été fait ? {#recensement}

### 1. Recensement des sources et des API:

Les posts web où on a des infos sur les sources dispos:

- https://cartonumerique.blogspot.com/p/les-donnees.html
- https://www.data.gouv.fr/fr/pages/donnees-geographiques/

### Le COG

COG: purement noms de commune, identifiants

* COG : insee.fr et référencé sur data.gouv
    + Identifié comme un des neufs jeux de données stratégiques de l'open-data par le service public de la donnée).
    + Les autres zonages qui sont non gérés officiellement par l'Insee : IRIS, EPCI, circonscriptions électorales, etc. 
    + Historique des fusions/disparitions de communes ajoute une complexité
* COG: 
    + Disponible par l'API données locales
    + SPARQL 

⚠️ les EPCI sont à cheval sur plusieurs départements. A priori pas un souci de prendre
comme niveau d'analyse fondamental la commune (on verra plus tard pour le 
niveau infracommunal)

### Base des codes postaux

La Poste, dispo sur
`data.gouv`. Peut être la galère car recoupe
pas directement les contours de communes. 
C'est donc pas un supracommunal mais un zonage alternatif. 

> 💭 __Remarque__: La BAN donne une adresse _(x,y)_ : associée à la fois
au code postal et au code commune

### Shapefiles de l'IGN.

- `AdminExpress`(nouveau nom
geofla)
- API de l'IGN sur geoservices:

Accès aux niveaux : département,
région, EPCI, commune, canton.

Données fournies par un `.shp`en 2154. Enjeu du 
format: `geoJSON` de plus en plus adapté

> ⚠️ **Warning**: Il y a les DROM mais pas les TOM.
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


## 2. Outils

- COGugaison
- COGiter
- Pynsee : requête le COG, ; mais plutôt isoler la partie Géo dans un package dédié
- R-drees : fonctions pour placer les DROM, etc.
- Créacartes
- datawrapper
- flourish
- https://github.com/etalab/geohisto

## 2️⃣ Recensement des personnes

Les personnes de la stat publique:

- Charlotte
- Kim A.
- François S.
- Lionel C.
- Sébastien N.
- Juliette et Mael

Les personnes de l'administration:
- Julien J.
- ANCT
- Forum 
- Nicolas Berthelot (IGN)
- Thomas Gratier (Etalab)

Les autres personnes:

- Hugues Pecout
- Ronan Ysebeart

⚠️ Faire un mail type, ce sera utile

## 3️⃣ Faire un synthèse de l'atelier, en résumant l'état des lieux et en listant les solutions à tester à l'avenir 

- Recensement de l'existant afin de minimiser la production de nouveau code
    - récolter le besoin utilisateur
    - contacter des experts pour bien lister de manière exhaustive
    - comparer les solutions existantes, avantages et défauts respectifs
- construire un package qui applique les meilleures solutions / astuces
- utiliser des standards (projection, encodage)
- objectifs : API rapide, facile d'utilisation et bien documentée

----------------
# Atelier 3️⃣ "Travail sur les livrables attendus à la fin du programme et la méthodologie à utiliser" {#atelier3}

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

- niveau communal: matching au COG --> permettra les zonages supracommunaux. Commune enclavée: comment c'est géré par l'IGN ? juillet
- niveau code postal: sources la poste: pas sûr dispo toutes les années ?  août

Dans les fonctions niveau utilisateur:

arguments

+ restrictions zones géographiques: département ça marche
+ année: ça dépendra des millésimes dispo de la poste
+ granularité: ça a du sens que pour le zonage administratif

input: nos sources open-data

3️⃣ Packagisation ou APIfication de ce code: relativement rapide si le code est resté simple et propre

objectif de septembre à mi octobre

4️⃣ Sites avec interface de filtre: plus compliqué mais une première version pourrait être tentée

objectif mi-octobre fin novembre


### Le livrable final 

output:

- intermédiaire: shapefiles en cache sous S3 pour accélérer les téléchargements et/ou 
changements de format (caché à l'utilisateur)
- final: API requêtée par l'utilisateur

Shapefiles reste en 2154 mais à documenter

Output de l'API: un fichier. Mais problème des .shp avec leurs 4 fichiers ?


### Les premiers "quick wins" par lesquels nous voulons commencer

catalogue


### Les technologies envisagées

- existant en `r` mais on reprned pas tout
- notre code en python
- api appelée dans langage désiré

Langage de dev de l'API : on se résrve le choix plus tard

### L'infrastructure requise

- SSPCloud pour hébergement de l'aPI
- SSPCloud pour stockage des output intermédiaures
- SSPCloud pour faire du python 😎 

### Des remarques sur la maintenance à long terme de la solution envisagée ?

Code maintenu par des bénévoles, _best effort_. 

hébérgement sur sspcloud et mainteneurs bénévoles. A long terme, il faudrait
une reprise institutionnelle (IGN ou Insee)

------------
## Atelier 4 : "Recensement des besoins techniques (canal tchap ? repo git ? besoin d’infra ?)" (1 heure)
_Le but de cet atelier est de réfléchir aux canaux de travail collaboratif que vous allez employer._

### Communication interne :
#### Quel canaux de communication allez-vous utiliser préférentiellement ? Tchap, mails, etc. ?

Tchap pour le début, puis si l'ampleur du projet le requiert, basculement sur Slack

### Planification
#### Comment gérer les tâches et les TO-DO ? Issues et discussions Github, Jira, Notion, etc. ?

Issues sur GitHub par habitude professionnelle. Gestion des TO-DO sur GitHub également, via les tasks dans les Issues. 

### Le code
#### Où héberger le code ?

GitHub, le dépôt est déjà créé : https://github.com/InseeFrLab/cartogether.

#### Comment gérer les branches git dans votre projet ?

Fonctionnement par branche uniquement, via les pull requests.
Puis discussions, et seulement suite à validation interne produire une merge en master.

### Les données
#### Comment partager des fichiers et des données ?

Stockage du SSP Cloud.

#### Où héberger les éventuelles bases de données ?

Éviter de passer par des BDD pour alléger la solution de transmission de l'info et ne pas rajouter de nouvelles sources. Exploitation de fichiers plats. Utilisation de tables intermédiaires pour réduire les temps d'accès des requêtes, stockées également sur le SSP Cloud. 

### Retour sur l'infrastructure

#### Où héberger quoi ? 

Code : https://github.com/InseeFrLab/cartogether
Données intermédiaires : Stockage SSP Cloud
L'API : déploiement sur le SSP Cloud pour le POC. Transition vers une infrastructure de production si succès du projet.

#### Avez-vous besoin de soutien infra ?

Pas à court terme, mais on garde en tête l'opportunité d'appeler à l'aide.

_S'il vous reste du temps, vous pouvez commencer à mettre en place ces outils (un salon Tchap a déjà été créé pour chacun des projets), et comment à vous répartir des tâches, et pourquoi pas mettre à jour votre calendrier prévisionnel en conséquence._