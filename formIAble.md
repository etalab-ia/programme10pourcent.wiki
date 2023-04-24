# Atelier de cadrage des avant-projets (1h30)

*L'objectif de cet atelier est de cerner les objectifs du projet, l'impact visé et de de proposer un périmètre et des usages cibles.* 

### Présentation des participants de l'atelier
- Jean-Baptiste Delfau - Data scientist (Gendarmerie Nationale) - jean-baptiste.delfau@gendarmerie.interieur.gouv.fr
- Clément Guenais - Data urbanist (Ministère de l'Intérieur) - clement.guenais@interieur.gouv.fr
- Belkacem Laimouche - Data scientist (DGAC) - belkacem.laimouche@aviation-civile.gouv.fr
- Lucie Le Rolland - Data scientist (DINUM) - lucie.le-rolland@data.gouv.fr
- Etienne Maeght - Data scientist (INSEE) - etienne.maeght@insee.fr
- Daphné Pertsékos - Data scientist (Gendarmerie Nationale) - daphne.pertsekos@gendarmerie.interieur.gouv.fr
- Tom Seimandi - Data scientist (INSEE) - tom.seimandi@insee.fr
- Lionel Vogelsgsang - Data scientist (Ministère de la Justice) - lionel.vogelsgsang@justice.gouv.fr

### A quels besoins cherche-t-on à répondre / à quel problème cherche-t-on à apporter une solution ?
Créer une boîte à outils permettant de réaliser facilement de l'extraction de textes et de tableau à partir de documents images
- Est-ce un besoin de votre service ? Oui
- Si pertinent, à quelles autres services pourrait-on également apporter cette solution ?

### Idéalement, quel impact aura la solution que vous visez ? Quelles difficultés résorbera-t-elle, ou quelles nouvelles possibilités apportera-t-elle ?

Le but est de rassembler des solutions technologiques existantes et disséminées au sein de diverses administrations, de les compiler et de les mettre à disposition des ministères afin de permettre une extraction rapide, fiable et sans connaissances techniques avancées. 

### Cadrage des objectifs finaux : 
- Ce qui est dans le périmètre 
Fonctions de prétraitement d'images, de segmentation de documents, de détection d'objets (tableaux, images, etc) et d'extraction de texte.
Création d'une interface utilisateur.
- Ce qui est exclu du périmètre  
Extraction d'entités nommées, entraînement de modèles d'OCR, extraction du style d'un document (mots en gras, surlignés, etc)
- Quels objectifs d'ici l'été ? Quels objectifs d'ici la fin de la saison 2023 ?
- Lister toutes les fonctionnalités essentielles dans le prétraitement
- Faire l'inventaire de ce qui est déjà codé
- Monter en compétence sur Tesseract python
- Constituer un corpus de texte annoté

### Peut-on définir des indicateurs de succès ? Lesquels ? 
On peut définir des indicateurs de succès pour les différentes tâches du projet (identification de paragraphes, de lignes, d'images, extraction du texte, identification de tableaux, etc)

### Quelles sont les compétences clefs à réunir pour ce projet ?
Gestion de projet, python, machine-learning

## État des lieux de l'existant

*Le but de cet atelier est de faire un état des lieux de l'existant, en partageant ce qui a déjà été fait par les membres de l'équipe et en recensant les ressources disponibles qui pourraient être utiles au projet.*

### Qu'est-ce qui a déjà été fait ? 
La Banque de France dispose déjà d'outils d'extraction d'informations performants. Par ailleurs, certaines équipes de la DGA se sont penchées sur l'extraction de données tabulaires.
### Avez-vous connaissance de répertoires open source sur lesquels on pourrait s'appuyer (ou éventuellement de solutions propriétaires) ? 
Modèles OCR: Tesseract, Grobid
- Quel est l'apport de cette ressource au projet ? 
- Est-elle utilisable telle quelle ou des modifications de code sont-elles nécessaires ? 
Ces modèles fonctionnent beaucoup mieux lorsque l'image a déjà été segmentée.
- Éventuellement, prendre un peu de temps pour faire des recherches sur Internet
### Partage d'expérience 
- Ce qui a été testé (qui aurait fonctionné ou non, sur tel ou tel cas d'usage)
- Ce qui peut-être testé facilement ? (si possible, le tester dans cet atelier)
- Ce qu'on devrait tester plus tard 

### Faire une synthèse de l'atelier, en résumant l'état des lieux et en listant les solutions à tester à l'avenir 


## Livrable et méthodologie

_L'objectif de la suite de l'atelier est de déterminer au sein de chaque groupe les jalons opérationnels de votre projet, ainsi que la production qui constituera le rendu majeur du projet.
Par exemple, un jalon peut être la mise en place d'une infrastructure, le développement d'un produit intermédiaire (documentation, API, logiciel, base de données, etc.), une contribution à un produit libre déjà existant, la réalisation d'une batterie de tests, etc.
La méthodologie qui sera déterminée pendant cet atelier pourra bien sûr être complétée et évoluer au fil du projet, l'objectif de cette séance est de se donner un premier guide pour structurer les collaborations._

### Les parties prenantes du projet
#### Qui contribue au projet (noms et principales compétences) ? 
#### Avec qui d'autre collaborer pour assurer la réussite du projet ? Pour chaque collaboration envisagée, indiquer la nature de la collaboration (partage de retours d'expériences, mise à disposition de données, écriture de code, etc.) : 
### Le livrable final 
#### Nature du livrable (documentation, API, logiciel, base de données, etc.) et description sommaire (technologies) : 
#### Les jalons intermédiaires (tests, développements, etc.): 
- Jalon "notre premier jalon" : nature et description
- Jalon "nos premiers tests" : 
- Jalon "notre deuxième jalon" : nature et description
- ...

#### Les premiers "quick wins" par lesquels nous voulons commencer
- mettre en place des fonctions basiques de traitement d'images
- inventorier ce qui a été produit et pourrait être partagé par la Banque de France
- faire tourner tesseract sur un texte simple

### Les sources de données envisagées (en phase d'entraîment, de tests, de production, etc.)
-
-

### Les technologies envisagées
- python3
- pytesseract, tablenet
- fastapi

### L'infrastructure requise
- ...

### Des remarques sur la maintenance à long terme de la solution envisagée ?
- ...
