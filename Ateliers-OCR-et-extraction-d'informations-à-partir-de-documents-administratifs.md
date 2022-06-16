# Ateliers autour du projet "OCR et extraction d'informations à partir de documents administratifs"

## Atelier 1 : "Définition des besoins et cadrage des objectifs finaux" (1 heure)

*L'objectif de cet atelier est de co-construire les objectifs du projet, et de définir son périmètre avec les membres de l'équipe et décrire les usages potentiels.* 

### Présentation des membres de l'équipe 
#### Pour chaque participant: Nom, Prénom, Administration

- Hermann Woehrel: DTNUM, data scientist
- Pavel Soriano: HAS, data scientist
- Jean-Baptiste Delfau: DGGN, data scientist
- Fabrice Jourdan: DNUM du Ministère de l'Intérieur, data scientist
- Guillaume Vimont : Labo BI du Ministère des Armées, data scientist
- Théo Zangato : Labo BI du Ministère des Armées, data scientist
- Julie Mordacq : Labo BI du Ministère des Armées, data scientist
- Alix Mansueto : Labo BI du Ministère des Armées, data scientist
- Franck Dazin : INPI, data scientist 


### A quels besoins on cherche à répondre / à quel problème on cherche à apporter une solution ?

####  DGGN : 
- extraction de données des CV afin d'alimenter un SIRH 
- extraction de données (profils/compétences/infos annexes) des fiches de postes afin d'apparier des postes / candidats 

#### Ministère des Armées 
- Extraction de tableaux dans des documents (afin de faire des synthèse pour de la veille antiterrorsite)
- Extraction de données de fiches de postes pour faire une cartographie de compétences 

#### HAS : 
Extraction de bonnes pratiques des rapports de recommandations (en open data, PDF numériques)
- PDF/ua : on peut utiliser PDFminer pour les transposer en de la données structurée qui ressemble html avec des balises
- D'autres PDF sont numériques mais pas sous ce format  
A extraire des PDF: un PDF traite d'un médicament, bonnes pratiques à extraire par document. 
But intermédiaire : extraire les recommandations pour indexer les documents dans Elastic Search et avoir un moteur de recherche dans les documents. 
But final: vérifier via le SNDS si les bonnes pratiques sont suivies ou pas. 

#### INPI : 
contrats de session en PDF (rendus publics uniquement lorsqu'il n'y a pas de données personnelles), contrôler que les numéros saisis dans le front office sont les même que ceux des contrats. OCRiser les PDF et aller chercher les numéros. Solution Abbyy (solution propriétaire spécialisée dans le scan de factures). Partie extraction d'info avec regex (numéro à extraire donc règles simples).
Besoins en extraction d'info sur les inscriptions aux registres: numéros de brevets, marques, etc et identifier les intervenants. Ce sont des documents publiés avec certaines info 
Flouter les documents PDF pour retirer les éléments à caractères personnels (repérer les titres d'identité


### Les changements apportés par la solution qui vont résoudre le problème

### Cadrage des objectifs finaux : 

#### Périmètre 
On se concentre sur des documents en français au vu des cas d'usages pressentis
#### Ce qui ne rentre pas dans le périmètre 
HTR (Handwritten text recognition) : pourrait être intéressant mais dépriorisé dans un premier temps

#### Quels objectifs on se donne à fin novembre ? 

- Brique OCR (inclu le prétraiement en lien avec la qualité de l'image)
- Brique de compréhension de documents (comprendre la structure du doc (zones dans le document, titres, chapitres, etc. )
- Extraction d'informations 
- Enrichissement de documents avec des métadonnées 
- Brique de corrections d'erreur 

#### Voyez-vous des compléments ou des modifications à apporter aux objectifs énoncés sur la page projet du site 10% ? 

### Peut-on définir des indicateurs de succès ? Lesquels ? 

- Est-ce qu'on a extrait tout ce qu'on voulait ? 
- Est- ce que l'info extraite est correcte ? 

## Atelier 2: "Etat des lieux de l'existant" (1 heure)

*Le but de cet atelier est de faire un état des lieux de l'existant, en partageant ce qui a déjà été fait par les membres de l'équipe et en recensant les ressources disponibles qui pourraient être utiles au projet.*

### Qu'est-ce qui a déjà été fait ? 
- Modèles d'extraction d'info pour les cartes d'identité, les bulletins de salaire : https://github.com/etalab-ia/ocr-xtract 
- Travaux sur l'extraction de données tableaux avec OpenCV (pas encore de code publié)
- NER : Spacy, FlauBERT
- App d'OCRisation de PDF avec la librairie OCRmyPDF: https://github.com/etalab-ia/pdf_api 
- INPI : app de recherche dans un PDF image, utilise la librairie Fitz (https://pymupdf.readthedocs.io/en/latest/module.html )


### Avez-vous connaissance de répertoires open source sur lesquels on pourrait s'appuyer (ou éventuellement de solutions propriétaires) ? 
- Quel est l'apport de cette ressource au projet ? 
- Est-elle utilisable telle quelle ou des modifications de code sont-elles nécessaires ? 
- Éventuellement, prendre un peu de temps pour faire des recherches sur Internet
### Partage d'expérience 

#### OCR
* Doctr
* Tesseract -> a aussi un mode de segmentation 
* OpenCV: extraction de tableaux, lignes, colonnes 
* Tabula: Extraction de tableaux :  (ne marche bien que pour les cas simples)
* OCRmyPDF
* PDFtoImage

#### Extraction d'infos 
* Grobid
* PDFAtto 
* PDF Miner 
* LayoutLMv2
* Tika 
* Camelot : PDF numérisé (ne marche pas pour des PDF images). Nécessite d'installer Poppler (plutôt que GoScript) 

#### NER : 
CamemBERT, FLAUBERT, Spacy (le modèle pré-entrainé ne marche pas bien sur des documents spécifiques)

#### Coreference : 
AllenNLP

#### Analyses sémantiques :
Bee4Sense (pas open source, pas terrible selon JBD), NOOJ

#### Text segmentation 
* https://paperswithcode.com/dataset/textseg

ElasticSearch (suite ELK plus python) pour du stockage de documents (son identifiant, son texte extrait, ses métadonnées)

#### Méthodologies testées : 
* Recherche d'information dans un texte à partir d'un dictionnaire : Spacy - PhraseMatcher
* Extraction par pattern (RegExp)

#### Annotation 
* LabelStudio 
* Doccano 

### A tester 

DocSegTR : https://arxiv.org/pdf/2201.11438.pdf / https://github.com/biswassanket/DocSegTr
CrossDomain Document Object Detection : https://arxiv.org/abs/2003.13197 
Footnote mark detection : pas de lib Python à notre connaissance 
Grobid et l'application de Grobid par Allen Institude : https://scia11y.org/ 
Rubrix : annotation 

### Faire un synthèse de l'atelier, en résumant l'état des lieux et en listant les solutions à tester à l'avenir 


## Atelier 3 : "Travail sur les livrables attendus à la fin du programme et la méthodologie à utiliser" (2 heures)

_L'objectif de cet atelier est de déterminer au sein de chaque groupe les jalons opérationnels de votre projet, ainsi que la production qui constituera le rendu majeur du projet.
Par exemple, un jalon peut être la mise en place d'une infrastructure, le développement d'un produit intermédiaire (documentation, API, logiciel, base de données, etc.), une contribution à un produit libre déjà existant, la réalisation d'une batterie de tests, etc.
La méthodologie qui sera déterminée pendant cet atelier pourra bien sûr être complétée etr évoluer au fil des projets, l'objectif de cette séance est de se donner un premier guide pour structurer les collaborations._

### Les parties prenantes du projet
#### Qui contribue au projet (noms et principales compétences) ? _TO DO_

Pavel: travailler sur l'extraction des entêtes / structure d'un document. Grobid. Faire une pipeline d'entrainement d'un modèle Grobid sur des documents qui ne soient pas des papiers scientifiques. Pourrait s'appliquer aux documents scientifiques. 

L'interface développée de l'INPI serait utile pour permettre à l'utilisateur de valider visuellement les données extraites. 

Hermann : OCRiser nombres et textes (en francais tesseract ocrise moins bien les nombres). Refaire l'app de l'INPI avec OCRmyPDF (ou autre solition d'OCR open source)

Franck: extraction d'info de brevets 


#### Avec qui d'autre collaborer pour assurer la réussite du projet ? Pour chaque collaboration envisagée, indiquer la nature de la collaboration (partage de retours d'expériences, mise à disposition de données, écriture de code, etc.) : _TO DO_

### Le livrable final 

Traiter un cas d'usage d'extraction d'infos en faisant une pipeline de bout en bout, incluant une solution d'annotation (éventuellement avec l'active learning). 
Documenter les outils nécessaires, la méthodo, pour que ce soit transposable à d'autres cas d'usages. 


#### Nature du livrable (documentation, API, logiciel, base de données, etc.) et description sommaire (technologies) : _TO DO_
#### Les jalons intermédiaires (tests, développements, etc.): 
- Benchmark des solutions d'annotation open source pour l'annotation des structures de documents. Au préalable, lister les fonctionnalités requises pour le projet (voir le giude d'annotation d'Etalab : https://guides.etalab.gouv.fr/annotation/#introduction-pourquoi-annoter )
- Prétraitement d'images (rotation, passage en niveau de gris, jeux sur les contrastes, etc.)
- Segmentation de PDF scannés avec OpenCV (explorer d'autres solutions: DocSegTr, Doctr)
- Segmentation de PDF numérisés avec Grobid (explorer d'autres solutions)
- Définir un cas d'usage et un schéma d'annotation associé (partager un guide entre tous les membres du projet)
- Question du choix entre une segmentation graphique ou une segmentation par mots clés dans le texte (ou combiner les 2 méthodes comme avec le modèle LayoutLM) à étudier 
- Entrainer un modèles sur les données annotées 


#### Les premiers "quick wins" par lesquels nous voulons commencer
- App OCR + aide à la vérification : reprendre le code de l'INPI + implémenter l'OCR avec une solution Open source (tester OCRmyPDF, ex https://github.com/etalab-ia/pdf_api )
- Rassembler les sources de données open data et utiles au projet 


### Les sources de données envisagées (en phase d'entraîment, de tests, de production, etc.)
- rapports de recommandations de bonnes pratiques de la HAS (open data)
- contrats de session de l'INPI (partiellement en open data)
- fiches de postes de la DGGN (à vérifier si disponibles et partageables par JBF)
- PDF des déclarations de la HATVP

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
Salon Tchap "Projet_ocr_extract"

### Planification
#### Comment gérer les tâches et les TO-DO ? Issues et discussions Github, Jira, Notion, etc. ?
GitHub

### Le code
#### Où héberger le code ?
Repo Etab IA : 
OCaRIA
sOCRatext

#### Comment gérer les branches git dans votre projet ?

### Les données

#### Où héberger les éventuelles bases de données ?
Onyxia (espace de stockage partagé)

### Retour sur l'infrastructure
#### Où héberger quoi ? 
#### Avez-vous besoin de soutien infra ?

_S'il vous reste du temps, vous pouvez commencer à mettre en place ces outils (un salon tchap a déjà été créé pour chacun des projets), et comment à vous répartir des tâches, et pourquoi pas mettre à jour votre calendrier prévisionnel en conséquence._