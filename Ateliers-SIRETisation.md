## Atelier 1 : "Définition des besoins et cadrage des objectifs finaux" (1 heure)
L'objectif de cet atelier est de co-construire les objectifs du projet, et de définir son périmètre avec les membres de l'équipe et décrire les usages potentiels.
Présentation des membres de l'équipe

### Pour chaque participant: Nom, Prénom, AdministrationA quels besoins on cherche à répondre / à quel problème on cherche à apporter une solution ?

- Constanza Bello - Ministère du Travail - DARES
- Raphaël Bevenot - DNUM Intérieur - Datalab
- Milena Suarez Castillo - Insee
- Quentin Desrousseaux - Minstère de l'Economie - Bercy Hub
- Pierre-Etienne Devineau - Lab IA DINUM
- William Grison (à partir de l'atelier 3) - INPI

 1) Avoir une recherche nominale intelligente 
 2) Avoir une recherche multi-critères (noms, activité/secteur, géographie), avec des critères qui changent (seul le nom serait commun)
 3) Être capable de sortir n résultats par recherche
 4) Être capable de CORRIGER / VERIFIER qu'un SIRET indiqué est correct (parfois, les SIRET déclarés par une entreprise existent mais ne désignent pas le bon établissement)
 5) Avoir un champ "autre nom" facultatif qui contiendrait l'historique des noms/des franchises (attention, difficile à ajouter, car pas sources ouvertes)/des noms d'usage (l'INSEE en a, mais pas en sources ouvertes)




### Dans votre administration

- Bercy Hub : a mis en open data les informations du plan de relance, et ne disposait pas des SIREN/SIRET
- Santé : nécessité de vérifier des SIRET renseignés par des établissements de santé, qui sont parfois erronés
- Travail : reconnaître l'entreprise qui embauche un candidat à partir du nom de l'entreprise indiqué dans une offre
- Intérieur : Détection de fraude sur des garages fictifs, ou sur les opérateurs funéraires 
- Insee: appariement pour des finalités statistiques entre SIRENE et des données administratives et d'enquêtes

### Avez-vous connaissance d'autres administrations ayant ce type de besoin ?Les changements apportés par la solution qui vont résoudre le problèmeCadrage des objectifs finaux
- cf ci-dessus

### Périmètre
- Renseigner le plus de champs possibles sur une entreprise (champs de recheche : libellé, données géographiques - construites à partir du code postal, du CEDEX -, secteur, NAF, SIREN/SIRET candidats, dirigeants) et le comparer de manière floue à la base SIRENE

### Ce qui ne rentre pas dans le périmètre
- noms d'usages (SAUF s'il existe des sources ouvertes utilisables)

### Quels objectifs on se donne à fin novembre ?
- Développement d'un outil (API et/ou barre de recherche) traitant le besoin décrit ci-dessous

### Voyez-vous des compléments ou des modifications à apporter aux obctifs énoncés sur la page projet du site 10% ?Peut-on définir des indicateurs de succès ? Lesquels ?
- Mise en ligne d'un service réellement innovant
- Indicateurs de performance comparée de recherche sur différents outils en utilisant une base de données test constituée pour l'occasion (aussi peu biaisée que possible) 

## Atelier 2: "Etat des lieux de l'existant" (1 heure)

*Le but de cet atelier est de faire un état des lieux de l'existant, en partageant ce qui a déjà été fait par les membres de l'équipe et en recensant les ressources disponibles qui pourraient être utiles au projet. *

### Qu'est-ce qui a déjà été fait ?

Ce qui nous intéresse c'est la recherche multi-critères pour retrouver un établissement (plus qu'une entreprise)

- API SireneV3
- Fabrique des Ministères sociaux
- Annuaire des Entreprises (et pas des Etablissements) à la DINUM, à partir d'Elasticsearch sur la base SIRENE de l'INSEE, et certaines données INPI, ainsi que des sources ouvertes

- Solution en développement à l'INSEE (et non publiée) à base d'Elasticsearch et de réseaux siamois.

- API SireneV4 à venir, mais avec ses contraintes (de temporalité, de nombre de requêtes)
- [Paul-Antoine] voir aussi https://git.leximpact.dev/cquest/siretor basé sur PostGres

Les difficultés :
- recherche au niveau de l'entreprise
- fiabiliser les sources ouvertes (base FINES pour les hôpitaux, base des conventions collectives)
- question de l'historique des changements de nom d'établissementn, etc.
- sujet des entreprises non diffusibles

Comprendre comment travailler ensemble

### Avez-vous connaissance de repertoires open source sur lesquels on pourrait s'appuyer (ou éventuellement de solutions propriétaires) ? 
- Quel est l'apport de cette ressource au projet ? 
- Est-elle utilisable telle quelle ou des modifications de code sont-elles nécessaires ? 
- Eventuellement, prendre un peu de temps pour faire des recherches sur Internet
### Partage d'expérience 
- Ce qui a été testé (qui aurait fonctionné ou non, sur tel ou tel cas d'usage)
- Ce qui peut-être testé facilement ? (si possible, le tester dans cet atelier)
- Ce qu'on devrait tester plus tard 

### Faire un synthèse de l'atelier, en résumant l'état des lieux et en listant les solutions à tester à l'avenir 

## Atelier 3 : "Travail sur les livrables attendus à la fin du programme et la méthodologie à utiliser" (2 heures)

_L'objectif de cet atelier est de déterminer au sein de chaque groupe les jalons opérationnels de votre projet, ainsi que la production qui constituera le rendu majeur du projet.
Par exemple, un jalon peut être la mise en place d'une infrastructure, le développement d'un produit intermédiaire (documentation, API, logiciel, base de données, etc.), une contribution à un produit libre déjà existant, la réalisation d'une batterie de tests, etc.
La méthodologie qui sera déterminée pendant cet atelier pourra bien sûr être complétée etr évoluer au fil des projets, l'objectif de cette séance est de se donner un premier guide pour structurer les collaborations._

### Les parties prenantes du projet
#### Qui contribue au projet (noms et principales compétences) ? 
- Milena : bonne connaissance de la base SIRENE, et d'autres bases INSEE (ex : base du recensement), expérience d'Elasticsearch (api Python) sur la base des entreprises. A participé à la mise en place d'un réseau siamois pour enrichir conjoitement les données recensement et les données SIRENE. Maîtrise d'Onyxia, et co-organise le Funathon de l'INSEE.
- Constanza : data scientist, connaît les cas d'usage de la DARES, et sera accompagnée par une autre personne de la DARES
- Geoffrey : bonne connaissance de SIRENE et de plusieurs bases open data de donnée d'entreprises. Data engineer, expert de la partie ops et traitement d'ingénieur. Bonne maîtrise d'Elasticsearch. L'annuaire des entreprises a déjà une infrastructure en place (DAG Airflow pour mettre à jour la base, API en IO, proxy de filtrage des requêtes pour Elasticsearch, interface web de recherche directe - peu de possibilités de recherche avancée, et c'est volontaire), ainsi que des dépôts ouverts. Remarque : les résultats affichés sont triés par nombre d'entreprises ouvertes.
- Raphäel : dev, data analyst, data science, data engineering. Pas encore d'expérience en Elastic. Serveur en FastAPI.
- William : prend en main Elasticsearch (api Python), compétence data science et deep learning. Utilisateur de la base SIRENE de l'INSEE. Connaît bien les données INPI.
- PE :  python, dont Elastic python. Compétences back python et data science. Utilisateur de SIRENE.


#### Avec qui d'autre collaborer pour assurer la réussite du projet ? Pour chaque collaboration envisagée, indiquer la nature de la collaboration (partage de retours d'expériences, mise à disposition de données, écriture de code, etc.) : 
    - l'INPI : publication du code source de William. Accès aux équipes de l'INPI pour se documenter sur les données ouvertes proposées par l'INPI. *QUESTIONS* : peut-on accéder aux données sans passer par un FTP ? Peut-pn accéder aux données de test (après nettoyage d'éventuelles données non publiques).
    - Etalab : code Annuaire entreprise ouvert.
    - INSEE : le code pourra-t-il être mis à disposition de 10%, voire être publié en open source ?
    
    _1) Avoir une recherche nominale intelligente_
    _2) Avoir une recherche multi-critères (noms, activité/secteur, géographie), avec des critères qui changent (seul le nom serait commun)_
    _3) Être capable de CORRIGER / VERIFIER qu'un SIRET indiqué est correct (parfois, les SIRET déclarés par une entreprise existent mais ne désignent pas le bon établissement)_

    _4) Avoir un champ "autre nom" facultatif qui contiendrait l'historique des noms/des franchises (attention, difficile à ajouter, car pas sources ouvertes)/des noms d'usage (l'INSEE en a, mais pas en sources ouvertes)_

    

### Le livrable final 
#### Nature du livrable (documentation, API, logiciel, base de données, etc.) et description sommaire (technologies) :  
- une bibliothèque documentée permettant de construire un index Elasticsearch (à partir d'une base de donneés INSEE, et de diverses autres sources), de le mettre à jour, et d'effectuer des recherches. On laisse chaque administration désirant utiliser cette bibliothèque déployer son propre service en traitant une base de données qu'elle héberge localement.

#### Les briques :
-*bibliothèque avec pipeline de récupération/actualisation des données, piepline de génération d'Elasticsearch, code qui interroge Elastic sur un maximum de champs facultatifs, module de test de requêtage*. Un dépôt éventuel avec une *API pour servir les données*. 
- lib python d'Elastic (module elasticsearch) pour construction et requêtage  des index
- un ETL de notre choix pour l'acquisition et l'indexation des nouvelles données, et pour la mise à jour de la base de données (tout dumper, puis remplacer toute la base progressivement)
- tests avec pytest/unittest
- doc de tous les codes Python (docstrings ?)
- doc du schéma de données
- données des exemples d'appel à nos fonctions Elasticsearch adaptés à divers cas d'usage
- Eventuel dépôt *machine learning*.

#### Les jalons intermédiaires (tests, développements, etc.): 
- Jalon *"prise en main des données et des sources"* : acquisition des codes sources (code ouvert Annuaire Entreprise Etalab, solliciter le code interne INSEE et le code SocialGouv de la fabriques des Ministères sociaux, qu'on va inviter à collaborer au projet). Benchmark de ces codes.
- Jalon "Cartographie des données ouvertes intéressantes" : échanger avec l'INPI pour savoir comment récupérer de manière pratique leurs données ouvertes (aujourd'hui, les données sont déposées régulièrement sur un serveur auxquels l'annuaire entreprise accède en FTP), récupérer les diverses sources ouvertes (l'annuaire entreprises a commencé une carto), si possible les sources ouvertes régulièrement mises à jour
- Jalon *"mise en place d'une infrastructure commune de développement"* :  Onyxia pour héberger notre Elastic
- Jalon "notre deuxième jalon" : développement de modules documentés
- Jalon "traiter l'historique"

#### Les premiers "quick wins" par lesquels nous voulons commencer
- ajout d'informations géocodées dans un index, et recherche sur ce critère

### Les sources de données envisagées (en phase d'entraîment, de tests, de production, etc.)
- à compléter avec le premier jalon
-

### Les technologies envisagées
- python3 / R / etc.
- bibliothèques ...
- framework web ...
- BDD ..., index ..., ETL ..., etc.

### L'infrastructure requise
- Onyxia

### Des remarques sur la maintenance à long terme de la solution envisagée ?
- ...
------------
## Atelier 4 : "Recensement des besoins techniques (canal tchap ? repo git ? besoin d’infra ?)" (1 heure)
_Le but de cet atelier est de réfléchir aux canaux de travail collaboratif que vous allez employer._

### Communication interne :
#### Quel canaux de communication allez-vous utiliser préférentiellement ? Tchap, mails, etc. ?

Tchap pour la communication, github wiki pour partager des propositions/décisions structurées.
Mail pour contacter les parties prenantes qui ne sont pas encore embarquées dans le projet.

### Planification
#### Comment gérer les tâches et les TO-DO ? Issues et discussions Github, Jira, Notion, etc. ?

Kanban dans github project partagé.

### Le code
#### Où héberger le code ?

Github, avec des comptes perso, sur etalab-ia.

#### Comment gérer les branches git dans votre projet ?

Un dépôt data-prep + construction Elastic + requêtes Elastic
Un dépôt avec l'API

### Les données
#### Comment partager des fichiers et des données ?

Partage de données de test par github pour les données ouvertes de petite taille. Creuser si on peut mettre des données publiques issues de l'INSEE avec des adresses sur github.

#### Où héberger les éventuelles bases de données ?

Utilisation d'une base SQL tampon (PostgreSQL) ?
Persistance Elastic dans onyxia dans la phase de développement.
Phase de prod à décider plus tard si on veut exposer un service.

### Retour sur l'infrastructure
#### Où héberger quoi ? 

Onyxia en phase de développement.

#### Avez-vous besoin de soutien infra ?

Oui : possibilité de solliciter des experts Onyxia 

_S'il vous reste du temps, vous pouvez commencer à mettre en place ces outils (un salon tchap a déjà été créé pour chacun des projets), et comment à vous répartir des tâches, et pourquoi pas mettre à jour votre calendrier prévisionnel en conséquence._