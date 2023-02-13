

## Atelier 1 : "Définition des besoins et cadrage des objectifs finaux" (1 heure)

*L'objectif de cet atelier est de co-construire les objectifs du projet, et de définir son périmètre avec les membres de l'équipe et décrire les usages potentiels.* 

Au préalable, quelques ressources sur PIAF et OpenTerms
- https://etalab-ia.github.io/piaf_agent/installation/
- https://piaf.etalab.studio/francophonie-ia/
- https://piaf.etalab.studio/cas-usage/
- [Démontrateur de l'algo](https://huggingface.co/etalab-ia/camembert-base-squadFR-fquad-piaf?context=Etalab+est+une+administration+publique+fran%C3%A7aise+qui+fait+notamment+office+de+Chief+Data+Officer+de+l%27%C3%89tat+et+coordonne+la+conception+et+la+mise+en+%C5%93uvre+de+sa+strat%C3%A9gie+dans+le+domaine+de+la+donn%C3%A9e+%28ouverture+et+partage+des+donn%C3%A9es+publiques+ou+open+data%2C+exploitation+des+donn%C3%A9es+et+intelligence+artificielle...%29.+Ainsi%2C+Etalab+d%C3%A9veloppe+et+maintient+le+portail+des+donn%C3%A9es+ouvertes+du+gouvernement+fran%C3%A7ais+data.gouv.fr.+Etalab+promeut+%C3%A9galement+une+plus+grande+ouverture+l%27administration+sur+la+soci%C3%A9t%C3%A9+%28gouvernement+ouvert%29+%3A+transparence+de+l%27action+publique%2C+innovation+ouverte%2C+participation+citoyenne...+elle+promeut+l%E2%80%99innovation%2C+l%E2%80%99exp%C3%A9rimentation%2C+les+m%C3%A9thodes+de+travail+ouvertes%2C+agiles+et+it%C3%A9ratives%2C+ainsi+que+les+synergies+avec+la+soci%C3%A9t%C3%A9+civile+pour+d%C3%A9cloisonner+l%E2%80%99administration+et+favoriser+l%E2%80%99adoption+des+meilleures+pratiques+professionnelles+dans+le+domaine+du+num%C3%A9rique.+%C3%80+ce+titre+elle+%C3%A9tudie+notamment+l%E2%80%99opportunit%C3%A9+de+recourir+%C3%A0+des+technologies+en+voie+de+maturation+issues+du+monde+de+la+recherche.+Cette+entit%C3%A9+charg%C3%A9e+de+l%27innovation+au+sein+de+l%27administration+doit+contribuer+%C3%A0+l%27am%C3%A9lioration+du+service+public+gr%C3%A2ce+au+num%C3%A9rique.+Elle+est+rattach%C3%A9e+%C3%A0+la+Direction+interminist%C3%A9rielle+du+num%C3%A9rique%2C+dont+les+missions+et+l%E2%80%99organisation+ont+%C3%A9t%C3%A9+fix%C3%A9es+par+le+d%C3%A9cret+du+30+octobre+2019.%E2%80%89+Dirig%C3%A9+par+Laure+Lucchesi+depuis+2016%2C+elle+rassemble+une+%C3%A9quipe+pluridisciplinaire+d%27une+trentaine+de+personnes.&question=Comment+s%27appelle+le+portail+open+data+du+gouvernement+%3F)
- https://search.piaf.etalab.studio/dila
- https://etalab-ia.github.io/knowledge-base/piaf/howtos/index.html
- Open terms Archiv : https://opentermsarchive.org/fr
- https://www.deepset.ai/weaviate-vector-search-engine-integration

### Présentation des membres de l'équipe 
- Pour chaque participant: Nom, Prénom, Administration
- Daphné Pertsekos - Gendarmerie
- Gladys Baudet - DREES, MSS

### A quels besoins on cherche à répondre / à quel problème on cherche à apporter une solution ?
- Répondre à la demande du lanceur de projet : moteur de recherche et interrogation des différentes CGU
- Valider les plaintes en lignes en s'assurant que tous les éléments nécessaires ont été fournis
- Questions/réponses droits des patients
- Mémos et notes pour que les gendarmes puissent interroger la base documentaire qui régit leurs fonctions

### Les changements apportés par la solution qui vont résoudre le problème
- 1

### Cadrage des objectifs finaux : 
- Périmètre : CGU (et pré-plaintes si accès aux données possible) : 
    - bloc requêtage pour récupérer les paragraphes d'intérêt
    - bloc PIAF pour chercher la réponse dans chaque bloc

- Ce qui ne rentre pas dans le périmètre 
    - correction orthographique des questions/réponses
    - 

- Quels objectifs on se donne à fin novembre ? 
    - 

- Voyez-vous des compléments ou des modifications à apporter aux objectifs énoncés sur la page projet du site 10% ? 
    - récupérer plusieurs éléments non contigus dans un même paragraphe
    - détecter qu'il n'y a pas de réponse / réponse "je ne sais pas"
    - numération / comparaison
    - comparer les réponses des différentes CGU

### Peut-on définir des indicateurs de succès ? Lesquels ? 
- avoir un moteur de recherche par mots-clés dans les différentes CGU
- avoir déployé piaf sur ces CGU

- comparer le gain de temps entre l'existant et la solution implémentée

## Atelier 2: "État des lieux de l'existant" (1 heure)

*Le but de cet atelier est de faire un état des lieux de l'existant, en partageant ce qui a déjà été fait par les membres de l'équipe et en recensant les ressources disponibles qui pourraient être utiles au projet. *

### Qu'est-ce qui a déjà été fait ? 
- [Moteur d’agrégation des CGU]( https://github.com/OpenTermsArchive) 



### Avez-vous connaissance de répertoires open source sur lesquels on pourrait s'appuyer (ou éventuellement de solutions propriétaires) ? 

- [haystack](https://github.com/deepset-ai/haystack)

  - Permet d'orchestrer les différentes phases du pipeline : document retrieval, question answering, et éventuellement summarization. 

  - Ressource utilisable telle quelle ou des modifications de code sont-elles nécessaires ? 
Semble utilisable tel quel

- [Weaviate](https://github.com/semi-technologies/weaviate)

  - Weaviate is a low-latency vector search engine with out-of-the-box support for different media types (text, images, etc.). It offers Semantic Search, Question-Answer-Extraction, Classification, Customizable Models (PyTorch/TensorFlow/Keras), and more. Built from scratch in Go.

  - Permet d'intégrer n'importe quel modèle de hugging face, et intégrable à haystack. 


### Partage d'expérience 


- Ce qui a été testé (qui aurait fonctionné ou non, sur tel ou tel cas d'usage)

 - PIAF sur pré plaintes en ligne, premiers résultats encourageants.

- Ce qui peut-être testé facilement ? (si possible, le tester dans cet atelier)
Comportement de PIaf avec des tableaux (Sur un exemple, il galère)

- Ce qu'on devrait tester plus tard 



### Faire un synthèse de l'atelier, en résumant l'état des lieux et en listant les solutions à tester à l'avenir 


## Atelier 3 : "Travail sur les livrables attendus à la fin du programme et la méthodologie à utiliser" (2 heures)

_L'objectif de cet atelier est de déterminer au sein de chaque groupe les jalons opérationnels de votre projet, ainsi que la production qui constituera le rendu majeur du projet.
Par exemple, un jalon peut être la mise en place d'une infrastructure, le développement d'un produit intermédiaire (documentation, API, logiciel, base de données, etc.), une contribution à un produit libre déjà existant, la réalisation d'une batterie de tests, etc.
La méthodologie qui sera déterminée pendant cet atelier pourra bien sûr être complétée etr évoluer au fil des projets, l'objectif de cette séance est de se donner un premier guide pour structurer les collaborations._

### Les parties prenantes du projet
#### Qui contribue au projet (noms et principales compétences) ? 
- Programme 10%

#### Avec qui d'autre collaborer pour assurer la réussite du projet ? Pour chaque collaboration envisagée, indiquer la nature de la collaboration (partage de retours d'expériences, mise à disposition de données, écriture de code, etc.) : 
- Matti Schneider, Open Terms Archive, mise à disposition des données

### Le livrable final 
#### Nature du livrable (documentation, API, logiciel, base de données, etc.) et description sommaire (technologies) : 
- Démonstrateur haystack/piaf sur les CGU

_/!\ Pas de données annotées, donc pas de moyen de mesurer la qualité du résultat ..?_

#### Les jalons intermédiaires (tests, développements, etc.): 
- Contact avec le porteur de projet
- Preprocessing des .md (5/6 fichiers de base), 
- Transformation en documents utilisables par Haystack
- Développement de la pipeline Haystack utilisant Piaf
- Page web de résultats using [piaf agent](https://github.com/etalab-ia/piaf_agent)
    - OU notre propre Streamlit pour ajouter un bouton "Etes-vous satisfait de la réponse ?" pour évaluer l'outil
- Preprocess l'ensemble des CGU et store dans une BDD

#### Questions en suspens, à poser au porteur de projet
- Annotations sur CGU ? Si porteur de projet (pour validation)
- Appel à la communauté Open Terms Archive pour annotations ?
    - Permettrait l'ajout d'une métrique
    - Permettrait d'ajouter un module data augmentation
- Cas d'usage type ? 
- "Améliorer" PIAF => nécessiterait beaucoup d'annotations ?
- Reproduire Usable Privacy => quelle partie ?
- Premier jet sur OTA airlines => repérer les mentions obligatoires et créer un dataset avec des paragraphes obligatoires manquants

### Les sources de données envisagées (en phase d'entraînement, de tests, de production, etc.)
- Open Terms Archive

### Les technologies envisagées
- python3
- [SSPCloud](https://datalab.sspcloud.fr/)


### Des remarques sur la maintenance à long terme de la solution envisagée ?
- Nécessite feed des données OTA plutôt qu'un dump


------------
## Atelier 4 : "Recensement des besoins techniques (canal tchap ? repo git ? besoin d’infra ?)" (1 heure)
_Le but de cet atelier est de réfléchir aux canaux de travail collaboratif que vous allez employer._

### Communication interne :
#### Quel canaux de communication allez-vous utiliser préférentiellement ? Tchap, mails, etc. ?
 - Tchap

### Planification
#### Comment gérer les tâches et les TO-DO ? Issues et discussions Github, Jira, Notion, etc. ?
- Tag dans les tâches
- Issues

### Le code
#### Où héberger le code ?
- Organisation 10% ?
- Sinon repo perso

#### Comment gérer les branches git dans votre projet ?
- une branche principale
- branche par nouvel élément de la pipeline

### Les données
#### Comment partager des fichiers et des données ?
- OTA déjà sur github

#### Où héberger les éventuelles bases de données ?
- 

### Retour sur l'infrastructure
#### Où héberger quoi ? 
#### Avez-vous besoin de soutien infra ?

_S'il vous reste du temps, vous pouvez commencer à mettre en place ces outils (un salon tchap a déjà été créé pour chacun des projets), et comment à vous répartir des tâches, et pourquoi pas mettre à jour votre calendrier prévisionnel en conséquence._